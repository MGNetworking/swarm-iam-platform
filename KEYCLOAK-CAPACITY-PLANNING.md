# Keycloak — Capacity Planning & Load Testing

Document de référence local pour estimer la capacité d'une instance Keycloak self-hosted
et la valider par des tests de charge.

---

## Sommaire

1. [Les bonnes métriques](#1-les-bonnes-métriques)
2. [Anatomie de la consommation de ressources](#2-anatomie-de-la-consommation-de-ressources)
3. [Formule pour estimer tes besoins](#3-formule-pour-estimer-tes-besoins)
4. [Le realm n'est pas une unité de sizing](#4-le-realm-nest-pas-une-unité-de-sizing)
5. [Ordres de grandeur concrets](#5-ordres-de-grandeur-concrets)
6. [Configuration JVM dans Kubernetes](#6-configuration-jvm-dans-kubernetes)
7. [Sizing du pool de connexions PostgreSQL](#7-sizing-du-pool-de-connexions-postgresql)
8. [Impact de la durée de vie des tokens](#8-impact-de-la-durée-de-vie-des-tokens)
9. [Load testing — les fondamentaux](#9-load-testing--les-fondamentaux)
10. [Script k6 complet](#10-script-k6-complet)
11. [Métriques Prometheus à surveiller](#11-métriques-prometheus-à-surveiller)
12. [Recommandations K8s pour linux-server](#12-recommandations-k8s-pour-linux-server)
13. [Checklist pré-production](#13-checklist-pré-production)

---

## 1. Les bonnes métriques

**L'erreur courante** : dimensionner en fonction du nombre total d'utilisateurs.
Un utilisateur inactif depuis 6 mois = zéro impact sur le serveur.

**Les trois métriques qui comptent vraiment :**

| Métrique | Définition | Coûteux ? |
|---|---|---|
| **Concurrent sessions** | Utilisateurs avec un token valide en ce moment | RAM (cache Infinispan) |
| **Logins/sec** | Nouvelles authentifications par seconde | CPU (bcrypt) |
| **Token refreshes/sec** | Renouvellements de token par seconde | DB (lecture session) |

> **Règle pratique** : les refreshes sont ~10x moins coûteux qu'un login.
> Un login = hachage bcrypt (lent par design). Un refresh = lookup DB + signature JWT (rapide).

---

## 2. Anatomie de la consommation de ressources

```
┌──────────────────────────────────────────────────────────────────┐
│                     Keycloak (Quarkus / JVM)                     │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐     │
│  │  RAM — JVM Heap                                         │     │
│  │  • Base JVM + Quarkus    : ~256-400 MB (overhead fixe)  │     │
│  │  • Cache sessions (Infinispan) : ~1-2 KB / session      │     │
│  │  • 10 000 sessions       : ~10-20 MB supplémentaires    │     │
│  │  • 100 000 sessions      : ~100-200 MB supplémentaires  │     │
│  └─────────────────────────────────────────────────────────┘     │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐     │
│  │  CPU — bcrypt au login                                  │     │
│  │  • Intentionnellement lent (protection brute-force)     │     │
│  │  • Cost factor par défaut Keycloak : 27 700 itérations  │     │
│  │  • ≈ 5-20 ms/login selon le CPU                         │     │
│  │  • Capacité : ~50-200 logins/sec par cœur CPU           │     │
│  │  • JWT signing (RSA/ECDSA) : rapide, négligeable        │     │
│  └─────────────────────────────────────────────────────────┘     │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐     │
│  │  Base de données (PostgreSQL)                           │     │
│  │  • Sessions persistées de façon asynchrone              │     │
│  │  • Lectures à chaque refresh token                      │     │
│  │  • Goulot si connection pool sous-dimensionné           │     │
│  └─────────────────────────────────────────────────────────┘     │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐     │
│  │  Réseau                                                 │     │
│  │  • JWT ≈ 1-2 KB par token                               │     │
│  │  • Authorization Code flow ≈ 3-4 requêtes HTTP          │     │
│  │  • Négligeable même à 500 logins/sec (< 1 Mbps)         │     │
│  └─────────────────────────────────────────────────────────┘     │
└──────────────────────────────────────────────────────────────────┘
```

**Conclusion :** le réseau n'est jamais le goulot. C'est presque toujours le **CPU (bcrypt)** qui limite
le débit de login, et la **RAM** qui limite le nombre de sessions simultanées.

---

## 3. Formule pour estimer tes besoins

### Étape 1 — Estimer les sessions actives

```
Sessions actives = Utilisateurs_actifs_par_jour × Taux_simultanéité
```

Exemples de taux de simultanéité selon le type d'application :

| Type d'app | Taux simultanéité | Exemple : 1 000 users/jour |
|---|---|---|
| SaaS B2B (horaires bureau) | 15-25% | 150-250 sessions |
| App grand public | 5-10% | 50-100 sessions |
| App mobile 24h/24 | 2-8% | 20-80 sessions |
| Pic événementiel | 40-60% | 400-600 sessions |

### Étape 2 — Estimer les logins/sec

```
Logins/sec = Logins_par_jour / (Heures_de_pic × 3 600)
```

Exemple : 10 000 logins/jour concentrés sur 4h de pic
```
10 000 / (4 × 3 600) = 0,69 logins/sec  →  très faible charge CPU
```

Exemple extrême : 100 000 logins en 1h
```
100 000 / (1 × 3 600) = 27,7 logins/sec  →  nécessite ~1-2 CPU dédiés
```

### Étape 3 — Calculer la RAM nécessaire

```
RAM_heap = RAM_base + (sessions × 2 KB)
RAM_base ≈ 512 MB (JVM + Quarkus + overhead)
```

| Sessions actives | RAM heap recommandée |
|---|---|
| < 5 000 | 512 MB - 1 GB |
| 5 000 - 50 000 | 1 - 2 GB |
| 50 000 - 200 000 | 2 - 4 GB |
| > 200 000 | Passer en cluster Keycloak (HA) |

---

## 4. Le realm n'est pas une unité de sizing

Un realm = **frontière de sécurité et d'isolation logique**, pas physique.

```
┌─────────────────────────────────────────┐
│          Keycloak Instance (JVM)        │
│                                         │
│  ┌──────────┐  ┌──────────┐  ┌───────┐  │
│  │ Realm A  │  │ Realm B  │  │ Realm │  │
│  │ 1 000 u. │  │ 2 000 u. │  │  C   │  │
│  └──────────┘  └──────────┘  └───────┘  │
│                                         │
│  Heap partagé  ──►  même JVM            │
│  DB partagée   ──►  même PostgreSQL     │
│  CPU partagé   ──►  même nœud           │
└─────────────────────────────────────────┘
```

**Ce que ça implique :**
- Un realm avec 10 000 users inactifs = presque zéro impact
- La charge d'un realm "bruyant" (beaucoup de logins) pénalise tous les autres
- Si un tenant a une charge très élevée et isolée → instance Keycloak dédiée

**Cas d'usage des realms :**
- `master` : administration uniquement (ne jamais mettre de vrais users dedans)
- `production` : utilisateurs réels de l'application
- `staging` : tests pré-production
- Multi-tenant : un realm par client (isolation des données)

---

## 5. Ordres de grandeur concrets

Benchmarks basés sur les tests officiels Red Hat / Keycloak (Quarkus mode) :

| Ressources allouées | Sessions simultanées | Logins/sec | Refreshes/sec |
|---|---|---|---|
| 1 vCPU / 1 GB RAM | ~2 000 | ~30 | ~200 |
| 2 vCPU / 2 GB RAM | ~10 000 | ~80 | ~600 |
| 2 vCPU / 4 GB RAM | ~30 000 | ~100 | ~800 |
| 4 vCPU / 8 GB RAM | ~100 000 | ~300 | ~2 000 |
| 8 vCPU / 16 GB RAM | ~300 000 | ~600 | ~4 000 |

> Ces chiffres sont indicatifs sur un seul nœud. Pour dépasser ces limites, on passe en cluster
> Keycloak avec Infinispan distribué (hors scope de ce projet).

**Contexte de ce projet (linux-server) :**
Un VPS 2-4 vCPU / 4-8 GB RAM supporte sans problème un usage PME / projet perso
(centaines à milliers d'utilisateurs actifs simultanément).

---

## 6. Configuration JVM dans Kubernetes

Keycloak (Quarkus) lit les variables d'environnement suivantes pour la JVM :

```yaml
# Dans k8s/overlays/linux-server/patches/keycloak-deployment.yaml
env:
  # Taille du heap JVM — adapter selon la RAM allouée
  - name: JAVA_OPTS_APPEND
    value: "-Xms256m -Xmx1024m -XX:+UseG1GC -XX:MaxGCPauseMillis=200"

  # Workers HTTP (défaut : nb_cores × 8 — souvent trop élevé sur petit VPS)
  - name: KC_HTTP_MAX_QUEUED_REQUESTS
    value: "1000"

  # Pool de connexions vers PostgreSQL (voir section 7)
  - name: KC_DB_POOL_INITIAL_SIZE
    value: "5"
  - name: KC_DB_POOL_MIN_SIZE
    value: "5"
  - name: KC_DB_POOL_MAX_SIZE
    value: "20"
```

### Règle pour Xmx

```
Xmx = RAM_allouée_au_pod × 0,75
```

Exemples :
- Pod limité à 1 GB RAM → `-Xmx768m`
- Pod limité à 2 GB RAM → `-Xmx1536m`
- Pod limité à 4 GB RAM → `-Xmx3g`

> Ne jamais mettre `Xmx` supérieur aux limits K8s → OOMKill garanti.

### G1GC vs ZGC

| Collecteur | Usage recommandé |
|---|---|
| **G1GC** (défaut) | < 4 GB heap — bon équilibre latence/throughput |
| **ZGC** | > 4 GB heap — pauses GC ultra-courtes (< 1ms) |

Pour changer : `-XX:+UseZGC` à la place de `-XX:+UseG1GC`.

---

## 7. Sizing du pool de connexions PostgreSQL

Keycloak maintient un pool de connexions persistant vers PostgreSQL.
Trop peu de connexions = goulot. Trop = saturation de PostgreSQL.

### Formule

```
KC_DB_POOL_MAX_SIZE = (nb_threads_keycloak × 0,5) + marge
```

Valeurs pratiques selon la taille du VPS :

| VPS | `KC_DB_POOL_MAX_SIZE` | `max_connections` PostgreSQL |
|---|---|---|
| 2 vCPU / 4 GB | 15-20 | 100 (défaut) |
| 4 vCPU / 8 GB | 25-40 | 200 |
| 8 vCPU / 16 GB | 50-80 | 300 |

> Penser à réserver des connexions pour les admins PostgreSQL (`superuser_reserved_connections`).
> Sur un VPS solo : `max_connections = 100`, `KC_DB_POOL_MAX_SIZE = 20` est un bon départ.

---

## 8. Impact de la durée de vie des tokens

La durée de vie des tokens **Access Token** et **Refresh Token** impacte directement
le nombre de sessions actives en mémoire.

### Access Token

- Durée par défaut Keycloak : **5 minutes**
- Court → sécurisé (fenêtre de compromission limitée)
- Long → moins de refreshes, moins de DB reads

### Refresh Token

- Durée par défaut Keycloak : **30 minutes** (session SSO : 10h)
- Tant que le refresh token est valide → session en cache

### Formule sessions actives vs durée de vie

```
Sessions_actives_à_instant_T = Logins_par_heure × (Durée_SSO_session_heures)
```

Exemple :
- 1 000 logins/heure, session SSO de 8h
- Sessions actives en moyenne : 1 000 × 8 = **8 000 sessions simultanées**

> Réduire la session SSO (ex: 2h au lieu de 8h) peut diviser par 4 la RAM nécessaire,
> au prix d'une reconnexion plus fréquente pour les utilisateurs inactifs.

### Recommandations pratiques

| Contexte | Access Token | Refresh Token | Session SSO |
|---|---|---|---|
| API B2B interne | 15 min | 2h | 8h |
| App grand public | 5 min | 30 min | 1-2h |
| Application mobile | 5-15 min | 7 jours | 30 jours |
| Administration critique | 1-5 min | 15 min | 30 min |

---

## 9. Load testing — les fondamentaux

### Différence avec les tests d'intégration

```
Tests d'intégration :  "Est-ce que ça fonctionne correctement ?"
                        → vérifie la CORRECTION du comportement

Load testing :          "Jusqu'à quelle charge ça tient ?"
                        → mesure la CAPACITÉ sous pression
```

Les tests d'intégration ne diront jamais que Keycloak tombe à 500 utilisateurs simultanés.
C'est le rôle du load testing.

### Les outils

| Outil | Langage | Points forts |
|---|---|---|
| **k6** (Grafana) | JavaScript | Léger, DSL moderne, excellent pour auth flows — **recommandé** |
| **Gatling** | Scala/DSL | Utilisé par Red Hat pour les benchmarks Keycloak officiels |
| **Locust** | Python | Simple à démarrer, bon pour prototyper |
| **JMeter** | Java + GUI | Classique, lourd, bon pour les équipes habituées |

> Keycloak maintient un projet officiel de benchmark :
> https://github.com/keycloak/keycloak-benchmark (basé sur Gatling + k6)

### Les 3 types de tests à connaître

```
┌─────────────────────────────────────────────────────────────┐
│  1. RAMP-UP TEST (test de montée en charge)                 │
│                                                             │
│  VUs  ▲                                                     │
│  100  │                              ╭──────                │
│   80  │                         ╭───╯                       │
│   60  │                    ╭───╯                            │
│   40  │               ╭───╯                                 │
│   20  │          ╭───╯                                      │
│    0  └──────────┴──────────────────────────────────► temps │
│                                                             │
│  But : trouver le point de rupture (latence qui s'emballe,  │
│         erreurs qui apparaissent)                           │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  2. SOAK TEST (test d'endurance)                            │
│                                                             │
│  VUs  ▲                                                     │
│   50  │       ╭──────────────────────────────╮              │
│    0  └───────┴──────────────────────────────┴─────► temps  │
│               │◄──────── 2h - 24h ──────────►│              │
│                                                             │
│  But : détecter les fuites mémoire, dégradation du pool DB, │
│         saturation progressive des connexions               │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  3. SPIKE TEST (test de pic)                                │
│                                                             │
│  VUs  ▲                                                     │
│  500  │          ╭──╮                                       │
│   50  │    ╭─────╯  ╰─────╮  ╭──╮  ╭──────────────         │
│    0  └────┴───────────────┴──┴──┴──┴──────────────► temps  │
│                                                             │
│  But : simuler un pic de trafic soudain (campagne mailing,  │
│         événement, flash sale) — le système récupère-t-il ? │
└─────────────────────────────────────────────────────────────┘
```

---

## 10. Script k6 complet

Installation : `brew install k6` / `apt install k6` / Docker

```javascript
// keycloak-load-test.js
// Usage : k6 run --vus 50 --duration 5m keycloak-load-test.js

import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate, Trend } from 'k6/metrics';

// ── Configuration ──────────────────────────────────────────────────────────
const KEYCLOAK_URL = __ENV.KC_URL || 'https://auth.example.com';
const REALM        = __ENV.KC_REALM || 'production';
const CLIENT_ID    = __ENV.KC_CLIENT || 'myapp';
const USERNAME     = __ENV.KC_USER || 'testuser@example.com';
const PASSWORD     = __ENV.KC_PASS || 'testpassword';

// ── Métriques custom ────────────────────────────────────────────────────────
const loginErrors   = new Rate('login_errors');
const refreshErrors = new Rate('refresh_errors');
const loginDuration = new Trend('login_duration_ms', true);

// ── Scénario de montée en charge progressive ────────────────────────────────
export const options = {
  stages: [
    { duration: '1m',  target: 10  },  // Montée douce
    { duration: '2m',  target: 50  },  // Charge nominale
    { duration: '2m',  target: 100 },  // Stress
    { duration: '1m',  target: 200 },  // Pic
    { duration: '2m',  target: 50  },  // Retour à la normale
    { duration: '1m',  target: 0   },  // Descente
  ],
  thresholds: {
    // Critères de succès / échec du test
    'http_req_duration{name:login}':   ['p(95)<2000'],  // 95% des logins < 2s
    'http_req_duration{name:refresh}': ['p(95)<500'],   // 95% des refreshes < 500ms
    'login_errors':                    ['rate<0.01'],   // < 1% d'erreurs de login
    'refresh_errors':                  ['rate<0.01'],
  },
};

const TOKEN_URL = `${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/token`;

// ── Scénario principal ──────────────────────────────────────────────────────
export default function () {

  // 1. Login (Authorization Code avec ROPC pour les tests)
  const loginStart = Date.now();
  const loginRes = http.post(TOKEN_URL, {
    grant_type: 'password',
    client_id:  CLIENT_ID,
    username:   USERNAME,
    password:   PASSWORD,
  }, { tags: { name: 'login' } });

  loginDuration.add(Date.now() - loginStart);

  const loginOk = check(loginRes, {
    'login: status 200':       (r) => r.status === 200,
    'login: access_token ok':  (r) => r.json('access_token') !== undefined,
  });
  loginErrors.add(!loginOk);

  if (!loginOk) {
    console.error(`Login échoué [${loginRes.status}]: ${loginRes.body}`);
    return;
  }

  const accessToken  = loginRes.json('access_token');
  const refreshToken = loginRes.json('refresh_token');

  // 2. Utilisation de l'application (simule le temps passé connecté)
  sleep(Math.random() * 15 + 5); // 5 à 20 secondes

  // 3. Refresh token (simule le renouvellement automatique côté client)
  const refreshRes = http.post(TOKEN_URL, {
    grant_type:    'refresh_token',
    client_id:     CLIENT_ID,
    refresh_token: refreshToken,
  }, { tags: { name: 'refresh' } });

  const refreshOk = check(refreshRes, {
    'refresh: status 200':      (r) => r.status === 200,
    'refresh: new token ok':    (r) => r.json('access_token') !== undefined,
  });
  refreshErrors.add(!refreshOk);

  // 4. Appel API authentifié (si applicable)
  // Décommenter pour tester un endpoint protégé
  // http.get('https://api.example.com/protected', {
  //   headers: { Authorization: `Bearer ${accessToken}` },
  //   tags: { name: 'api_call' },
  // });

  // 5. Logout (optionnel — libère la session côté serveur)
  http.post(`${KEYCLOAK_URL}/realms/${REALM}/protocol/openid-connect/logout`, {
    client_id:     CLIENT_ID,
    refresh_token: refreshToken,
  }, { tags: { name: 'logout' } });

  sleep(1);
}
```

### Lancer le test

```bash
# Test rapide (10 users, 2 min)
k6 run --vus 10 --duration 2m \
  -e KC_URL=https://auth.tondomaine.com \
  -e KC_REALM=production \
  -e KC_CLIENT=myapp \
  -e KC_USER=testuser@example.com \
  -e KC_PASS=monmotdepasse \
  keycloak-load-test.js

# Avec sortie JSON pour analyse
k6 run --out json=results.json keycloak-load-test.js

# Avec sortie vers Grafana Cloud k6
k6 run --out cloud keycloak-load-test.js
```

### Interpréter les résultats k6

```
✓ login: status 200 ............. 2813/2813 (100%)
✓ login: access_token ok ........ 2813/2813 (100%)
✓ refresh: status 200 ........... 2801/2801 (100%)

login_duration_ms................: avg=487ms  p(95)=1.2s  p(99)=2.1s
http_req_duration{name:login}....: avg=487ms  p(95)=1.2s  ✓ < 2s
http_req_duration{name:refresh}..: avg=45ms   p(95)=120ms ✓ < 500ms
login_errors.....................: 0.00%      ✓ < 1%
```

**Signaux d'alerte :**
- `p(95)` du login dépasse 2s → CPU saturé (bcrypt)
- `p(95)` du refresh dépasse 500ms → pool DB saturé ou DB lente
- Taux d'erreur > 1% → limite de connexions atteinte ou OOMKill

---

## 11. Métriques Prometheus à surveiller

Keycloak expose des métriques Prometheus sur `/metrics` (à activer via `KC_METRICS_ENABLED=true`).

### Métriques Keycloak

```promql
# Taux de logins réussis/échoués (par realm)
rate(keycloak_logins_total[5m])
rate(keycloak_failed_login_attempts_total[5m])

# Nombre de sessions actives par realm
keycloak_active_sessions

# Latence des requêtes HTTP (P95)
histogram_quantile(0.95, rate(http_server_requests_seconds_bucket[5m]))

# Utilisation du cache Infinispan (sessions en mémoire)
vendor_cache_manager_default_cache_approximate_entries_in_memory
```

### Métriques JVM (exposées par Quarkus)

```promql
# Heap utilisé vs alloué
jvm_memory_used_bytes{area="heap"}
jvm_memory_committed_bytes{area="heap"}

# Pression GC (pause > 500ms = problème)
jvm_gc_pause_seconds_max

# Threads actifs
jvm_threads_live_threads
```

### Métriques PostgreSQL (via postgres_exporter)

```promql
# Connexions actives vs max
pg_stat_database_numbackends / pg_settings_max_connections

# Transactions par seconde
rate(pg_stat_database_xact_commit[5m])

# Temps de requête moyen
rate(pg_stat_statements_total_time[5m]) / rate(pg_stat_statements_calls[5m])
```

### Dashboard Grafana recommandé

Le dashboard officiel Keycloak pour Grafana : ID **14390**
(importer depuis grafana.com/dashboards/14390)

---

## 12. Recommandations K8s pour linux-server

Configuration recommandée pour un VPS standard (2-4 vCPU, 4-8 GB RAM) :

```yaml
# Patch à appliquer dans k8s/overlays/linux-server/patches/keycloak-deployment.yaml
resources:
  requests:
    cpu: "500m"      # 0.5 CPU garanti au démarrage
    memory: "768Mi"  # Assure le scheduling sur le nœud
  limits:
    cpu: "2000m"     # Max 2 CPU (évite d'écraser les autres pods)
    memory: "1536Mi" # Xmx doit être ≤ 75% de cette valeur → Xmx1152m

env:
  - name: JAVA_OPTS_APPEND
    value: "-Xms256m -Xmx1152m -XX:+UseG1GC -XX:MaxGCPauseMillis=200"

  # Pool DB adapté à un VPS moyen
  - name: KC_DB_POOL_MIN_SIZE
    value: "5"
  - name: KC_DB_POOL_MAX_SIZE
    value: "20"

  # Activer les métriques Prometheus
  - name: KC_METRICS_ENABLED
    value: "true"

  # Health checks
  - name: KC_HEALTH_ENABLED
    value: "true"
```

### Probe de liveness/readiness

```yaml
livenessProbe:
  httpGet:
    path: /health/live
    port: 9000
  initialDelaySeconds: 60
  periodSeconds: 30
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /health/ready
    port: 9000
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 3
```

> Keycloak met ~30-60s à démarrer selon la taille du heap. Sans probe adaptée,
> K8s tue le pod avant qu'il soit prêt.

---

## 13. Checklist pré-production

### Sizing validé

- [ ] Sessions actives estimées (formule section 3 appliquée)
- [ ] Logins/sec estimés et vérifiés compatibles avec les CPUs alloués
- [ ] RAM `limits` ≥ RAM_base + sessions × 2 KB + 25% marge
- [ ] `Xmx` = 75% de `limits.memory`

### PostgreSQL

- [ ] `KC_DB_POOL_MAX_SIZE` dimensionné (section 7)
- [ ] `max_connections` PostgreSQL > `KC_DB_POOL_MAX_SIZE` × nb_pods_KC
- [ ] Backup PostgreSQL opérationnel + backup off-site NAS testé

### Tokens

- [ ] Durée de vie Access Token revue (défaut 5min — ok pour la plupart des cas)
- [ ] Durée de vie Session SSO revue selon le contexte utilisateur

### Sécurité

- [ ] Realm `master` réservé à l'administration uniquement
- [ ] Brute-force protection activée (Realm Settings > Security Defenses)
- [ ] Password policy configurée (min length, complexity)
- [ ] Client secrets rotatés

### Observabilité

- [ ] `KC_METRICS_ENABLED=true`
- [ ] `KC_HEALTH_ENABLED=true`
- [ ] Prometheus scrape configuré sur `/metrics`
- [ ] Dashboard Grafana importé (ID 14390)
- [ ] Alertes sur : heap > 80%, login errors > 1%, latence P95 > 2s

### Load testing

- [ ] Ramp-up test exécuté (point de rupture identifié)
- [ ] Soak test ≥ 1h exécuté (pas de fuite mémoire)
- [ ] `p(95)` login < 2s sous charge nominale
- [ ] `p(95)` refresh < 500ms sous charge nominale

---

*Sources : [Keycloak Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/),
[keycloak/keycloak-benchmark](https://github.com/keycloak/keycloak-benchmark),
[Red Hat SSO Performance Tuning](https://access.redhat.com/documentation/en-us/red_hat_single_sign-on)*

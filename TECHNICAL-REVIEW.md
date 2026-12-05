# Analyse technique — swarm-iam-platform

Évaluation du niveau de maturité du projet, des gaps à combler pour une mise en production réelle,
et des alternatives architecturales disponibles avec k3s.

---

## Sommaire

- [1. Niveau de maturité actuel](#1-niveau-de-maturité-actuel)
- [2. Ce qui est bien fait](#2-ce-qui-est-bien-fait)
- [3. Ce qui manque pour la production](#3-ce-qui-manque-pour-la-production)
  - [3.1 TLS / HTTPS](#31-tls--https)
  - [3.2 Gestion des secrets](#32-gestion-des-secrets)
  - [3.3 Isolation réseau (NetworkPolicy)](#33-isolation-réseau-networkpolicy)
  - [3.4 Haute disponibilité (HA)](#34-haute-disponibilité-ha)
  - [3.5 Observabilité](#35-observabilité)
  - [3.6 Mise à jour sans coupure](#36-mise-à-jour-sans-coupure)
  - [3.7 Test de restauration automatisé](#37-test-de-restauration-automatisé)
  - [3.8 Limites de ressources et qualité de service](#38-limites-de-ressources-et-qualité-de-service)
- [4. Alternatives architecturales avec k3s](#4-alternatives-architecturales-avec-k3s)
  - [4.1 Helm au lieu de Kustomize](#41-helm-au-lieu-de-kustomize)
  - [4.2 GitOps avec Flux CD](#42-gitops-avec-flux-cd)
  - [4.3 GitOps avec ArgoCD](#43-gitops-avec-argocd)
  - [4.4 Terraform pour provisionner l'infrastructure](#44-terraform-pour-provisionner-linfrastructure)
  - [4.5 K3s HA (3 nœuds) avec embedded etcd](#45-k3s-ha-3-nœuds-avec-embedded-etcd)
  - [4.6 Rancher pour la gestion multi-cluster](#46-rancher-pour-la-gestion-multi-cluster)
- [5. Roadmap de mise en production](#5-roadmap-de-mise-en-production)

---

## 1. Niveau de maturité actuel

**Verdict : environnement de staging robuste / infrastructure personnelle sécurisée.**

Le projet n'est pas prêt pour une production avec des utilisateurs réels tels quel, mais il
constitue une base architecturale solide. Les pratiques d'ingénierie sont correctes : le code
est structuré, versionné, documenté, et les scripts sont idempotents.

| Domaine | Note | Commentaire |
|---|---|---|
| Architecture K8s | ✅ Bonne | Kustomize overlays, séparation base/env |
| Sécurité des secrets | ⚠️ Partielle | Scripts bash, pas de gestionnaire de secrets |
| Réseau | ❌ Insuffisant | Pas de TLS, pas de NetworkPolicy |
| Résilience | ❌ Single-node | Un crash serveur = coupure totale |
| Observabilité | ❌ Absente | Aucun monitoring, aucune alerte |
| Backup | ✅ Correct | Local + off-site, mais pas de test auto |
| CI/CD | ⚠️ Manuel | Scripts idempotents, mais pas de GitOps |
| Documentation | ✅ Bonne | Guides par environnement, référence scripts |

---

## 2. Ce qui est bien fait

### Kustomize overlays (séparation base / environnements)

Le projet utilise la bonne pratique Kustomize : une `base/` commune et des overlays par environnement.
Aucune valeur hardcodée dans la base — tout ce qui diffère par environnement est dans un patch.

```
k8s/base/           ← manifests communs, pas de valeur spécifique à un env
k8s/overlays/
  linux-server/     ← patches pour VPS bare metal
  local-dev/        ← patches pour WSL2 (StorageClass, hostname local, mode dev)
  cloud/azure/      ← patches pour AKS
  cloud/aws/        ← patches pour EKS
```

Cette organisation permet de déployer sur n'importe quel environnement avec une seule commande
(`kubectl apply -k`) sans modifier les manifests de base.

### Secrets hors du dépôt git

Les secrets ne sont jamais dans le dépôt. Les fichiers `.env` sont ignorés par `.gitignore`,
et les secrets Kubernetes sont créés à l'exécution par des scripts dédiés qui lisent le `.env`
local. Un attaquant ayant accès au dépôt git ne peut pas récupérer les mots de passe.

### Scripts idempotents

Tous les scripts peuvent être relancés plusieurs fois sans effet de bord. La création de secrets
Kubernetes utilise le pattern `--dry-run=client -o yaml | kubectl apply -f -` qui crée ou met
à jour sans jamais échouer si la ressource existe déjà. Cela est fondamental pour l'automatisation
et les pipelines CI/CD.

### Stratégie de backup en deux couches

```
PostgreSQL (pod k8s)
    │
    ▼ pg_dumpall (CronJob 2h)
💾 /var/backups/postgresql/  (disque VPS — hostPath)
    │
    ▼ rclone copy (CronJob 3h, 1h après le backup local)
🗄️ NAS Synology /Backup-server/postgresql/  (réseau local)
```

La séquence est intentionnelle : le CronJob rclone part 1 heure après le backup local pour
s'assurer que le fichier `.sql.gz` du jour est présent avant la synchronisation. La rétention
est de 30 jours sur le disque local (gérée par `find -mtime`). `rclone copy` (pas `sync`) évite
la suppression accidentelle sur le NAS si le dossier source est vide.

### Logging standardisé

Chaque script produit un fichier de log horodaté dans `log/<categorie>/script_YYYY-MM-DD_HH-MM-SS.log`.
Les secrets ne sont jamais loggués : le pipeline `kubectl create --dry-run | kubectl apply` loggue
uniquement la sortie de `kubectl apply` ("configured" ou "unchanged"), pas le YAML contenant les
valeurs base64.

### Multi-environnements cohérents

Le même overlay Kustomize est utilisé pour `linux-server` et `local-dev`, avec uniquement les
différences nécessaires (StorageClass `local-path` vs `hostPath`, hostname, mode `start-dev`).
Un déploiement qui fonctionne en `local-dev` a toutes les chances de fonctionner sur `linux-server`.

---

## 3. Ce qui manque pour la production

### 3.1 TLS / HTTPS

**Risque actuel :** tous les échanges entre le navigateur et Keycloak transitent en HTTP.
Les tokens OAuth 2.0, les mots de passe, et les données de session circulent en clair sur le réseau.
C'est inacceptable pour une plateforme IAM.

**Solution : cert-manager + Let's Encrypt**

cert-manager est un opérateur Kubernetes qui gère automatiquement les certificats TLS.
Il s'intègre nativement avec Traefik.

```bash
# 1. Installer cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml

# 2. Créer un ClusterIssuer Let's Encrypt (production)
```

```yaml
# k8s/base/cert-manager/cluster-issuer.yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@mondomaine.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            class: traefik
```

```yaml
# patch pour l'Ingress Keycloak (linux-server)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: keycloak
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    traefik.ingress.kubernetes.io/router.entrypoints: websecure
    traefik.ingress.kubernetes.io/router.tls: "true"
spec:
  tls:
    - hosts:
        - keycloak.mondomaine.com
      secretName: keycloak-tls
```

cert-manager détecte l'annotation, contacte Let's Encrypt, complète le challenge HTTP-01
via Traefik, et place le certificat dans le secret `keycloak-tls`. Renouvellement automatique
30 jours avant expiration.

**Côté Keycloak**, il faut aussi activer HTTPS et désactiver HTTP en production :

```yaml
env:
  - name: KC_HTTP_ENABLED
    value: "false"   # était "true" — désactiver en prod
  - name: KC_HTTPS_CERTIFICATE_FILE
    value: /etc/x509/https/tls.crt
  - name: KC_HTTPS_CERTIFICATE_KEY_FILE
    value: /etc/x509/https/tls.key
```

---

### 3.2 Gestion des secrets

**Problème actuel :** les secrets viennent d'un fichier `.env` sur le filesystem du poste de
déploiement. Si ce poste est compromis, les mots de passe sont exposés. De plus, il n'y a
aucune rotation automatique, aucune auditabilité des accès, et aucune révocation possible.

**Solution A — External Secrets Operator + HashiCorp Vault (on-premise)**

External Secrets Operator (ESO) est un opérateur Kubernetes qui synchronise des secrets depuis
un gestionnaire de secrets externe vers des secrets Kubernetes natifs.

```
HashiCorp Vault (serveur dédié ou pod k8s)
    │
    ▼ ESO lit les secrets au démarrage et à intervalles réguliers
Kubernetes Secrets (pg-password, redis-password, keycloak-admin)
    │
    ▼ montés dans les pods comme d'habitude
```

```yaml
# Définition d'un ExternalSecret
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: pg-password
  namespace: iam-system
spec:
  refreshInterval: 1h   # re-synchronise toutes les heures
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: pg-password   # nom du secret K8s créé
  data:
    - secretKey: password
      remoteRef:
        key: iam-platform/postgresql
        property: password
```

**Solution B — AWS Secrets Manager / Azure Key Vault (cloud)**

Pour les overlays `cloud/azure` et `cloud/aws`, ESO s'intègre nativement avec les services
de secrets cloud respectifs. Aucun serveur Vault à maintenir.

```yaml
# SecretStore pour Azure Key Vault
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: azure-keyvault
spec:
  provider:
    azurekv:
      vaultUrl: "https://mon-keyvault.vault.azure.net"
      authType: WorkloadIdentity
```

**Solution C — SOPS + age (minimaliste, adapté à ce projet)**

Pour un projet personnel sans infra Vault, SOPS chiffre les secrets directement dans git.
La clé de déchiffrement (`age`) est stockée hors du dépôt.

```bash
# Chiffrer le .env avec age
sops --encrypt --age age1xxxxxxxxxx environments/linux-server/.env > environments/linux-server/.env.enc

# Le .env.enc est commité — lisible uniquement avec la clé privée age
# Déchiffrement au déploiement
sops --decrypt environments/linux-server/.env.enc > environments/linux-server/.env
```

---

### 3.3 Isolation réseau (NetworkPolicy)

**Problème actuel :** tous les pods dans `iam-system` peuvent communiquer librement entre eux
et vers l'extérieur. Un pod Keycloak compromis peut interroger directement PostgreSQL avec
des requêtes arbitraires sans passer par l'application.

**Solution : NetworkPolicy Kubernetes**

```yaml
# Politique pour PostgreSQL : accepte uniquement les connexions de Keycloak
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgresql-ingress
  namespace: iam-system
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: postgresql
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: keycloak
      ports:
        - protocol: TCP
          port: 5432

---
# Politique pour Redis : accepte uniquement les connexions de Keycloak
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: redis-ingress
  namespace: iam-system
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: redis
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: keycloak
      ports:
        - protocol: TCP
          port: 6379
```

> **Note k3s :** le plugin CNI par défaut de k3s est `flannel` qui **ne supporte pas** les
> NetworkPolicy. Il faut remplacer flannel par `Calico` ou `Cilium` lors de l'installation :
> ```bash
> curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--disable=traefik --flannel-backend=none \
>   --disable-network-policy" sh -
> # Puis installer Calico
> kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
> ```

---

### 3.4 Haute disponibilité (HA)

**Problème actuel :** k3s tourne sur un seul nœud. Si le serveur est redémarré pour une mise
à jour, tombe en panne, ou si le disque est plein, Keycloak est indisponible. Pour une plateforme
IAM, cela signifie que tous les utilisateurs et toutes les applications qui dépendent du SSO
sont bloqués.

**Solution A — k3s HA avec 3 nœuds server et embedded etcd**

k3s supporte nativement un mode HA avec `--cluster-init` et embedded etcd (depuis k3s v1.19).
Il faut 3 nœuds server (nombre impair pour le quorum etcd) et un LoadBalancer devant les API servers.

```
┌─────────────────────────────────────────────────────┐
│                   LoadBalancer                       │
│              (HAProxy ou cloud LB)                   │
│        IP publique → 3 nœuds API server             │
└───────────┬──────────────┬──────────────┬───────────┘
            │              │              │
    ┌───────▼──────┐ ┌─────▼──────┐ ┌────▼───────┐
    │  Server 1    │ │  Server 2  │ │  Server 3  │
    │  (etcd)      │ │  (etcd)    │ │  (etcd)    │
    │  control-    │ │  control-  │ │  control-  │
    │  plane       │ │  plane     │ │  plane     │
    └──────────────┘ └────────────┘ └────────────┘
```

```bash
# Nœud 1 — initialise le cluster etcd
curl -sfL https://get.k3s.io | K3S_TOKEN=SECRET_CLUSTER \
  INSTALL_K3S_EXEC="server --cluster-init --disable=traefik \
  --tls-san IP_LOADBALANCER" sh -

# Nœuds 2 et 3 — rejoignent le cluster
curl -sfL https://get.k3s.io | K3S_TOKEN=SECRET_CLUSTER \
  INSTALL_K3S_EXEC="server --server https://IP_NOEUD1:6443 --disable=traefik \
  --tls-san IP_LOADBALANCER" sh -
```

Les pods (Keycloak, PostgreSQL, Redis) sont schedulés sur les nœuds disponibles. Avec 3 nœuds,
1 nœud peut tomber sans perte de service (quorum etcd maintenu à 2/3).

**Solution B — PostgreSQL HA avec Patroni ou CloudNativePG**

PostgreSQL en StatefulSet single-instance est un point de défaillance unique pour les données.
[CloudNativePG](https://cloudnative-pg.io/) est un opérateur Kubernetes qui gère automatiquement
le failover PostgreSQL (primary + replicas synchrones).

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: postgresql
  namespace: iam-system
spec:
  instances: 3         # 1 primary + 2 replicas synchrones
  storage:
    size: 10Gi
  backup:
    barmanObjectStore:
      destinationPath: s3://mon-bucket/postgresql
```

---

### 3.5 Observabilité

**Problème actuel :** aucune visibilité sur l'état du système. On ne sait pas si un backup
a échoué, si la mémoire PostgreSQL est saturée, si Keycloak répond avec des erreurs 5xx, ou
si le disque de backup approche la limite. Les incidents sont découverts par les utilisateurs.

**Solution : stack kube-prometheus-stack + Loki**

La stack `kube-prometheus-stack` (Helm chart officiel) installe en une commande :
- **Prometheus** : scrape les métriques de tous les pods
- **Grafana** : dashboards de visualisation
- **Alertmanager** : envoi d'alertes (email, Slack, PagerDuty)
- **kube-state-metrics** : métriques sur l'état des objets K8s (pods, PVC, CronJobs)

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  --set grafana.adminPassword=MonPassword
```

**Alertes critiques à configurer :**

```yaml
# Alerte si un CronJob de backup échoue
- alert: BackupCronJobFailed
  expr: kube_job_status_failed{job_name=~"postgresql-backup.*|rclone-offsite.*"} > 0
  for: 5m
  annotations:
    summary: "Backup job {{ $labels.job_name }} a échoué"

# Alerte si le PVC backup dépasse 80% de capacité
- alert: BackupPVCAlmostFull
  expr: |
    kubelet_volume_stats_used_bytes{persistentvolumeclaim="postgresql-backups"}
    / kubelet_volume_stats_capacity_bytes{persistentvolumeclaim="postgresql-backups"} > 0.80
  annotations:
    summary: "PVC postgresql-backups à {{ $value | humanizePercentage }} de sa capacité"

# Alerte si Keycloak n'est pas Running depuis 5 minutes
- alert: KeycloakDown
  expr: kube_deployment_status_replicas_available{deployment="keycloak"} == 0
  for: 5m
  annotations:
    summary: "Keycloak indisponible depuis 5 minutes"
```

**Loki** pour la centralisation des logs :

```bash
helm install loki grafana/loki-stack -n monitoring \
  --set promtail.enabled=true \
  --set grafana.enabled=false   # Grafana déjà installé avec kube-prometheus
```

Loki collecte les logs de tous les pods via Promtail et les rend interrogeables dans Grafana
avec le langage LogQL. Les logs persistent même si un pod redémarre.

---

### 3.6 Mise à jour sans coupure

**Problème actuel :** mettre à jour Keycloak de la version 26 à 27 nécessite de modifier l'image
dans le manifest, de relancer `deploy-infra.sh`, ce qui provoque un redémarrage du pod Keycloak
et une coupure de service de ~90 secondes.

**Solution A — PodDisruptionBudget**

Empêche K8s de supprimer plus d'un pod à la fois pendant une mise à jour ou une maintenance nœud :

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: keycloak-pdb
  namespace: iam-system
spec:
  minAvailable: 1   # au moins 1 pod Keycloak disponible en permanence
  selector:
    matchLabels:
      app.kubernetes.io/name: keycloak
```

**Solution B — Rolling update avec replicas > 1**

Passer Keycloak à 2 replicas permet des rolling updates sans coupure (K8s démarre le nouveau
pod avant de supprimer l'ancien) :

```yaml
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0   # jamais 0 pods disponibles
      maxSurge: 1         # au maximum 3 pods pendant la mise à jour (2+1)
```

> Keycloak 26+ supporte le mode cluster (Infinispan) pour partager les sessions entre instances.
> Sans configuration du clustering, les sessions ne sont pas partagées entre replicas — un
> utilisateur peut être déconnecté si sa requête tombe sur le nouveau pod.

---

### 3.7 Test de restauration automatisé

**Problème actuel :** les backups sont créés chaque nuit, mais personne ne vérifie qu'ils sont
réellement restaurables. Un backup corrompu ou incomplet n'est découvert qu'au moment où on
en a besoin — c'est-à-dire en situation de crise.

**Solution : CronJob de test de restauration hebdomadaire**

Un CronJob qui restaure le backup dans une base temporaire et vérifie que les tables critiques
sont présentes :

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup-restore-test
  namespace: iam-system
spec:
  schedule: "0 5 * * 0"   # tous les dimanches à 5h (après le backup de 2h)
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: restore-test
              image: postgres:17-alpine
              command: ["/bin/sh", "-c"]
              args:
                - |
                  set -eu
                  LATEST=$(ls /backups/CLUSTER-*.sql.gz | sort | tail -1)
                  echo "Test de restauration: $LATEST"

                  # Restaurer dans une base temporaire
                  createdb -h postgresql -U "$POSTGRES_USER" restore_test_$(date +%s)
                  gunzip -c "$LATEST" | psql -h postgresql -U "$POSTGRES_USER" restore_test_* \
                    --quiet 2>&1 | tail -5

                  # Vérifier que la table realm de Keycloak existe
                  TABLE_COUNT=$(psql -h postgresql -U "$POSTGRES_USER" -d kc_db \
                    -t -c "SELECT COUNT(*) FROM information_schema.tables WHERE table_name='realm'")
                  [ "$TABLE_COUNT" -gt 0 ] || { echo "ERREUR: table realm introuvable"; exit 1; }

                  echo "OK: backup valide et restaurable"
                  dropdb -h postgresql -U "$POSTGRES_USER" restore_test_*
```

---

### 3.8 Limites de ressources et qualité de service

**Problème actuel :** Redis et Traefik ont des `requests` et `limits` définis. Keycloak a une
`limit` mémoire mais PostgreSQL n'a aucune limite CPU. Sans limites, un pod peut consommer
100% des ressources du nœud et provoquer des OOMKill sur les autres pods.

**Solution : définir `requests` et `limits` pour tous les conteneurs**

```yaml
# PostgreSQL StatefulSet — à ajouter
resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    cpu: 1000m      # 1 vCPU max
    memory: 1Gi     # 1 GB max
```

Les `requests` sont utilisées par le scheduler K8s pour placer les pods. Les `limits` sont
les plafonds matériels. Un pod qui dépasse sa `limit` mémoire est tué (OOMKill). Un pod qui
dépasse sa `limit` CPU est throttlé (ralenti, pas tué).

La **Quality of Service** (QoS) K8s dépend de ces valeurs :
- `Guaranteed` : requests == limits → priorité maximale, dernier à être évicté
- `Burstable` : requests < limits → éviction possible sous pression mémoire
- `BestEffort` : aucune limite → premier évicté en cas de pression

Pour une plateforme IAM critique, tous les pods devraient être en classe `Guaranteed`.

---

## 4. Alternatives architecturales avec k3s

### 4.1 Helm au lieu de Kustomize

Keycloak, PostgreSQL et Redis disposent de Helm charts officiels maintenus par Bitnami et
la communauté.

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install postgresql bitnami/postgresql \
  -n iam-system \
  --set auth.password=MonPassword \
  --set primary.persistence.size=10Gi

helm install keycloak bitnami/keycloak \
  -n iam-system \
  --set auth.adminPassword=MonPassword \
  --set postgresql.enabled=false \
  --set externalDatabase.host=postgresql
```

**Avantages de Helm :**
- Charts maintenus par des experts — mises à jour, correctifs de sécurité inclus
- Gestion des dépendances entre charts (`requirements.yaml`)
- Rollback en une commande : `helm rollback keycloak 1`
- Templating puissant pour des configurations conditionnelles complexes

**Inconvénients de Helm :**
- Moins de contrôle sur les manifests exacts — difficile de savoir ce qui est réellement déployé
- Le `values.yaml` de Bitnami Keycloak dépasse 1000 lignes — courbe d'apprentissage élevée
- Dépendance aux releases upstream — une mise à jour du chart peut changer des comportements non documentés
- Plus difficile à auditer pour la sécurité

**Recommandation pour ce projet :** Kustomize est le bon choix pour un projet d'apprentissage
et une infrastructure contrôlée. Helm serait plus adapté si l'équipe ne veut pas maintenir les
manifests Kubernetes elle-même.

---

### 4.2 GitOps avec Flux CD

Flux CD est un opérateur Kubernetes qui surveille un dépôt git et applique automatiquement
tout changement sur la branche configurée. Plus de `deploy-infra.sh` à lancer manuellement —
un `git push` suffit.

```
Développeur → git push → GitHub
                              │
                              ▼
                     Flux CD (pod dans k3s)
                     détecte le changement
                              │
                              ▼
                     kubectl apply -k
                     (automatique)
```

**Installation de Flux CD :**

```bash
# Prérequis : GitHub token avec accès repo
export GITHUB_TOKEN=ghp_xxxxxxxxxxxx

flux bootstrap github \
  --owner=MGNetworking \
  --repository=swarm-iam-platform \
  --branch=main \
  --path=k8s/overlays/linux-server \
  --personal
```

Flux installe ses propres pods dans le namespace `flux-system` et configure une webhook GitHub.
À chaque push sur `main`, Flux réconcilie l'état du cluster avec le dépôt.

**Gestion des secrets avec SOPS dans Flux :**

Flux intègre nativement SOPS pour déchiffrer les secrets chiffrés dans git :

```yaml
# Configurer Flux pour utiliser une clé age
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: iam-platform
  namespace: flux-system
spec:
  path: ./k8s/overlays/linux-server
  decryption:
    provider: sops
    secretRef:
      name: sops-age   # clé age stockée comme secret K8s (jamais dans git)
```

**Drift detection :** si quelqu'un modifie un manifest directement via `kubectl apply` sans
passer par git, Flux détecte l'écart et remet le cluster dans l'état du dépôt dans les minutes
qui suivent. C'est la garantie de cohérence entre le code et l'infrastructure réelle.

**Avantages :** auditabilité totale (chaque déploiement = un commit git), réconciliation auto,
gestion des secrets chiffrés.  
**Inconvénients :** complexité supplémentaire, le cluster doit avoir accès à internet pour
lire le dépôt git.

---

### 4.3 GitOps avec ArgoCD

ArgoCD est une alternative à Flux avec une interface web complète pour visualiser l'état du
cluster et déclencher des déploiements manuellement.

```
Interface web ArgoCD
    ├── App: iam-platform (linux-server)  ✅ Synced
    ├── App: iam-platform (local-dev)     ⚠️ OutOfSync (1 diff)
    └── App: monitoring                    ✅ Synced
```

```bash
# Installer ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Créer une Application
argocd app create iam-platform \
  --repo https://github.com/MGNetworking/swarm-iam-platform \
  --path k8s/overlays/linux-server \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace iam-system \
  --sync-policy automated
```

**Différences Flux vs ArgoCD :**

| Critère | Flux CD | ArgoCD |
|---|---|---|
| Interface | CLI uniquement | Web UI + CLI |
| Intégration Kustomize | Native | Native |
| Ressources requises | ~50 MB RAM | ~300 MB RAM |
| Multi-cluster | Oui (via Fleet) | Oui (natif) |
| RBAC | Limité | Complet (rôles par app) |
| Courbe d'apprentissage | Modérée | Plus élevée |

**Recommandation :** Flux CD est plus léger et plus simple pour un projet single-cluster.
ArgoCD est préférable si plusieurs clusters doivent être gérés depuis un point central.

---

### 4.4 Terraform pour provisionner l'infrastructure

Terraform permet de provisionner le VPS, configurer le DNS, installer k3s, et déployer les
manifests Kubernetes dans un seul workflow déclaratif.

```hcl
# Créer le VPS chez Hetzner
resource "hcloud_server" "k3s_node" {
  name        = "iam-k3s-01"
  server_type = "cx21"        # 2 vCPU, 4 GB RAM
  image       = "ubuntu-22.04"
  location    = "nbg1"        # Nuremberg
  ssh_keys    = [hcloud_ssh_key.default.id]
}

# Configurer l'enregistrement DNS
resource "cloudflare_record" "keycloak" {
  zone_id = var.cloudflare_zone_id
  name    = "keycloak"
  value   = hcloud_server.k3s_node.ipv4_address
  type    = "A"
  ttl     = 300
}

# Installer k3s via remote-exec
resource "null_resource" "k3s_install" {
  connection {
    host        = hcloud_server.k3s_node.ipv4_address
    user        = "root"
    private_key = file("~/.ssh/id_ed25519")
  }

  provisioner "remote-exec" {
    inline = [
      "curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC='--disable=traefik' sh -"
    ]
  }
}

# Déployer les manifests Kustomize via le provider Kubernetes
resource "kubernetes_manifest" "iam_platform" {
  depends_on = [null_resource.k3s_install]
  # ...
}
```

**Avantages :** infrastructure entièrement reproductible avec `terraform apply`, destruction
propre avec `terraform destroy`, état centralisé (tfstate).

**Inconvénients :** Terraform n'est pas conçu pour gérer des déploiements Kubernetes applicatifs
en rolling update. Il gère bien la création/suppression, mal les mises à jour partielles.
Pour les manifests K8s, rester sur Kustomize/Helm et réserver Terraform à l'infrastructure
(serveur, DNS, réseau).

---

### 4.5 K3s HA (3 nœuds) avec embedded etcd

Pour un déploiement haute disponibilité sans dépendance à une base etcd externe, k3s propose
depuis la version 1.19 un mode HA avec embedded etcd.

**Architecture cible :**

```
Internet
    │
    ▼
Load Balancer (HAProxy, Nginx, ou LB cloud)
Port 6443 (API) + 80/443 (workloads)
    │
    ├──► Server Node 1  (control-plane + etcd + worker)
    │    192.168.1.10
    │
    ├──► Server Node 2  (control-plane + etcd + worker)
    │    192.168.1.11
    │
    └──► Server Node 3  (control-plane + etcd + worker)
         192.168.1.12
```

**Installation :**

```bash
# Nœud 1 — premier serveur (crée le cluster etcd)
curl -sfL https://get.k3s.io | \
  K3S_TOKEN=MON_SECRET_CLUSTER \
  INSTALL_K3S_EXEC="server \
    --cluster-init \
    --disable=traefik \
    --tls-san=IP_DU_LOAD_BALANCER \
    --tls-san=IP_NOEUD1" sh -

# Nœuds 2 et 3 — rejoignent le cluster existant
curl -sfL https://get.k3s.io | \
  K3S_TOKEN=MON_SECRET_CLUSTER \
  INSTALL_K3S_EXEC="server \
    --server=https://IP_NOEUD1:6443 \
    --disable=traefik \
    --tls-san=IP_DU_LOAD_BALANCER" sh -
```

**Quorum etcd :** avec 3 nœuds, le cluster tolère la perte de 1 nœud. Avec 5 nœuds, il tolère
la perte de 2 nœuds. Le nombre de nœuds doit toujours être impair pour éviter le split-brain.

**Impact sur ce projet :** les scripts `deploy-infra.sh` et les overlays Kustomize fonctionnent
à l'identique sur un cluster HA. Seule l'installation de k3s change.

---

### 4.6 Rancher pour la gestion multi-cluster

[Rancher](https://www.rancher.com/) est une plateforme de gestion Kubernetes open-source qui
fournit une interface web centralisée pour gérer plusieurs clusters k3s (ou tout autre cluster
K8s) depuis un seul endroit.

```
Rancher Server (cluster dédié)
    │
    ├──► Cluster linux-server (production)
    ├──► Cluster local-dev (dev/test)
    └──► Cluster cloud/azure (staging)
```

Rancher inclut :
- Interface web pour déployer des apps, voir les logs, gérer les secrets
- RBAC multi-cluster (un utilisateur peut avoir accès à dev mais pas à prod)
- Monitoring intégré (Prometheus + Grafana)
- Catalogue d'applications (Helm charts)
- Gestion des certificats

**Recommandation :** Rancher est surdimensionné pour un projet single-cluster. Il devient
pertinent à partir de 3+ clusters à gérer.

---

## 5. Roadmap de mise en production

Priorités classées par impact/effort :

| Priorité | Action | Impact | Effort | Prérequis |
|---|---|---|---|---|
| 🔴 **P0** | TLS avec cert-manager | Critique sécurité | Moyen | Nom de domaine |
| 🔴 **P0** | Limites ressources sur tous les pods | Stabilité | Faible | — |
| 🟠 **P1** | NetworkPolicy (Calico) | Isolation réseau | Moyen | Remplacer flannel |
| 🟠 **P1** | Monitoring (kube-prometheus-stack) | Visibilité | Moyen | — |
| 🟠 **P1** | PodDisruptionBudget | Mises à jour sans coupure | Faible | — |
| 🟡 **P2** | External Secrets Operator + SOPS | Gestion secrets | Élevé | — |
| 🟡 **P2** | Loki (centralisation logs) | Observabilité | Faible | Helm |
| 🟡 **P2** | CronJob test restauration backup | Fiabilité backup | Moyen | — |
| 🟢 **P3** | k3s HA 3 nœuds | Haute disponibilité | Élevé | 3 serveurs |
| 🟢 **P3** | Flux CD / GitOps | Déploiement continu | Élevé | — |
| 🟢 **P3** | CloudNativePG (PostgreSQL HA) | Données HA | Très élevé | k3s HA |

**Chemin minimal vers la production (P0 + P1) :**

```bash
# 1. cert-manager + Let's Encrypt
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml

# 2. Monitoring
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack -n monitoring

# 3. NetworkPolicy (après remplacement flannel → Calico)
kubectl apply -f k8s/base/network-policies/

# 4. PodDisruptionBudget
kubectl apply -f k8s/base/pdb/
```

Avec ces 4 étapes, le projet passe d'un niveau staging à un niveau production acceptable
pour une infrastructure personnelle ou une petite organisation.

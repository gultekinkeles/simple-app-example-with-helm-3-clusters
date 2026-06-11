# Product Catalog Repository

Bu repository, Product Catalog uygulamasının OpenShift/Kubernetes yapılandırmalarını Helm + Kustomize Hybrid yapısıyla içerir. Uygulama üç katmanlıdır: **Database** (MariaDB), **Server** (Quarkus Backend) ve **Client** (NodeJS Frontend).

## 📋 Yeni Yapı - Helm + Kustomize Hybrid

Repository artık aşağıdaki yapıyı kullanır:

```
repo-product-catalog/
├── Chart.yaml                 # Main Helm chart metadata
├── values.yaml                # Default Helm values
├── charts/                    # Sub-charts for each component
│   ├── database/              # MariaDB sub-chart
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   │       ├── deployment.yaml
│   │       ├── service.yaml
│   │       ├── pvc.yaml
│   │       ├── secret.yaml
│   │       └── configmap.yaml
│   ├── server/                # Quarkus Server sub-chart
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   │       ├── deployment.yaml
│   │       ├── service.yaml
│   │       ├── route.yaml
│   │       ├── rolebinding.yaml
│   │       └── configmap.yaml
│   └── client/                # NodeJS Client sub-chart
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           ├── service.yaml
│           └── route.yaml
├── components/                # Legacy (deprecated) - for reference only
├── overlays/                  # Kustomize overlays
│   ├── prod/                  # Production environment
│   │   └── kustomization.yaml
│   ├── pre-prod/              # Pre-production environment
│   │   └── kustomization.yaml
│   └── test/                  # Test environment
│       └── kustomization.yaml
└── kustomization.yaml         # Root kustomization
```

## 🏗️ Architecture

### Components

| Component | Type | Image | Port |
|-----------|------|-------|------|
| Database | MariaDB | registry.redhat.io/rhel8/mariadb-103 | 3306 |
| Server | Quarkus | quay.io/gnunn/server | 8080 |
| Client | NodeJS | quay.io/gnunn/client | 8080 |

### Deployment Replicas

| Ortam | Database | Server | Client |
|-------|----------|--------|--------|
| Test | 1 | 1 | 1 |
| Pre-prod | 1 | 2 | 2 |
| Prod | 1 | 4 | 4 |

## 🚀 Quick Start

### 1. Test Ortamında Deploy

```bash
# Test'e deploy et
kubectl apply -k repo-product-catalog/overlays/test

# Status kontrol et
kubectl get all -n product-catalog-test
kubectl get routes -n product-catalog-test
```

### 2. Pre-prod'a Deploy

```bash
# Pre-prod'a deploy et
kubectl apply -k repo-product-catalog/overlays/pre-prod

# Status kontrol et
kubectl get all -n product-catalog-pre-prod
```

### 3. Production'a Deploy

```bash
# Production'a deploy et
kubectl apply -k repo-product-catalog/overlays/prod

# Status kontrol et
kubectl get all -n product-catalog-prod

# Database PVC (20Gi) kontrol et
kubectl get pvc -n product-catalog-prod
```

## 🔧 Customize

### Server Replica Count Değiştir

Production'da 6 replica istiyorsanız:

```yaml
# overlays/prod/kustomization.yaml
helmCharts:
  - name: product-catalog
    values:
      server:
        replicaCount: 6    # Change this
```

Sonra reapply et:
```bash
kubectl apply -k repo-product-catalog/overlays/prod
```

### Database Credentials Değiştir

```yaml
# values.yaml veya overlay'deki values
database:
  credentials:
    username: myuser        # Change
    password: MySecurePass  # Change
    rootPassword: MyRootPass  # Change
    databaseName: mycatalog # Change
```

### Resource Limits Değiştir

```yaml
# charts/server/values.yaml
resources:
  requests:
    memory: "500Mi"       # Increase
    cpu: "200m"          # Increase
  limits:
    memory: "1Gi"         # Increase
    cpu: "500m"          # Increase
```

## 📊 Database Configuration

### Default Credentials

```
Username: productdb
Password: Demo1234
Root Password: Demo1234
Database Name: productdb
```

### Database Initialization

Database sub-chart, aşağıdaki init scripts'leri içerir:
- `90-init-database.sh` - Database initialization
- `schema.sql` - Database schema
- `import.sql` - Sample data import

Bu dosyalar `charts/database/templates/configmap.yaml`'da placeholder'dur ve gerçek içerik ile güncellenmelidir.

## 🔍 Debugging

### Build Çıktısını Kontrol Et

```bash
# Production manifest'lerini göster
kubectl kustomize repo-product-catalog/overlays/prod

# Test manifest'lerini göster
kubectl kustomize repo-product-catalog/overlays/test

# All resources
kubectl kustomize repo-product-catalog/overlays/prod | grep -E "kind:|name:"
```

### Logs Kontrol Et

```bash
# Server logs
kubectl logs -n product-catalog-prod -l app=server

# Client logs
kubectl logs -n product-catalog-prod -l app=client

# Database logs
kubectl logs -n product-catalog-prod -l app=productdb

# Stream logs (follow)
kubectl logs -n product-catalog-prod -l app=server -f
```

### Describe Resources

```bash
# Server pod details
kubectl describe pod -n product-catalog-prod -l app=server

# Database PVC status
kubectl describe pvc -n product-catalog-prod productdb

# Service details
kubectl get svc -n product-catalog-prod -o wide
```

### Database Connection Test

```bash
# Port-forward to database
kubectl port-forward -n product-catalog-prod svc/productdb 3306:3306

# Connect from local (requires mysql client)
mysql -h 127.0.0.1 -u productdb -pDemo1234 productdb

# Or through pod
kubectl exec -it -n product-catalog-prod deployment/productdb -- mysql -u productdb -pDemo1234 productdb
```

### Server Health Check

```bash
# Liveness probe endpoint
kubectl exec -it -n product-catalog-prod deployment/server -- curl http://localhost:8080/q/health/live

# Readiness probe endpoint
kubectl exec -it -n product-catalog-prod deployment/server -- curl http://localhost:8080/q/health/ready
```

## 🔄 Update Strategies

### Gradual Rollout (Canary)

```bash
# Test'te yeni version test et
kubectl set image deployment/server server=quay.io/gnunn/server:v2.0 -n product-catalog-test
kubectl rollout status deployment/server -n product-catalog-test

# Başarılıysa pre-prod'a
kubectl set image deployment/server server=quay.io/gnunn/server:v2.0 -n product-catalog-pre-prod

# Production'a sadece onaylanmış version
kubectl set image deployment/server server=quay.io/gnunn/server:v2.0 -n product-catalog-prod
```

### Rollback

```bash
# Deployment'ın history'sini göster
kubectl rollout history deployment/server -n product-catalog-prod

# Önceki versiyona rollback
kubectl rollout undo deployment/server -n product-catalog-prod
```

## 📝 Component Details

### Database (MariaDB)

- **Strategy**: Recreate (stateful workload)
- **PVC**: Persistent storage
- **Health Check**: TCP port probe
- **Init Scripts**: Schema ve sample data

### Server (Quarkus)

- **Framework**: Quarkus (Cloud-native Java)
- **Probes**: Liveness + Readiness (HTTP endpoints)
- **Config**: Kubernetes ConfigMap integration
- **Ports**: HTTP (8080), HTTPS (8443), Metrics (8778)
- **Dependencies**: Database via environment variable

### Client (NodeJS)

- **Framework**: NodeJS
- **Probes**: Liveness + Readiness (health.html)
- **Ports**: HTTP (8080)
- **Dependencies**: Server (frontend calls backend)

## 🔐 Security Notes

### Current Status (Demo)

⚠️ **WARNING**: Credentials currently hardcoded for demo purposes:
- Database password: `Demo1234`
- Root password: `Demo1234`

### Production Recommendations

1. **Use Sealed Secrets or External Secret Operator** instead of hardcoded values
2. **Enable TLS/HTTPS** for routes (secure-route.yaml patches)
3. **Network Policies** to restrict traffic
4. **RBAC** - Current RoleBinding allows view access
5. **Pod Security Policy** - Restrict privileged containers

## 🆘 Common Issues

### Issue: Database pod crashing

```bash
# Check logs
kubectl logs -n product-catalog-prod deployment/productdb

# Check PVC
kubectl describe pvc productdb -n product-catalog-prod

# Check resource usage
kubectl top pod -n product-catalog-prod -l app=productdb
```

### Issue: Server can't connect to database

```bash
# Test DNS resolution
kubectl exec -it deployment/server -n product-catalog-prod -- nslookup productdb

# Test connectivity
kubectl exec -it deployment/server -n product-catalog-prod -- telnet productdb 3306

# Check ConfigMap
kubectl get cm -n product-catalog-prod server -o yaml
```

### Issue: Routes not accessible

```bash
# Check route status
kubectl get routes -n product-catalog-prod

# Check service endpoints
kubectl get endpoints -n product-catalog-prod
```

## 📖 More Information

Helm ve Kustomize integration'ı hakkında detaylı bilgi:
[HELM-KUSTOMIZE-SETUP.md](../HELM-KUSTOMIZE-SETUP.md)

## 📝 Notes

- Helm sub-charts: `charts/` klasöründe
- Default values: `values.yaml`
- Component override'ları: `overlays/*/kustomization.yaml`
- Eski component-based yapı reference için tutulmuştur
- Database init scripts placeholder'dur - gerçek SQL'le güncellenmelidir

---
**Last Updated:** 2024
**Architecture:** 3-Tier (Database + Backend + Frontend)
**Maintainer:** DevOps Team

## Root Kustomization

`repo-product-catalog/kustomization.yaml` dosyası şu kaynakları içerir:

- `components/client/base`
- `components/server/base`
- `components/database/base`

Root kustomization ayrıca `server` ve `client` için default replika değerlerini tutar.

## Base Bileşenler

### Client Base

`components/client/base/kustomization.yaml`:

- `client-service.yaml`
- `client-route.yaml`
- `client-deployment.yaml`

Bu yapı frontend için ClusterIP Service, Route ve Deployment sağlar.

### Server Base

`components/server/base/kustomization.yaml`:

- `default-view-rolebinding.yaml`
- `server-service.yaml`
- `server-route.yaml`
- `server-deployment.yaml`
- `config/application.properties` dosyasını `ConfigMap` olarak oluşturur

### Database Base

`components/database/base/kustomization.yaml`:

- `db-pvc.yaml`
- `db-secret.yaml`
- `db-service.yaml`
- `db-deployment.yaml`
- `config/90-init-database.sh`, `config/import.sql` ve `config/schema.sql` dosyalarını `ConfigMap` olarak oluşturur

## Overlay Konfigürasyonları

### Test Ortamı (`overlays/test`)

- `resources: - ../../`
- Namespace: `product-catalog`
- `server` ve `client` için 1 replika
- `commonLabels: environment: test`
- `patchesStrategicMerge` ile `patches/route-host.yaml` uygulanır

`route-host.yaml` içinde test ortamı için aşağıdaki hostlar tanımlıdır:

- `client.apps.baremetal.konsalt.info`
- `server.apps.baremetal.konsalt.info`

### Pre-Production Ortamı (`overlays/pre-prod`)

- `resources: - ../../`
- Namespace: `product-catalog`
- `server` ve `client` için 2 replika
- `commonLabels: environment: pre-prod`

### Production Ortamı (`overlays/prod`)

- `resources: - ../../`
- Namespace: `product-catalog`
- `server` ve `client` için 4 replika
- `commonLabels: environment: prod`
- `patchesStrategicMerge` ile:
  - `patches/db-pvc-size.yaml`
  - `patches/secure-route.yaml`

`db-pvc-size.yaml` prod ortamında database PVC boyutunu `10Gi` olarak artırır.
`secure-route.yaml` prod ortamı için `Route` TLS terminasyonunu `passthrough` olarak ayarlar.

## Deployment

### Base Deployment

```bash
kubectl apply -k repo-product-catalog/
```

### Test Ortamı

```bash
kubectl apply -k repo-product-catalog/overlays/test/
```

### Pre-Production Ortamı

```bash
kubectl apply -k repo-product-catalog/overlays/pre-prod/
```

### Production Ortamı

```bash
kubectl apply -k repo-product-catalog/overlays/prod/
```

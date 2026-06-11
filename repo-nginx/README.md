# Nginx Web Server Repository

Bu repository, Nginx web server'ının OpenShift/Kubernetes yapılandırmalarını Helm + Kustomize Hybrid yapısıyla içerir.

## 📋 Yeni Yapı - Helm + Kustomize Hybrid

Repository artık aşağıdaki yapıyı kullanır:

```
repo-nginx/
├── Chart.yaml                      # Helm chart metadata
├── values.yaml                     # Default Helm values
├── templates/                      # Helm templates
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── pvc.yaml
│   ├── route.yaml
│   └── configmap.yaml
├── components/nginx/base/
│   └── kustomization.yaml          # Legacy (deprecated)
└── overlays/                       # Kustomize overlays
    ├── prod/                       # Production environment
    │   ├── kustomization.yaml
    │   └── index.html
    ├── pre-prod/                   # Pre-production environment
    │   ├── kustomization.yaml
    │   └── index.html
    └── test/                       # Test environment
        ├── kustomization.yaml
        └── index.html
```

## 🚀 Quick Start

### 1. Test Ortamında Deploy

```bash
# Test'e deploy et (1 replica)
kubectl apply -k repo-nginx/overlays/test

# Status kontrol et
kubectl get all -n web-pay-test
```

### 2. Pre-prod'a Deploy

```bash
# Pre-prod'a deploy et (2 replica)
kubectl apply -k repo-nginx/overlays/pre-prod

# Status kontrol et
kubectl get all -n web-pay-pre-prod
```

### 3. Production'a Deploy

```bash
# Production'a deploy et (3 replica)
kubectl apply -k repo-nginx/overlays/prod

# Status kontrol et
kubectl get all -n web-pay
```

## 🔧 Customize

### Replica Count Değiştir

Örneğin production'da 5 replica istiyorsanız:

```yaml
# overlays/prod/kustomization.yaml
helmCharts:
  - name: nginx
    values:
      replicaCount: 5    # Change this
```

Sonra reapply et:
```bash
kubectl apply -k repo-nginx/overlays/prod
```

### Resource Limits Değiştir

```yaml
# values.yaml
resources:
  requests:
    memory: "128Mi"      # Increase
    cpu: "200m"         # Increase
  limits:
    memory: "512Mi"      # Increase
    cpu: "1000m"        # Increase
```

## 📊 Environment Karşılaştırması

| Ortam | Namespace | Replicas | PVC Size |
|-------|-----------|----------|----------|
| Test | web-pay-test | 1 | 1Gi |
| Pre-prod | web-pay-pre-prod | 2 | 1Gi |
| Prod | web-pay | 3 | 1Gi |

## 🔍 Debugging

### Build Çıktısını Kontrol Et

```bash
# Prod manifest'lerini göster
kubectl kustomize repo-nginx/overlays/prod

# Test manifest'lerini göster
kubectl kustomize repo-nginx/overlays/test
```

### Logs Kontrol Et

```bash
# Nginx pod'unda log'lar
kubectl logs -n web-pay -l app=nginx

# All pods in test namespace
kubectl logs -n web-pay-test -l app=nginx
```

### Describe Pod

```bash
kubectl describe pod -n web-pay -l app=nginx
```

## 🔄 Yükseltme Yol Haritası

Bu yapıda, eski Kustomize-only yapısından Helm + Kustomize Hybrid'e geçtik:

- ✅ **Helm Chart** - Reusable template yapısı
- ✅ **Kustomize Overlays** - Environment-specific config
- ✅ **Values Override** - Flexible parameterization
- ✅ **Backward Compatible** - Existing deployments çalışmaya devam eder

## 📖 Daha Fazla Bilgi

Helm ve Kustomize integration'ı hakkında detaylı bilgi için:
[HELM-KUSTOMIZE-SETUP.md](../HELM-KUSTOMIZE-SETUP.md)

## 🆘 Sorun Giderme

### Helm chart bulunamıyor

```bash
helm lint ./
helm template . --values overlays/prod/values.yaml
```

### ConfigMap mismatch

Kustomization.yaml'da `disableNameSuffixHash: true` kontrol et.

## 📝 Notes

- Helm template'ler `templates/` klasöründe
- Default values `values.yaml`'da
- Environment override'ları `overlays/*/kustomization.yaml`'da
- Eski component-based yapı reference için tutulmuştur

---
**Last Updated:** 2024
**Maintainer:** DevOps Team

### Nginx Service

`components/nginx/base/nginx-service.yaml`:

- `ClusterIP` tipi Service
- Port 80 üzerinden HTTP trafiği hedefler
- `app: nginx` selector ile bağlantı kurar

### Nginx PVC

`components/nginx/base/nginx-pvc.yaml`:

- `nginx-html` PersistentVolumeClaim
- `ReadWriteOnce` erişim modu
- `1Gi` depolama talebi

### Nginx Route

`components/nginx/base/nginx-route.yaml`:

- OpenShift `Route` kaynağı tanımlar
- `nginx` servisinin `http` portuna yönlendirir

### Nginx Konfigürasyonu

`components/nginx/base/nginx-custom-config.yaml`:

- Nginx konfigürasyonunu `ConfigMap` olarak tutar
- `/tmp/html` kökünü ve `index.html` için root ayarlarını içerir

## Overlay Konfigürasyonları

### Test Ortamı (`overlays/test`)

- `resources: - ../../components/nginx/base`
- Namespace: `web-pay`
- `nginx` için 1 replika
- `commonLabels: environment: test`
- `configMapGenerator` ile `index.html` dosyası embed edilir
- `index.html` içeriği `Hello World from TEST Cluster` şeklindedir

### Pre-Prod Ortamı (`overlays/pre-prod`)

- `resources: - ../../components/nginx/base`
- Namespace: `web-pay`
- `nginx` için 2 replika
- `commonLabels: environment: pre-prod`
- `index.html` içeriği `Hello World from PRE-PROD Cluster` şeklindedir

### Prod Ortamı (`overlays/prod`)

- `resources: - ../../components/nginx/base`
- Namespace: `web-pay`
- `nginx` için 3 replika
- `commonLabels: environment: prod`
- `configMapGenerator` ile `index.html` dosyası embed edilir

## Deployment

### Test Ortamı

```bash
kubectl apply -k repo-nginx/overlays/test/
```

### Pre-Prod Ortamı

```bash
kubectl apply -k repo-nginx/overlays/pre-prod/
```

### Prod Ortamı

```bash
kubectl apply -k repo-nginx/overlays/prod/
```

## Önemli Notlar

- Base yapı `components/nginx/base` altında tanımlıdır.
- Overlay'ler ortam bazlı içerik ve replika sayısını yönetir.
- `nginx-route.yaml` OpenShift `Route` kaynağı sağlar.

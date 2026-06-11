# Helm + Kustomize Hybrid Setup Guide

Bu guide, Kustomize tabanlı repository'nin Helm + Kustomize Hybrid yapısına dönüştürülmesini anlatır.

## Genel Yapı

### Helm Nedir?
Helm, Kubernetes template engine'i olarak tanımlanabilir. YAML manifest'lerini parametrize eder ve değerlere göre generate eder.

### Kustomize Nedir?
Kustomize, native Kubernetes'te built-in olarak gelen config management tool'dur. Base ve overlay'ler kullanarak farklı environment'lar için manifest'leri override edebiliriz.

## Hybrid Yaklaşımın Avantajları

1. **Helm Charts** - Reusable, shareable, versioned yapı
2. **Kustomize Overlay'ler** - Environment-specific konfigürasyon
3. **Flexibility** - Her iki tool'un güçlü yönleri birlikte
4. **Gradual Migration** - Mevcut setup'tan kolay geçiş

## Yapı

```
repo-nginx/
├── Chart.yaml              # Helm chart metadata
├── values.yaml             # Default Helm values
├── templates/              # Helm templates
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── pvc.yaml
│   ├── route.yaml
│   └── configmap.yaml
├── components/nginx/base/  # Reference (deprecated)
└── overlays/               # Kustomize overlays
    ├── prod/
    ├── pre-prod/
    └── test/
```

## Deployment Yöntemleri

### Yöntem 1: Helm Directly (Helm-only)

```bash
# Production deployment
helm install nginx ./repo-nginx \
  --namespace web-pay \
  --values repo-nginx/overlays/prod/values-prod.yaml

# Test deployment
helm install nginx-test ./repo-nginx \
  --namespace web-pay-test \
  --values repo-nginx/overlays/test/values-test.yaml
```

### Yöntem 2: Helm + Kustomize (Recommended)

Kustomize, Helm chart'ı base olarak kullanır ve overlay'ler üzerinden customize eder:

```bash
# Production deployment
kustomize build repo-nginx/overlays/prod | kubectl apply -f -

# Test deployment  
kustomize build repo-nginx/overlays/test | kubectl apply -f -

# Pre-prod deployment
kustomize build repo-nginx/overlays/pre-prod | kubectl apply -f -
```

### Yöntem 3: kubectl apply ile (Helm integration)

```bash
# Production
kubectl apply -k repo-nginx/overlays/prod

# Test
kubectl apply -k repo-nginx/overlays/test
```

## Values Override Hiyerarşisi

```
1. Default values (values.yaml)
   ↓
2. Overlay values (kustomization.yaml içindeki values)
   ↓
3. Environment-specific patches
```

## Örnek Values Override

### Production (prod/kustomization.yaml):
```yaml
helmCharts:
  - name: nginx
    values:
      replicaCount: 3          # Default: 1
      commonLabels:
        environment: prod      # Environment tag
```

### Test (test/kustomization.yaml):
```yaml
helmCharts:
  - name: nginx
    values:
      replicaCount: 1          # Minimal for test
      commonLabels:
        environment: test
```

## Setup İşlemleri

### 1. Chart Repo Setup (Opsiyonel)

Helm chart'ı repo'ya publish etmek için:

```bash
# Chart repo oluştur
helm repo create ./repo-nginx

# Chart'ı package et
helm package ./repo-nginx

# Repo'ya ekle
helm repo add myrepo ./repo-nginx
```

### 2. Kustomize Build

```bash
# Build çıktısını görüntüle
kustomize build repo-nginx/overlays/prod

# Helm template'leri expand et
kustomize build repo-nginx/overlays/prod --enable-helm

# Dry-run yap
kubectl apply -k repo-nginx/overlays/prod --dry-run=client -o yaml
```

### 3. Deployment

```bash
# Production deploy
kubectl apply -k repo-nginx/overlays/prod

# Statu kontrol et
kubectl get all -n web-pay

# Service expose (Route via OpenShift)
kubectl get routes -n web-pay
```

### 4. Update ve Rollback

```bash
# Replica count'ı update et
# overlays/prod/kustomization.yaml dosyasını edit et ve redeploy et:
kubectl apply -k repo-nginx/overlays/prod

# Helm history
helm history nginx -n web-pay

# Rollback
helm rollback nginx -n web-pay
```

## Environment'lar Arasında Geçiş

### Test → Pre-prod

```bash
# Test'ten pre-prod'a promote
kustomize build repo-nginx/overlays/test > /tmp/test-manifest.yaml
kustomize build repo-nginx/overlays/pre-prod > /tmp/pre-prod-manifest.yaml

# Diff kontrol et
diff /tmp/test-manifest.yaml /tmp/pre-prod-manifest.yaml
```

### Pre-prod → Production

```bash
# Pre-prod'dan prod'a promote
kustomize build repo-nginx/overlays/pre-prod | kubectl apply -f - --dry-run=client
kustomize build repo-nginx/overlays/prod | kubectl apply -f -
```

## Troubleshooting

### Issue: Helm chart bulunamıyor

```bash
# Helm chart.yaml'ı doğrula
helm lint ./repo-nginx

# Values syntax'ını doğrula
helm template ./repo-nginx --values overlays/prod/values.yaml
```

### Issue: Kustomize Helm integration'ı algılamıyor

```bash
# kustomization.yaml dosyasında `helmCharts` section'ı var mı kontrol et
cat repo-nginx/overlays/prod/kustomization.yaml | grep helmCharts

# Enable flags'ini kontrol et
kustomize build repo-nginx/overlays/prod --enable-helm
```

### Issue: ConfigMap hash mismatch

Helm vs Kustomize arasında ConfigMap name'leri farklı olabilir:

```bash
# generatorOptions'ı Kustomize'da disable et:
disableNameSuffixHash: true
```

## Best Practices

1. **Default values'ları Helm'de tanımla** - Chart reusability için
2. **Environment-specific'leri kustomization.yaml'da override et** - Separation of concerns
3. **Namespace'leri overlay'lerde manage et** - İzolasyon
4. **CommonLabels'ı her overlay'de set et** - Tracking ve monitoring için
5. **ConfigMap'leri generatorOptions ile manage et** - Consistency

## Links ve Kaynaklar

- [Helm Official Documentation](https://helm.sh/docs/)
- [Kustomize Official Documentation](https://kustomize.io/)
- [Helm + Kustomize Integration](https://kubectl.docs.kubernetes.io/references/kustomize/)

# Kustomize → Helm + Kustomize Hybrid Migration Guide

Bu guide, eski Kustomize-only yapısından yeni Helm + Kustomize Hybrid yapısına geçişi anlatır.

## 🔄 Migration Overview

### Before (Pure Kustomize)

```
repo-nginx/
├── components/nginx/base/
│   ├── kustomization.yaml
│   ├── nginx-deployment.yaml
│   ├── nginx-service.yaml
│   └── ...
└── overlays/
    ├── prod/kustomization.yaml
    ├── pre-prod/kustomization.yaml
    └── test/kustomization.yaml
```

### After (Helm + Kustomize Hybrid)

```
repo-nginx/
├── Chart.yaml                # NEW: Helm metadata
├── values.yaml               # NEW: Default values
├── templates/                # NEW: Helm templates
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ...
├── components/nginx/base/
│   └── kustomization.yaml    # DEPRECATED: Reference only
└── overlays/
    ├── prod/kustomization.yaml    # UPDATED: Helm integration
    ├── pre-prod/kustomization.yaml # UPDATED
    └── test/kustomization.yaml     # UPDATED
```

## 📋 Migration Checklist

### Phase 1: Preparation
- [ ] Mevcut deployment'ların statu kontrolü
- [ ] Backup al
- [ ] Test ortamında migration test et
- [ ] Team'e bilgi ver

### Phase 2: Implementation
- [ ] Helm Chart dosyaları oluştur
- [ ] Templates migrate et
- [ ] Default values tanımla
- [ ] Test edebilmek için values override'ları hazırla

### Phase 3: Testing
- [ ] `kustomize build` output'unu kontrol et
- [ ] Test ortamında deploy et
- [ ] Logs ve metrics kontrol et
- [ ] Health probe'ları verify et
- [ ] Routes/Services erişebilir mi kontrol et

### Phase 4: Rollout
- [ ] Pre-prod'da deploy et
- [ ] Production'da deploy et (gradual rollout)
- [ ] Monitoring aktif et
- [ ] Eski manifest'ler temizle

### Phase 5: Cleanup
- [ ] Deprecated `components/*/base` dosyalarını arşivle
- [ ] Documentation güncelle
- [ ] Team training yap

## 🧪 Test Prosedürü

### 1. Build Output Kontrolü

```bash
# Eski Kustomize output
kustomize build repo-nginx/overlays/prod > /tmp/old-manifest.yaml

# Yeni Helm + Kustomize output  
kustomize build repo-nginx/overlays/prod --enable-helm > /tmp/new-manifest.yaml

# Diff kontrol et (major differences varsa?)
diff /tmp/old-manifest.yaml /tmp/new-manifest.yaml
```

### 2. Dry Run Deployment

```bash
# Dry run with old
kubectl apply -k repo-nginx/overlays/prod --dry-run=client -o yaml | wc -l

# Dry run with new
kubectl apply -k repo-nginx/overlays/prod --dry-run=client -o yaml --enable-helm | wc -l
```

### 3. Test Deployment

```bash
# Create test namespace
kubectl create namespace web-pay-migration-test

# Deploy using new structure
kubectl apply -k repo-nginx/overlays/test -n web-pay-migration-test

# Kontrol et
kubectl get all -n web-pay-migration-test
kubectl describe pod -n web-pay-migration-test
kubectl logs -n web-pay-migration-test
```

## 🚀 Rollout Plan

### Environment 1: Test

```bash
# Current status
kubectl get all -n web-pay-test

# Backup current
kubectl get all -n web-pay-test -o yaml > /tmp/web-pay-test-backup.yaml

# Update kustomization.yaml ile Helm integration
# ... kustomization.yaml dosyası update et ...

# Apply new
kubectl apply -k repo-nginx/overlays/test

# Verify
kubectl get all -n web-pay-test
kubectl logs -n web-pay-test -l app=nginx
```

### Environment 2: Pre-prod

```bash
# Current status
kubectl get all -n web-pay-pre-prod

# Backup
kubectl get all -n web-pay-pre-prod -o yaml > /tmp/web-pay-pre-prod-backup.yaml

# Apply new
kubectl apply -k repo-nginx/overlays/pre-prod

# Verify + smoke test
kubectl run -it --rm --image=nginx test-nginx -- curl nginx.web-pay-pre-prod.svc.cluster.local
```

### Environment 3: Production (Canary)

```bash
# Option 1: Blue-Green Deployment

# Blue (existing) - statu koru
kubectl get all -n web-pay

# Green (yeni) - ayrı namespace'de test et
kubectl apply -k repo-nginx/overlays/prod -n web-pay-prod-green

# Verify green works
kubectl get all -n web-pay-prod-green

# Switch traffic (Route'u update et)
kubectl patch route nginx-route -p '{"spec":{"to":{"name":"nginx-green"}}}' -n web-pay

# Rollback gerekirse
kubectl patch route nginx-route -p '{"spec":{"to":{"name":"nginx"}}}' -n web-pay
```

```bash
# Option 2: Rolling Update (minimum downtime)

# Apply yeni
kubectl apply -k repo-nginx/overlays/prod

# Monitor rollout
kubectl rollout status deployment/nginx -n web-pay

# Rollback gerekirse
kubectl rollout undo deployment/nginx -n web-pay
```

## 🔍 Verification Checklist

Her deployment sonrası kontrol et:

```bash
# 1. Pod'lar running mı?
kubectl get pods -n web-pay -l app=nginx
# Expected: Running

# 2. Service accessible mı?
kubectl get svc -n web-pay
# Expected: ClusterIP assigned

# 3. Route accessible mı? (OpenShift)
kubectl get routes -n web-pay
# Expected: Route created and exposed

# 4. Pod logs normal mı?
kubectl logs -n web-pay -l app=nginx --tail=50
# Look for errors

# 5. Health probe'lar working mı?
kubectl describe pod -n web-pay -l app=nginx | grep -A5 "Liveness\|Readiness"
# Expected: Probe passing

# 6. ConfigMap data doğru mı?
kubectl get cm -n web-pay index-html -o yaml
# Expected: index.html content present

# 7. Correct replicas var mı?
kubectl get deployment nginx -n web-pay -o yaml | grep "replicas:"
# Expected: 3 for prod

# 8. Environment specific labels mı?
kubectl get pods -n web-pay -l app=nginx --show-labels
# Expected: environment=prod label
```

## ⚠️ Common Issues ve Solutions

### Issue 1: ConfigMap name mismatch

**Symptom**: Pod'lar `configmap not found` hatası veriyor

**Cause**: Helm vs Kustomize arasında ConfigMap name'ler farklı

**Solution**:
```yaml
# kustomization.yaml
generatorOptions:
  disableNameSuffixHash: true
```

### Issue 2: Image pull error

**Symptom**: Pod pending veya image pull backoff

**Cause**: Image repo erişilemiyor veya credentials gerekli

**Solution**:
```bash
# Image repo'su accessible mı kontrol et
kubectl run -it --rm --image=registry.redhat.io/rhel8/nginx-120:latest test

# Private registry gerekirse, imagePullSecrets ekle
```

### Issue 3: PVC stuck pending

**Symptom**: PVC `Pending` durumunda

**Cause**: Storage class bulunamıyor

**Solution**:
```bash
# Available storage classes kontrol et
kubectl get storageclass

# PVC yaml'da correct storage class set mi?
kubectl describe pvc nginx-html -n web-pay
```

### Issue 4: Route not accessible

**Symptom**: Route created ama erişilemiyor

**Cause**: Route'un backend service'i uygun değil

**Solution**:
```bash
# Route detay kontrol et
kubectl get route -n web-pay -o yaml

# Service endpoints kontrol et
kubectl get endpoints -n web-pay

# Pod'lar running mı?
kubectl get pods -n web-pay
```

## 🔄 Rollback Procedure

Eğer migration başarısız olursa:

### Option 1: Kustomize rollback

```bash
# Eski kustomization.yaml'ı restore et
git checkout repo-nginx/overlays/prod/kustomization.yaml

# Redeploy eski version
kubectl apply -k repo-nginx/overlays/prod
```

### Option 2: Kubernetes rollback

```bash
# Helm history varsa (eğer Helm ile deploy ettiyse)
helm history nginx -n web-pay

# Önceki versiyona rollback
helm rollback nginx -n web-pay

# Veya Deployment rollback
kubectl rollout undo deployment/nginx -n web-pay
```

### Option 3: Manual restore

```bash
# Backup'tan restore et
kubectl apply -f /tmp/web-pay-backup.yaml
```

## 📊 Pre-Migration vs Post-Migration

### Resource Comparison

```bash
# Eski system kaynak kullanımı
kubectl top nodes -n web-pay
kubectl top pods -n web-pay

# Yeni system kaynak kullanımı (deploy sonrası)
# Değerleri karşılaştır - performans farklılığı olmamalı
```

### Config Comparison

```bash
# Eski config
kubectl get deployment nginx -n web-pay -o yaml

# Yeni config (Helm üzerinden)
helm get values nginx -n web-pay

# Aralarındaki fark?
helm get manifest nginx -n web-pay | diff - <(kubectl get all -o yaml)
```

## ✅ Migration Completion

Başarılı migration'ın işaretleri:

1. ✅ Tüm pod'lar running
2. ✅ Service'ler accessible
3. ✅ Route'lar responsive
4. ✅ Logs clean (no errors)
5. ✅ Monitoring/metrics normal
6. ✅ Load test başarılı
7. ✅ Team training completed
8. ✅ Documentation updated

## 📚 Related Documents

- [HELM-KUSTOMIZE-SETUP.md](./HELM-KUSTOMIZE-SETUP.md) - Detailed setup guide
- [repo-nginx/README.md](./repo-nginx/README.md) - Nginx specific info
- [repo-product-catalog/README.md](./repo-product-catalog/README.md) - Product catalog info

## 📞 Support

Migration sırasında sorun çıkarsa:

1. Logs kontrol et: `kubectl logs -n [namespace]`
2. Events kontrol et: `kubectl describe pod -n [namespace]`
3. Manifest validate et: `kustomize build --enable-helm`
4. Helm lint çalıştır: `helm lint`

---

**Migration Date:** [TO BE FILLED]
**Completed By:** [TO BE FILLED]
**Status:** [IN PROGRESS / COMPLETED / ROLLED BACK]

# DevOps ve Platform Proje Profili

## Gerekirse Sorulacak Sorular

1. Hedef ortam local, test, staging veya production mı?
2. Container, Kubernetes, Terraform, CI/CD veya cloud sağlayıcısı hangisi?
3. Değişiklik plan mı uygulanacak mı?
4. Secret ve environment yönetimi nasıl yapılıyor?
5. Downtime, rollback ve approval gereksinimi var mı?

## Token Verimli İnceleme

- Önce ilgili service, workflow, module veya manifest'i incele.
- Tüm cluster, state veya environment çıktısını bağlama ekleme.
- Büyük plan/log çıktılarında yalnızca değişen ve hata veren bölümü kullan.
- Başka environment dosyalarını yalnızca ortak module etkileniyorsa aç.
- Varsayılan olarak plan/diff üret; açık yetki olmadan apply/deploy yapma.

## Korunacak Alanlar

- Secret yönetimi
- Environment ayrımı
- State güvenliği
- Rollback
- Least privilege
- Network policy
- Resource limit
- Availability ve deployment strategy

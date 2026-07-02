# Backend ve API Proje Profili

## Gerekirse Sorulacak Sorular

1. Framework, dil ve build aracı nedir?
2. Mimari yaklaşım ve modül sınırları nelerdir?
3. Authentication/authorization modeli nedir?
4. Veri tabanı, transaction ve migration yaklaşımı nedir?
5. Public API geriye uyumluluğu kritik mi?

## Token Verimli İnceleme

- Önce ilgili endpoint/controller, service/use-case, repository, DTO ve testi incele.
- Tüm entity veya repository'leri açma.
- Query sorunu yoksa tüm schema veya migration geçmişini bağlama ekleme.
- Mevcut exception, validation, mapping ve transaction kalıplarını yeniden kullan.
- API değişmiyorsa tüm consumer'ları tarama; değişiyorsa hedefli kullanım araması yap.

## Korunacak Alanlar

- API contract
- Authorization
- Transaction sınırları
- Idempotency
- Validation
- Error contract
- Audit/logging
- Data consistency

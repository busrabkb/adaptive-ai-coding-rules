# Web Frontend Proje Profili

## Gerekirse Sorulacak Sorular

1. Framework ve render yaklaşımı nedir: SPA, SSR, SSG veya hybrid?
2. UI/component kütüphanesi ve tema sistemi nedir?
3. State, data fetching ve form yönetimi için mevcut standart nedir?
4. Tarayıcı, responsive ve accessibility gereksinimleri nelerdir?
5. Korunması gereken API contract veya kritik kullanıcı akışı var mı?

## Token Verimli İnceleme

- Önce hedef component/page, doğrudan hook/store, API client, type ve style dosyalarını incele.
- Tüm component kütüphanesini veya tüm route'ları açma.
- API contract değişmiyorsa backend dosyalarını bağlama ekleme.
- Görsel değişiklikte mevcut design token ve component örneklerini hedefli ara.
- Tam component rewrite yerine odaklı patch kullan.

## Korunacak Alanlar

- State ve async davranış
- API contract
- Routing
- Accessibility
- Responsive davranış
- Form validation
- Loading/error/empty states

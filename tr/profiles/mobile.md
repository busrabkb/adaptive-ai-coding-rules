# Mobil Proje Profili

Bu profili Android, iOS, Flutter, React Native veya benzeri mobil projelerde etkinleştir.

## Gerekirse Sorulacak Sorular

Repository'den çıkarılamıyorsa en fazla şu sorulardan gerekli olanları sor:

1. Native mi cross-platform mu; hangi framework kullanılıyor?
2. Hedef platform Android, iOS veya ikisi mi?
3. Minimum OS sürümü ve desteklenen cihaz kapsamı nedir?
4. State management, navigation ve networking için mevcut standart nedir?
5. Offline çalışma, push notification, deep link veya secure storage kritik mi?

## Token Verimli İnceleme

- Önce ilgili screen/component, state/store, navigation ve API katmanını incele.
- Tüm ekranları veya tüm platform klasörlerini varsayılan olarak açma.
- Platforma özel sorun yoksa Android/iOS native klasörlerini okuma.
- UI görevi için backend veya tüm domain katmanını bağlama ekleme.
- Tek platform hatasında diğer platform dosyalarını yalnızca ortak kod etkileniyorsa incele.

## Korunacak Alanlar

- Navigation akışı
- State ve lifecycle davranışı
- Offline cache/sync
- Permission yönetimi
- Secure storage
- Push notification ve deep link
- Platform-specific build ayarları

## Doğrulama

Önce hedef platform ve ilgili ekran için test/type-check/build çalıştır. İki platformu yalnızca ortak kod veya release davranışı etkileniyorsa doğrula.

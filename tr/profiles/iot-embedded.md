# IoT ve Embedded Proje Profili

Bu profili mikrodenetleyici, firmware, edge device, RTOS ve IoT gateway projelerinde etkinleştir.

## Gerekirse Sorulacak Sorular

1. Hedef donanım/MCU ve toolchain nedir?
2. RTOS, bare-metal veya embedded Linux mı?
3. Bellek, flash, enerji veya gerçek zaman kısıtı var mı?
4. Haberleşme protokolü nedir: MQTT, BLE, Modbus, CAN, LoRa, HTTP veya başka?
5. OTA, güvenli boot, cihaz kimliği veya fiziksel güvenlik kritik mi?

## Token Verimli İnceleme

- Önce hedef board config, ilgili driver, task ve protokol katmanını incele.
- Tüm HAL, vendor SDK veya generated kodu bağlama ekleme.
- Datasheet'in yalnızca ilgili register, timing veya elektriksel bölümünü kullan.
- Loglarda boot zinciri ve hataya en yakın bölümü incele.
- Donanım bağımsız kod değişmiyorsa diğer board varyantlarını açma.

## Korunacak Alanlar

- Timing ve gerçek zaman garantileri
- ISR güvenliği
- Bellek/stack kullanımı
- Watchdog davranışı
- Güç tüketimi
- Haberleşme güvenliği
- OTA ve rollback
- Donanım pin/config eşleşmesi

## Doğrulama

Önce hedef board için build ve ilgili unit/HIL testi çalıştır. Donanım etkisi varsa varsayım yapma; datasheet veya board tanımıyla doğrula.

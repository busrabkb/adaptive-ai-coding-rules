# Data ve AI Proje Profili

## Gerekirse Sorulacak Sorular

1. Görev analiz, ETL, ML training, inference veya LLM uygulaması mı?
2. Veri boyutu, formatı ve hassasiyet seviyesi nedir?
3. Başarı metriği ve kabul eşiği nedir?
4. Çalışma ortamı ve compute kısıtı nedir?
5. Reproducibility, model registry veya experiment tracking kullanılıyor mu?

## Token Verimli İnceleme

- Önce ilgili pipeline stage, schema, feature/model config ve metriği incele.
- Tüm dataset'i prompta taşıma; schema, örnek satır ve istatistik kullan.
- Notebook'un yalnızca ilgili hücrelerini incele.
- Model dosyası veya büyük artifact'i gereksiz açma.
- LLM uygulamalarında uzun örnekler yerine temsilî küçük örnek ve ölçüm kullan.

## Korunacak Alanlar

- Veri gizliliği
- Train/validation/test ayrımı
- Data leakage
- Reproducibility
- Metric tanımı
- Model/version uyumu
- Prompt ve evaluation değişikliklerinin ölçümü

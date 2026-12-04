# yesimin
# Hücre Segmentasyonu ve Sayımı – Görüntü İşleme Projesi

Klasik görüntü işleme yöntemleriyle (yoğunluk düzeltme, filtreleme, eşikleme, morfoloji, bağlı bileşen analizi, watershed) floresan mikroskop görüntülerinde hücre çekirdeklerini bölütleyip karedeki hücre sayısını tahmin eden bir pipeline'ın tasarımı ve değerlendirmesi.

## Veri seti

- **Cell Tracking Challenge – Fluo-N2DH-GOWT1** (eğitim arşivi): https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip
- Dizi `01` ve `02`, her birinde 92 kare. Her kare için görüntü (`t###.tif`) ve TRA anotasyonu (`man_track###.tif`) mevcut.
- Gerçek hücre sayısı, TRA etiket görüntüsündeki benzersiz pozitif etiketlerin sayısıdır.

## Veri bölmesi

Bölme `SEED = 14046` ile üretilmiştir. Kareler rastgele değil, komşu kareler arasındaki sızıntıyı azaltmak için aralıklara göre ayrılmıştır.

| Küme | Dizi | Kare sayısı | Amaç |
|---|---|---|---|
| Geliştirme (dev) | 01 | 10 | Parametre ve deney seçimi |
| Doğrulama (validation) | 01 | 5 | Aday pipeline karşılaştırması |
| Test | 02 | 15 (3 ardışık blok × 5) | Nihai, bağımsız değerlendirme |

Test tahminleri, gerçek değerler okunmadan önce `test_predictions_locked.csv` dosyasına kilitlenmiştir. Gerçek değerler yalnızca değerlendirme hücresinde okunur.

## Pipeline

Her adım `cfg` sözlüğü ile ayarlanır, böylece deneyler tekrarlanabilir.

1. **Yoğunluk düzeltme:** `none`, `stretch` (1–99. yüzdelik), `hist_eq`, `clahe`
2. **Filtre:** `gauss3`, `gauss5`, `median5`, `sharpen` (birleştirilebilir)
3. **Segmentasyon:** sabit eşik, Otsu, uyarlamalı eşik
4. **Morfoloji:** aşındırma, genişletme, açma, kapama (eliptik çekirdek)
5. **Ayırma:** bağlı bileşen analizi ya da mesafe dönüşümü tabanlı watershed
6. **Sayım:** alanı `min_area` değerinden küçük bileşenler elenir

### Nihai pipeline

Validation sonucuna göre seçilen pipeline **E12**: `gauss5` → Otsu → `dilate3` → bağlı bileşen → alan ≥ 50. Ayrıntılar `final_pipeline.json` dosyasındadır.

## Deneyler

20 deney (E01–E20) geliştirme kümesinde karşılaştırılmıştır. Sonuçlar `experiments.csv` dosyasındadır. Temel bulgular:

- **`min_area` en etkili parametre.** Baseline'da 0 iken MAE 734, 50 iken 4.8 (dev). `min_area=50` seçilmiştir.
- **`stretch` ve `clahe`** baseline hatasını yarıya indirmiştir (4.8 → 2.4).
- **`hist_eq` başarısız** (MAE 527.9): arka plan gürültüsünü büyütüp Otsu eşiğini bozmuştur.
- **Uyarlamalı eşik** (E10) fazla nesne sayar (Bias +9.5).
- **Watershed** (E18–E20) tüm denemelerde aşırı bölme yapmıştır (Bias = MAE, +16.5 ile +27.4). Mesafe haritası yumuşatılmamış ve `min_distance` küçük bırakılmıştır.

## Sonuçlar

### Doğrulama (5 kare)

Adaylar, geliştirme MAE'sine göre ilk üç deneyden seçilmiştir.

| Pipeline | Deney | MAE | RMSE | Süre (s) |
|---|---|---|---|---|
| **C (seçildi)** | **E12** | **3.40** | **4.27** | 0.0241 |
| A | E04 | 5.00 | 5.46 | 0.0235 |
| B | E02 | 5.00 | 5.57 | 0.0374 |

Dev'de en iyi olan E04 ve E02 (MAE 2.4) validation'da genellenmemiş, E12 (3.1 → 3.4) daha kararlı kalmıştır.

### Test (15 kare, dizi 02)

| Yöntem | MAE | RMSE | Bias | Exact-count | Süre (s) |
|---|---|---|---|---|---|
| Baseline (E01) | 5.67 | 6.25 | −5.67 | 0.067 | 0.0183 |
| Nihai (E12) | 5.93 | 6.87 | +1.13 | 0.000 | 0.0201 |

Nihai pipeline, baseline'dan **daha iyi değildir**. Blok bazlı MAE: Blok 1 (3.6 / 2.6), Blok 2 (6.2 / 9.4), Blok 3 (7.2 / 5.8) (baseline / nihai).

## Yorum ve sınırlılıklar

- Şekillere göre pipeline **parlak çekirdekleri** bölütlüyor, **soluk çekirdekleri** büyük ölçüde kaçırıyor. Küresel tek eşik bu parlaklık farkını karşılayamıyor.
- Dokulu (benekli) çekirdekler birden fazla parçaya bölünebiliyor. Eksik ve fazla sayım kısmen birbirini götürdüğü için Bias küçük görünse de RMSE daha dürüst bir ölçüdür.
- Hücre sayısı dev/validation'da 20–24 iken testte 28–30'dur. Dev'de ayarlanan parametreler bu yoğunlukta sınırlı genelleme göstermiştir.
- Validation yalnızca 5 kareden oluştuğu için adaylar arasındaki küçük farklar şansla açıklanabilir.
- Hücre sayısı neredeyse sabit olduğundan, sabit sayı tahmini (≈ 21) de güçlü bir referanstır. Test'te bu referansın MAE'si yaklaşık 6.4'tür ve iki yöntemden belirgin bir üstünlüğü yoktur.
- Test sonuçlarından sonra pipeline değiştirilmemiştir.

### Olası iyileştirmeler

- Yerel veya uyarlamalı eşikleme ile soluk çekirdeklerin yakalanması
- Yumuşatılmış mesafe haritası ve hücre çapına göre `min_distance` seçimi ile watershed
- Birden fazla faktörün birlikte denendiği kombinasyon deneyleri

## Çıktı dosyaları

| Dosya | İçerik |
|---|---|
| `experiments.csv` | E01–E20 geliştirme sonuçları |
| `validation_results.csv` | Aday pipeline'ların validation sonuçları |
| `final_pipeline.json` | Seed, nihai deney ve parametreleri |
| `test_predictions_locked.csv` | Kilitlenmiş test tahminleri (gerçek değer yok) |
| `test_results.csv` | Test tahminleri ve gerçek değerler |
| `test_summary.csv` | Baseline ve nihai pipeline test özeti |
| `figures/fig1_pipeline_flow.png` | Pipeline akış diyagramı |
| `figures/fig2_intensity.png` | Yoğunluk dönüşümleri ve histogramlar |
| `figures/fig3_seg_morph.png` | Segmentasyon ve morfoloji karşılaştırması |
| `figures/fig4_final_stages.png` | Nihai pipeline aşamaları |
| `figures/fig5_temporal.png` | Test bloklarında zamansal analiz |
| `figures/fig6_examples.png` | En iyi / orta / en kötü örnekler |

## Çalıştırma

Notebook Google Colab'da hücreler sırayla çalıştırılarak yeniden üretilebilir. Veri seti, klasör yoksa otomatik indirilir.

1. Kurulum ve veri indirme
2. Veri bölmesi (dev / validation / test)
3. Pipeline bileşenleri ve metrikler
4. Baseline ve deneyler (E01–E20)
5. Validation ve nihai pipeline seçimi
6. Nihai pipeline'ı kilitle, test tahminlerini kaydet
7. Test değerlendirmesi
8. Şekiller

Gerekli kütüphaneler: `numpy`, `pandas`, `opencv-python`, `matplotlib`, `scikit-image`.

## Tekrarlanabilirlik

- `SEED = 14046`
- Pipeline klasik yöntemlerden oluştuğu için deterministiktir. Süre ölçümleri çalıştırmalar arasında küçük farklar gösterebilir.

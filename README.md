# Market Raflarında Ürün Tespiti

Yoğun market raflarındaki ürünleri bulan nesne tespiti projesi. SKU-110K veri setinde MobileNetV3 omurgalı Faster R-CNN modeli eğitilmiş ve ölçülmüştür.

## Problem

Bir raf fotoğrafında ortalama 147 ürün bulunur. Ürünler küçük, birbirine benzer ve bitişiktir. Bu yüzden model, görüntü başına yüzlerce kutu bulabilmelidir.

## Sonuçlar

Eğitimde kullanılmayan 2.935 test görüntüsü ve 431.419 ürün üzerinde:

| Model | mAP@0.5 | Precision | Recall | F1 |
|---|---|---|---|---|
| Faster R-CNN + MobileNetV3-Large | **0,337** | 0,474 | 0,397 | 0,432 |

- Precision, recall ve F1 için güven eşiği (0,35) test verisinden değil, doğrulama verisinden seçilmiştir.
- Model 18,9 milyon parametrelidir.
- Model ürünlerin yaklaşık %40'ını bulur. Kaçırmaların olası bir nedeni, 800 piksele küçültülen görüntüde ürünlerin çok küçük kalmasıdır (ortanca yaklaşık 24×43 piksel).

## Yöntem

- **Veri:** 8.215 eğitim görüntüsü. Bozuk dosyalar ayıklanmış, görüntülerin uzun kenarı 800 piksele indirilmiştir.
- **Model:** COCO ile ön eğitimli Faster R-CNN. Küçük ürünler için çapa boyutları küçültülmüş, görüntü başına kutu sınırı 400'e çıkarılmıştır.
- **Eğitim:** 6 epoch, SGD, karma hassasiyet, yatay çevirme. Google Colab T4 GPU.
- **Ölçüm:** IoU ≥ 0,5 eşleşmesi. Her gerçek ürün en fazla bir tahminle eşleşir.

## Çalıştırma

1. `raf_urun_tespiti.ipynb` dosyasını Google Colab'da açın ve T4 GPU seçin.
2. Hücreleri sırayla çalıştırın. Defter yaklaşık 13,6 GB'lık veri setini kendisi indirir.
3. Hızlı deneme için ilk hücrede `EPOCHS = 1`, `TRAIN_LIMIT = 500` ve `EVAL_LIMIT = 100` yazın.

Eğitim kaydı Google Drive'da tutulur, bağlantı kopsa da kaldığı yerden devam eder. `MODEL_NAME = "tiny"` seçeneği, TinyGAPNet'in 4 katmanlı omurgasını sıfırdan eğitir. Bu modelin sonucu henüz ölçülmemiştir.

## Geliştirme fikirleri

- Daha yüksek görüntü çözünürlüğü
- Daha uzun eğitim
- `tiny` modelini aynı koşullarda ölçmek

## Veri seti

[SKU-110K](https://github.com/eg4000/SKU110K_CVPR19) (Goldman ve ark., CVPR 2019). Fotoğraflar yalnız akademik kullanım içindir ve paylaşılamaz. Bu nedenle depoda görüntü bulunmaz.

## Hakkında

5 kişilik derin öğrenme dersi projesinde başlayan çalışmanın, gerçek etiketlerle yeniden eğitilmiş bireysel sürümüdür.

Sıla Özbey

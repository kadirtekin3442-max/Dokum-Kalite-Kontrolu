# Döküm Parçalarında Görsel Kalite Kontrol

CNN, ResNet18 ve CLIP modellerinin karşılaştırılması · DL501 Uygulamalı Derin Öğrenme dönem projesi

Bir döküm parçasının (dalgıç pompa çarkı) görüntüsünden **sağlam** mı **kusurlu** mu olduğunu sınıflandırır. Üç yaklaşım aynı test kümesinde karşılaştırılır:

1. Küçük CNN (sıfırdan eğitim, temel model)
2. ResNet18 (ImageNet ön eğitimli, transfer öğrenme)
3. CLIP (eğitimsiz, sıfır-örnek sınıflandırma)

## Sonuçlar

Test kümesi: 195 görüntü (78 sağlam, 117 kusurlu). Kusurlu sınıf için ölçümler, eşik 0,50.

| Model | Recall | Precision | F1 | Doğruluk | ROC-AUC |
|---|---|---|---|---|---|
| Küçük CNN | 0,9487 | 0,9024 | 0,9250 | 0,9077 | 0,9769 |
| **ResNet18** | **0,9915** | **1,0000** | **0,9957** | **0,9949** | **1,0000** |
| CLIP (zero-shot) | 0,8205 | 0,7869 | 0,8033 | 0,7590 | 0,8350 |

Az veri deneyi (sınıf başına eğitim görüntüsü, 3 seed ortalaması, kusurlu F1):

| Model | 20 | 50 | 200 |
|---|---|---|---|
| Küçük CNN | 0,773 | 0,805 | 0,894 |
| ResNet18 | 0,864 | 0,905 | 0,987 |

Test kümesi küçük olduğu için (ResNet18 recall: 116/117) sonuçların güven aralığı geniştir; ayrıntılar ve sınırlılıklar raporda verilmiştir.

## Veri

Kaggle: [Real Life Industrial Dataset of Casting Product](https://www.kaggle.com/datasets/ravirajsinh45/real-life-industrial-dataset-of-casting-product)
(`casting_512x512` klasörü, çoğaltılmamış 1.300 görüntü: 519 sağlam, 781 kusurlu).

Veri bu depoda **yer almaz**; lisansı CC BY-NC-ND 4.0'dır (ticari kullanım yok) ve yalnızca ders amacıyla kullanılmıştır. Not defteri veriyi `kagglehub` ile indirir.

Veri setindeki hazır train/test klasörleri bölünmeden önce çoğaltılmış olduğundan aynı parçanın kopyaları hem eğitimde hem testte bulunabilir. Bu yüzden çoğaltılmamış görüntüler kullanılmış ve ayrım stratified olarak (%70/%15/%15, `random_state=42`) bu çalışmada yapılmıştır.

## Nasıl çalıştırılır

1. `dokum_kalite_kontrol.ipynb` dosyasını [Google Colab](https://colab.research.google.com)'da açın (*File > Upload notebook*).
2. *Runtime > Change runtime type* kısmından GPU (T4) seçin.
3. *Runtime > Run all* ile tüm hücreleri çalıştırın. Kaggle girişi istenirse hesabınızla giriş yapın.

Çıktılar (`karsilastirma.csv`, `esik_sonuclari.csv`, `az_veri.csv`, `split.csv`, şekiller, model ağırlıkları) Colab'da `/content/dokum_proje` klasörüne yazılır. Not defterinin son hücresindeki satırlarla Google Drive'a kopyalanabilir.

Yerelde çalıştırmak için: `pip install -r requirements.txt` (CUDA destekli bir GPU önerilir).

## Tekrar üretilebilirlik

- Tüm rastgelelik `seed=42` ile sabitlenmiştir; az veri deneyinde seed 0, 1, 2 kullanılır.
- Eğitim kümesinde veri artırma: yatay/dikey çevirme ve ±15° döndürme. Doğrulama ve test kümelerinde artırma yoktur.
- CNN: 25 epoch, lr 1e-3. ResNet18: 12 epoch, lr 1e-4. Her ikisinde AdamW; en iyi epoch doğrulama F1'ine göre seçilir.
- CLIP: `openai/clip-vit-base-patch32`, metin çifti doğrulama kümesinde seçilir; test kümesi seçimde kullanılmaz.
- GPU'ya ve kütüphane sürümüne bağlı olarak küçük sayısal farklar oluşabilir.

## Depo yapısı

```
dokum_kalite_kontrol.ipynb   # tüm deneyler (çıktılarıyla birlikte)
requirements.txt
README.md
```

## Sınırlılıklar

- Test kümesi 195 görüntüden oluşur ve tek veri kaynağından gelir; farklı kamera, ışık veya üretim partisinde sonuçlar değişebilir.
- Sınıflandırma ikilidir (sağlam/kusurlu); kusur türleri ayrılmamıştır.
- Grad-CAM haritaları nitel bir incelemedir, modelin doğru gerekçeyle karar verdiğini kanıtlamaz.

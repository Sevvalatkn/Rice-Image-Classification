# Rice Image Classification

## Proje
YZO 201 — Yapay Sinir Ağları ve Derin Öğrenme dönem sonu projesi. Amaç, pirinç görüntülerini beş sınıftan birine atayan bir CNN görüntü sınıflandırıcısı geliştirmektir.

## Veri kümesi
Kaggle: Rice Image Dataset (Murat K. dataset)  
Beklenen klasör yolu:
`/kaggle/input/datasets/muratkokludataset/rice-image-dataset/Rice_Image_Dataset`

Sınıflar: Arborio, Basmati, Ipsala, Jasmine, Karacadag. Veri kümesi kaynağı: https://www.kaggle.com/datasets/muratkokludataset/rice-image-dataset

## Dosyalar
- `Rice_Image_Classification_Final.ipynb`: veri kontrolü, stratified veri ayırma, eğitim, değerlendirme ve grafikler.
- `Rice_Image_Classification_Sunum_Final.pptx`: proje sunumu.
- `Proje_Raporu.pdf`: rapor taslağı; gerçek deney sonuçları notebook çalıştırıldıktan sonra eklenmelidir.

## Çalıştırma (Kaggle)
1. Kaggle'da yeni Notebook oluşturun.
2. Add Input bölümünden Rice Image Dataset veri kümesini ekleyin.
3. `Rice_Image_Classification_Final.ipynb` dosyasını içe aktarın veya hücrelerini Kaggle notebook'una kopyalayın.
4. Accelerator ayarından GPU seçin (varsa).
5. Run All ile tüm hücreleri sırayla çalıştırın.
6. Çalışma sonunda oluşan test doğruluklarını, sınıflandırma raporlarını, eğitim/doğrulama grafiklerini ve karışıklık matrislerini kaydedin.
7. `/kaggle/working/` içindeki `baseline_model.keras` ve `improved_model.keras` dosyalarını isterseniz indirin.

## Yöntem
- Görüntüler 128×128 boyutuna yeniden boyutlandırılır.
- Piksel değerleri 1/255 ile [0,1] aralığına ölçeklenir.
- Sabit rastgelelik tohumu: 123.
- Veri ayrımı: %70 eğitim, %15 doğrulama, %15 test (stratified).
- Batch size: 32.
- Optimizer: Adam.
- Loss: sparse categorical crossentropy.
- Çıkış: 5 sınıf için Softmax.

## Deneyler
1. Baseline CNN: Conv2D(32) + MaxPooling + Dense(64).
2. Geliştirilmiş CNN: daha derin Conv2D blokları (32/64/128), Dense(128), Dropout(0.5) ve EarlyStopping (patience=2).

İki model aynı doğrulanmış test kümesi üzerinde karşılaştırılır. Gerçek metrikler çalıştırma sonunda üretilir; önceden varsayılmaz.

## Ortam / paketler
Kaggle TensorFlow ortamı kullanılır. Notebook içinde TensorFlow, NumPy, Pandas, Matplotlib ve scikit-learn kullanılır. Kesin paket sürümlerini çalıştırma başında `tf.__version__`, `np.__version__` vb. çıktılarından kaydedin.

## Önemli not
Notebook henüz Kaggle üzerinde çalıştırılmadığı için test doğruluğu, precision/recall/F1 değerleri ve karışıklık matrisi bu pakette doldurulmuş değildir. Bunlar çalıştırma çıktılarından rapora ve sunuma aktarılmalıdır.

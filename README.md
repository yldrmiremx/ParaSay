# ParaSay · Görüntü işleme ile madeni para sayımı

JupyterLab defteri, hazır örnek ve yüklenen fotoğraflarda aynı işlem adımlarını kullanır. Daireye benzeyen nesneleri numaralandırır. Para birimini veya toplam TL değerini belirlemez.

## Çalıştırma

1. Anaconda Prompt içinde proje klasörünü açın.
2. Gerekirse `python -m pip install -r requirements.txt` çalıştırın.
3. `jupyter lab` ile ParaSay.ipynb defterini açın ve **Run → Run All Cells** seçin.
4. Son hücreden JPG veya PNG seçin. Yöntemi değiştirip sonuçları karşılaştırın. **PNG kaydet** paneli çalışma klasörüne yazar.

## Ders uygulamaları

- OpenCV ile min–maks normalizasyonu, Gaussian filtresi ve CLAHE. Histogram, filtreli görüntüyü CLAHE ile karşılaştırır.
- Sabit eşik, adaptif Gaussian eşik ve Sobel işaretli Watershed karşılaştırması. CLAHE adaptif dalda kullanılır.
- Erozyon ve genişletme ile açma, ardından kapama, delik doldurma ve sınırdaki bölgeleri eleme.
- Bağlı bölgelerde alan, dairesellik, doluluk ve uzama kontrolü.

## Deney

Varsayılan ayarlarla test edilen örnekler. Sütunlar tespit edilen aday sayısını gösterir.

| Girdi | Beklenen | Sabit | Adaptif | Watershed |
|---|---:|---:|---:|---:|
| scikit-image coins (Brooklyn Museum) | 24 | 15 | 20 | 24 |
| Aynı fotoğrafın PNG ve JPEG kopyaları (her biri) | 24 | 15 | 20 | 24 |
| Beş beyaz şekil | 5 | 5 | 5 | 5 |
| YBS yazısı | 0 | 0 | 0 | 0 |
| Aslan fotoğrafı | 0 | 0 | 0 | 0 |

Ders görselleri depoya eklenmedi. Aynı fotoğrafın kopyaları bağımsız test örnekleri değildir. Bu sonuçlar genel doğruluk oranı vermez. Düz ve zıt renkli zeminde paraları aralıklı yerleştirin. Gölgeler, temas eden paralar, kadraja değen nesneler ve benzer yuvarlak cisimler hataya yol açabilir.

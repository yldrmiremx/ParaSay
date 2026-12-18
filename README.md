# ParaSay
JupyterLab üzerinde fotoğraftaki madeni paraları sayan görüntü işleme projesi.

## Çalıştırma
Anaconda ortamında gerekirse pip install -r requirements.txt komutunu çalıştırın. JupyterLab içinde ParaSay.ipynb dosyasını açın ve **Run → Run All Cells** seçin.

Örnek fotoğraf scikit-image data.coins() veri setinden gelir (Brooklyn Museum). Sobel ve Watershed ile 24 para bulundu. Elle sayım da 24. Sabit eşikler 100, 130 ve 160 için sayımlar sırasıyla 22, 24 ve 21 oldu.

## Kendi fotoğrafınız
Fotoğraf seç düğmesiyle JPG veya PNG yükleyin. Bu mod kenar şeridinden zemin parlaklığını tahmin eder ve alan ile dairesellik filtrelerini uygular. Düz zeminde aralıklı duran paralar kullanın. Gölgeler ve temas eden nesneler hataya yol açabilir. Parasal değer hesaplanmaz.

Commitler mevcut defterin işlevlere ayrılarak yeniden düzenlenmesini gösterir.

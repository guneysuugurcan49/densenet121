Maske Tanıma Modeli
Bu proje, bir kişinin maske takıp takmadığını görüntüden tahmin eden bir derin öğrenme modelini eğitmeyi amaçlar. Proje, TensorFlow ve Keras kütüphaneleri kullanılarak oluşturulmuştur ve DenseNet121 önceden eğitilmiş modelini temel almaktadır.

Özellikler
Görüntü veri kümesi yükleme ve ayıklama
Veri kümesini eğitim ve doğrulama setlerine ayırma
Görüntü artırma teknikleri
DenseNet121 tabanlı transfer öğrenmesi
Modelin eğitimi ve kaydedilmesi
Yeni görüntüler üzerinde tahmin yapma
Kurulum
Projeyi çalıştırmak için aşağıdaki adımları izleyin:

Google Colab Not Defterini Açın: Bu projeyi Google Colab ortamında çalıştırmanız önerilir.
Veri Kümesini Yükleyin: Projenin çalışması için maskeli ve maskesiz yüzlerin bulunduğu bir zip dosyası formatında bir veri kümesine ihtiyacınız olacaktır. Not defterinde bulunan dosya yükleme aracını kullanarak veri kümenizi yükleyin. Veri kümesinin her bir sınıf için alt klasörler (örneğin, maske, maskesiz) içerdiğinden emin olun.
Not Defterini Çalıştırın: Not defterindeki hücreleri sırayla çalıştırın. Bu adımlar veri kümesini işleyecek, modeli eğitecek ve kaydedecektir.
Kullanım
Model eğitildikten sonra, yeni bir görüntü yükleyerek modelin tahminini alabilirsiniz. Not defterindeki ilgili hücreyi kullanarak tahmin yapmak istediğiniz görüntüyü yükleyin ve kodu çalıştırın.

Kullanılan Kütüphaneler
os
zipfile
tensorflow
tensorflow.keras
google.colab
sklearn
shutil
numpy
matplotlib
Model Mimarisi
Proje, DenseNet121 önceden eğitilmiş modelini kullanarak transfer öğrenmesi yöntemini kullanır. DenseNet121 modelinin üzerine küresel ortalama havuzlama katmanı, yoğun bağlı katman ve çıktı katmanı eklenmiştir. Model, ikili sınıflandırma için sigmoid aktivasyon fonksiyonu ve binary crossentropy kaybı ile derlenmiştir.

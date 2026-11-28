
# Müşteri Memnuniyeti ve Müşteri Kaybı Analizi

Bu projede Kaggle'dan aldığım, 10.000 müşteriden oluşan bir abonelik verisi üzerinde çalıştım. Amacım müşterilerin neden ayrıldığını anlamak, hangi müşterilerin risk altında olduğunu belirlemek ve veride gözüme çarpan sorunları raporlamaktı.

Analizin tamamı `musteri_memnuniyeti_analizi.ipynb` dosyasında. Dosyanın başındaki "Open in Colab" butonuyla doğrudan açılabilir.

## Ne buldum?

Veride iki değişken müşteri kaybıyla çok net bir ilişki gösterdi: memnuniyet puanı (CSAT) ve ödeme hataları.

CSAT puanı 1 veya 2 olan müşterilerin yaklaşık %25'i ayrılmış. Puanı 3 ve üzeri olanlarda bu oran %7 civarında. İlginç olan, risk puan düştükçe yavaş yavaş artmıyor; 2 ile 3 arasında birden sıçrıyor.

Ödeme hatalarında da benzer bir durum var. Bir kez hata yaşayan müşteri neredeyse hiç etkilenmiyor ama ikinci hatadan sonra ayrılma oranı %8,7'den %25'e çıkıyor.

Bu iki durumdan en az birini yaşayan müşterileri "riskli" olarak grupladığımda, bu grubun tüm müşterilerin %23'ü olduğunu ama kaybedilen müşterilerin %56'sını oluşturduğunu gördüm. İki durumu birden yaşayanlarda kayıp oranı %37.

## Dashboard

Bulguları Excel'de PivotTable ve grafiklerle tek sayfalık bir dashboard'a dönüştürdüm. Dosya: `musteri_kaybi_dashboard.xlsx`

![Dashboard](Dashboard.png)

## Öneri

Faturalama tarafındaki sorun çözülür ve 2+ ödeme hatası yaşayan müşterilerin kayıp oranı normal seviyeye inerse, yaklaşık 148 müşteri kaybedilmemiş olur. Bu da toplam kaybın %14,5'i demek. Bunun için not defterinde PUKÖ döngüsüne göre adım adım bir iyileştirme planı hazırladım.

## Veriyle ilgili sorunlar

Analiz sırasında veride üç tutarsızlık fark ettim:

- Şikâyet türü boş bırakılan 2.045 kaydın 1.402'sinde aslında destek talebi var. Tersine, şikâyet türü girilmiş 2.369 müşterinin hiç destek talebi yok.
- NPS değerleri müşteri bazında -100 ile +100 arasında. Normalde müşteriler 0-10 arası puan verir, -100/+100 aralığı şirketin genel skoru için kullanılır.
- Anket cevabı ile CSAT puanı birbirini tutmuyor. "Memnun değilim" diyen 307 kişi CSAT'a 5 vermiş, "memnunum" diyen 108 kişi 1 vermiş.

Bu yüzden NPS ve anket sütunlarını sonuçlara dayanak olarak kullanmadım.

## Kullandıklarım

Python (pandas, matplotlib, seaborn), Google Colab, Excel (PivotTable, PivotChart)


# Luca AI Fiş & Fatura Otomasyonu (Yerel Vision LLM)

Tek karede birden fazla fiş bulunan fotoğrafları **%100 yerel ve ücretsiz** olarak okuyup Türkiye Tek Düzen Hesap Planı'na (TDHP) göre muhasebeleştiren ve **Luca MMP Excel Fiş Aktarımı** şablonuna birebir uygun `.xlsx` çıktısı üreten otomasyon aracı.

## Öne Çıkan Özellikler
- **%100 Yerel ve Gizlilik Odaklı:** Harici API veya ücret gerektirmez; Ollama üzerinden yerel GPU'da çalışan `qwen3-vl:8b` görsel dil modelini kullanır.
- **Çoklu Fiş Ayrıştırma (OpenCV):** Tek fotoğraftaki 6–8 fişi kontur analizi ile otomatik tespit edip tek tek kırpar ve okur.
- **Otomatik KDV & Matrah Hesaplama:** Yazar kasa fişlerindeki toplam ve KDV tutarlarından çoklu KDV oranlarını (%1, %10, %20) ayırır, matrahı hesaplar ve Borç = Alacak denkliğini garanti eder.
- **Binek Araç %70 / %30 KKEG Kuralı:** Akaryakıt ve otopark fişlerini otomatik tespit ederek %70 gider, %30 KKEG (`689`) ve indirilemeyen KDV satırlarına böler.
- **Belirsizlik İşaretleme:** Okunamayan tarih/tutar veya KDV uyuşmazlığı durumunda fiş açıklamasını otomatik olarak kontrol edilmek üzere işaretler.
- **Luca MMP Uyumlu Çıktı:** Resmi 15 sütunlu `Fiş Aktarım Şablon` yapısına, `MF` belge türüne ve `GG.AA.YYYY` tarih formatına uygun Excel dosyası üretir.

## Kurulum ve Çalıştırma
1. [Ollama](https://ollama.com) kurun ve modeli indirin:
```bash
ollama pull qwen3-vl:8b
```
2. Paketleri yükleyin:
```bash
pip install -r requirements.txt
```
3. Fiş görsellerini `fisler/` klasörüne koyun ve `luca_fis_otomasyon.ipynb` hücrelerini sırayla çalıştırın.
4. Oluşan `luca_fis_aktarim.xlsx` dosyasını Luca'da **Muhasebe → Fiş İşlemleri → Excel Veri Aktarımı** ekranından yükleyin.

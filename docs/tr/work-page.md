# Çalışma Sayfası (Work Page)

**Process → Work Page** menüsünden açılır.

<img src="../_media/1-WorkPage.png" width="700" alt="Work Page">

| Alan | Açıklama |
|---|---|
| **Scanned Barcode** | Barkod okuyucudan gelen ham barkod değeri buraya yansır. |
| **Scan Barcode Disabled** | İşaretlendiğinde barkod okuyucu devre dışı kalır; parça bilgileri manuel girilir. |
| **Actual Position** | Makinenin o anki eksen pozisyonu (mm). |
| **Part Length** | `barcode.csv` üzerinden veya manuel olarak belirlenen parça uzunluğu (mm). |
| **Screw Y Position** | Vida atma Y ekseni ofseti (mm). |
| **Manual Edit** | İşaretlendiğinde aşağıdaki iki alan aktif hale gelir ve barkod yerine manuel değerler kullanılır. |
| **First Screwing Position** | İlk vida pozisyonu (mm). Yalnızca Manual Edit modunda düzenlenebilir. |
| **Screwing Distance** | Vidalar arası mesafe (mm). Yalnızca Manual Edit modunda düzenlenebilir. |
| **Screw Drop Button** | Vida bırakma işlemini tetikler. |

## Otomatik Vida Deseni (Manual Edit kapalıyken)

**Manual Edit** işaretli **değilse** makine, barkoddan okunan **Part Length** değerini kullanarak vida konumlarını aşağıdaki kurala göre otomatik hesaplar:

| Kural | İnç | mm |
|---|---|---|
| İlk vida, baş (HEAD) uçtan mesafesi | 7¾" | **196,85 mm** |
| Son vida, kuyruk (END) ucundan mesafesi | 7¾" | **196,85 mm** |
| Araya giren vidalar arası sabit mesafe | 12" | **304,8 mm** |
| Son vida ile sondan bir önceki vida arası max mesafe | ≤ 12" | **≤ 304,8 mm** |

> **Not:** Değerler orijinal dökümanda inç (") olarak tanımlanmıştır. 1" = 25,4 mm.

**Hesaplama:**

```
Parça boyu ≥ 2 × 196,85 mm → En az 1 vida (baş + son)

HEAD ◄─ 196,85 mm ─► [İlk] ◄─ 304,8 mm ─► ... ◄─ ≤304,8 mm ─► [Son] ◄─ 196,85 mm ─► END
```

İki vida arasındaki tüm boşluklar 304,8 mm'ye bölünerek vida sayısı belirlenir; son aralık 304,8 mm'yi geçmeyecek şekilde yuvarlanır.

> **Not:** Ekranın alt kısmındaki **Alarms and Warnings** paneli makine alarmlarını ve uyarılarını gerçek zamanlı gösterir.

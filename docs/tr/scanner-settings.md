# Barkod Ayar Dosyası (barcode.csv)

## Dosya Konumu

Dosya, makine bilgisayarındaki aşağıdaki klasörde bulunur:

```
dv408-20 > MSC_V2X > DataDV408 > barcode.csv
```

<img src="../_media/2-ScannerSettingFile.png" width="700" alt="Scanner Setting File">

Yazılım başlangıçta bu dosyayı okur. Değişiklik yapıldıktan sonra yazılımın yeniden başlatılması gerekmez; dosya her barkod okumada tekrar yüklenir.

## Dosya Formatı

Dosya UTF-8 kodlamalı, virgülle ayrılmış (CSV) düz metin formatındadır.

```csv
Id,Name,Len,Start,Count
1,test,4,0,4
2,sba,20,15,4
```

## Sütun Açıklamaları

| Sütun | Tip | Açıklama |
|---|---|---|
| **Id** | Tam sayı | Satır sıra numarası. Her satır için benzersiz olmalıdır. |
| **Name** | Metin | Parça tipi adı. Barkoddan okunan değer bu isimle eşleştirilir. |
| **Len** | Tam sayı | Barkod dizisinde parça tipini tanımlamak için okunacak karakter sayısı. |
| **Start** | Tam sayı | Parça boyunun okunmaya başlanacağı barkod pozisyonu (0 tabanlı indeks). |
| **Count** | Tam sayı | `Start` pozisyonundan itibaren okunacak basamak sayısı. Bu basamaklar birleştirilerek **Part Length** (parça boyu) değeri elde edilir. |

## Örnek Okuma Mantığı

Makinenin okuduğu ham barkod değeri şöyle olduğunu varsayalım:

```
test00120001234XXXXXXX1234XXXX
^              ^
0              15
```

**Satır 1 — `test`:** `Len=4`, `Start=0`, `Count=4`
- Pozisyon 0'dan 4 karakter okunur → parça tipi `test` olarak tanınır.
- Parça boyu: `Start=0` konumundan `Count=4` basamak okunur → örn. `0012` → **Part Length = 12 mm**.

**Satır 2 — `sba`:** `Len=20`, `Start=15`, `Count=4`
- Pozisyon 0'dan 20 karakter okunur → parça tipi `sba` olarak tanınır.
- Parça boyu: `Start=15` konumundan `Count=4` basamak okunur → örn. `1234` → **Part Length = 1234 mm**.

Yazılım bu değeri **Work Page** ekranındaki **Part Length** alanına yazar.

## Önemli Notlar

- `barcode - Copy.csv` orijinal dosyanın yedeğidir; makine tarafından kullanılmaz.
- `Id` sütunu boşluksuz, ardışık tam sayı olmalıdır.
- `Start` değerleri çakışan satırlar tanımlanabilir; her satır bağımsız bir segment okur.
- Dosyada Türkçe karakter kullanılmaması tavsiye edilir.

# Barcode Settings File (barcode.csv)

## File Location

The file is located on the machine computer at:

```
dv408-20 > MSC_V2X > DataDV408 > barcode.csv
```

<img src="../_media/2-ScannerSettingFile.png" width="700" alt="Scanner Setting File">

The software reads this file on startup. No restart is required after changes; the file is reloaded on every barcode scan.

## File Format

Plain text, UTF-8 encoded, comma-separated (CSV).

```csv
Id,Name,Len,Start,Count
1,test,4,0,4
2,sba,20,15,4
```

## Column Descriptions

| Column | Type | Description |
|---|---|---|
| **Id** | Integer | Row sequence number. Must be unique per row. |
| **Name** | Text | Part type name. The value read from the barcode is matched against this name. |
| **Len** | Integer | Number of characters to read from the barcode to identify the part type. |
| **Start** | Integer | Barcode position (0-based index) where reading for **Part Length** begins. |
| **Count** | Integer | Number of digits to read starting from `Start`. These digits combined form the **Part Length** value. |

## Example Reading Logic

Assume the raw barcode value read by the machine is:

```
test00120001234XXXXXXX1234XXXX
^              ^
0              15
```

**Row 1 — `test`:** `Len=4`, `Start=0`, `Count=4`
- 4 characters are read from position 0 → part type identified as `test`.
- Part length: 4 digits read from `Start=0` → e.g. `0012` → **Part Length = 12 mm**.

**Row 2 — `sba`:** `Len=20`, `Start=15`, `Count=4`
- 20 characters are read from position 0 → part type identified as `sba`.
- Part length: 4 digits read from `Start=15` → e.g. `1234` → **Part Length = 1234 mm**.

The software writes this value to the **Part Length** field on the Work Page.

## Important Notes

- `barcode - Copy.csv` is a backup of the original file and is not used by the machine.
- The `Id` column must contain sequential integers with no gaps.
- Rows with overlapping `Start` ranges are allowed; each row reads an independent segment.
- Avoid using non-ASCII characters in the file.

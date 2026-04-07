# Work Page

Accessible from **Process → Work Page**.

<img src="../_media/1-WorkPage.png" width="700" alt="Work Page">

| Field | Description |
|---|---|
| **Scanned Barcode** | Raw barcode value received from the barcode reader. |
| **Scan Barcode Disabled** | When checked, the barcode reader is disabled and part data must be entered manually. |
| **Actual Position** | Current axis position of the machine (mm). |
| **Part Length** | Part length determined from `barcode.csv` or entered manually (mm). |
| **Screw Y Position** | Y-axis offset for screw placement (mm). |
| **Manual Edit** | When checked, the two fields below become active and manual values are used instead of barcode data. |
| **First Screwing Position** | First screw position (mm). Editable only in Manual Edit mode. |
| **Screwing Distance** | Distance between screws (mm). Editable only in Manual Edit mode. |
| **Screw Drop Button** | Triggers the screw drop operation. |

## Automatic Screw Pattern (when Manual Edit is off)

When **Manual Edit** is **not** checked, the machine automatically calculates screw positions using the **Part Length** value read from the barcode:

| Rule | Inch | mm |
|---|---|---|
| First screw distance from HEAD end | 7¾" | **196.85 mm** |
| Last screw distance from END | 7¾" | **196.85 mm** |
| Fixed spacing between intermediate screws | 12" | **304.8 mm** |
| Maximum distance between penultimate and last screw | ≤ 12" | **≤ 304.8 mm** |

> **Note:** Original values are defined in inches in the customer specification. 1" = 25.4 mm.

**Calculation:**

```
Part length ≥ 2 × 196.85 mm → At least 2 screws (first + last)

HEAD ◄─ 196.85 mm ─► [First] ◄─ 304.8 mm ─► ... ◄─ ≤304.8 mm ─► [Last] ◄─ 196.85 mm ─► END
```

The remaining length between first and last screws is divided by 304.8 mm to determine the number of intermediate screws; the final gap is rounded so it does not exceed 304.8 mm.

> **Note:** The **Alarms and Warnings** panel at the bottom of the screen displays machine alarms and warnings in real time.

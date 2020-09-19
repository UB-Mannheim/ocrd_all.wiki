## Performance data

### Hosts used for tests

#### Home workstation

PC, Processor AMD® Ryzen 7 1700x eight-core processor × 16, 15,7 GiB, Graphics GeForce GTX 1060 6 GB / PCIe / SSE2, Ubuntu 20.04

## Selected OCR-D test runs

All books are from UB Mannheim.

The books were processed with `ocrd process` and workflows similar to the ones described [in the official documentation](https://ocr-d.de/en/workflows).

All timings were calculated using `ocrd-times` from https://github.com/UB-Mannheim/ocrd_contrib_ubma.

Workflow (using Tesseract OCR):
<pre>
ocrd process \
  "olena-binarize -I MAX -O OCR-D-BIN -P impl sauvola" \
  "anybaseocr-crop -I OCR-D-BIN -O OCR-D-CROP" \
  "olena-binarize -I OCR-D-CROP -O OCR-D-BIN2 -P impl kim" \
  "cis-ocropy-denoise -I OCR-D-BIN2 -O OCR-D-BIN-DENOISE -P level-of-operation page" \
  'tesserocr-deskew -I OCR-D-BIN-DENOISE -O OCR-D-BIN-DENOISE-DESKEW -P operation_level page' \
  'tesserocr-segment-region -I OCR-D-BIN-DENOISE-DESKEW -O OCR-D-SEG-REG' \
  'segment-repair -I OCR-D-SEG-REG -O OCR-D-SEG-REPAIR -P plausibilize true' \
  'cis-ocropy-deskew -I OCR-D-SEG-REPAIR -O OCR-D-SEG-REG-DESKEW -P level-of-operation region' \
  'cis-ocropy-clip -I OCR-D-SEG-REG-DESKEW -O OCR-D-SEG-REG-DESKEW-CLIP -P level-of-operation region' \
  'tesserocr-segment-line -I OCR-D-SEG-REG-DESKEW-CLIP -O OCR-D-SEG-LINE' \
  'tesserocr-recognize -I OCR-D-SEG-LINE -O OCR-D-OCR-TESS -P model Fraktur_50000000.502_198857.traineddata' \
  'fileformat-transform -I OCR-D-OCR-TESS -O FULLTEXT -P from-to "page alto"' \
  'fileformat-transform -I OCR-D-OCR-TESS -O OCR-D-OCR-TEXT -P from-to "page text" -P ext .txt'
</pre>

And the recommended Workflow (using Calamari OCR):
<pre>
ocrd process \
  "olena-binarize -I MAX -O OCR-D-BIN -P impl sauvola" \
  "anybaseocr-crop -I OCR-D-BIN -O OCR-D-CROP" \
  "olena-binarize -I OCR-D-CROP -O OCR-D-BIN2 -P impl kim" \
  "cis-ocropy-denoise -I OCR-D-BIN2 -O OCR-D-BIN-DENOISE -P level-of-operation page" \
  "tesserocr-deskew -I OCR-D-BIN-DENOISE -O OCR-D-BIN-DENOISE-DESKEW -P operation_level page" \
  "tesserocr-segment-region -I OCR-D-BIN-DENOISE-DESKEW -O OCR-D-SEG-REG" \
  "segment-repair -I OCR-D-SEG-REG -O OCR-D-SEG-REPAIR -P plausibilize true" \
  "cis-ocropy-deskew -I OCR-D-SEG-REPAIR -O OCR-D-SEG-REG-DESKEW -P level-of-operation region" \
  "cis-ocropy-clip -I OCR-D-SEG-REG-DESKEW -O OCR-D-SEG-REG-DESKEW-CLIP -P level-of-operation region" \
  "tesserocr-segment-line -I OCR-D-SEG-REG-DESKEW-CLIP -O OCR-D-SEG-LINE" \
  "segment-repair -I OCR-D-SEG-LINE -O OCR-D-SEG-REPAIR-LINE -P sanitize true" \
  "cis-ocropy-dewarp -I OCR-D-SEG-REPAIR-LINE -O OCR-D-SEG-LINE-RESEG-DEWARP" \
  "calamari-recognize -I OCR-D-SEG-LINE-RESEG-DEWARP -O OCR-D-OCR -P checkpoint /home/jkamlah/Documents/calamari-model/\*.ckpt.json" \
  "fileformat-transform -I OCR-D-OCR -O OCR-D-OCR-ALTO -P from-to \"page alto\"" \
  "fileformat-transform -I OCR-D-OCR -O OCR-D-OCR-TEXT -P from-to \"page text\" -P ext .txt"
</pre>

## Test results

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-12053
[Diéreville, N. de. _Relation du voyage du Port Royale de l'Acadie ou de la Nouvelle France_ Amsterdam 1710](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-12053)

493 pages.

Total processing time 26 s / page (on home workstation)

#### Processed on home workstation with workflow settings

The timings of the recommended workflow are almost identical.

<pre>
processor                t m:s
olena-binarize            26:01
anybaseocr-crop            2:11
olena-binarize            31:51
cis-ocropy-denoise         2:03
tesserocr-deskew           8:12
tesserocr-segment-region   3:24
segment-repair             0:18
cis-ocropy-deskew         15:32
cis-ocropy-clip            2:01
tesserocr-segment-line     5:59
tesserocr-recognize       63:43
fileformat-transform      29:17
fileformat-transform      22:58
total                    213:30
</pre>

Accuracy metrics with dinglehopper:

<pre>
     workflow recommended workflow
CER: 0.0364   0.0337
WER: 0.125    0.1328
</pre>

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-22977
[Melanchthon, Philipp. _Philips Melanchtho[n] anweisung in die warhafftig haylig geschrifft gottes, allen Christglaubigen menschen ser dienstlich_ Augsburg 1523](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-22977)

329 pages.

Total processing time 37 s / page (on home workstation)

#### Processed on home workstation with workflow settings

The timings of the recommended workflow are almost identical.

<pre>
processor                t m:s
olena-binarize            21:20
anybaseocr-crop            4:25
olena-binarize            27:21
cis-ocropy-denoise         3:18
tesserocr-deskew           9:14
tesserocr-segment-region   5:17
segment-repair             0:09
cis-ocropy-deskew         32:52
cis-ocropy-clip            1:55
tesserocr-segment-line     6:39
tesserocr-recognize       54:17
fileformat-transform      19:16
fileformat-transform      15:18
total                    201:21
</pre>


Accuracy metrics with dinglehopper:

<pre>
     workflow recommended workflow
CER: 0.0156   0.052
WER: 0.0731   0.1553
</pre>

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-29628
[_Vier bey diesem jetzigen Auffstande, deß gantzen heiligen Römischen Reichs hoch nothwendige Fragen und discurs .._  1621](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-29628)

57 pages.

Total processing time 47 s / page (on home workstation)

#### Processed on home workstation with workflow settings

The timings of the recommended workflow are almost identical.

<pre>
processor                t m:s
olena-binarize             3:50
anybaseocr-crop            0:43
olena-binarize             4:49
cis-ocropy-denoise         0:37
tesserocr-deskew           1:48
tesserocr-segment-region   1:05
segment-repair             0:01
cis-ocropy-deskew          6:08
cis-ocropy-clip            0:18
tesserocr-segment-line     1:11
tesserocr-recognize       18:27
fileformat-transform       3:09
fileformat-transform       2:19
total                     44:25
</pre>

Accuracy metrics with dinglehopper:

<pre>
     workflow recommended workflow
CER: 0.0837   0.106
WER: 0.2472   0.2889
</pre>

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-29737
[Vialart, Charles. _Tome 1, année 1624 - 1626 und tome 2, année 1627 - 1629_ Paris 1650](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-29737)

785 pages.

Total processing time 30 s / page (on home workstation)

#### Processed on home workstation with workflow settings

The timings of the recommended workflow are almost identical.

<pre>
processor                t m:s
olena-binarize            40:57
anybaseocr-crop            3:09
olena-binarize            55:52
cis-ocropy-denoise         3:39
tesserocr-deskew          13:12
tesserocr-segment-region   6:13
segment-repair             0:42
cis-ocropy-deskew         20:56
cis-ocropy-clip            4:14
tesserocr-segment-line    13:26
tesserocr-recognize      152:21
fileformat-transform      44:51
fileformat-transform      35:23
total                    394:55
</pre>

Accuracy metrics with dinglehopper:

<pre>
     workflow recommended workflow
CER: 0.8881   0.7991
WER: 0.9903   0.9968
</pre>

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-31317
[Kotzebue, August von. _Der Flußgott Niemen und Noch Jemand_ St. Petersburg 1813](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-31317)

24 pages.

Total processing time 24 s / page (on home workstation)

#### Processed on home workstation with workflow settings

The timings of the recommended workflow are almost identical.

<pre>
processor                t m:s
olena-binarize             1:22
anybaseocr-crop            0:14
olena-binarize             1:41
cis-ocropy-denoise         0:06
tesserocr-deskew           0:22
tesserocr-segment-region   0:08
segment-repair             0:01
cis-ocropy-deskew          0:35
cis-ocropy-clip            0:04
tesserocr-segment-line     0:11
tesserocr-recognize        2:20
fileformat-transform       1:23
fileformat-transform       1:05
total                      9:32
</pre>

Accuracy metrics with dinglehopper:

<pre>
     workflow recommended workflow
CER: 0.0671   0.0836
WER: 0.1529   0.1656
</pre>

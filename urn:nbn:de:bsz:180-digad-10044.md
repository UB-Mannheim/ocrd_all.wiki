## urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-10044
[Melanchthon, Philipp. _Philippi Melanchthonis De Rhetorica Libri Tres_. Köln 1523](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-10044)

129 pages.

### Test results

Total processing time from 16 s / page up to 55 s / page (depending on workflow)

#### OCR Accuracy of selected pages
| page | CER | WER | GT | dinglehopper report |
|---|---|---|---|---|
| 011 | 16.4 % | 27.8 % | [011](https://digi.bib.uni-mannheim.de/fileadmin/vl/ubmaweick/451435/gt/451435_011_459877.gt.withmarginalcolumn.txt) | [011](https://digi.bib.uni-mannheim.de/fileadmin/vl/ubmaweick/451435/dh_011.html) |
| 027 |  5.7 % | 14.4 % | [027](https://digi.bib.uni-mannheim.de/fileadmin/vl/ubmaweick/451435/gt/451435_027_459893.gt.txt) | [027](https://digi.bib.uni-mannheim.de/fileadmin/vl/ubmaweick/451435/dh_027.html) |

On page 11 OCR Software generates a deviating reading order for the marginal column.

On page 27 (page with empty marginal column) one line is missing from OCR Result.


### Tests
#### Test script

`ocrd process 'tesserocr-deskew -I OCR-D-BIN-DENOISE -O OCR-D-BIN-DENOISE-DESKEW -P operation_level page' 'tesserocr-segment-region -I OCR-D-BIN-DENOISE-DESKEW -O OCR-D-SEG-REG' 's
egment-repair -I OCR-D-SEG-REG -O OCR-D-SEG-REPAIR -P plausibilize true' 'cis-ocropy-deskew -I OCR-D-SEG-REPAIR -O OCR-D-SEG-REG-DESKEW -P level-of-operation region' 'cis-ocropy-cli
p -I OCR-D-SEG-REG-DESKEW -O OCR-D-SEG-REG-DESKEW-CLIP -P level-of-operation region' 'tesserocr-segment-line -I OCR-D-SEG-REG-DESKEW-CLIP -O OCR-D-SEG-LINE' 'tesserocr-recognize -I 
OCR-D-SEG-LINE -O OCR-D-OCR-TESS -P model Fraktur_50000000.334_450937' 'fileformat-transform -I OCR-D-OCR-TESS -O FULLTEXT -P from-to "page alto"' 'fileformat-transform -I OCR-D-OCR
-TESS -O OCR-D-OCR-TEXT -P from-to "page text"'`

First test aborted in tesserocr-deskew. Passed after fixing software regressions.

#### Processed on ub-backup with fixed processors

<pre>
processor                t m:s
tesserocr-deskew           2:44
tesserocr-segment-region   1:24
segment-repair             0:01
cis-ocropy-deskew          6:57
cis-ocropy-clip            0:36
tesserocr-segment-line     1:30
tesserocr-recognize        8:45
fileformat-transform       6:34
fileformat-transform       4:53
total                     33:24
</pre>

<pre>
processor                t m:s
olena-binarize             6:57
anybaseocr-crop            3:17
olena-binarize             8:24
cis-ocropy-denoise         0:41
tesserocr-deskew           2:47
tesserocr-segment-region   1:20
tesserocr-segment-region   1:20
segment-repair             0:02
cis-ocropy-deskew          6:18
cis-ocropy-clip            0:30
tesserocr-segment-line     1:32
tesserocr-recognize        7:29
total                     40:37
</pre>

#### Processed on ub-backup (workflow "Good results for slower processors", but text recognition with tesseract-recognize)

<pre>
processor                t m:s
olena-binarize             7:20
anybaseocr-crop            3:57
olena-binarize             9:53
cis-ocropy-denoise         0:50
tesserocr-deskew           3:26
tesserocr-segment-region   1:37
segment-repair             0:02
cis-ocropy-deskew          6:53
cis-ocropy-clip            0:29
tesserocr-segment-line     1:49
tesserocr-recognize        8:12
fileformat-transform       6:25
fileformat-transform       4:46
total                     55:39
</pre>

#### Processed on ub-backup (based on workflow "Best results for selected pages")

<pre>
ocrd process \
  "olena-binarize -I MAX -O OCR-D-BIN -P impl sauvola" \
  "anybaseocr-crop -I OCR-D-BIN -O OCR-D-CROP" \
  "olena-binarize -I OCR-D-CROP -O OCR-D-BIN2 -P impl kim" \
  "cis-ocropy-denoise -I OCR-D-BIN2 -O OCR-D-BIN-DENOISE -P level-of-operation page" \
  "cis-ocropy-deskew -I OCR-D-BIN-DENOISE -O OCR-D-BIN-DENOISE-DESKEW -P level-of-operation page" \
  "tesserocr-segment-region -I OCR-D-BIN-DENOISE-DESKEW -O OCR-D-SEG-REG" \
  "segment-repair -I OCR-D-SEG-REG -O OCR-D-SEG-REPAIR -P plausibilize true" \
  "cis-ocropy-deskew -I OCR-D-SEG-REPAIR -O OCR-D-SEG-REG-DESKEW -P level-of-operation region" \
  "cis-ocropy-clip -I OCR-D-SEG-REG-DESKEW -O OCR-D-SEG-REG-DESKEW-CLIP -P level-of-operation region" \
  "cis-ocropy-segment -I OCR-D-SEG-REG-DESKEW-CLIP -O OCR-D-SEG-LINE -P level-of-operation region" \
  "segment-repair -I OCR-D-SEG-LINE -O OCR-D-SEG-REPAIR-LINE -P sanitize true" \
  "cis-ocropy-dewarp -I OCR-D-SEG-REPAIR-LINE -O OCR-D-SEG-LINE-RESEG-DEWARP" \
  "calamari-recognize -I OCR-D-SEG-LINE-RESEG-DEWARP -O OCR-D-OCR -P checkpoint $HOME/src/github/OCR-D/calamari-models/\*.ckpt.json" \
  "fileformat-transform -I OCR-D-OCR -O FULLTEXT -P from-to \"page alto\"" \
  "fileformat-transform -I OCR-D-OCR -O OCR-D-OCR-TEXT -P from-to \"page text\""

processor                t m:s
olena-binarize             7:47
anybaseocr-crop            3:37
olena-binarize             9:33
cis-ocropy-denoise         0:46
cis-ocropy-deskew         10:55
tesserocr-segment-region   1:22
segment-repair             0:01
cis-ocropy-deskew          6:16
cis-ocropy-clip            0:28
cis-ocropy-segment        16:38
segment-repair             7:27
cis-ocropy-dewarp          7:23
calamari-recognize        34:27
fileformat-transform       6:21
fileformat-transform       4:51
total                    117:52
</pre>

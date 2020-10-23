## urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-22977

[Melanchthon, Philipp. _Philips Melanchtho[n] anweisung in die warhafftig haylig geschrifft gottes, allen Christglaubigen menschen ser dienstlich_. Augsburg 1523](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-22977)

328 pages.

### Test Results

Total processing time from 13 s / page up to 26 s / page (depending on workflow)

#### OCR Accuracy of selected pages
| page | workflow | ocr-d version |CER | WER | GT | dinglehopper report |
|---|---|---|---|---|---|---|
| 055 | 1 | git (2020-09-10) | 12.8 % | 26.6 % | [055](http://digi.bib.uni-mannheim.de/fileadmin/digi/477429599/gt/477429599_0055.gt.txt) | [055](http://digi.bib.uni-mannheim.de/fileadmin/digi/477429599/ocrd-20200918/dh_055_20200918.html) |
| 055 | 2 | git (2020-09-23) |  7.4 % | 16.4 % | [055](http://digi.bib.uni-mannheim.de/fileadmin/digi/477429599/gt/477429599_0055.gt.txt) | [055](http://digi.bib.uni-mannheim.de/fileadmin/digi/477429599/ocrd-20200923/report2.html)

Layout problems like two missing text lines contribute to the low OCR result.

OCR Software does not detect the glyph ![Abbreviation sign der](https://ocr-d.de/gt//trans_documentation/images/F51B.png) (_Abbreviation sign der_) listed in [OCR-D Coordination Project Coding](https://ocr-d.de/gt//trans_documentation/ocr_d_koordinationsgremium_codierung.html).

### Tests
#### Processed on ub-backup

<pre>
processor                t m:s
tesserocr-segment-region   ?:??
tesserocr-segment-line     ?:??
tesserocr-recognize       39:52
total                     39:52
</pre>

#### Processed on bss11

Aborted, see https://github.com/OCR-D/ocrd_segment/issues/45.

<pre>
processor                t m:s
olena-binarize            14:46
anybaseocr-crop            3:15
olena-binarize            19:17
cis-ocropy-denoise         2:26
tesserocr-deskew           7:53
tesserocr-segment-region   4:41
segment-repair          aborted
total                     52:18
</pre>

#### Processed on bss11 (2020-09-20)

<pre>
processor                t m:s
tesserocr-segment-region  19:54
tesserocr-recognize       27:40
fileformat-transform      13:16
fileformat-transform       9:27
total                     70:17
</pre>

#### Processed on bss11, workflow 2 (2020-09-23)

<pre>
processor                t m:s
olena-binarize            14:46
anybaseocr-crop            3:16
olena-binarize            19:16
cis-ocropy-denoise         2:25
tesserocr-deskew           7:47
tesserocr-segment-region   4:43
segment-repair             0:06
cis-ocropy-deskew         27:55
cis-ocropy-clip            1:31
tesserocr-segment-line     5:29
tesserocr-recognize       23:29
fileformat-transform      14:55
fileformat-transform      10:01
total                    135:39
</pre>

New test after installation of `intel-microcode` with kernel parameters from https://make-linux-fast-again.com/.

<pre>
processor                t m:s
olena-binarize            15:04
anybaseocr-crop            3:22
olena-binarize            19:41
cis-ocropy-denoise         2:37
tesserocr-deskew           8:14
tesserocr-segment-region   4:57
segment-repair             0:07
cis-ocropy-deskew         29:55
cis-ocropy-clip            1:32
tesserocr-segment-line     5:42
tesserocr-recognize       24:30
fileformat-transform      14:20
fileformat-transform      10:05
total                    140:06
</pre>

#### Processed on bss11, workflow 2 (2020-09-25)

This new test run took longer, maybe because bss11 was rebooted after installation of `intel-microcode`.

<pre>
processor                t m:s
olena-binarize            15:31
anybaseocr-crop            3:22
olena-binarize            20:14
cis-ocropy-denoise         2:37
tesserocr-deskew           8:16
tesserocr-segment-region   4:56
segment-repair             0:06
cis-ocropy-deskew         30:00
cis-ocropy-clip            1:32
tesserocr-segment-line     5:46
tesserocr-recognize       24:45
fileformat-transform      14:41
fileformat-transform      10:23
total                    142:09
</pre>

New test after reboot with kernel parameters from https://make-linux-fast-again.com/.

<pre>
processor                t m:s
olena-binarize            15:07
anybaseocr-crop            3:22
olena-binarize            19:41
cis-ocropy-denoise         2:38
tesserocr-deskew           8:12
tesserocr-segment-region   4:55
segment-repair             0:06
cis-ocropy-deskew         29:54
cis-ocropy-clip            1:32
tesserocr-segment-line     5:42
tesserocr-recognize       24:34
fileformat-transform      17:31
fileformat-transform      10:05
total                    143:19
</pre>

#### Processed on bss11, workflow 2 (2020-10-01)

<pre>
processor                t m:s
olena-binarize            15:32
anybaseocr-crop            3:21
olena-binarize            19:44
cis-ocropy-denoise         2:43
tesserocr-deskew           8:04
tesserocr-segment-region   4:56
segment-repair             0:07
cis-ocropy-deskew         30:12
cis-ocropy-clip            1:35
tesserocr-segment-line     5:47
tesserocr-recognize       24:41
fileformat-transform      14:29
fileformat-transform      10:07
total                    141:18
</pre>

Another run of tesserocr-recognize had a nearly identical time 24:46 (real 1485.96, user 2117.57, sys 1696.57).

Using the same Tesseract model with parameter `tessedit_do_invert=0` reduces the time significantly to 21:46 (real 1306.73, user 1919.40, sys 1670.34). Normally Tesseract tries the text recognition a 2nd time on an inverted image. The new model disables this additional step which is not needed for most texts as inverted text is rather rare. More runs with the same model gave 22:03 (real 1323.29, user 1937.10, sys 1678.44) / (0avgtext+0avgdata 332188maxresident)k / 680inputs+67880outputs (5major+632630minor)pagefaults 0swaps.

#### Processed on bss11, workflow 2 (2020-10-21)

<pre>
processor                t m:s
tesserocr-recognize       23:35 (latest tesseract with improved code)
</pre>

#### Processed on ub-backup, workflow 2 (2020-10-22)

<pre>
processor                t m:s
olena-binarize            21:08
anybaseocr-crop            4:14
olena-binarize            23:58
cis-ocropy-denoise         3:36
tesserocr-deskew           9:32
tesserocr-segment-region   5:46
segment-repair             0:07
cis-ocropy-deskew         36:43
cis-ocropy-clip            1:47
tesserocr-segment-line     6:14
tesserocr-recognize       27:08
fileformat-transform      17:41
fileformat-transform      13:05
total                    170:59

11066.29user 777.63system 2:51:14elapsed 115%CPU (0avgtext+0avgdata 682108maxresident)k
1503688inputs+7183400outputs (1934major+203548519minor)pagefaults 0swaps
</pre>

#### Processed on ubnote19, workflow 2 (2020-10-15)

<pre>
processor                t m:s
olena-binarize            15:27
anybaseocr-crop            3:22
olena-binarize            19:16
cis-ocropy-denoise         2:45
tesserocr-deskew           7:40
tesserocr-segment-region   4:29
segment-repair             0:07
cis-ocropy-deskew         30:32
cis-ocropy-clip            1:22 (with local crash fix)
tesserocr-segment-line     5:01
tesserocr-recognize       21:28
fileformat-transform      14:47
fileformat-transform      10:13
total                    136:29

8277.95user 366.57system 2:16:40elapsed 105%CPU (0avgtext+0avgdata 679116maxresident)k
92256inputs+7192952outputs (253major+224298671minor)pagefaults 0swaps
</pre>

#### Processed on ubnote19, workflow 2 (2020-10-21)

This test was done with new Tesseract code which improved the speed by about 2.4 %.

<pre>
processor                t m:s
olena-binarize            15:23
anybaseocr-crop            3:17
olena-binarize            19:15
cis-ocropy-denoise         2:45
tesserocr-deskew           7:40
tesserocr-segment-region   4:30
segment-repair             0:08
cis-ocropy-deskew         30:40
cis-ocropy-clip            1:22
tesserocr-segment-line     5:05
tesserocr-recognize       20:58
fileformat-transform      14:32
fileformat-transform      10:12
total                    135:47

8246.26user 363.71system 2:15:59elapsed 105%CPU (0avgtext+0avgdata 676256maxresident)k
89080inputs+7195304outputs (250major+224578482minor)pagefaults 0swaps
</pre>

### Workflows
### Workflow 1
Based on recommended OCR-D workflow with tesseract-recognize and the Fraktur_50000000.334_450937 model.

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
  "tesserocr-recognize -I OCR-D-SEG-LINE -O OCR-D-OCR-TESS -P model Fraktur_50000000.334_450937" \
  "fileformat-transform -I OCR-D-OCR-TESS -O OCR-D-OCR-ALTO -P from-to \"page alto\"" \
  "fileformat-transform -I OCR-D-OCR-TESS -O OCR-D-OCR-TEXT -P from-to \"page text\""
</pre>

### Workflow 2
This is like workflow 1, but with tesseract-recognize using the Fraktur_50000000.502_198857 model.

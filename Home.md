Welcome to the ocrd_all wiki!

## Performance data

### Hosts used for tests

#### bss11

PC, Intel(R) Core(TM) i5-8500T CPU @ 2.10GHz, 3 cores / 6 threads, 16 GiB RAM, Debian bullseye

#### digi

Virtual machine, Intel(R) Xeon(R) CPU E5-2609 0 @ 2.40GHz, 6 cores, 12 GiB RAM, Debian stretch

#### ub-backup

Server, Intel(R) Xeon(R) CPU E5-2620 v4 @ 2.10GHz, 16 cores / 32 threads, 65 GiB RAM, Debian buster

### Build time

Duration of single threaded build `make all`.

<table>
<th>make all<td>host</td><td>date</td><td>duration</td><td>notes</td></th>
<tr><td></td><td>bss11</td><td>2020-09-12</td><td>18m 01s</td><td>uses locally built python-3.7, submodules were up-to-date</td></tr>
<tr><td></td><td>digi</td><td>2020-09-06</td><td>29m 24s</td><td>partial build because of missing scikit-image</td></tr>
<tr><td></td><td>ub-backup</td><td>2020-08-15</td><td>25m 59s</td><td></td></tr>
<tr><td></td><td>ub-backup</td><td>2020-09-04</td><td>20m 30s</td><td></td></tr>
<tr><td></td><td>ub-backup</td><td>2020-09-07</td><td>22m 31s</td><td></td></tr>
</table>

## Selected OCR-D test runs

Unless otherwise noted all books are from UB Mannheim.

The books were processed with `ocrd process` and workflows similar to the ones described [in the official documentation](https://ocr-d.de/en/workflows).

All timing were calculated using `ocrd-times` from https://github.com/UB-Mannheim/ocrd_contrib_ubma.

### urn:nbn:&ZeroWidthSpace;de:0220-gd-15345368 (Georg-Eckert-Institut)
[Mundt, Johann Büscher, Peter Joseph. _Fibel oder erstes Lesebuch für Elementarschulen_. Köln 1860](http://gei-digital.gei.de/viewer/resolver?urn=urn%3Anbn%3Ade%3A0220-gd-15345368)

See [urn:nbn:​de:0220-gd-15345368](https://github.com/UB-Mannheim/ocrd_all/wiki/urn:nbn:de:0220-gd-15345368).

Fraktur und handwritten fonts.

Tested 2020-01-23 on ub-backup with ocrd-make, not successful.

44 pages processed on bss11, failed because of regression (https://github.com/OCR-D/ocrd_tesserocr/issues/149):

<pre>
processor                t m:s
olena-binarize             2:03
anybaseocr-crop            0:06
olena-binarize             1:54
cis-ocropy-denoise         0:06
tesserocr-deskew           0:30
tesserocr-segment-region   0:12
segment-repair             0:00
cis-ocropy-deskew          0:44
cis-ocropy-clip            0:05
tesserocr-segment-line  aborted
total                      5:40
</pre>

44 pages processed on bss11, failed (see https://github.com/OCR-D/ocrd_tesserocr/issues/153):

<pre>
processor                t m:s
olena-binarize             1:43
anybaseocr-crop            0:07
olena-binarize             1:54
cis-ocropy-denoise         0:06
tesserocr-deskew           0:30
tesserocr-segment-region   0:12
segment-repair             0:00
cis-ocropy-deskew          0:44
cis-ocropy-clip            0:05
tesserocr-segment-line     0:16
tesserocr-recognize        1:20
fileformat-transform    aborted
total                      6:57
</pre>

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-8419
[Münster, Sebastian. _Fürmalung und künstlich Beschreibung der Horologien_. Basel 1537](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-8419)

172 pages processed on digi, failed because of regression:

<pre>
processor                t m:s
olena-binarize            16:39
olena-binarize            17:45
cis-ocropy-denoise         2:08
tesserocr-deskew        aborted
total                     36:32
</pre>

172 pages processed on digi:

<pre>
processor                t m:s
olena-binarize            16:00
olena-binarize            17:12
cis-ocropy-denoise         2:00
tesserocr-deskew           6:09
tesserocr-segment-region   3:30
segment-repair             0:10
cis-ocropy-deskew          8:05
cis-ocropy-clip            1:35
tesserocr-segment-line     3:11
tesserocr-recognize       27:06
fileformat-transform      10:57
fileformat-transform       9:07
total                    105:02
</pre>

172 pages processed on ub-backup, failed because of regression:

<pre>
processor                t m:s
olena-binarize             9:17
anybaseocr-crop            4:56
olena-binarize            10:40
cis-ocropy-denoise         1:08
tesserocr-deskew           3:26
tesserocr-segment-region   1:43
segment-repair             0:02
cis-ocropy-deskew          4:49
cis-ocropy-clip            0:42
tesserocr-segment-line  aborted
total                     36:43
</pre>

<pre>
processor                t m:s
olena-binarize             9:15
anybaseocr-crop            4:17
olena-binarize            10:33
cis-ocropy-denoise         1:01
tesserocr-deskew           3:24
tesserocr-segment-region   1:40
segment-repair             0:03
cis-ocropy-deskew          4:40
cis-ocropy-clip            0:42
tesserocr-segment-line  aborted
total                     35:35
</pre>

172 pages processed on bss11:

<pre>
processor                t m:s
olena-binarize             6:36
anybaseocr-crop            3:36
olena-binarize             8:04
cis-ocropy-denoise         0:45
tesserocr-deskew           2:48
tesserocr-segment-region   1:22
segment-repair             0:02
cis-ocropy-deskew          3:48
cis-ocropy-clip            0:33
tesserocr-segment-line     1:18
tesserocr-recognize        8:29
total                     37:21
</pre>

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-10044
[Melanchthon, Philipp. _Philippi Melanchthonis De Rhetorica Libri Tres_. Köln 1523](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-10044)

`ocrd process 'tesserocr-deskew -I OCR-D-BIN-DENOISE -O OCR-D-BIN-DENOISE-DESKEW -P operation_level page' 'tesserocr-segment-region -I OCR-D-BIN-DENOISE-DESKEW -O OCR-D-SEG-REG' 's
egment-repair -I OCR-D-SEG-REG -O OCR-D-SEG-REPAIR -P plausibilize true' 'cis-ocropy-deskew -I OCR-D-SEG-REPAIR -O OCR-D-SEG-REG-DESKEW -P level-of-operation region' 'cis-ocropy-cli
p -I OCR-D-SEG-REG-DESKEW -O OCR-D-SEG-REG-DESKEW-CLIP -P level-of-operation region' 'tesserocr-segment-line -I OCR-D-SEG-REG-DESKEW-CLIP -O OCR-D-SEG-LINE' 'tesserocr-recognize -I 
OCR-D-SEG-LINE -O OCR-D-OCR-TESS -P model Fraktur_50000000.334_450937' 'fileformat-transform -I OCR-D-OCR-TESS -O FULLTEXT -P from-to "page alto"' 'fileformat-transform -I OCR-D-OCR
-TESS -O OCR-D-OCR-TEXT -P from-to "page text"'`

First test aborted in tesserocr-deskew. Passed after fixing software regressions.

129 pages processed on ub-backup with fixed processors:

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

129 pages processed on ub-backup (workflow "Good results for slower processors", but text recognition with tesseract-recognize):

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

129 pages processed on ub-backup (based on workflow "Best results for selected pages"):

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

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-22977

[Melanchthon, Philipp. _Philips Melanchtho[n] anweisung in die warhafftig haylig geschrifft gottes, allen Christglaubigen menschen ser dienstlich_. Augsburg 1523](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-22977)

328 pages processed on ub-backup:

<pre>
processor                t m:s
tesserocr-segment-region   ?:??
tesserocr-segment-line     ?:??
tesserocr-recognize       39:52
total                     39:52
</pre>

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-35210

[Münster, Sebastian. _Der Horologien Oder Sonnen vhren Künstliche Beschreibung_. Basel 1579](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-35210)

242 pages processed on ub-backup, failed because of regression:

<pre>
processor                t m:s
olena-binarize            20:29
anybaseocr-crop            6:20
olena-binarize            21:49
cis-ocropy-denoise         4:37
tesserocr-deskew           9:30
tesserocr-segment-region aborted
total                     62:45
</pre>

242 pages processed on bss11 (failed):

<pre>
processor                t m:s
olena-binarize            13:07
anybaseocr-crop            4:33
olena-binarize            15:53
cis-ocropy-denoise         2:56
tesserocr-deskew           7:47
tesserocr-segment-region aborted
</pre>

242 pages processed on bss11:

<pre>
processor                t m:s
olena-binarize            13:09
anybaseocr-crop            4:29
olena-binarize            15:53
cis-ocropy-denoise         2:56
tesserocr-deskew           7:47
tesserocr-segment-region   5:31
segment-repair             0:04
cis-ocropy-deskew         25:31
cis-ocropy-clip            4:29
tesserocr-segment-line     6:17
tesserocr-recognize       24:53
total                    110:59
</pre>

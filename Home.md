Welcome to the ocrd_all wiki!

## Performance data

### Hosts used for tests

#### ub-backup

Server, Intel(R) Xeon(R) CPU E5-2620 v4 @ 2.10GHz, 16 cores / 32 threads, 65 GiB RAM

#### digi

Server, 

### Build time

Duration of single threaded build `make all`.

<table>
<th>make all<td>host</td><td>date</td><td>duration</td></th>
<tr><td></td><td>ub-backup</td><td>2020-08-15</td><td>25m 59s</td></tr>
<tr><td></td><td>ub-backup</td><td>2020-09-04</td><td>20m 30s</td></tr>
<tr><td></td><td>ub-backup</td><td>2020-09-07</td><td>22m 31s</td></tr>
</table>

## Selected OCR-D test runs

Unless otherwise noted all books are from UB Mannheim.

### [urn:nbn:de:0220-gd-15345298](urn:nbn:de:0220-gd-15345298) (GEI)
_Fibel oder erstes Lesebuch für Elementarschulen_. 1860. Fraktur und Schreibschrift
Tested 2020-01-23 on ub-backup with ocrd-make, not successful.

### urn:nbn:de:bsz:180-digad-8419
### urn:nbn:de:bsz:180-digad-10044
Melanchthon, Philipp. _Philippi Melanchthonis De Rhetorica Libri Tres_. Köln 1523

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

### urn:nbn:de:bsz:180-digad-22977

Melanchthon, Philipp. _Philips Melanchtho[n] anweisung in die warhafftig haylig geschrifft gottes, allen Christglaubigen menschen ser dienstlich_. Augsburg 1523
https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-22977

328 pages processed on ub-backup:

<pre>
processor                t m:s
tesserocr-segment-region   ?:??
tesserocr-segment-line     ?:??
tesserocr-recognize       39:52
total                     39:52
</pre>

### urn:nbn:de:bsz:180-digad-35210

Münster, Sebastian. _Der Horologien Oder Sonnen vhren Künstliche Beschreibung_. Basel 1579
https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-35210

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

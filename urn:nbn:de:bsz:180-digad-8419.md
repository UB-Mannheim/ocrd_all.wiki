## urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-8419
[Münster, Sebastian. _Fürmalung und künstlich Beschreibung der Horologien_. Basel 1537](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-8419)

172 pages.

### Test results

The test used one of the recommended OCR-D workflows with tesseract-recognize and the Fraktur_50000000.334_450937 model.

Total processing time 13 s / page (on bss11)

#### OCR Accuracy of selected pages
| page | CER | WER | GT | dinglehopper report |
|---|---|---|---|---|
| 014 |  2.4 % | 11.6 % | [014](http://digi.bib.uni-mannheim.de/fileadmin/vl/ubmadesb/66726/gt/66726_0014.gt.txt) | [014](http://digi.bib.uni-mannheim.de/fileadmin/vl/ubmadesb/66726/dh_014.html) |

OCR Software detects ů (LATIN SMALL LETTER U WITH RING ABOVE) for uͦ (SMALL LETTER U + U+0366 COMBINING LATIN SMALL LETTER O).

### Tests
#### Processed on digi, failed because of regression

<pre>
processor                t m:s
olena-binarize            16:39
olena-binarize            17:45
cis-ocropy-denoise         2:08
tesserocr-deskew        aborted
total                     36:32
</pre>

#### Processed on digi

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

#### Processed on ub-backup, failed because of regression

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

#### Processed on bss11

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

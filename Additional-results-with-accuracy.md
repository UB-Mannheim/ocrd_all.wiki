## Performance data

### Hosts used for tests

#### Home workstation

PC, Processor AMD® Ryzen 7 1700x eight-core processor × 16, 15,7 GiB, Graphics GeForce GTX 1060 6GB/PCIe/SSE2, Ubuntu 20.04

## Selected OCR-D test runs

Unless otherwise noted all books are from UB Mannheim.

The books were processed with `ocrd process` and workflows similar to the ones described [in the official documentation](https://ocr-d.de/en/workflows).

All timing were calculated using `ocrd-times` from https://github.com/UB-Mannheim/ocrd_contrib_ubma.

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-12053

493 pages processed on home workstation:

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
CER: 0.0364
WER: 0.125
</pre>

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-22977

329 pages processed on home workstation:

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
CER: 0.0156
WER: 0.0731
</pre>

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-29628

57 pages processed on home workstation:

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
CER: 0.0837
WER: 0.2472
</pre>

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-29737

785 pages processed on home workstation:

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
CER: 0.8881
WER: 0.9903
</pre>

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-31317

24 pages processed on home workstation:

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
CER: 0.0671
WER: 0.1529
</pre>

# Welcome to the OCR-D Wiki of UB Mannheim!

Here we document our OCR-D test results. 

Links to similar documentation from others:

* [UB Heidelberg](https://digi.ub.uni-heidelberg.de/cgi-bin/ocrd-compare-300dpi.cgi), [layout segmentation](https://digi.ub.uni-heidelberg.de/diglitData/v/ocrd-segmenter.pdf)

## Performance data

### Hosts used for tests

#### bss11

PC, Intel(R) Core(TM) i5-8500T CPU @ 2.10GHz, 3 cores / 6 threads, 16 GiB RAM, Debian bullseye

#### digi

Virtual machine, Intel(R) Xeon(R) CPU E5-2609 0 @ 2.40GHz, 6 cores, 12 GiB RAM, Debian stretch

#### ocr-01

Server, AMD EPYC 7502, 32 cores / 64 threads, 64 GiB RAM, Debian bullseye

#### ub-backup

Server, Intel(R) Xeon(R) CPU E5-2620 v4 @ 2.10GHz, 16 cores / 32 threads, 65 GiB RAM, Debian buster

#### ubnote19

Notebook, Fujitsu Lifebook U7410 ([bwNotebook](https://www.bw-pc.uni-freiburg.de/bwnotebook)), Intel(R) Core i5-10310U CPU @ 1.70GHz, 4 cores / 8 threads, 8 GiB, Linux Mint 20 (Ulyana)

#### Home workstation

PC, AMD® Ryzen 7 1700x, 8 cores / 16 threads, 15,7 GiB, Graphics GeForce GTX 1060 6 GB / PCIe / SSE2, Ubuntu 20.04

### Build time

Duration of single threaded build `make all`.

<table>
<th>make all<td>host</td><td>date</td><td>duration</td><td>notes</td></th>
<tr><td></td><td>bss11</td><td>2020-09-12</td><td>18m 01s</td><td>uses locally built python-3.7, submodules were up-to-date</td></tr>
<tr><td></td><td>bss11</td><td>2020-09-19</td><td>17m 54s</td><td>uses locally built python-3.7, submodules were up-to-date</td></tr>
<tr><td></td><td>bss11</td><td>2020-09-23</td><td>18m 46s</td><td>uses locally built python-3.7, submodules were up-to-date</td></tr>
<tr><td></td><td>bss11</td><td>2020-09-25</td><td>19m 02s</td><td>uses locally built python-3.7, submodules were up-to-date</td></tr>
<tr><td></td><td>bss11</td><td>2020-10-01</td><td>18m 41s</td><td>uses locally built python-3.7, submodules were up-to-date</td></tr>
<tr><td></td><td>bss11</td><td>2020-10-21</td><td>21m 23s</td><td>uses locally built python-3.7, submodules were up-to-date</td></tr>
<tr><td></td><td>bss11</td><td>2020-11-01</td><td>23m 46s</td><td>uses locally built python-3.7, submodules were up-to-date</td></tr>
<tr><td></td><td>bss11</td><td>2020-12-03</td><td>21m 45s</td><td>uses locally built python-3.7, submodules were up-to-date</td></tr>
<tr><td></td><td>digi</td><td>2020-09-06</td><td>29m 24s</td><td>partial build because of missing scikit-image</td></tr>
<tr><td></td><td>ocr-01</td><td>2020-12-11</td><td>20m 05s</td><td>submodules were up-to-date</td></tr>
<tr><td></td><td>ub-backup</td><td>2020-08-15</td><td>25m 59s</td><td></td></tr>
<tr><td></td><td>ub-backup</td><td>2020-09-04</td><td>20m 30s</td><td></td></tr>
<tr><td></td><td>ub-backup</td><td>2020-09-07</td><td>22m 31s</td><td></td></tr>
<tr><td></td><td>ub-backup</td><td>2020-10-22</td><td>25m 56s</td><td>submodules were up-to-date</td></tr>
<tr><td></td><td>ub-backup</td><td>2020-10-26</td><td>23m 54s</td><td>submodules were up-to-date</td></tr>
<tr><td></td><td>ubnote19</td><td>2020-10-13</td><td>2m 20s</td><td>installation of submodules</td></tr>
<tr><td></td><td>ubnote19</td><td>2020-10-13</td><td>18m 46s</td><td>uses locally built python-3.7, submodules were up-to-date</td></tr>
<tr><td></td><td>ubnote19</td><td>2020-10-21</td><td>19m 03s</td><td>uses locally built python-3.7, submodules were up-to-date</td></tr>
</table>

## Selected OCR-D test runs

Unless otherwise noted all books are from UB Mannheim.

The books were processed with `ocrd process` and workflows similar to the ones described [in the official documentation](https://ocr-d.de/en/workflows).

All timings were calculated using `ocrd-times` from https://github.com/UB-Mannheim/ocrd_contrib_ubma.

### urn:nbn:&ZeroWidthSpace;de:0220-gd-15345368 (Georg-Eckert-Institut)
[Mundt, Johann Büscher, Peter Joseph. _Fibel oder erstes Lesebuch für Elementarschulen_. Köln 1860](http://gei-digital.gei.de/viewer/resolver?urn=urn%3Anbn%3Ade%3A0220-gd-15345368)

See [urn:nbn:​de:0220-gd-15345368](https://github.com/UB-Mannheim/ocrd_all/wiki/urn:nbn:de:0220-gd-15345368).

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-8419
[Münster, Sebastian. _Fürmalung und künstlich Beschreibung der Horologien_. Basel 1537](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-8419)

See [urn:nbn:​de:bsz:180-digad-8419](https://github.com/UB-Mannheim/ocrd_all/wiki/urn:nbn:de:bsz:180-digad-8419).

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-10044
[Melanchthon, Philipp. _Philippi Melanchthonis De Rhetorica Libri Tres_. Köln 1523](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-10044)

See [urn:nbn:​de:bsz:180-digad-10044](https://github.com/UB-Mannheim/ocrd_all/wiki/urn:nbn:de:bsz:180-digad-10044).

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-12053
[Diéreville, N. de. _Relation du voyage du Port Royale de l'Acadie ou de la Nouvelle France_. Amsterdam 1710](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-1205)

See [urn:nbn:​de:bsz:180-digad-12053](https://github.com/UB-Mannheim/ocrd_all/wiki/Additional-results-with-accuracy#urnnbndebsz180-digad-12053).

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-22977

[Melanchthon, Philipp. _Philips Melanchtho[n] anweisung in die warhafftig haylig geschrifft gottes, allen Christglaubigen menschen ser dienstlich_. Augsburg 1523](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-22977)

See [urn:nbn:​de:bsz:180-digad-22977](https://github.com/UB-Mannheim/ocrd_all/wiki/urn:nbn:de:bsz:180-digad-22977).

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-29628
[_Vier bey diesem jetzigen Auffstande, deß gantzen heiligen Römischen Reichs hoch nothwendige Fragen und discurs ..._. 1621](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-29628)

See [urn:nbn:​de:bsz:180-digad-29628](https://github.com/UB-Mannheim/ocrd_all/wiki/Additional-results-with-accuracy#urnnbndebsz180-digad-29628).

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-29737
[Vialart, Charles. _Tome 1, année 1624 - 1626 und tome 2, année 1627 - 1629_. Paris 1650](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-29737)

See [urn:nbn:​de:bsz:180-digad-29737](https://github.com/UB-Mannheim/ocrd_all/wiki/Additional-results-with-accuracy#urnnbndebsz180-digad-29737).

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-31317
[Kotzebue, August von. _Der Flußgott Niemen und Noch Jemand_. St. Petersburg 1813](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-31317)

See [urn:nbn:​de:bsz:180-digad-31317](https://github.com/UB-Mannheim/ocrd_all/wiki/Additional-results-with-accuracy#urnnbndebsz180-digad-31317).

### urn:nbn:&ZeroWidthSpace;de:bsz:180-digad-35210

[Münster, Sebastian. _Der Horologien Oder Sonnen vhren Künstliche Beschreibung_. Basel 1579](https://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-35210)

See [urn:nbn:​de:bsz:180-digad-35210](https://github.com/UB-Mannheim/ocrd_all/wiki/urn:nbn:de:bsz:180-digad-35210).

# Server für OCR

## Protokoll der Einrichtung eines Servers für OCR-BW / OCR-D

### 2020-12-09

Der neue Server ist da. Ausgepackt, angeschlossen, Debian bullseye installiert (Netzwerkinstallation), läuft.
Dummerweise nicht lange. Nach einer Stunde ist er nicht mehr ansprechbar.

### 2020-12-10

Die Ursache des "Ausfalls" war, dass die Debian-Installation auch `gdm3` installiert hatte, was den Rechner nach längerer Untätigkeit in den Ruhezustand schickt. `gdm3` und weitere überflüssige Pakete entfernt. Jetzt läuft der Server durch.

Generieren von `tesseract` mit `make -j32` in 10 Sekunden, inklusive Trainingtools in 15 Sekunden.

Erster Versuch mit `tesseract` und GNU `parallel` für 329 Seiten eines Buches in knapp 30 Sekunden.

### 2020-12-11

OCR-D mit `ocrd_all` unter Nutzung eines CPU Cores in 20 Minuten. Das entspricht in etwa der Zeit auf neueren Intel-Bürorechnern.
Single threaded bringt der neue Server offenbar keinen Gewinn an Performance.

OCR-D single threaded auf das Buch mit 329 Seiten in 2h 26min.

### 2020-12-14

Server steht jetzt im Rechenzentrum, eingebaut in ein Serverrack. Er ist redundant ans Netzwerk angeschlossen (2 x 1 GiB/s), ein dritter Netzwerkanschluss ist für Remote Diagnose. Wir müssen noch ausprobieren, wie damit Zugriff auf Keyboard / Maus / Monitor (KVM) funktioniert.

# Messdatenaufnahme mit dem SpectraEIT-Kit

Dieses Repository stellt verschiedene Funktionen bereit, um die Messdatenaufnahme und die Visualisierung der Datensätze zu vereinfachen. Dafür wurde die Bibliothek `loby.py` geschrieben. Die Rekonstruktion der aufgenommenen Daten kann mit Hilfe zweier Algorithmen und dessen Implementierung in [OpenEIT](https://github.com/OpenEIT) und [pyEIT](https://github.com/liubenyuan/pyEIT) vorgenommen werden. Der Versuchsaufbau beinhaltet auch einen Drehteller von [Schunk](https://schunk.com/shop/de/de?gclid=CjwKCAiAx8KQBhAGEiwAD3EiP8NxQk1sLJsbEDVDF8NAgCG_fTC6IqKnvy5oEqD18ojnLwEXBb2lrBoC9GYQAvD_BwE). Ohne diesen müssen selbstständig Änderungen an der Bibliothek vorgenommen werden.

***

## Installation
* git clone https://github.com/JacobTh98/EIT_Measurement.git
* pip install -r requirements.txt

## [Messdatenaufnahme](https://github.com/JacobTh98/EIT_Measurement/blob/master/Measurement.ipynb)
1. Anschließen des SpectraEIT-Kits
2. Anschließen des Schunk Drehtellers
3. Herausfinden des richtigen Ports
4. Definieren der Messparameter
5. Herunterladen und Ausdrucken des [Zylinderkoordinatensystem](https://github.com/JacobTh98/EIT_Measurement/blob/master/images/koordinate_system.png)
5. Messung starten

## [Messdatenvisualisierung](https://github.com/JacobTh98/EIT_Measurement/blob/master/Reconstruction.ipynb)
Voraussetzung ist, dass die zu visualisierenden bzw. zu rekonstruierenden Daten mit dem vorgegebenen Skript `Messdatenaufnahme` erstellt worden sind. Grund dafür ist die Parameterextraktion aus dem `info.txt` des Datensatzes. Anderenfalls müssten Funktionen der Bibliothek angepasst werden.
1. Definieren des Pfades zum Datensatz bzw. dem entsprechenden Ordner
2. Auswahl der gewünschten Rekonstruktion


### Quellen
[OpenEIT](https://github.com/OpenEIT/OpenEIT),
[pyEIT](https://github.com/liubenyuan/pyEIT)
***
Kontakt: jacob.thoenes@uni-rostock.de>

## Downloadvarianten
Wir bieten diese Software in verschiedenen Paketen zum Download an. Je nach Version des Betriebssystems bieten die verschiedenen Pakete Vorteile und Nachteile. In der folgenden Liste sind sämtliche Varianten aufgezählt:
- [ZIP-Archiv](#zip-archiv) `Alle benötigten Dateien um das Programm auszuführen`
- [EXE-Installer](#exe-installer) `Automatischer Setup-Assistent`
- [ISO-Image](#iso-image) `Einlesbare ISO-CD mit Setup-Assistent`
- [Master-Archiv](#master-archiv) `ZIP-Archiv mit allen Dateien aus dem aktuellen master branch`

## Welche Variante sollte ich wählen?

**Windows**

Für jeden, der keine Probleme mit Windows SmartScreen und Virenprogrammen hat empfehlen wir unseren [EXE-Installer](#exe-installer), der das Programm automatisch nach Ihren Wünschen auf Ihrem Computer installiert. Wir garantieren die Virenfreiheit unsereres Programms. Sollte SmartScreen daher eine Warnung anzeigen können Sie diese einfach wegklicken.

Ab Windows 8 empfehlen wir das [ISO-Image](#iso-image), welches ganz einfach per Doppelklick als virtuelle CD eingebunden werden kann. Nach dem Einbinden kann der in dem Image vorhandene Installer ausgeführt werden. Dieser installiert das Programm vollautomatisch auf Ihrem Computer.

**Linux**

Für Linux Nutzer empfehlen wir das [ZIP-Archiv](#zip-archiv), welches alle benötigten Dateien enthält um das Programm auf einem Linux PC zu starten.

Sollten Sie ein bereits sehr erfahrener Linux- & Java-Nutzer sein, können Sie sich das Programm auch manuell selbst Kompilieren. Nutzen Sie dafür die Dateien aus dem [Master-Archiv](#master-archiv). Beachten Sie die [Drittanbieterbibliotheken](https://github.com/HEBK/wer-wird-millionaer/wiki#drittanbieterbibliotheken) und [Java Anforderungen](https://github.com/HEBK/wer-wird-millionaer/wiki#java-version).

## ZIP-Archiv

Das ZIP-Archiv ist besonders für Linux geeignet, da es alle benötigten Dateien enthält um das Programm zu starten.

1. [ZIP-Archiv herunterladen](https://cdn.kleine-vorholt.eu/software/hebk/Wer_wird_Millionaer/latest/download.php?type=zip)
2. Archiv in einen neuen leeren Ordner entpacken
3. Die entpackte `wwm.jar` Datei mithilfe von **Java SE 15** ausführen

Achten Sie darauf, dass Sie Java SE 15 nutzen um das Programm zu starten. Ein Terminal-Befehl kann wie folgt aussehen:  `java -jar wwm.jar`

## EXE-Installer

Der EXE-Installer kann unter Windows verwandt werden um das Programm vollautomatisch und einfach auf dem Computer zu installieren.
1. [EXE-Installer herunterladen](https://cdn.kleine-vorholt.eu/software/hebk/Wer_wird_Millionaer/latest/download.php?type=exe)
2. Installer mit einem Doppelklick ausführen
3. Die Anweisungen des Setup-Assistent befolgen
4. Das Programm wird installiert und ggf. eine Verknüpfung auf dem Desktop erstellt

Bei dieser Variante benötigen Sie keine vorinstallierte Java Runtime.

## ISO-Image

Das ISO-Image kann ab Windows 8 automatisch als virtuelle CD eingebunden werden um die Software zu installieren.
1. [ISO-Image herunterladen](https://cdn.kleine-vorholt.eu/software/hebk/Wer_wird_Millionaer/latest/download.php?type=iso)
2. ISO-Image mit einem Doppelklick einbinden.
3. Den enthaltenen Setup-Assistenten mit einem Doppelklick ausführen
4. Die Anweisungen des Setup-Assistent befolgen
5. Das Programm wird installiert und ggf. eine Verknüpfung auf dem Desktop erstellt

Bei dieser Variante benötigen Sie keine vorinstallierte Java Runtime.

## Master-Archiv

Das Master-Archiv kann verwandt werden um das Programm manuell zu kompilieren.

Beachten Sie die Hinweise zu den [Drittanbieterbibliotheken](https://github.com/HEBK/wer-wird-millionaer/wiki#drittanbieterbibliotheken) und zur [Java-Version](https://github.com/HEBK/wer-wird-millionaer/wiki#java-version).

- [Master-Archiv herunterladen](https://github.com/HEBK/wer-wird-millionaer/archive/refs/heads/master.zip)
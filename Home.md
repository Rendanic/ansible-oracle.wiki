# Vorwort

Diese Seite wird den Einsatz von ansible-oracle beschreiben. Auf die Abweichungen und Hintergründe zum Fork wird ebenfalls eingegangen.

## Warum ist die Seite in Deutsch?

Weil ich viel mehr Zeit für eine Übersetzung aufbringen müßte und ich hier erstmal einen Anfang für eine Beschreibung machen möchte. Vielleicht findet sich später jemand, der das dann übersetzen möchte. Für mich ist der zeitliche Aufwand dafür einfach nicht zu tragen, da alle Tätigkeiten in der Freizeit statt finden.

## Warum das Wiki?

Das Wiki wurde notwendig, damit Änderungen einfacher dokumentiert werden können. Der Grund liegt darin, das der master des Repositories immer einem bestimmten Zeitpunkt des Originals entspricht. Im master werden Änderungen somit immer nur aus dem Original übernommen. Das hat zu Folge, das ich in dem Branch keine Dokumentation und/oder Änderungen einfügen kann.

Alternativ wäre ein Ablegen in einem Branch möglich gewesen. Dann muß aber jeder Wissen den Branch kennen und 


# ansible-oracle
## Warum ein Fork?

Der Fork wurde notwendig, damit Änderungen und Erweiterungen getestet werden können
## Branches

# Installation
## Clone und Checkout

    git clone https://github.com/Rendanic/ansible-oracle.git
	cd ansible-oracle
	git checkout tbrvagrant

## Vorbereitung
### Verzeichnisstruktur für Installationsmedien

Das Verzeichnis für die Installationsmedien wird über folgende Variable definiert:

> inventory/tbrvagrant/group_vars/all

    oracle_stage_remote: /sw/oracle/linux64

> Welche Installationsmedien werden benötigt?

Nachfolgend die Struktur wie sie gemäß oracle_stage_remote aussehen muß.

    /sw/oracle/linux64/linuxx64_12201_grid_home.zip
	/sw/oracle/linux64/12.2.0.1/database

> Patches

Die genaue Liste der Patches muß jeweils der Defintion des Playbooks entnommen werden, da sich sie je nach Situation ändern kann.
Grundsätzlich gilt, das die Patches in einer festgelegten Struktur vorgehalten werden müssen.

    <oracle_stage_remote>/<Version>/<Patchnummer>/<unzip p27100009*.zip>

> Beispiel für 27100009: (bundle.xml ist nicht immer vorhanden. Der Dateiname dient hier nur zur Illustration der benötigten Struktur!)

	/sw/oracle/linux64/12.2.0.1/27100009/bundle.xml
	/sw/oracle/linux64/12.2.0.1/p6880880_122010_Linux-x86-64.zip

## Playbook starten

Die Playbooks müssen immer aus dem Basisverzeichnis vom 'git clone' gestartet werden. Die Beispiele weiter unten müssen ohne Anpassung von Pfaden aufgerufen werden!

### Datenbank mit Filesystem

    time ansible-playbook -i inventory/tbrvagrant/hosts tbr_single-instance-db-on-fs.yml  | tee -a install.log


### Datenbank mit Oracle Restart

    time ansible-playbook -i inventory/tbrvagrant/hosts tbr_single-instance-db-on-asm.yml  | tee -a install.log

	
## Anforderunen


# Dockerfile für geoas/gdal

Dieses Dockerfile wird verwendet, um ein Docker-Image zu erstellen, das OpenJPEG, PROJ und GDAL kompiliert. Es kompiliert auch das ECW-Format mit GDAL, das in MapServer verwendet wird.

### Erstellen des Docker-Images

Um das Docker-Image zu erstellen, befolgen Sie diese Schritte:

1.Stellen Sie sicher, dass Docker auf Ihrem System installiert ist.

2.Navigieren Sie zum Verzeichnis, das dieses Dockerfile enthält.

3.Das Verzeichnis sollte "hexagon" (ECW), "gdal-3.4.1.tar.gz" (GDAL) und "bh-set-envvars.sh" enthalten.

4.Führen Sie den folgenden Befehl aus, um das Image zu erstellen:

docker build -t geoas/gdal .

5.Ausführen des Docker-Containers: docker run -it geoas/gdal


***



### ARG-Variablen

* PROJ_INSTALL_PREFIX: Diese ARG-Variable gibt das Installationspräfix für die PROJ-Bibliothek an (Standard: "/usr/local").
* BASE_IMAGE: ubuntu:22.04
## Einrichten der Build-Umgebung für PROJ 

* Herunterladen des PROJ-Quellcodes von GitHub (die Version wird durch PROJ_VERSION definiert).
* Konfigurieren der Build-Umgebung, Festlegen von Optionen wie gemeinsame Bibliotheken und Installationspfaden.
* PROJ mit den angegebenen Optionen kompilieren.
* Installation der PROJ-Bibliothek im Verzeichnis "/build".
* Optional: Hochladen eines Caches an einen Remote-Standort (falls RSYNC_REMOTE definiert ist).
* Erstellen von symbolischen Verknüpfungen für gemeinsame PROJ-Bibliotheken und Entfernen von Debug-Informationen.

## OpenJPEG kompilieren: 
* -DBUILD_SHARED_LIBS=ON: Erstellung gemeinsamer Bibliotheken.
* -DBUILD_STATIC_LIBS=OFF: Keine Erstellung statischer Bibliotheken.
* -DCMAKE_BUILD_TYPE=Release: Kompilieren im Release-Modus.
* -DCMAKE_INSTALL_PREFIX=/usr: Festlegen des Installationspfads auf "/usr".
* Kopieren von OpenJPEG-Bibliotheken: Die gemeinsamen OpenJPEG-Bibliotheken werden in das Verzeichnis "/build_thirdparty/usr/lib" kopiert.


## GDAL mit ECW-Unterstützung erstellen
Dieser Abschnitt des Dockerfiles ist für das Erstellen von GDAL mit ECW-Unterstützung verantwortlich. Er umfasst die folgenden Schritte:


1. **Wechsel zum Root-Benutzer**:  Der Docker-Container wechselt zum Root-Benutzer, um administrative Aufgaben auszuführen.

2. **Festlegen des Arbeitsverzeichnisses**: Das Arbeitsverzeichnis wird auf "/build/gdal-3.4.1" für die nachfolgenden GDAL-Aufgaben festgelegt.

3. **Festlegen der Umgebungsvariable GDAL_USE_ECW**: Die Umgebungsvariable GDAL_USE_ECW wird auf "ON" gesetzt, um anzuzeigen, dass GDAL während des Builds die ECW-Unterstützung aktivieren soll.

4. **Installieren von Abhängigkeiten**: Das Docker-Image wird aktualisiert, und erforderliche Abhängigkeiten werden mithilfe von apt-get installiert. Dazu gehören unter anderem:
   - `build-essential`
   - `cmake`
   - `libproj-dev` and `libpq-dev`
   - Other packages wie `make`, `gcc`, und`libtiff5`.

5. **Kopieren von Hexagon-Dateien**: Das Docker-Image kopiert den Inhalt des Verzeichnisses "/hexagon" in "/usr/local/hexagon".

6. **Kopieren des GDAL-Quellcodes**: Das GDAL-Quellcodearchiv (Version 3.4.1) wird in den Container kopiert.

7. **Entpacken des GDAL-Quellcodes**: Der GDAL-Quellcode wird aus dem Archiv extrahiert.

8. **Verschieben von ECW-bezogenen Dateien**: Dateien im Zusammenhang mit ECW werden in spezifische Verzeichnisse innerhalb von "/usr/local/hexagon" verschoben, um den Anforderungen von GDAL zu entsprechen.

9. **Kopieren von ECW-Bibliotheken und Include-Dateien**: ECW-bezogene Bibliotheken und Include-Dateien werden in die entsprechenden Verzeichnisse unter "/usr/local/lib" und "/usr/local/include" kopiert.

10. **Ausführen von ldconfig**: ldconfig wird ausgeführt, um die Laufzeitverknüpfungen des dynamischen Linkers zu aktualisieren.

11. **Konfigurieren von GDAL zur Verwendung von ECW**:
 GDAL wird mit folgenden Optionen für die Verwendung des ECW-Formats konfiguriert:

--with-ecw=/usr/local/hexagon: Gibt den Pfad zu den ECW-Dateien an.

--with-pg=yes: Aktiviert die PostgreSQL-Unterstützung.


12. **Aufräumen des GDAL-Builds**: Der Befehl make clean wird verwendet, um zuvor erstellte GDAL-Artefakte zu bereinigen.

13.**Kompilieren von GDAL**: GDAL wird mit dem Befehl make kompiliert.

14.**Installieren von GDAL**: Die GDAL-Binärdateien und Bibliotheken werden mit dem Befehl make install installiert.

15.**Erstellen von symbolischen Verknüpfungen**: Symbolische Verknüpfungen für gemeinsame GDAL-Bibliotheken werden in "/usr/lib" erstellt.

16.**Aktualisieren des Systems**: Das Docker-Image wird aktualisiert und auf den neuesten Stand gebracht, um sicherzustellen, dass Systempakete aktuell sind.

17.**Installieren von PROJ- und GDAL-Abhängigkeiten**: Zusätzliche Abhängigkeiten, die für PROJ und GDAL benötigt werden, werden installiert.

## Testen von GDAL mit ECW-Unterstützung

Sie können GDAL mit ECW-Unterstützung testen, indem Sie den folgende  Befehl eingeben . 
'gdalinfo --formats | grep' 
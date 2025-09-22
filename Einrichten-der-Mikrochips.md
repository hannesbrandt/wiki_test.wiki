# Installation der Arduino IDE 2.0

Folgen Sie den Anweisungen für Linux, Windows oder macOS auf der
[Arduino IDE 2 Download-Seite](https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing/).

Verlief die Installation erfolgreich, fahren Sie mit dem Abschnitt
[Erste Schritte mit dem Mikrochip](#erste-schritte-mit-dem-mikrochip) fort.

Für eventuelle Probleme bei der Installation listen wir im Folgenden ein paar
Hinweise auf. Falls Ihr Problem nicht von den Hinweisen abgedeckt ist, wenden
Sie sich in Ihrem nächsten Programmiertutorium an Ihren Tutor oder suchen
Sie selbstständig nach Lösungen.
Geben Sie uns gerne Bescheid (per Mail, über den Tutor oder über
[Github](Zum-Wiki-Beitragen.md)), damit wir die Hinweis-Sektion entsprechend
aktualisieren können.

## Windows
- Während des Installationsprozesses werden sie darum gebeten verschiedene
  Programme zu installieren, die im Bezug zum USB-Port stehen.
  Diese Programme sind notwendig, damit ihr Mikrochip von der IDE erkannt und
  bearbeitet werden kann.

## Linux

- Um die runtergeladene Datei ausführbar zu machen können sie alternativ über
  die Kommandozeile arbeiten.

      chmod +x arduino-ide_2.3.6_Linux_64bit.AppImage

- Ebenso können Sie die Datei über die Kommandozeile ausführen

      ./arduino-ide_2.3.6_Linux_64bit.AppImage

- Die Datei `/etc/udev/rules.d/99-arduino.rules` müssen sie wahrscheinlich erst
  neu anlegen. Des Weiteren benötigen Sie dafür für gewöhnlich Admin-Rechte.
  Rufen Sie zum Beispiel

      sudo vim /etc/udev/rules.d/99-arduino.rules

  auf. Nach eventueller Eingabe des sudo-Passworts bearbeiten Sie dann die
  Datei mittels der folgenden Tastatureingaben

  `i >`
  `SUBSYSTEMS=="usb", ATTRS{idVendor}=="2341", GROUP="plugdev", MODE="0666"`
  `> ESC > :wq > ENTER`

  Statt `vim` können Sie auch einen anderen Text-Editor, zum Beispiel
  `nano` verwenden.

# Erste Schritte mit dem Mikrochip

1. Sobald die Installation der Arudino IDE 2.0 abgeschlossen ist, können Sie sie
   jederzeit wieder öffnen, indem Sie erneut
   `arduino-ide_2.3.6_Linux_64bit.AppImage` ausführen.

2. Verbinden Sie den Mikrochip über einen USB-Port mit Ihrem Gerät.

3. In der Arduino IDE drücken Sie auf den Knopf `Select Board`.
   Dort sollte nun `Arduino Leonardo` zur Auswahl stehen.
   Wählen Sie diese Option aus.

4. Nun können Sie ein erstes Testprogramm erstellen und laufen lassen.
   Die IDE sollte bereits ein Beispielprogramm mit zwei Funktionen setup und
   loop erstellt haben. Kopieren Sie stattdessen das folgende Testprogramm in
   das Feld.

        void setup() {
          Serial.begin(9600); /* Starte den seriellen Input und Output. */
        }

        void loop() {
          Serial.println("Hello World!"); /* Schreibe "Hello World!" auf die Konsole. */
          delay(2000); /* Warte 2 Sekunden (2000ms) bevor das Programm beendet wird.*/
        }

5. Drücken sie nun auf `Upload`.
   Am unteren Ende der IDE sollte sich ein Fenster mit der Überschrift
   `Output` öffnen.
   Des Weiteren sollte ein Popup-Window über den Erfolg des Uploads berichten.
   Ist dies nicht der Fall, recherchieren und beheben Sie eine eventuelle
   Fehlermeldung, die im Output Fenster erscheinen sollte.

6. Drücken Sie nun auf `Serial Monitor`.
   Im unteren Fenster sollte sich nun ein weiteres Fenster mit der Überschrift
   `Serial Monitor` geöffnet haben, auf welchem im Abstand von zwei Sekunden
   eine neue Zeile mit dem Text `Hello World!` erscheint.

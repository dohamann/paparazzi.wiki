Hier findet ihr:
- eine Anleitung zum Flashen
- eine Anleitung zum Bluthouthlink erstellen
- Hinweis


- Im Terminal in das paparazzi Verzeichnis mit "cd paparazzi" wechseln
- Paparazzi mit "./paparazzi" ausführen

Flashen den Quadrokopters:
- Den Quadrokopter über USB mit dem Computer verbinden
    - die Batterie darf nicht angeschlossen sein (Hinweis: Bei dem grünen Quadrocopter könnte eine Batterie 
      von nöten sein, einfach mal zuerst ohne Batterie testen)
In Paparazzi folgendes machen
    - A/C (oben links) auf "Quad_Lia_ovgu_01" einstellen
    - Den Build Button drücken
    - Upload Button drücken
          Wenn [0%====50%====100%] kommt und darunter "#" kommen und alles durchläuft ist der
          Quadrokoter geflasht :)
             Sollte jedoch folgender Fehler aufterten: 
                  "NoDFU-Device found! 
                   in not nihe[1]***upload Error 1  [...]"
             Dann einfach das USB-Kabel ziehen und wieder reinstecken und nochmals den 
             Upload-Button drücken     
 
Bluthothlink herstellen (nachdem der Quadrokopter geflasht wurde):
Im Terminal einen neuen Reiter öffnen
 - im paparazi-Ordner oder eine Ebene drüber gibt es den Ordner "bt-bridge"
 - In den "bt-bridge" Ordner mit "cd bt-bridge" wechseln
 - hier den Befehl "ls" verwenden
 - Je nach Quadrocopter muss nun die "<farbe>.sh" geöffnet werden. Im folgenden wir der weiße 
   Quadrokopter verwendet.
 - "./white.sh" in die Console eintippen
    - In der (ersten) Zeile sollte um Ende hin "N PTY is /dev/pts/<Zahl>" stehen, dabei 
      ist "/dev/pts/<Zahl>" der wichtige Teil und muss kopiert werden

In Paparazzi
- Ausführen drücken (oben rechts)
- Dies sollte noch nicht funktionieren, dies ist aber OK
- Es sollte nun die Zeile "Data Link" erschienen sein (ansonsten auch oben links unter "Tools" zu finden)
  - Hier am Ende "def/rfcomm0" durch "/dev/pts/<Zahl>" (Von 6 Zeilen vorher) ersetzen
- Zur rechten bei allen Zeilen auf "Wiederholen" klicken
  => Der Bluthouthlink sollte erstellt werden


Hinweis:
- sollte der Quadrocopter ausgeschaltet werden, muss "dev/pts/<Zahl> erneut ausgelesen werden, 
  da sich <Zahl> verändert haben könnte, und in der Zeie "Data Link" neu eingefügt werden

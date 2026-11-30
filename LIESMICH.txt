FEUERWEHR GERÄTE-FINDER – Anleitung für GitHub Pages

Hinweis: Bei kostenlosen GitHub-Konten muss das Repository öffentlich sein.
Gegenstände, Fahrzeuge und Fotos können dann von jedem im Internet gesehen werden.

A) EINMALIG EINRICHTEN
1. Auf github.com ein Konto anlegen und oben rechts über "+" > "New repository"
   ein neues Repository erstellen, z. B. "feuerwehr-finder", Sichtbarkeit "Public".
2. Diese ZIP-Datei auf deinem Computer entpacken. Im neuen Repository auf
   "uploading an existing file" klicken und die Dateien index.html und data.json
   hineinziehen (nicht die ZIP selbst). Unten auf "Commit changes" klicken.
3. Im Repository: Settings > Pages > "Deploy from a branch", Branch "main",
   Ordner "/ (root)" > Save. Nach ein bis zwei Minuten steht dort die Adresse,
   meist https://DEIN-NAME.github.io/feuerwehr-finder/
4. Token erstellen (damit die Seite für dich veröffentlichen darf):
   Oben rechts Profilbild > Settings > Developer settings > Personal access tokens
   > Fine-grained tokens > Generate new token.
   - Name frei wählen, Ablaufdatum z. B. 1 Jahr
   - Repository access: "Only select repositories" und dein Repository wählen
   - Permissions > Repository permissions > Contents: "Read and write"
   Token kopieren (er wird nur einmal angezeigt).

B) DATEN EINTRAGEN (nur du als Admin)
1. Adresse mit #admin am Ende öffnen, z. B.
   https://DEIN-NAME.github.io/feuerwehr-finder/#admin
2. Reiter "Einstellungen": Repository (DEIN-NAME/feuerwehr-finder), Branch (main)
   und Token eintragen. Das wird nur in deinem Browser gespeichert.
3. Reiter "Fahrzeuge" und "Gegenstände": alles eintragen.
4. Gelbe Leiste oben (oder Einstellungen): "Veröffentlichen" klicken.
   Nach ein bis zwei Minuten sehen alle den neuen Stand.

Alle anderen öffnen die Adresse ohne #admin und können nur suchen.

HINWEISE
- Bis du veröffentlichst, sind deine Änderungen nur ein Entwurf in deinem Browser.
  Browserdaten dort nicht löschen.
- Der Ordner "images" im Repository gehört der Seite. Nicht mehr benutzte Bilder
  (.jpg) darin werden beim Veröffentlichen automatisch entfernt.
- Läuft der Token ab, einfach einen neuen erstellen und unter Einstellungen eintragen.
- Hell/Dunkel stellt jeder selbst über den Knopf unten rechts ein.

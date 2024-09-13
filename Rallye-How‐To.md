# Intro

Bei der Website handelt es sich um eine github page, also eine statische Website. Sie ist erreichbar unter:

https://fachschaft-n-hsma.github.io/

Das Repo hierfür liegt unter:

https://github.com/fachschaft-n-hsma/fachschaft-n-hsma.github.io

Eigentümer ist der Fachschaftsaccount.
Username und Passwort stehen im keepass-file.
## Funktionsweise

Das Framework der Website ist die Blogsoftware [Jekyll](https://jekyllrb.com/docs/). Jede Unterseite ist ein Markdown file. Die Rallye ist in Posts gesplittet. Es wird geteilt in eine Rallye für MTB und eine in IEB/TIB. Die Stages sind bis auf die Studiengangsleiter-Stages gleich. Wahrscheinlich ist es besser noch eine dritte Version für KIB zu machen, da dort für das WS24/25 bis zu 60 Leute angemeldet sind.

Wenn ein File im Repo geändert und committed wird, baut ein Action-Runner von github die Seite automatisch neu.
Den Fortschritt kann man [hier](https://github.com/fachschaft-n-hsma/fachschaft-n-hsma.github.io/actions) sehen. Ist auch gut um zu debuggen.

Die Bilder für die Posts / Versionen der Rallye liegen auf clousi. Der Account wird zum 31.08.2024 gelöscht. die müste man transferieren.
## Aufbau des Repos

`_posts` : Hier liegen die Versionen der Ralleys.

`_config.yml`: Hier stehen basic-config sachen drin wie z.B der Titel der Website, d as theme usw.

---

`404.html`: einfach das 404

`about.markdown`: Hier steht aktuell nichts drin. Hier könnte man das Impressum reinschreiben

`index.markdown`: Autogeneriert. Muss man nicht verändern.

---
⚠️ `Gemfile`: ⚠️ Hier stehen die infows die Jekyll braucht. Bitte nichts ändern.

⚠️ Gemfile.lock⚠️ Hier stehen die Versionen der Pakages die Jekyll braucht. Auch nichts verändern.

# Rallye bearbeiten

Man kann das Repo klonen und die Website lokal mit Jekyll laufen lassen um sie zu testen, dann comitten und bauen lassen. Dabei kommt es allerdings immer wieder zu fehlern.

Besser ist es die seite im Order `_posts` im github-web-editor zu ändern. Hierfür zuerst als Fachschaft im github einloggen oder als Contributor zum Repo hinzufügen lassen.

Dann im Ordner `_posts` die Rallye abändern.
Zum Editieren in Github die daste `.` (Punkt) drücken. Es öffnet sich vs-code in Browser. Mega cool.

Wichtig: Der Dateiname muss mit einem Datum anfangen. Man muss ein Datum nehmen was *nicht* in der Zukunft liegt, sonst wird die Website nicht angezeigt (erst am Tag des Datums lol). Das gleiche Datum muss dann oben in die Attributes des markdown-files (das was ganz oben zwischen den '---' steht).
Layout ist post und title ist der Title der Seite den ihr wollt.

Anschließend bearbeitet ihr das Markdown file wie ein ganz normales markdown file. Die Rätsel sind alle schon drin und bleiben auch im großteil so. Es empfiehlt sich vorher bei der Planung eine Gesamtversion zu machen wo alle stages drin sind und dann zu markieren welche Stages in welche Version müssen (MTB, IEB-TIB usw.). Dann einen neuen Post anlegen und die Stages jeweils einfach reinkopieren.

# Bauen lassen

Wenn ihr fertig seid mit bearbeiten, dann könnt ihr die Datei(en) speichern, adden und comitten. Da ihr ja direkt aufm repo in der cloud rumpfuscht müsst ihr nicht pushen.

Unter dem Tab *Actions* in Github sseht ihr nun ob das Bauen der Website klappt oder nicht (dauert ca. 30s). Eigentlich baut es fast immer, außer man verletzt die Markdown syntax irgendwie. Kleine html snippets sind aber auch möglich. Danach ist die Seite live.

# Bilder

Die Bilder sind auf Clousi gehostet. Dafür einfach die gewünschten Bilder in Clousi einem Album hinzufügen. Anschließend unter dem Abschnitt *teilen* einen Freigabelink erzeugen. Kopiert euch den Freigabelink und öffnet ihn im Browser. Anschließend mit einem Rechtsklick auf das angezeigte Bild und hier *Bild in neuem Tab öffnen* auswählen. Wenn ihr das Bild dann in einem extra Browserfenster habt, könnt ihr diesen Link kopieren und in das entsprechende Rallye Dokument einfügen.
So bekommt man die Bilder pratksich umsonst gehostet. Falls es hier irgendeine besser Alternative gibt mit der man das Bild als eigene Ressource in der URL bekommt (https://blablabla/img.png)(endung .png), dann kann man natürlich auch die nehmen. Hauptsache sie ist öffentlich erreichbar (kein localhost obviously).

# Troubleshoot

Wenn was schief geht sieht man das meistens beim Bauen. Dann läuft der Action-Runner nicht durch und man kann in den Logs in Github sehen warum. Da die Website unter Versionsverwaltung steht sollte sie aber immer wieder rückspielbar sein auf einen alten Stand.

# Sonstiges

Früher war die Website auch unter rallye.studiere.it erreichbar. Auf Anfrage kann Prof. Bohli dies auch freischalten.
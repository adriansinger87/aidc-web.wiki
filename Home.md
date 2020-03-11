# Willkommen zum Tutorial des AIDC-Web Projekts

Inhalt
* [Einführung](#einführung)
* [Tutorial](#tutorial)
  * [Download](#1-download)
  * [Arbeitsumgebung](#2-arbeitsumgebung)
  * [HTML vorbereiten](#3-html-vorbereiten)

## Einführung

AIDC steht für `Automatic Identification and Data Capture`. Das Projekt sammelt Daten über das Mqtt-Protokoll und stellt die empfangenen Werte in Tabellenform dar. Mittels moderner Web-Technologien werden die Datenstrukturen verarbeitet und 
visualisiert.

Das nachfolgende Tutorial soll in einfachen Schritten die Erstellung der Demo-Software zeigen.

## Tutorial

### 1. Download
Lade dir das Projekt auf deinen Arbeitsrechner. Du kannst
*  den Befehl `git clone` verwenden, wenn du [git](https://git-scm.com/) installiert hast oder
*  du lädst das Repository einfach **[hier](https://github.com/adriansinger87/aidc-web/archive/master.zip)** herunter und entpackst es auf deinem Rechner.  

### 2. Arbeitsumgebung

Du brauchst einen Texteditor, um die Dateien in dem Projekt bearbeiten zu können. Ich empfehle [Visual Studio Code](https://code.visualstudio.com/), denn der Editor ist kostenfrei, schnell, übersichtlich und man ist dank zahlloser Erweiterungen für alle zukünftigen Programmieraufgaben bestens ausgerüstet. - Für AIDC-Web ist das allerdings kein Muss. Die weiteren Bilder stammen jedoch aus VSCode.

Wenn man sich das Projekt anschaut, dann sieht man folgende Struktur.

![tree](https://raw.githubusercontent.com/adriansinger87/aidc-web/release-1-0/assets/img/tree.jpg)

Alle Dateien werden hier in aller Kürze erläutert:
* `index.html` - stellt denn statischen Inhalt der Webseite dar.
* `main.js` - stellt die JavaScript-Funktionen zur Verfügung, welche die Programmlogik auszeichnen. 
* `lib.js` - stellt JavaScript Funktionen bereit, die global in allen anderen JavaScript-Bereichen genutzt werden können.
* `main.css` - beinhaltet die Cascading Style Sheets, also das Design der Webseite
* `favicon.png` - Das Logo der Webseite
* `README.md` - eine Liesmich Datei, die auf GitHub dargestellt wird.
* `LICENSE` - Die Open Source Lizenz des Projekts (MIT)
* `.gitignore` - Eine Datei zur Angabe von Ordnern oder Dateien, die nicht versioniert werden sollen.
  
### 3. HTML vorbereiten

Wem das Gebiet der Web-Entwicklung noch neu ist, dem empfehle ich die Seite [W3Schools](https://www.w3schools.com/). Hier lernt man alles Wichtige über HTML, CSS, JavaScript und weiterführende Web-Technologien.

Wie du siehst, ist die `index.html` nicht leer. Es sind bereits einige Bausteine vorgefertigt. Die grundlegendsten Elemente sind `html`, `head` und `body`.

**Das `head` Element** soll als wichtige Informationen noch einen `title` und verschiedene `link` Elemente besitzen, damit die Webseite einen richtigen Namen hat und ein modernes Design nutzen kann.
```html
  <title>AIDC-Web</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/materialize/1.0.0/css/materialize.min.css">
  <link rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/MaterialDesign-Webfont/4.9.95/css/materialdesignicons.min.css">
  <link rel="stylesheet" href="assets/css/main.css">
```

Die drei Stylesheets legen fest, wie die Elemente der Seite dargestellt werden sollen. Dabei kommen zwei externe Quellen und die lokale `main.css` für eigene Anpassungen zum Einsatz.

---
Hava a nice day! - Adrian

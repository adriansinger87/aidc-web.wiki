# Starten wir mit Hypertext Markup Language

* [Das Head-Element](#das-head-element)
* [Der Body](#der-body)

Wem das Gebiet der Web-Entwicklung noch neu ist, dem empfehle ich die Seite [W3Schools](https://www.w3schools.com/). Hier lernt man alles Wichtige über HTML, CSS, JavaScript und weiterführende Web-Technologien.

Wie du siehst, ist die `index.html` nicht leer. Es sind bereits einige Bausteine vorgefertigt. Die grundlegendsten Elemente sind `html`, `head` und `body`.

## Das Head-Element

Das `head` Element soll als wichtige Informationen noch einen `title` und verschiedene `link` Elemente besitzen, damit die Webseite einen richtigen Namen hat und ein modernes Design nutzen kann.

```html
  <title>AIDC-Web</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/materialize/1.0.0/css/materialize.min.css">
  <link rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/MaterialDesign-Webfont/4.9.95/css/materialdesignicons.min.css">
  <link rel="stylesheet" href="assets/css/main.css">
```

Die drei Stylesheets legen fest, wie die Elemente der Seite dargestellt werden sollen. Dabei kommen zwei externe Quellen und die lokale `main.css` für eigene Anpassungen zum Einsatz.

## Der Body

Alles was im Browser zu sehen ist, wird innerhalb des `body` Elements platziert. Als Inhalt steht bereits eine Navigations- und eine Fußleiste vorgefertigt bereit. Wer die nicht mag, kann die Elemente `nav` und `footer` einfach löschen.

Zwischen den beiden Leisten soll nun ein dynamisch generierter Inhalt oder einfach eine Tabelle dargestellt werden. Eine Tabelle hat folgende Grundstruktur, um Tabellenkopf, Zeilen und Spalten zu erzeugen.
```html
   <table>
     <thead>
       <tr>
         <th>Spalte eins</th>
         <th>Spalte zwei</th>
         <th>Spalte drei</th>
       </tr>
     </thead>
     <tbody>
       <tr>
         <td>Lorem ipsum</td>
         <td>dolor sit</td>
         <td>amet</td>
       </tr>
     </tbody>
   </table>
```

Damit nun die Daten, die per [Mqtt empfangen](wiki/mqtt) werden

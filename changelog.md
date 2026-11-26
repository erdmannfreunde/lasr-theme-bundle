# Changelog

## 5.1.0 (unveröffentlicht)

- Referenzen: Die Detailansicht nutzt jetzt das Twig-Template des Themes. Bisher hat das `.html5`-Template des Portfolio-Bundles gewonnen, weil das Theme-Bundle vor dem Portfolio-Bundle geladen wurde.
- Hinweis: Wer die Detailansicht per CSS angepasst hat, sollte sie prüfen – `.portfolio__client` ist jetzt ein `div` in `.portfolio__meta` statt eines Absatzes.
- Demo-Inhalte: In der Referenz-Detailansicht steht die Überschrift „Wollen Sie mehr über das Projekt erfahren?“ jetzt als eigenes Überschrift-Element über dem Kontakt-Element. Bisher war sie Teil des Kontakt-Elements und stand dadurch innerhalb von dessen Rahmen. Die Klasse `heading--4` hält die bisherige Schriftgröße.
- Hauptnavigation: Bei skalierter Windows-Anzeige (z. B. 125 % oder 150 %) konnte die Fensterbreite knapp unter 832px genau zwischen die Media Queries für die mobile und die Desktop-Navigation fallen. Dann griff keine der beiden und die Navigation war fehlerhaft dargestellt. Der Menü-Breakpoint in der `_config.scss` nutzt jetzt wie die übrigen Breakpoints die Nutshell-Variable `$max-diff` (0,02px) statt eines Abstands von 1px.
- Hinweis: Wer eine eigene `_config.scss` im Custom-Verzeichnis liegen hat, sollte dort `52em - 0.0625em` durch `52em - $max-diff` ersetzen und `$max-diff: 0.00125em;` vor `$additional_breakpoints` definieren.
- Dachzeile: Das Theme-Bundle installiert jetzt `nutshell-framework/core-bundle`. Die Inhaltselemente Überschrift und Text haben damit das Feld „Dachzeile“, ein kurzer Text über der Überschrift. Die Dachzeile wird Teil der Überschrift; Screenreader lesen sie mit Doppelpunkt davor („Unsere Leistungen: Wir gestalten die Zukunft“). Die Farbe lässt sich über `--headline-supline-color` anpassen, auf `article--dark` und `article--highlight` übernimmt sie die Textfarbe.
- Demo-Inhalte: 14 Überschriften auf Startseite, Leistungen (inkl. aller sechs Leistungsseiten), Unternehmen, Karriere, Aktuelles und in der Referenz-Detailansicht haben eine Dachzeile bekommen. Die Dokumentation zeigt auf der Seite „Überschrift“ ein Beispiel.
- Hinweis: Nach dem Update einmal die Datenbank aktualisieren (`contao:migrate` oder Contao Manager), damit die Spalte `supline` angelegt wird. Wer eine eigene `_type.scss` im Custom-Verzeichnis liegen hat, erhält die Styles für die Dachzeile nicht automatisch.
- Sticky-Header: Neues JavaScript-Template `js_header--sticky`. Ist es im Seitenlayout ausgewählt, scrollt der Header zunächst normal mit, blendet sich beim Hochscrollen oben ein und beim Runterscrollen wieder aus. Eingeblendet bekommt er einen Schatten (`--base-box-shadow`), der weich ein- und ausblendet. Bei reduzierter Bewegung (`prefers-reduced-motion`) erscheint er ohne Animation, per Tastatur fokussierte Links blenden ihn ebenfalls ein. Neue Dateien: `js/sticky-header.js`, die Styles stehen in `base/_layout.scss`.
- Mobiles Menü: Nach dem Schließen steht die Seite wieder an der vorherigen Scrollposition. Bisher sprang sie beim Öffnen an den Seitenanfang und blieb dort. Wer eine eigene `navigation.js` im Custom-Verzeichnis liegen hat, erhält die Korrektur nicht automatisch.
- Demo-Inhalte: Die sechs Seitenlayouts nutzen jetzt den Sticky-Header. Für den bisherigen Header gibt es jedes Layout zusätzlich als Variante „…, ohne Sticky-Header“.
- Hinweis: Bestehende Installationen behalten den bisherigen Header, ihre Seitenlayouts bleiben unverändert. Wer den Sticky-Header nutzen möchte, wählt im Seitenlayout unter „JavaScript-Templates“ zusätzlich `js_header--sticky` aus. Voraussetzung sind die aktuellen Theme-Dateien (`sticky-header.js` und `_layout.scss`); wer eine eigene `_layout.scss` im Custom-Verzeichnis liegen hat, erhält die Styles nicht automatisch.
- Referenzen als Slider: Das neue Template `mod_portfoliolist_slider` zeigt eine Referenzliste als Swiper-Slider (Smartphone 1 plus Anschnitt des nächsten, ab 550px 2, ab 940px 3 Einträge nebeneinander). Die Slides laufen bis zum Browserrand, bereits gesehene sind abgeblendet. Auswahl im Modul unter „Individuelles Template“. Script und Styles kommen vom Contao-Slider-Element, beide funktionieren zusammen auf einer Seite. In der Demo nutzt die Startseite den Slider.
- Referenzen: Neues Twig-Template `portfolio_latest` mit Bild, Überschrift und Teaser in dunkler Schrift auf Weiß. Die ganze Karte ist verlinkt, der Link „Weiterlesen“ entfällt. In der Demo nutzt es der Slider auf der Startseite, die Demo-Referenzen haben dafür neue Überschriften, Teaser und Kunden.
- Slider: Die Pfeile von Content-Slider und Referenzen-Slider stehen jetzt in hellen Kreisen rechts unter dem Slider statt seitlich auf dem Bild, bei Hover in der Markenfarbe. Die Punkte des Content-Sliders bleiben auf dem Bild, der Referenzen-Slider kommt ohne Punkte aus.
- Fakten: `text--fact` übernimmt jetzt den Border-Radius des Presets (`--text-fact-border-radius`, Standard `var(--base-border-radius)`).
- Demo-Inhalte: Alle Seitenlayouts binden `js_countup` ein, die Zahlen auf Startseite und Unternehmen zählen jetzt hoch. Bisher war es nur im Layout „Layout begrenzt“ aktiv.
- Hinweis: Der Referenzen-Slider braucht die aktuelle `components/_portfolio.scss`. Die Karten-Styles hängen jetzt an `.portfolio-list .layout_short` statt an `.portfolio-list .portfolio__items .layout_short`. Eine eigene `_portfolio.scss` im Custom-Verzeichnis entsprechend anpassen, sonst sind die Karten im Slider ungestaltet.
- Hinweis: Wer `portfolio_latest` schon nutzt: Das Template des Themes ersetzt das des Portfolio-Bundles, der Link „Weiterlesen“ fällt weg. Die Gestaltung steckt in der aktuellen `components/_portfolio.scss`.
- Hinweis: Die Pfeile unter dem Slider kommen aus `components/_slider.scss`. Mit einer eigenen `_slider.scss` im Custom-Verzeichnis bleiben sie seitlich auf dem Bild.
- Hinweis: Count-up für Fakten: im Seitenlayout unter „JavaScript-Templates“ `js_countup` auswählen. Eigene `_text.scss` oder `_variables.scss` im Custom-Verzeichnis erhalten den Border-Radius der Fakten nicht automatisch.

## 5.0.5 (29.09.2026)

- Lizenzbedingungen liegen dem Paket jetzt bei: `LIZENZ-de.txt` als maßgebliche Fassung und `LICENSE-en.txt` als englische Übersetzung. Bisher enthielt das Paket keinerlei Lizenztext.
- Neue `CREDITS.txt` weist alle Bestandteile Dritter nach – Schriften, Icons, das `count-up.js` und die Demo-Bilder. Die vollständigen Lizenztexte liegen im Ordner `licenses/`, weil sowohl die SIL Open Font License als auch die Apache License 2.0 die Mitlieferung des Textes verlangen.
- Lizenzangabe in der `composer.json` von `LGPL-3.0-or-later` auf `proprietary` geändert. Die bisherige Angabe widersprach den Lizenzbedingungen. Das Theme-Bundle `erdmannfreunde/lasr-theme-bundle` bleibt davon unberührt und weiterhin LGPL.
- `trumps/_documentation.scss` aufgeräumt: `.color-palette` und die ungenutzten `.bg-*`-Klassen entfernt. `.bg-dark` bleibt, die Meta-Navigation der Demo nutzt sie.

## 5.0.4 (23.09.2026)

- Das Logo der Demo kommt jetzt aus dem Theme (`assets/lasr-theme/img/logo.svg`) statt aus `files/demo`. Damit lässt es sich über den Theme Editor ersetzen.
- Theme Toolbox 4.2 wird ausdrücklich verlangt. Bisher stand dort ^4.0, obwohl die Presets und Design-Tokens von LASR 5 den Live-Editor ab 4.2 voraussetzen.
- Demo-Inhalte aktualisiert: Impressum nennt Adobe Stock als Bildquelle, die Link-Elemente und der Copyright-Hinweis verweisen auf flow-contao-themes.de.
- Dokumentation im Demo-Inhalt überarbeitet: veraltete Angaben zu `files/theme` und die Seite „Variablen“ sind entfallen. Diese Themen stehen jetzt in der zentralen Dokumentation unter docs.flow-contao-themes.de.

## 5.0.3 (07.09.2026)

- Hauptnavigation: Dropdowns lassen sich auf Windows-Hybridgeräten (z. B. Surface) jetzt auch per Maus öffnen, wenn der Touchscreen als primäres Eingabegerät gemeldet wird (Danke Micha!)
- Hauptnavigation: Nach einer Touch-Geste wird der erste Mausklick auf einen Menüpunkt mit Untermenü nicht mehr verschluckt
- Hauptnavigation: Ein per Touch geöffnetes Dropdown schließt jetzt auch beim Klick außerhalb der Navigation
- Hinweis: Wer eine eigene `_navs.scss` oder `navigation.js` im Custom-Verzeichnis liegen hat, erhält die Korrekturen nicht automatisch — die Theme Toolbox löst Custom-Dateien vor den Theme-Originalen auf

## 5.0.2 (23.07.2026)

- Border-Radius für das Medien-Video korrigiert
- Pfad zum Checkbox-Icon in Formularen korrigiert

## 5.0.1 (22.07.2026)

- LASR unterstützt nun den neuen Live-Theme-Editor im Frontend und hat 4 Presets dabei
- kleinere Anpassungen, u.a. für Card, Kontakt und Portfolio, um Änderungen beim Border und Border-Radius via Live-Theme-Editor dirtekt sichtbar zu machen
- card--minimal in der Dokumentation ergänzt

## 5.0.0 (06.05.2026)

Die neue Version 5.0 bringt neben einer verbesserten Unterstützung für Contao 5.7 (z.B. Twig-Templates) eine völlig neue Theme Struktur und Arbeitsweise über die Theme Toolbox mit.

### Neue Theme-Struktur

- Assets wie SCSS, Bilder, JS und Fonts liegen nicht mehr unter `files/theme`, sondern unter `layout/lasr-theme`
- Dadurch lassen sich Assets nicht mehr über die Dateiverwaltung bearbeiten, sondern über den Theme-Editor der Theme Toolbox oder einen eigenen Code-Editor
- JS-Dateien (`accessibility.js`, `count-up.js`, `navigation.js`, `portfolio-filter-animation.js`) werden nun unkomprimiert ausgeliefert, damit sie sich über den Theme-Editor anpassen lassen
- Theme-Updates lassen sich jetzt direkt über das Backend der Theme Toolbox hochladen

### Templates

- Modul- und News-Templates wurden auf das neue Twig-Format umgestellt (`mod_article.html.twig`, `news_latest.html.twig`, `news_simple.html.twig`)
- News-Templates geben jetzt automatisch Schema.org-/JSON-LD-Daten aus

### Styling

- Aufräumarbeiten in den SCSS-Dateien (u. a. Entfernen nicht mehr benötigter Vendor-Prefixes)

## Allgemein:

* Allgemeine Entwickler-Dokumentation: https://docs.contao.org/dev/getting-started/extension/
* umfangreiche Linksammlung: https://github.com/netzarbeiter/awesome-contao

## Grundgerüst

* Rumpf-Datei-Strukturen anlegen (sehr hilfreich): https://github.com/markocupic/contao-bundle-creator-bundle
* Contao Hello World Bundle Tutorial (Deutsch, sehr umfangreich): https://gist.github.com/joergmoldenhauer/90fa0c9c6af2c7a36bdbc2d039095142

## Composer

* composer.json verstehen: https://www.marcosimbuerger.ch/tech-blog/composer-verstehen-teil-3-composer-json.html

## Videos

* Video Christian Schiffler - Extension from scratch in Contao 4 - Contao Nordtag 2017: https://www.youtube.com/watch?v=34R7buoM_cc
  * Mindestens diese Dateien sind notwendig:
    * composer.json
    * src/ExtensionBundle.php (Name individuell)
    * src/Ressources/contao/config/config.php
    * src/Ressources/contao/dcs/... 
    * src/Ressources/contao/languages/...
    * src/(Element, Module, Eventistener, Util....)/....php
  * entfallen (im Vergleich zu Contao 3):
    * autoload.php, autoload.ini
  * composer.json:
    * type: cocnta-bundle
    * bitte nur modernes PHP ab PHP7 verwenden
  * src/Ressources/public => Dateien sind über den /web-Ordner online erreichbar (Bilder, JS, CSS etc)
  * src/Ressources/config => Symfony Configuration (u.a. services)
  * src/Ressources/views => Templates für Twig (ersetzt langfristig die Contao-Templates). 
  * src/Ressources/contao/templates => Templates für .html5 Templates
  * src/Ressources/contao => war vorher (bis Contao 3) unter system/modules/xy (config, DCA usw). system/modules/xy ist depricated.
* Video David Greminger - Contao 4 Extension Development - Contao Konferenz 2016: https://www.youtube.com/watch?v=hrFnud6CtLg
  * Beschreibt in 5:00ff die verschiedenen Namen-Vorgaben und Verzeichnisstruktur
* Video Leo Feyer - Erweiterungen für Contao 4 – Contao Konferenz 2018: https://www.youtube.com/watch?v=VzDYjEd7OyQ
  * ab 23:17: Backend-Modul mit eigenen Template als Symphony
  * umfangreiches Tutorial zum Skeleton Bundle: https://gist.github.com/joergmoldenhauer/90fa0c9c6af2c7a36bdbc2d039095142

## Contao Manager

* Veröffentlichung im Contao Manager (Packagist -> Contao Manager): siehe Durchlaufzeitpunkt der Action: https://github.com/contao/package-metadata/actions
* Bild + Beschreibung im Contao Manager anpassen/schöner machen: https://github.com/contao/package-metadata/blob/main/docs/de/README.md

## Backend

* Backendrouten: https://docs.contao.org/dev/guides/back-end-routes/
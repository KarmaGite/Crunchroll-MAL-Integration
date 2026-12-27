# Crunchroll-MAL-Integration

Ein Tampermonkey-Userscript, das auf Crunchyroll-Crunchylists Bewertungen von
[MyAnimeList](https://myanimelist.net/) anzeigt.

## Installation

1. [Tampermonkey](https://www.tampermonkey.net/) im Browser installieren und aktivieren.
2. [Userscript installieren](https://github.com/KarmaGite/Crunchroll-MAL-Integration/raw/HEAD/crunchylist-mal.user.js) und die Installation in Tampermonkey bestätigen.
   Alternativ die Datei `crunchylist-mal.user.js` öffnen und ihren Inhalt in ein neues
   Tampermonkey-Skript kopieren.
3. Eine Crunchylist auf Crunchyroll öffnen oder neu laden.

## Funktionen und Hinweise

- Zeigt den MAL-Score und, sofern verfügbar, die Verteilung der Reviews direkt bei jedem Listeneintrag.
- Zeigt Scores verknüpfter Staffeln und Teile, soweit MAL diese als Prequel oder Sequel führt.
- Sucht anhand des Crunchyroll-Titels auf MAL. Falls kein exakter Titel gefunden wird,
  wird der erste Treffer als möglicher Treffer angezeigt und sollte überprüft werden.
- Lädt Einträge erst in der Nähe des sichtbaren Bereichs, begrenzt Anfragen und
  speichert Ergebnisse für 24 Stunden im Tampermonkey-Speicher. Bis zu 30 verknüpfte
  MAL-Einträge werden je Titel geladen; Filme werden dabei nicht in der Liste angezeigt.
- Das Skript benötigt Zugriff auf Crunchyroll und sendet die gesuchten Titel an
  `myanimelist.net`. Änderungen an den Webseiten können die Funktion beeinträchtigen.

## Lizenz

[CC0 1.0 Universal](LICENSE)

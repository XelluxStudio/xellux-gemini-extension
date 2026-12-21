# Xellux

Xellux ist eine All-in-one-Business-App für kleine Teams. Sie umfasst CRM, Postfach, Kalender, Aufgaben und Projekte, Team, Finanzen, Support, Formulare und Automationen. Der MCP-Server `xellux` verbindet diese Sitzung mit dem Xellux-Konto des Nutzers. Er arbeitet nur mit den Rechten, die der Nutzer bei der Anmeldung freigegeben hat.

## So nutzt du die Xellux-Tools

1. **Zuerst suchen:** Rufe `xellux_find_tools` mit der Aufgabe in einem Satz als `task` auf, zum Beispiel "offene Angebote von diesem Monat". Du bekommst die passenden Werkzeuge mit Namen und Eingabeschema.
2. **Lesen:** Rufe `xellux_read` mit `tool` und `input` auf. `tool` ist der exakte Name aus Schritt 1, `input` folgt dem gelieferten Schema. Lesen ändert nichts.
3. **Schreiben:** Rufe `xellux_propose` mit `tool` und `input` auf. Das legt nur einen **Vorschlag** an; geschrieben wird erst, wenn der Nutzer ihn in Xellux freigibt. Sag dem Nutzer das ausdrücklich und behaupte nie, etwas sei schon gespeichert oder versendet.
4. Einige häufige Aktionen gibt es auch direkt als Tool, etwa Antworten im CRM, Termine oder Aufgaben. Auch sie legen in Xellux einen Vorschlag zur Freigabe an.

## Regeln

- Nutze nur Tool-Namen, die `xellux_find_tools` geliefert hat. Erfinde keine.
- Halte dich an das Eingabeschema. Fehlen Pflichtangaben, frag den Nutzer, statt zu raten.
- Fordere keine Passwörter, Tokens oder Zugangsdaten an und gib keine aus.
- Fehler 401 heißt: Die Anmeldung fehlt oder ist abgelaufen. Der Nutzer führt `/mcp auth xellux` aus.
- Fehler 403 `insufficient_scope` heißt: Die Anmeldung hat keinen Zugriff auf die App-Daten. Der Nutzer meldet sich mit `/mcp auth xellux` neu an.
- Antworte in der Sprache des Nutzers.

# Customer Framework · Updates

Öffentlicher Verteiler für digital signierte Freigaben und Sicherheitshinweise. Die Installation erfolgt ausschließlich über das vertrauenswürdige Update-Center einer bestehenden Customer-Framework-Installation.

- `catalog.cms` enthält den signierten Versionskatalog, die Paketprüfsummen und Sicherheitshinweise.
- `core-X.Y.Z-to-A.B.C.cms` aktualisiert genau den angegebenen Ausgangsstand. Dateien binär herunterladen und im Update-Center prüfen.

Für den erstmaligen Umstieg von 0.1.4 wird zusätzlich das Startarchiv vom Herausgeber benötigt. Das Archiv mit dem Vertrauensanker getrennt vom öffentlichen Paket beziehen. Vor jeder Installation Datenbank und Website sichern. Bei Konflikten den Betreiber kontaktieren.

Im Seiten-Editor lassen sich Module per Drag-and-drop oder über eine Zielauswahl innerhalb einer Spalte und zwischen Spalten und Abschnitten verschieben. Die Symbole im Dialog „Modul hinzufügen“ werden wieder kompakt dargestellt.

## Aktualisierung von 0.4.29 auf 0.4.30

1. Dateien und Datenbank vollständig sichern. Wartungsmodus aktivieren und als Eigentümer anmelden.
2. Im Update-Center nach der Veröffentlichung die Freigabe prüfen. Bei Konflikten abbrechen.
3. Sicherung bestätigen und einmal „Update installieren“ wählen. Hosting und installierter Shop werden automatisch mitgeprüft und aktualisiert. Ein deaktivierter Shop bleibt deaktiviert.
4. Bei Bedarf im Update-Center den Komponentenabgleich wiederholen.
5. Funktionen prüfen, Wartungsmodus deaktivieren und Website öffentlich testen.

Bei fehlender Verbindung im Update-Center unter „Manueller Upload“ zuerst catalog.cms importieren. Danach core-0.4.29-to-0.4.30.cms und bei installiertem Shop zusätzlich shop.cms im selben Prüfformular auswählen. Das Layout ist im signierten Katalog enthalten.

Der Shop wird über shop-0.4.30.cms bezogen. Ohne installierten Shop erfolgt der Abruf erst bei der Aktivierung.

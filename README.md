# Customer Framework · Updates

Öffentlicher Verteiler für digital signierte Freigaben und Sicherheitshinweise. Die Installation erfolgt ausschließlich über das vertrauenswürdige Update-Center einer bestehenden Customer-Framework-Installation.

- `catalog.cms` enthält den signierten Versionskatalog, die Paketprüfsummen und Sicherheitshinweise.
- `core-X.Y.Z-to-A.B.C.cms` aktualisiert genau den angegebenen Ausgangsstand. Dateien binär herunterladen und im Update-Center prüfen.

Für den erstmaligen Umstieg von 0.1.4 wird zusätzlich das Startarchiv vom Herausgeber benötigt. Das Archiv mit dem Vertrauensanker getrennt vom öffentlichen Paket beziehen. Vor jeder Installation Datenbank und Website sichern. Bei Konflikten den Betreiber kontaktieren.

## Aktualisierung von 0.4.2 auf 0.4.3

Vorab die vollständige Installation einschließlich versteckter Dateien und Datenbank sichern. Als Eigentümer den Wartungsmodus aktivieren und im Update-Center das Update prüfen und installieren. Die Seite bis zur Bestätigung des Komponentenabgleichs geöffnet lassen. Bei einer Unterbrechung den Abgleich wiederholen. Erst nach erfolgreicher Prüfung den Wartungsmodus beenden.

Der signierte Katalog enthält das Hosting-Layout und bindet das passende Shop-Paket per Prüfsumme. Der automatische Abruf verwendet shop-0.4.3.cms. Der installierte Shop wird auch im deaktivierten Zustand aktualisiert. Ohne Shop erfolgt der Abruf bei der ersten Aktivierung.

Für ein manuelles Update zuerst catalog.cms und core-0.4.2-to-0.4.3.cms prüfen. Bei fehlender Verbindung anschließend unter „Hosting und Shop aktualisieren“ layout.cms und bei installiertem Shop oder vorhandenem Offline-Paket shop.cms verwenden. Keine Setup-Datei ins Webverzeichnis kopieren.

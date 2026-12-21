# Customer Framework · Updates

Öffentlicher Verteiler für digital signierte Freigaben und Sicherheitshinweise. Die Installation erfolgt ausschließlich über das vertrauenswürdige Update-Center einer bestehenden Customer-Framework-Installation.

- `catalog.cms` enthält den signierten Versionskatalog, die Paketprüfsummen und Sicherheitshinweise.
- `core-X.Y.Z-to-A.B.C.cms` aktualisiert genau den angegebenen Ausgangsstand. Dateien binär herunterladen und im Update-Center prüfen.

Für den erstmaligen Umstieg von 0.1.4 wird zusätzlich das Startarchiv vom Herausgeber benötigt. Das Archiv mit dem Vertrauensanker getrennt vom öffentlichen Paket beziehen. Vor jeder Installation Datenbank und Website sichern. Bei Konflikten den Betreiber kontaktieren.

## Aktualisierung von 0.4.1 auf 0.4.2

Vorab die vollständige Installation einschließlich versteckter Dateien und Datenbank sichern. Im Wartungsmodus zunächst den Core über das Update-Center aktualisieren. Bei manuellem Import zuerst catalog.cms und dann core-0.4.1-to-0.4.2.cms auswählen.

Anschließend als Eigentümer in der Seitenleiste „Hosting und Shop aktualisieren“ öffnen. layout.cms auswählen und bei installiertem Shop oder vorhandenem Offline-Shop-Paket auch shop.cms hinzufügen. Beide Dateien müssen aus demselben Release stammen. Die Änderungsliste prüfen und erst nach Bestätigung der Sicherung installieren. Bei Konflikten den Wartungsmodus beibehalten und die betroffenen Dateien prüfen.

Für das Update keine Setup-Datei ins Webverzeichnis kopieren.

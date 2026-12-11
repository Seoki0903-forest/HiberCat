# HiberCat · Datenschutzerklärung

Zuletzt aktualisiert am 11. Dezember 2026

Diese Erklärung gilt für die Android-App HiberCat (`app.hibercat`) von Seoki Apps.

## Verarbeitung auf dem Gerät

- **Apps und Speicher** — HiberCat prüft Namen, Symbole, Paketnamen und Ausführungsstatus installierter Apps sowie Speicherkennungen, Dateipfade und Dateigrößen. Diese Informationen dienen der Anzeige der Apps und ihrer Speicherbelegung sowie dem von dir angeforderten App-Start und Speicherwechsel.
- **Verschobene Dateien** — Wenn du eine Verschiebung anforderst, liest und kopiert HiberCat die Dateien. Ihre Hashwerte und der Vorgangsstatus werden auf dem Gerät gespeichert, um Kopien zu prüfen und unterbrochene Vorgänge fortzusetzen. Der Android-Paketmanager verschiebt die App selbst und ihre privaten Daten.
- **Kabelloses Debugging und Shizuku** — Beim kabellosen Debugging verbindet sich HiberCat mit einem Android-Dienst auf dem Gerät. Der Kopplungscode dient dem Verbindungsaufbau, der Authentifizierungsschlüssel wird im Android Keystore gespeichert. Bei Auswahl von Shizuku nutzt HiberCat den von dir autorisierten lokalen Shizuku-Dienst.

## Übermittlung und Weitergabe außerhalb des Geräts

Für HiberCat ist kein eigenes Benutzerkonto erforderlich. Die Dateiverwaltung sendet weder die Liste installierter Apps noch Start- oder Verschiebungsprotokolle, die Spiele identifizieren, Dateiinhalte, Pfade, Hashwerte oder Kopplungscodes nach außen. Links zu öffentlichen Dokumenten öffnen GitHub im Standardbrowser. Anfragen empfangen wir über den von dir gewählten Kontaktweg.

**Werbung und Datenschutzeinstellungen** — Versionen mit aktivierter Werbung verwenden Google AdMob. Zur Anzeigenauslieferung, Analyse und Betrugsprävention kann das Google Mobile Ads SDK die IP-Adresse und den daraus abgeleiteten ungefähren Standort, Interaktionen mit Anzeigen und Apps, Diagnosedaten sowie Geräte- oder Kontokennungen wie die Werbe-ID verarbeiten. Die Übertragung erfolgt verschlüsselt. In Regionen, die eine Auswahl zum Datenschutz bei Werbung verlangen, triffst du diese auf der von Google angezeigten Seite. Soweit zutreffend kannst du sie unter **Entwickler unterstützen · Werbung entfernen / Premium → Datenschutz für Werbung** ändern. [Google Datenschutz und Nutzungsbedingungen](https://policies.google.com/technologies/partner-sites)

**Kauf zur Werbeentfernung** — Google Play verarbeitet die einmalige Zahlung. HiberCat prüft die von Play übermittelten Produktdaten und den Kaufstatus und speichert auf dem Gerät, ob die Werbung entfernt wurde. In HiberCat musst du weder Kartennummer noch Zahlungspasswort eingeben. Mit dem Kaufverlauf desselben Google Play-Kontos kannst du die Werbeentfernung wiederherstellen.

**Fehlerberichte der Betaversion** — Wenn du einen Bericht sendest oder dem automatischen Versand ausdrücklich zustimmst, übermittelt HiberCat zur Fehlerbehebung App-Version, Android-API-Stufe, allgemeines Gerätemodell, letzte Arbeitsschritte, Fehlercodes und deren Position im App-Code per HTTPS an seokiapps.com. Unter **Fehler melden** kannst du deine Einwilligung widerrufen. Ausstehende automatische Sendungen werden ebenfalls abgebrochen. Nur die Website-Administration kann die Originalberichte lesen. Der Hostinganbieter verarbeitet Netzwerkverbindungen für Sicherheits- und Betriebszwecke.

## Speicherung und Löschung

App-Einstellungen, Startorte und Verschiebungsverlauf werden auf dem Gerät gespeichert. Nach Abschluss einer Verschiebung werden die temporären Kopien und Hashwerte des Vorgangs entfernt. Temporäre Dateien unterbrochener Vorgänge können zur Fortsetzung erhalten bleiben. Unter **Speicher verwalten → Temporäre Kopien verwalten** siehst du, welche Dateien sich bereinigen lassen.

Wenn du in den Android-Einstellungen die App-Daten von HiberCat löschst, werden App-Einstellungen und Verschiebungsverlauf gelöscht. Schließe vorher unterbrochene Verschiebungen ab oder bereinige temporäre Kopien. Bereits verschobene Spieldateien und Arbeitsordner werden getrennt von den App-Einstellungen gespeichert. Die Kopplung kannst du in den Android-Einstellungen für kabelloses Debugging entfernen und die Shizuku-Berechtigung in den Shizuku-Einstellungen widerrufen.

Bei Zustimmung zu automatischen Berichten im offenen Test speichert HiberCat den beim ADB-Verbindungsabbruch festgestellten Zustand und die Diagnoseeinträge unmittelbar vor dem Fehler vor dem Versand auf dem Gerät. Wird die App bei der SD-Karteneinrichtung oder beim Verschieben beendet, werden beim nächsten Start der letzte Schritt und dessen Fortschritt erfasst. Bei einem erneuten Versuch verknüpft eine für jeden Vorgang zufällig erzeugte Nummer den Abbruch mit dem Ergebnis.

Die Gerätediagnose ist auf die letzten 7 Tage und höchstens 96 Einträge pro Bericht begrenzt. Beim Löschen der App-Daten wird sie ebenfalls gelöscht. Die Website zeigt die Originalberichte der letzten 30 Tage. Abgelaufene Originale werden beim Eingang eines neuen Berichts oder beim Öffnen der Liste durch die Administration gelöscht. Eingangs-ID, App, Zeitpunkt und Berichtshash werden getrennt von den Originalen aufbewahrt, um doppelte Eingänge zu verhindern und Meldungen zu zählen. Die Löschung eingegangener Berichte kannst du beim unten genannten Support beantragen.

## Fragen zum Datenschutz

Nutze das Kontaktformular des Supports von Seoki Apps oder den bei Google Play genannten Supportkontakt von HiberCat.

- [Support von Seoki Apps](https://seokiapps.com/ko/support/)

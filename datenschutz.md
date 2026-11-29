# Datenschutzerklärung

Stand: 29. November 2026

## 1. Verantwortlicher

Joost Hinrichs
<STRASSE HAUSNUMMER>
<PLZ ORT>, Deutschland
E-Mail: <KONTAKT-E-MAIL>

## 2. Worum es geht

„Heimserver Backup“ ist ein privates, nicht öffentlich angebotenes Werkzeug. Es lädt verschlüsselte Sicherungen eines Heimservers in das Google Drive des Verantwortlichen hoch. Einziger Nutzer ist der Verantwortliche selbst.

## 3. Zugriff auf Google-Nutzerdaten

Die App meldet sich über Google OAuth an und fordert nur diese Berechtigung an:

| Berechtigung | Zweck |
|---|---|
| `https://www.googleapis.com/auth/drive.file` | Anlegen, Lesen, Aktualisieren und Löschen der eigenen Sicherungsdateien in einem eigenen Ordner |

Mit dieser Berechtigung sieht die App **nur Dateien, die sie selbst erstellt hat**. Andere Dateien, Ordner, E-Mails, Kontakte oder Profildaten werden weder gelesen noch verarbeitet.

## 4. Welche Daten verarbeitet werden

- **Sicherungsdaten:** Konfigurationsdateien und Datenbankauszüge des Heimservers. Sie werden vor dem Hochladen mit restic verschlüsselt. Google kann den Inhalt nicht lesen.
- **Anmeldetoken:** Das von Google ausgestellte Zugriffs- und Aktualisierungstoken wird ausschließlich lokal auf dem Heimserver gespeichert (rclone-Konfiguration, nur für den Administrator lesbar).

Es werden keine Analyse-, Tracking- oder Werbedaten erhoben.

## 5. Weitergabe von Daten

Daten werden an niemanden weitergegeben, verkauft oder für Werbung genutzt. Die einzige Übertragung erfolgt an Google Drive als Speicherort, auf Veranlassung des Verantwortlichen selbst.

Die Nutzung von Daten, die über Google-APIs empfangen werden, entspricht der [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), einschließlich der Anforderungen zur eingeschränkten Nutzung (Limited Use).

## 6. Speicherdauer

Sicherungen werden automatisch rotiert: Aufbewahrt werden ein Tagesstand und zwei Monatsstände. Ältere Stände werden gelöscht. Das Anmeldetoken bleibt gespeichert, bis die Verbindung getrennt wird.

## 7. Zugriff widerrufen und Daten löschen

Der Zugriff kann jederzeit unter [myaccount.google.com/permissions](https://myaccount.google.com/permissions) widerrufen werden. Danach kann die App nicht mehr auf Google Drive zugreifen. Die Sicherungsdateien lassen sich direkt in Google Drive löschen; das lokale Token wird mit `rclone config delete gdrive` entfernt.

## 8. Diese Webseite

Diese Seite wird über GitHub Pages bereitgestellt. Beim Aufruf verarbeitet GitHub technisch notwendige Daten wie die IP-Adresse. Details: [GitHub-Datenschutzerklärung](https://docs.github.com/de/site-policy/privacy-policies/github-general-privacy-statement).

## 9. Deine Rechte

Nach der DSGVO bestehen Rechte auf Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung, Datenübertragbarkeit und Widerspruch sowie das Recht auf Beschwerde bei einer Datenschutzaufsichtsbehörde. Anfragen bitte an die oben genannte E-Mail-Adresse.

## 10. Änderungen

Diese Datenschutzerklärung wird angepasst, wenn sich die App oder die Rechtslage ändert. Es gilt die hier veröffentlichte Fassung.

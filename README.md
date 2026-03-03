# Zeit-Erfassung – Setup Anleitung
## time.mediaav.eu

---

## Dateien
- `index.html` – Hauptseite für Mitarbeiter (mobil-first)
- `admin.html` – Admin-Übersicht (passwortgeschützt)

---

## Installation (Shared Hosting)
1. Beide HTML-Dateien per FTP auf dein Hosting hochladen (z.B. `/public_html/time/`)
2. Die Subdomain `time.mediaav.eu` auf diesen Ordner zeigen lassen
3. Fertig – kein PHP, keine Datenbank, kein Backend nötig!

---

## Admin-Passwort ändern
In `admin.html` (Zeile ca. 200) findest du:
```javascript
const ADMIN_PW = 'admin123'; // ← Change this password!
```
Ersetze `admin123` durch dein gewünschtes Passwort.

---

## Datenspeicherung
- Alle Daten werden im **localStorage des Browsers** gespeichert
- Die Einträge bleiben dauerhaft auf dem Gerät gespeichert
- Beim Klick auf „Formular Senden" wird eine **Excel-Datei (.xlsx)** heruntergeladen

> **Hinweis:** Da kein Backend vorhanden ist, werden Daten lokal gespeichert.
> Für die Admin-Übersicht empfehlen wir, alle Mitarbeiter den Admin-Link zu schicken,
> damit Einträge zentral eingesehen werden können – oder alle Geräte nutzen denselben Browser/Computer.

---

## Funktionen

### Mitarbeiter-App (index.html)
- ✅ Name eingeben (Pflichtfeld)
- ✅ Datum wird automatisch angezeigt (nicht änderbar)
- ✅ 6 Zeiterfassungs-Buttons mit automatischer Zeitstempelung
- ✅ Echtzeit-Zusammenfassung der erfassten Zeiten
- ✅ Automatische Berechnung der Netto-Arbeitszeit
- ✅ Excel-Export per Klick
- ✅ Heutiger Stand bleibt nach Seitenreload erhalten

### Admin (admin.html)
- 🔒 Passwortschutz
- 📊 Statistik-Übersicht (Gesamteinträge, Mitarbeiter, heute, Monat)
- 🔍 Filter nach Mitarbeiter, Datum, Monat
- 📥 Export aller gefilterten Einträge als Excel
- 📅 Monats-Export pro Mitarbeiter
- 🗑 Einträge löschen

---

## E-Mail-Versand (optional, für Fortgeschrittene)
Da Shared Hosting kein direktes E-Mail-Versand aus JavaScript unterstützt,
gibt es zwei einfache Optionen:

**Option A – Formspree.io (kostenlos, kein Backend nötig):**
1. Account auf formspree.io erstellen
2. In `index.html` die `submitForm()` Funktion um einen fetch-Call ergänzen:
```javascript
fetch('https://formspree.io/f/DEIN_FORM_ID', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify(entry)
});
```

**Option B – EmailJS (kostenlos bis 200 E-Mails/Monat):**
Siehe: https://www.emailjs.com/

---

## Browser-Kompatibilität
- ✅ Chrome/Edge (Android & Desktop)
- ✅ Safari (iOS)
- ✅ Firefox
- Empfohlen: Chrome auf Android für beste Performance

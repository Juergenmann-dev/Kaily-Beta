# KAILY · Epilepsie-Begleiter

**Erkenne. Verstehe. Lebe freier.**

KAILY ist eine App für Familien, die mit Epilepsie leben. Entstanden ist sie aus dem Alltag mit meinem Enkel: Bei einem Anfall zählt jede Sekunde, und niemand will dann in einer App suchen. Deshalb gilt bei KAILY: ein Tipp statt drei, große Knöpfe, klare Farben.

🔗 **Website:** https://kailyapp.de

▶️ **Android:** [KAILY bei Google Play](https://play.google.com/store/apps/details?id=de.kaily.epilepsiemanager), Early Access seit Weihnachten 2026. iOS ist in Arbeit.

> Dieses Repository stellt KAILY vor, die frühere Beta-Seite leitet auf kailyapp.de weiter. Der App-Code ist privat, weil echte Gesundheitsdaten im Spiel sind. Im Gespräch zeige ich gern, wie es drinnen aussieht.

---

## Was KAILY kann

**📖 Anfallstagebuch**
- Anfall per Timer erfassen („Anfall starten“ / „Anfall stoppen“) oder nachträglich eintragen
- Schweregrad, Anfalltyp, Auslöser, Schlaf, Ort und Notizen
- Tagesübersicht mit Zusammenfassung, Filter nach Schweregrad

**💊 Medikamente**
- Einnahmezeiten, Bestätigung im Zeitfenster ±30 Minuten, Status als Ampel (grün, gelb, rot)
- Erinnerung 30 Minuten vor der Einnahme, auch auf der Uhr
- Vorrat mit Hinweis, wenn nur noch 5 Tage übrig sind
- Liste vergessener Einnahmen, Nebenwirkungen erfassen

**🆘 SOS**
- Notfall-Alarm mit Countdown an hinterlegte Kontakte, mit Standort
- Stiller Alarm: dreimal schnell die Leiser-Taste
- Auslösen auch von der Uhr

**⌚ Wear OS**
- Drei Seiten zum Wischen: Anfall-Timer, SOS, Medikamente
- Einträge von der Uhr landen direkt im Tagebuch auf dem Handy

**📊 Statistik**
- Auswertung nach Woche, Monat, Jahr und Schweregrad

**🎨 Themen für jedes Alter**
- Kinder, Teens, Erwachsene und Pflege
- Die Kinderthemen haben gemalte Wimmelbilder mit kleinem Suchspiel, damit Kinder die App gern selbst benutzen

<p align="center"><img src="wimmelbild-bauernhof.png" width="260" alt="Kinderthema Bauernhof als Wimmelbild"></p>

---

## Technik

| | |
|---|---|
| **Android** | Kotlin, Android SDK, Wear OS (eigenes Modul), Data Layer API für Handy ↔ Uhr |
| **Backend** | Firebase (Auth, Realtime Database, Cloud Messaging) |
| **Sicherheit** | Entsperren per Biometrie |
| **Sprachen** | 30 Sprachen |
| **iOS-Fassung** | Swift, SwiftUI, watchOS, HealthKit (separates Projekt) |

## Was ich dabei gelernt habe

Zuverlässigkeit schlägt Funktionsumfang. Eine Funktion, die im Ernstfall hakt, ist schlimmer als keine.

---

Jürgen Mann · [Lebenslauf zum Durchklicken](https://juergenmann-dev.github.io/) · juergen@mann-erz.de

*KAILY ersetzt keine ärztliche Beratung.*

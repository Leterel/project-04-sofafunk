# SofaFunk

Erster eigener Test: [Kurzanleitung](ERSTTEST.md).

Windows 0.1.4 ergänzt eine lokale Absturzdiagnose (`--diagnose-app`).
Build und geprüfte Grenzen: [VERIFICATION-0.1.4.md](VERIFICATION-0.1.4.md).
Die geprüften Windows-/Linux-Pakete sind als GitHub-Vorabversion 0.1.4 verfügbar.

Ein privater Gesprächsraum für zwei Freunde: Textchat, Mikrofon, Kamera und
Bildschirmfreigabe. Windows 11 und Linux x64, mit eigener Server-Konfiguration.

## Installieren und starten

[Windows- und Linux-Downloads](https://github.com/Leterel/project-04-sofafunk/releases/tag/v0.1.4)
(öffentliches Repository).

**Windows:** `SofaFunk.Setup.0.1.4.exe` ausführen, Installationsordner wählen
und SofaFunk über das Startmenü öffnen. Der Prototyp hat kein
Codesigning-Zertifikat.

**Linux:** `SofaFunk-0.1.4.AppImage` ausführbar machen und starten:

```bash
chmod +x SofaFunk-0.1.4.AppImage
./SofaFunk-0.1.4.AppImage
```

Alternativ `sofa-funk-0.1.4.tar.gz` in einen eigenen Ordner entpacken und darin
`./sofa-funk` starten. Beide Linux-Pakete wurden unter Ubuntu 24.04 in WSL
gebaut. Das Fenster der gebauten Linux-Binary wurde dort geöffnet und geprüft.
Ein vollständiger Test auf CachyOS/Wayland steht aus.

**Für euch beide:** dieselbe Serveradresse (`wss://…`), denselben Raumnamen und
denselben Raumschlüssel eintragen, dann „Rein da“. Mikrofon, Kamera und Teilen
starten jeweils erst per Klick. Freigabe beenden oder Raum verlassen stoppt
die aktiven Aufnahmen.

## Server

Es ist kein öffentlicher SofaFunk-Dienst eingerichtet. Ihr benötigt einen
Signalisierungsserver und für zuverlässige Verbindungen zwischen Heimnetzen
einen TURN-Relay. Der vorbereitete Docker-Stack kombiniert Node.js, Caddy/TLS
und coturn. Einrichtung, DNS, Ports und Betrieb: [SERVER.md](SERVER.md).
Einen vorhandenen Server von beiden Rechnern aus pruefen:
[SERVER-CHECK.md](SERVER-CHECK.md). Der Check startet keinen oeffentlichen Dienst.

Der Signalisierungsserver vermittelt den Verbindungsaufbau; Chat und Medien
laufen über WebRTC, direkt oder über TURN. Der Server speichert keine
Nachrichten. Nachrichten bleiben im App-Fenster bis zum Schließen der App.
Der Serverbetreiber und der gemeinsame Raumschlüssel sind eure
Vertrauensgrenze; es gibt keine zusätzliche Identitätsprüfung.

## Lokal entwickeln

Node.js 24 LTS empfohlen; mindestens 22.12 für die Build-Werkzeuge.

```powershell
npm ci
$env:ROOM_SECRET = 'eigene-lange-test-passphrase'
npm run server
```

In einem zweiten Terminal `npm start`. Auf demselben Rechner funktioniert
`ws://127.0.0.1:8787`. Für einen anderen Rechner akzeptiert die App ausschließlich
`wss://` mit gültigem Zertifikat, auch im LAN. Ein Signalisierungsserver allein
garantiert keine Verbindung zwischen zwei Heimnetzen.

## Prüfen und bauen

```powershell
npm test
npm run test:desktop
npm run test:desktop-rtc
npm run test:desktop-media
$env:TEST_CHROME = 'C:\Program Files\Google\Chrome\Application\chrome.exe'
npm run test:e2e
npm run test:picker
npm run test:connection
npm run dist:win -- --publish never
```

Auf Linux: `npm ci`, `npm test`, `npm run dist:linux -- --publish never`.
Ergebnisse landen in `dist/`. Die Linux- und Windows-Abhängigkeiten müssen
jeweils auf ihrem Zielsystem installiert werden; `node_modules` nicht teilen.
`npm run pack:win-portable -- --publish never` erzeugt optional ein Windows-ZIP.

Tests prüfen Server/Authentifizierung, TURN-Credentials, isolierte Räume,
sauberes Schließen sowie Abbruch und veraltete Antworten bei Bildschirmwahl.
Der Integrationstest verbindet zwei echte WebRTC-Peers mit synthetischem Audio,
Kamera- und Bildschirmmaterial. Er prüft Chat, RTP-Übertragung, Stop und Rejoin.
Der Fenstertest prüft das echte Electron-Fenster und die isolierte
Preload-Brücke. Details und offene Gerätetests: [PROGRESS.md](PROGRESS.md).

`test:desktop-media` prüft zwei echte Desktop-Prozesse mit erzeugtem Audio und
Canvas-Bildern: RTP-Empfang, Kamera, parallele Bildschirmübertragung, Stop und
Neuverbinden. Keine physischen Aufnahmegeräte oder Desktopinhalte werden
verwendet. Mit `TEST_DESKTOP_EXE` lässt sich der Test gegen eine gebaute App
ausführen; jeder Test erhält eigene Profile. Der frische Windows-Installer
wurde installiert, geprüft und wieder deinstalliert. Aktueller Nachweis mit
exaktem Paket-Hash: [Prüfung vom 07.10.2026](VERIFICATION-20261007.md).

Zusätzlich wurde am 23.09. eine Verbindung über einen echten lokalen coturn-Relay
erzwungen und für beide Peers nachgewiesen. Das prüft Relay und temporäre
Zugangsdaten; öffentliches Hosting und Verbindungen zwischen Heimnetzen bleiben
separate Praxistests.

Relay-Test auf Linux mit vorhandenem coturn und Chromium:
`bash test/turn-relay.sh`. Er bindet nur Loopback, verwendet einen zufälligen
Testschlüssel und beendet coturn anschließend. Optional `TURN_BIN` und
`TEST_CHROME` auf vorhandene Binaries setzen. Die Belege landen in
`test-results/turn/`; direkte Verbindungen können diesen Test nicht bestehen.
`bash test/turn-relay.sh --external` prueft zusaetzlich den Server-Checker und
den externen Clientmodus gegen einen getrennten lokalen Server. Auch dieser
Test belegt keine oeffentliche TLS-Verbindung oder zwei Heimnetze.

## Neu in 0.1.3

Wenn der Browser die Tonwiedergabe blockiert, bleibt ein eigener Hinweis mit
**Ton freigeben** sichtbar. Ein Klick oder Enter auf dem Knopf versucht die
Wiedergabe erneut. Verlassen entfernt den Hinweis; verspätete Antworten einer
alten Verbindung können ihn nicht wieder einblenden.

Die Servervorbereitung kann mit `node deploy/configure.mjs` sichere, getrennte
Schlüssel erzeugen und die Eingaben prüfen. Vorhandene Konfigurationen bleiben
unangetastet. Anleitung: [SERVER.md](SERVER.md).

Der Audio-Regressionstest verwendet einen absichtlich erzeugten Browserfehler
und synthetischen Ton: `node test/audio-recovery.mjs`. Die normalen WebRTC-Tests
warten ausdrücklich auf tatsächlich empfangene RTP-Daten und dekodierte
Videobilder. Desktop-Smoke-Tests verwenden jeweils ein eigenes Testprofil.

Windows-Installation und Deinstallation sowie zwei gebaute App-Instanzen auf
Windows und Ubuntu/WSL wurden geprüft. Ergebnisse und genaue Grenzen:
[Prüfbericht 0.1.3](VERIFICATION-0.1.3.md).

## Vorherige Verbesserungen in 0.1.2

- Die Verbindungsanzeige prüft den tatsächlich gewählten WebRTC-Weg: direkt
  oder über einen TURN-Vermittlungsserver. Wenn verfügbar, zeigt sie die
  gemessene Hin-und-zurück-Laufzeit in Millisekunden. IP-Adressen und
  Zugangsdaten werden dafür nicht angezeigt oder protokolliert.
- „Neu verbinden“ baut Raum-/Medienverbindungen neu auf. Aktive Aufnahmen
  enden sofort; Mikrofon, Kamera und Bildschirm bleiben anschließend aus,
  bis ihr sie ausdrücklich wieder startet.
- Mit Server 0.1.2 kann dabei die eigene hängen gebliebene Sitzung ersetzt
  werden, ohne den Platz des Kollegen zu belegen. Dafür verwendet die App ein
  zufälliges Sitzungstoken nur im Arbeitsspeicher; der Raumschlüssel bleibt
  erforderlich. Beim ausdrücklichen Verlassen wird das Token vergessen.
- Serveraufbau und Anmeldung haben jeweils ein Zeitlimit von zwölf Sekunden.
  Danach ist ein neuer Versuch möglich. Falscher Schlüssel und voller Raum
  bekommen verständliche Meldungen.
- „Wenn die Verbindung hakt“ erklärt den aktuellen Weg und ob euer Server
  einen TURN-Vermittler anbietet. Ein angebotener TURN-Server allein ist noch
  kein Beweis, dass er aus eurem Netz erreichbar ist.

Für die verbesserte Wiederverbindung auch den selbst gehosteten Server auf
0.1.2 aktualisieren. Alte Server bieten diesen Sitzungsaustausch noch nicht an.

## Vorherige Verbesserungen in 0.1.1

- Bei mehreren Bildschirmquellen unter Wayland ist eine ausdrueckliche
  Auswahl noetig; die erste Quelle wird nicht automatisch freigegeben.
- Abgebrochene oder abgelaufene Freigaben schliessen den Auswahldialog,
  damit erneutes Teilen und Verlassen funktionieren.
- `./SofaFunk-0.1.1.AppImage --diagnose-linux` prueft Linux-Voraussetzungen
  ohne Aufnahme oder Systemaenderungen. Einzelheiten und ein kurzer
  Funktionstest: [LINUX-SCREENSHARING.md](LINUX-SCREENSHARING.md).
- Neue Serverpruefung fuer Health, Anmeldung, Signalisierung und
  TURN-Konfiguration; optionaler Medientest mit erzwungenem Relay.

## Grenzen

Keine Konten, Nachrichtenhistorie auf dem Server, Dateiuploads oder
Systemaudio-Freigabe. Bildschirmfreigabe überträgt Bild; Mikrofon läuft separat.
Für Wayland benötigt der Desktop PipeWire und ein passendes xdg-desktop-portal-
Backend. Der echte Portal-Picker auf CachyOS und zwei reale Heimnetze müssen
noch getestet werden. Der Docker-Stack wurde konfigurationsgeprüft und nicht
öffentlich bereitgestellt.

MIT-Lizenz. Änderungen sollen die Verbindungs- und Freigabe-Abbruchtests
erhalten. Abhängigkeiten bleiben per Lockfile fixiert.

## Einfacher lokaler Ersttest (23.10.2026)

Für einen reinen Browser-Test im Quellordner einmal `npm ci --omit=dev`
ausführen, dann `Start-Testserver.cmd` öffnen oder `npm run demo` starten.
Mit bereits vorhandenen Abhängigkeiten entfällt der Installationsschritt.
Das Terminal zeigt Browseradresse, WebSocket-Adresse, Raum und frischen
Testschlüssel. Zwei Browserfenster mit unterschiedlichen Namen öffnen und die
angezeigten Werte eintragen; alternativ die installierte SofaFunk-App verwenden.
Text benötigt keine Kamera-/Mikrofonfreigabe. Strg+C beendet den Testserver.

Der Demo-Start bindet ausschließlich 127.0.0.1 an einen freien Port. Er erzeugt
für jeden Start einen eigenen Schlüssel im Speicher und ignoriert HOST, PORT,
ROOM_SECRET und TURN-Konfiguration aus der Umgebung. Kein öffentliches Hosting,
kein Relay, keine Datei mit Schlüsseln. Andere Geräte erreichen diesen Modus
nicht. Für einen tatsächlichen Fernanruf weiterhin SERVER.md beachten.

## Automatische Quelltests

GitHub Actions führt bei Push auf main und bei Pull Requests die synthetischen
Node-Regressionstests unter Ubuntu und Windows mit Node24 aus. Aktionen sind auf
exakte offizielle Commit-IDs festgelegt, Tokenrechte nur contents:read, keine
Secrets, keine Artefakt-/Cache-Uploads und keine produktiven Server. Diese Suite
ersetzt keine Browser-/Android-/Medien-/Signierprüfung. Laufresultate:
[GitHub Actions](https://github.com/Leterel/project-04-sofafunk/actions/workflows/node-tests.yml).

## Langfristige Produktvision (Planung, noch nicht implementiert)

Dieses Projekt soll sich langfristig zu einer modularen, transparenten und
plattformübergreifenden Kommunikationsplattform entwickeln. Die folgenden
Punkte sind eine Produktvision und keine Aussage über bereits vorhandene
Funktionen. Der aktuelle Implementierungsstand und seine nachgewiesenen
Grenzen stehen in den Abschnitten oben sowie in [PROGRESS.md](PROGRESS.md).

### Produktprinzipien

- **Zuverlässigkeit vor Effekten:** Verbindungen, Wiederherstellung nach
  Netzwerkwechseln, verständliche Fehlerzustände und dauerhaft gespeicherte
  Benutzereinstellungen haben Vorrang vor kosmetischen Extras.
- **Benutzerkontrolle:** Nutzer sollen Geräte, Daten, Audioverarbeitung,
  Oberfläche und Hosting möglichst selbst kontrollieren können.
- **Transparenz statt Black Box:** Technische Vorgänge und Datenflüsse sollen
  nachvollziehbar und verständlich dargestellt werden.
- **Einfachheit mit optionaler Tiefe:** Ein einfacher Modus für den Alltag und
  ein Expertenmodus mit detaillierten Einstellungen und Diagnosedaten.
- **Qualität der Interaktion vor Engagement-Zahlen:** Die Software soll
  sinnvolle Kommunikation ermöglichen, nicht künstlich Bildschirmzeit,
  Kontaktzahlen oder Aktivität maximieren.
- **Wartbarkeit:** Verständlicher, modularer und gut getesteter Code für
  menschliche Entwickler und KI-gestützte Entwicklungswerkzeuge. Zusätzliche
  Sprachen und Abhängigkeiten nur, wenn sie einen klaren technischen Nutzen
  haben.

### Langfristige Plattform- und Funktionsziele

- Zielplattformen: Windows, macOS, Linux, FreeBSD, Android, iOS und Webbrowser.
  Jede Plattform muss separat auf Funktion, Bedienbarkeit und Performance
  geprüft werden; Unterstützung gilt erst nach einem entsprechenden Nachweis.
- Sprach- und Videoanrufe, mehrere gleichzeitige Bildschirmfreigaben und die
  Möglichkeit, dieselbe Unterhaltung auf mehreren eigenen Geräten zu nutzen
  oder zwischen Geräten zu wechseln.
- Flexible, skalierbare und anpassbare Fenster, Panels und Arbeitsbereiche.
- Optional selbst gehosteter Betrieb und ein betreibbarer Cloud-Dienst.
- Erweiterbarkeit über dokumentierte APIs, Bots, Plugins und Skripting.
- Community- und Kontaktfunktionen, die zwischen bloßen Kontakten und
  tatsächlich gepflegten sozialen Beziehungen unterscheiden, ohne
  Interaktionspflichten oder künstliche Freundschafts-Scores.

### Audio- und Videotransparenz

Audio soll nicht als undurchsichtige Black Box behandelt werden. Langfristig
sollen Nutzer den Signalweg von der Quelle bis zum Empfänger nachvollziehen und
kontrollieren können. Dazu gehören:

- Auswahl und Routing von Mikrofonen, Ausgabegeräten, Systemaudio und
  virtuellen Audiogeräten sowie unabhängige Lautstärkeregelung.
- Sichtbare und konfigurierbare Verarbeitung wie Rauschunterdrückung,
  Echokompensation und automatische Pegelregelung.
- Pegelanzeigen, Clipping-Hinweise, Monitoring und Loopback-Tests.
- Sichtbare technische Daten wie Codec, Bitrate, Sample-Rate, Kanalzahl,
  Latenz, Jitter und Paketverlust, soweit verfügbar.
- Bewusste Unterstützung hochwertiger Stereo- und Musikübertragung.
- Ein allgemeines **„Statistics for Nerds“**-Panel für Audio, Video,
  Verbindung, Serverpfad, Netzwerk und Ressourcenverbrauch.

### Datenschutz und Datenkontrolle

Die Anwendung soll erklären, welche Daten sie verarbeitet, zu welchem Zweck,
wohin sie übertragen werden und wie lange sie gespeichert bleiben. Server-
und Client-Verhalten, Protokollierung und Vertrauensgrenzen sollen dokumentiert
sein. Diagnosedaten sollen möglichst datensparsam sein; sensible Informationen
und Zugangsdaten dürfen nicht versehentlich offengelegt werden.

### Oberfläche und Anpassbarkeit

- Frei konfigurierbare Farben, Farbpaletten, Schriften, Themes und Skins.
- Eigene Hintergründe und Texturen, einschließlich gekachelter Bildmuster.
- Verschiebbare, skalierbare und andockbare Panels sowie anpassbare Layouts
  und Tastenkürzel.
- Import und Export von Einstellungen, Themes und Audio-Profilen.
- Themes sollen sicher begrenzt sein und nicht ohne ausdrückliche Entscheidung
  beliebigen ausführbaren Code ausführen.

### Offene Entwicklung und Support

- GitHub Issues, Roadmap, Changelog und bekannte Probleme sollen den
  Entwicklungsstand nachvollziehbar machen.
- Fehlerberichte sollen nach Möglichkeit mit Reproduktion, Priorität,
  Pull Request, Commit und Release verknüpft werden.
- Ein geschlossenes Ticket gilt nicht automatisch als gelöstes Problem.
- Sicherheitslücken und persönliche Daten benötigen einen vertraulichen
  Meldeweg; andere Entwicklungsdiskussionen sollen möglichst öffentlich sein.
- Support soll Probleme verständlich beantworten und ihre Lösung verfolgen,
  statt nur Vorgänge zu schließen.

Leitgedanke: **Public by default, private when necessary, accountable always.**

### Geschäftsmodell

Angestrebt wird ein nachhaltiges Freemium-Modell: grundlegende Kommunikation,
Sicherheit und Zuverlässigkeit sollen nicht künstlich verschlechtert werden,
um ein Abonnement zu erzwingen. Bezahlte Angebote sollen zusätzlichen,
klar erkennbaren Mehrwert finanzieren. Eine mögliche Positionierung lautet:
**Your conversations. Your software. Your rules.**

### Architektur und Technologie

Die konkrete Technologieauswahl ist offen. Programmiersprachen und Frameworks
sollen nach Wartbarkeit, Plattformunterstützung, Sicherheit, Performance und
Entwicklerproduktivität ausgewählt werden. Rust ist eine zu evaluierende
Option für geeignete Kernkomponenten, aber noch keine festgelegte Entscheidung.
Insbesondere FreeBSD, mobile Plattformen und Browser müssen in technischen
Prototypen berücksichtigt werden, bevor eine gemeinsame Architektur zugesagt
wird.

### Markenname

„SofaFunk“ ist derzeit der Repository- und Arbeitsname, aber noch keine
endgültige Markenentscheidung. „ViMe“ und „ViMi“ wurden als Namensideen
diskutiert; beide sind unverbindlich und müssen vor kommerzieller Nutzung
hinsichtlich Marken, Domains und bestehender Produkte geprüft werden.

### Umsetzungshinweis

Diese Vision ist bewusst langfristig. Vor einer Umsetzung müssen die Ziele mit
dem vorhandenen Code, den bestehenden Tests und den verfügbaren Ressourcen
abgeglichen werden. Zuerst werden ein kleiner, zuverlässiger Funktionsumfang
und messbare Qualitätskriterien festgelegt. Neue Funktionen dürfen bestehende
Verbindungs-, Sicherheits- und Abbruchtests nicht regressieren.

## Dokumentationsabgleich (12.12.2026)

**Repository-Zweck:** Projekt 04 · SofaFunk — Kommunikationsprototyp für Textchat, Audio, Video und Bildschirmfreigabe auf Windows/Linux; eigener Server erforderlich.

**Erfasste Sprachen:** Dockerfile, Shell, JavaScript, HTML, PowerShell, Batchfile. Der Dateibaum enthält 66 Dateien. Dies ist eine Bestandsaufnahme, kein Build- oder Laufzeitnachweis.

**Plattformen:** Die oben dokumentierten Ziele und Einschränkungen bleiben maßgeblich; keine pauschale Flutter-Migration oder zusätzliche Plattformfreigabe.

**Website/Hosting:** Keine Homepage in den Repository-Metadaten eingetragen; bestehende Hosting-Angaben oben bleiben maßgeblich.

## Qualitätsaddendum (23.12.2026): Aus realen Kommunikationserfahrungen lernen

**Geltungsbereich:** Dieses Addendum konkretisiert die langfristige Produktvision anhand von 19 eigenen Supportvorgängen bei Discord aus 2025 und 2026. Wiederholte Meldungen desselben Fehlers wurden zusammengefasst. Die geschilderten Symptome und Supportverläufe sind Erfahrungsberichte, keine unabhängige Bestätigung der internen Ursachen oder eine repräsentative Bewertung aller Nutzer. Insbesondere Zusammenhänge zwischen VPN, Rate-Limits, Kontositzungen und Sicherheitsmechanismen sind nicht abschließend geklärt.

SofaFunk soll aus diesen Erfahrungen systematisch lernen, statt lediglich andere Produkte zu kritisieren. Alle nachfolgenden Anforderungen sind Entwicklungs- und Abnahmeziele, **keine Behauptung, dass Version 0.1.4 diese bereits erfüllt**. Nicht vorhandene Funktionen (z. B. Konten, Nutzerverwaltung, Dateitransfer, mobile Apps, Abrechnung) werden erst bei ihrer jeweiligen Einführung an den Kriterien gemessen. Keine unnötige Erweiterung des aktuellen Zwei-Personen-Prototyps und kein Architekturwechsel allein aufgrund dieses Addendums.

### Q01 · Netzwerke, VPN und Dateitransfer

**Auslöser:** Bildübertragungen scheiterten bei aktivem VPN unter Windows im Desktop- und Webclient. Auf Android wurde eine Verbindung erst nach Anmeldung ohne VPN möglich; danach ließ sich das VPN wieder aktivieren. DNS-Varianten und die Reihenfolge des Sitzungsaufbaus wurden als mögliche Einflussfaktoren untersucht. Die Ursache ist nicht nachgewiesen.

**Konkrete Gegenproben (eigener Erfahrungsbericht, 22.12.2026):**

| Plattform / Konfiguration | Beobachtung |
| --- | --- |
| Windows, Discord-Desktop-App und Firefox-Webclient, Mullvad VPN aktiv mit DNS-Inhaltsfiltern | Bilderupload fehlgeschlagen (JPG/JPEG, PNG und WebP getestet) |
| Windows, Mullvad VPN deaktiviert | Bilderupload funktioniert |
| Windows, Mullvad VPN aktiv, sämtliche Mullvad-DNS-Inhaltsfilter deaktiviert | Bilderupload funktioniert |
| Android, Mullvad VPN bereits beim Sitzungsaufbau aktiv | Verbindung/Anmeldung fehlgeschlagen |
| Android, zunächst ohne VPN anmelden, anschließend VPN aktivieren | Bestehende Sitzung funktioniert weiter; Bilder/Screenshots konnten über Android gesendet werden |

**Einordnung:** Die Gegenproben grenzen den Fehler ein, beweisen aber weder
einen bestimmten DNS-Filter bzw. eine blockierte Domain noch einen Fehler in
Cookies, Tokens, IP-Reputation oder serverseitiger Sitzungsvalidierung. Ob beide
Plattformen dieselbe Ursache haben, bleibt offen. Der VPN-Anbieter und
die DNS-Konfiguration allein sind kein Beleg dafür, welcher Dienst den Fehler
verursacht. Das vorübergehende Abschalten von Schutzmaßnahmen ist lediglich
ein beobachteter Workaround, keine akzeptable Standardlösung.

**Zusätzliche Regressionstests (Q01/Q02/Q07):**

- Netzwerk-Testmatrix mit Mullvad als konkretem Referenzfall erweitern:
  VPN aus/an, DNS-Inhaltsfilter alle aus/alle an/einzeln aktiviert,
  außerdem unterschiedliche VPN-Ausgangsserver bei sonst unveränderter
  Konfiguration. Weitere VPN- und DNS-Anbieter nach Bedarf separat prüfen.
- Frischen Sitzungsaufbau, Wiederverbindung, bestehende Sitzung, Token-Erneuerung
  und IP-/DNS-Wechsel getrennt testen; legitime Sicherheitsprüfungen müssen
  erhalten bleiben. Nicht aus einem funktionierenden laufenden Betrieb auf
  einen funktionierenden Erstlogin schließen.
- Nach Einführung des Dateitransfers JPG/JPEG, PNG und WebP sowie unterstützte
  Nichtbild-Anhänge (z. B. TXT/ZIP) mit identischen Testdateien je Konfiguration
  prüfen. Gültige Dateien unterhalb dokumentierter Größenlimits müssen bei
  erreichbaren Diensten übertragen werden; Ablehnung oder Abbruch müssen
  nachvollziehbar sein. Empfang, Dateigröße und Integrität verifizieren.
- DNS-Auflösung, Verbindungs-/TLS-Fehler, HTTP-/API-Status (soweit vorhanden),
  Authentifizierung sowie Transferzustand getrennt diagnostizieren,
  ohne Geheimnisse zu protokollieren. Bei blockierten oder nicht erreichbaren
  Endpunkten einen gezielten Fehler und sichere Abhilfemöglichkeiten anzeigen;
  keine automatische Umgehung von DNS- oder VPN-Schutzmaßnahmen.

**Allgemeine Produktanforderungen:**

- VPN-Nutzung als regulären Betriebsfall behandeln; keine pauschale Abwertung eines Fehlerberichts aufgrund eines VPNs. Die Sicherheitsanforderungen bleiben bestehen. Kein Nutzer soll für eine normale Funktion ohne zwingenden Grund seine Privatsphäre oder Schutzmaßnahmen aufgeben müssen.
- Sitzungsaufbau, Signalisierung, Medienkanäle und (spätere) Dateitransfers getrennt beobachten und diagnostizieren. Fehler in einem Kanal dürfen andere funktionsfähige Kanäle nicht unnötig unterbrechen.
- Netzwerkwechsel, IP-Wechsel, IPv4/IPv6, WLAN/Mobilfunk, DNS-Varianten, geteilte VPN-Ausgangs-IP, restriktive NATs, direkte WebRTC-Verbindungen und TURN-Relay berücksichtigen. Einschränkungen verständlich und vorab dokumentieren.
- Dateitransfer mit Status, Fortschritt, Abbruch, kontrolliertem Wiederholungsversuch, Größen-/Typgrenzen und Integritätsprüfung. Keine vorgetäuschten erfolgreichen Uploads oder unbeabsichtigten Duplikate. Bei Unterbrechung einen nachvollziehbaren Zustand behalten.
- Keine automatische unsichere Ausweichverbindung außerhalb eines VPNs, keine heimliche Deaktivierung von Sicherheitsfunktionen.

**Abnahme:** Für jede freigegebene Plattform die Kernfunktionen in einer dokumentierten Netzwerk-Testmatrix ohne VPN, mit VPN vor Anmeldung sowie nach Verbindungsaufbau aktiviert/deaktiviert prüfen. Zusätzlich WLAN-/Mobilfunkwechsel und erzwungenen Relay-Pfad prüfen, sofern die Plattform das unterstützt. Erfolgreicher Sitzungsaufbau und Transfers müssen am Empfänger verifiziert werden. Nicht erreichbare Dienste müssen einen korrekten Fehler statt einer Endlosschleife anzeigen. Kein Versprechen universeller VPN-Kompatibilität ohne Nachweis.

### Q02 · Sitzungsstabilität und Authentifizierung

**Auslöser:** Wiederholt gemeldete unerwartete Abmeldungen nach Blockier- und Stummschaltaktionen, teils gleichzeitig auf mehreren Geräten, mit gelegentlich beobachteter API-Ratenbegrenzung. Das Verhalten wurde auf mehreren Plattformen, Netzwerken und Geräten berichtet; ein kausaler Zusammenhang mit der Ratenbegrenzung bleibt offen.

- Anwendungsaktionen (Blockieren, Stummschalten, Raumwechsel, Nachrichten, Transfers) strikt von Authentifizierung und Sicherheitsentscheidungen trennen.
- Eine einzelne fehlgeschlagene Anfrage, Netzunterbrechung, Ratenbegrenzung oder abgelaufene Verbindung darf nicht automatisch als ungültige Kontoanmeldung interpretiert werden.
- Abgelaufene oder widerrufene Zugangsdaten gezielt behandeln; legitime Sicherheitsereignisse müssen weiterhin eine erneute Authentifizierung oder globale Sitzungswiderrufung ermöglichen. Keine Abschwächung von Kontoschutz.
- Bei zukünftigen Konten gerätebezogene Sitzungsverwaltung, ausdrücklich ausgelöstes Abmelden einzelner oder aller Geräte und verständliche Gründe für Sitzungsbeendigung vorsehen.
- Wiederverbindung muss begrenzt, kontrolliert und nachvollziehbar sein; kein endloses Login-/Logout-Pingpong. Medienfreigaben dürfen nach Verbindungsabbruch nicht ohne gültige Nutzerentscheidung erneut starten.

**Abnahme:** In einem kontrollierten Test mit mehreren gleichzeitig aktiven Sitzungen mindestens 100 sequenzielle Schutzaktionen sowie parallele Aktionen auf mehreren Testgeräten ausführen. Fehler, Zeitlimits und Ratenbegrenzungen gezielt simulieren. Kein unbeabsichtigter Sitzungsverlust; ausdrücklich autorisierter Widerruf und echte Authentifizierungsfehler müssen weiterhin korrekt wirken. Die Zahl 100 ist ein anfängliches Testziel, kein Produktionslimit.

### Q03 · Rate-Limits, Missbrauchsschutz und Fehlersemantik

- Ratenbegrenzungen nach Risiko, Aktion, Konto und Infrastruktur differenzieren; gemeinsame IP-Adressen und legitime Benutzung großer Räume berücksichtigen. Globale Notfallgrenzen nur begründet einsetzen.
- Schutzaktionen gegenüber belästigenden Nutzern müssen auch bei hoher legitimer Nutzung praktikabel bleiben. Keine unbegrenzten Aktionen versprechen und Missbrauchsschutz nicht umgehen.
- Bei zeitweiser Begrenzung verständlich mitteilen, welche Aktion betroffen ist und wann ein weiterer Versuch sinnvoll ist, soweit dies sicher möglich ist. Authentifizierungsfehler, fehlende Berechtigung, Ratenbegrenzung, Netzwerkfehler und interner Fehler unterscheiden.
- Server und Client sollen begrenzte Warteschlangen, Backoff, Deduplizierung und idempotente Wiederholungen einsetzen, wo sinnvoll. Keine unkontrollierten Retry-Stürme; keine irreführende Aufforderung zur erneuten Anmeldung.
- Öffentliche Dokumentation der für Nutzer relevanten Grenzen und ihrer Auswirkungen, ohne interne Sicherheitsdetails offenzulegen, die Missbrauch erleichtern.

**Abnahme:** Testfälle für zulässige Serienaktionen, absichtliches Überschreiten konfigurierter Grenzen, konkurrierende Geräte, gemeinsame IP-Adressen und Erholung nach Ablauf der Sperre. Korrekte Rückmeldung, keine unbeabsichtigten doppelten Änderungen, kein grundloser Logout; andere zulässige Funktionen bleiben verfügbar, soweit sicher möglich.

### Q04 · Persönliche Schutzfunktionen: Blockieren, Ignorieren, Stummschalten

**Auslöser:** Blockieraktionen scheiterten in einem mobilen Browser mit einer Fehlermeldung zu Freundschaftsanfragen; Nutzer blieben ungesperrt. Lokale Stummschaltungen gingen nach einiger Zeit verloren. Blockieren und Stummschalten mussten getrennt ausgeführt werden. Für viele Nutzer fehlte ein effizienter Verwaltungsablauf.

- Semantik eindeutig definieren: Blockieren begrenzt unerwünschte persönliche Interaktionen, Stummschalten unterdrückt lokal empfangene Audiosignale, Ignorieren bzw. Ausblenden steuert Sichtbarkeit und Benachrichtigungen. Lokale Schutzfunktionen sind keine globalen Moderatorenrechte.
- Eine Option „Blockierte Nutzer automatisch stummschalten“ anbieten, sobald gemeinsame Sprachräume existieren; Schutzwirkung und Ausnahmen (etwa gemeinsame Gruppen) sichtbar erklären. Keine überraschenden Änderungen unabhängiger Einstellungen beim Entblockieren.
- Blockierung erst als bestätigt anzeigen, wenn der maßgebliche Zustand erfolgreich gesetzt wurde. Bei Fehlern den tatsächlichen Zustand und einen geeigneten nächsten Schritt zeigen. Keine Fehlermeldungen einer fachfremden Aktion.
- Schutzstatus dauerhaft und konsistent speichern; Mehrgeräteabgleich mit klarer Konfliktregel. Lokales Mute, Lautstärke, Block und Ignore nicht durch Raumwechsel, Neustart, Update oder Wiederverbindung unbeabsichtigt zurücksetzen. Zeitlich begrenzte Stummschaltung nur nach ausdrücklicher Auswahl.
- Beim Eintritt in einen Raum gespeicherte Schutzregeln anwenden, bevor blockierte/stummgeschaltete Inhalte oder Audio abgespielt werden.
- Zentral verwaltbare, durchsuchbare Schutzliste und bei ausreichendem Produktumfang Mehrfachauswahl mit gezieltem Blockieren/Entblockieren/Stummschalten, Vorschau, Bestätigung und nachvollziehbaren Einzelergebnissen. Keine irreversiblen Massenaktionen oder globalen Sperren aus einer lokalen Auswahl ableiten.

**Abnahme:** Schutzaktionen auf jedem freigegebenen Client prüfen: Erfolg, Ablehnung, parallele Änderungen, Wiederholung, Raumwechsel, Gerätewechsel, Neustart, Update, Wiederverbindung und Offline-Synchronisation. Bei aktiviertem automatischem Mute darf von einem betroffenen blockierten Teilnehmer kein hörbares Audio durchkommen. Fehlgeschlagene Blockierungen dürfen nicht als erfolgreich erscheinen. Massenaktionen müssen Teilfehler pro Nutzer korrekt anzeigen und dürfen den angemeldeten Nutzer nicht grundlos abmelden.

### Q05 · Plattformgleichheit, Touch-Bedienung und gespeicherte Präferenzen

**Auslöser:** Eine Option, wiederholte Bestätigungen beim Sprachraumwechsel zu unterdrücken, war in mobilen Browsern per Touch nicht aktivierbar; Mausbedienung konnte teilweise funktionieren. Die native App war in diesem Fall nicht betroffen, bot aber nach Nutzerbericht andere benötigte Funktionen nicht an.

- Eine öffentlich gepflegte Funktionsmatrix je Plattform, Client, Version und Eingabemethode führen: implementiert und geprüft, eingeschränkt, experimentell oder nicht unterstützt. Fehlende Funktionen nicht hinter pauschalen Plattformversprechen verstecken.
- Alltagsabläufe mit Touch, Maus und Tastatur sowie relevanten Bedienhilfen gleichwertig gestalten. Bedienflächen, Fokus, Beschriftungen, Kontrast, Layout und responsive Ansichten prüfen. Desktop-Ansicht im mobilen Browser ist ein eigener Testfall, kein Ersatz für eine mobile Oberfläche.
- Dialoge nur dann wiederholen, wenn nötig. Eine freiwillige „Nicht erneut fragen“-Präferenz muss tatsächlich umschaltbar, persistent und in den Einstellungen widerrufbar sein. Sicherheitskritische Bestätigungen dürfen nicht versehentlich dauerhaft ausgeschaltet werden.
- Einstellungen ausdrücklich mit definiertem Geltungsbereich (Gerät, Konto, Raum) versehen. Speicherung, Migration und Fehlerzustände nachvollziehbar behandeln.
- Regressionen auch in experimentellen Umgebungen erfassen und priorisieren; nicht unterstützte Umgebungen ehrlich kennzeichnen, ohne vorzutäuschen, ein reproduzierbares Symptom sei damit erklärt.

**Abnahme:** Für freigegebene Kombinationen aus Betriebssystem, Client, Browser und Eingabegerät die Kernabläufe real ausführen, nicht nur visuell prüfen. Raumwechsel mit und ohne gespeicherte Präferenz wiederholt testen, einschließlich Reload, Neustart, Update und Rücksetzen. Eine mit Maus funktionierende Oberfläche besteht den mobilen Test erst nach erfolgreicher Touch-Bedienung.

### Q06 · Audio: vollständige Kontrolle ohne überraschendes Ducking

**Auslöser:** Unter Windows wurde während Anrufen ein unerwartetes Absenken oder Stummschalten anderer Anwendungen und des Desktop-Audios berichtet. Veränderungen schienen mit Sprachaktivität und Mikrofonaktionen anderer Teilnehmer zusammenzufallen. Eine genaue Ursache ist nicht bestätigt.

- Keine ungefragte Absenkung fremder Anwendungen durch SofaFunk. Optionale Dämpfung (Ducking/Attenuation) nur mit klarer Einstellung; Standard für SofaFunk-eigene Dämpfung: aus. Verhalten des Betriebssystems separat diagnostizieren, nicht ungefragt verändern.
- Mikrofon, Empfangslautstärke pro Teilnehmer, lokale Lautstärke, Systemaudio und ausgehende Bildschirmfreigabe als getrennte Signalwege behandeln, soweit die jeweilige Plattform dies ermöglicht.
- Andere Teilnehmer dürfen keine lokalen Audioeinstellungen oder Aufnahmefreigaben eines Nutzers ohne dessen ausdrückliche Autorisierung ändern.
- Signalverarbeitung (Echo- und Rauschunterdrückung, automatische Verstärkung, Pegel, Clipping, Routing, Codec, Bitrate, Sample-Rate und Kanalzahl) transparent machen, soweit die APIs diese Daten liefern. Verfügbare Messwerte von geschätzten Werten unterscheiden.
- Zukünftige Musik-/HiFi-Profile und Systemaudio-Freigabe sollen unabhängig von Sprachoptimierung steuerbar sein. Bildschirm- und Tonfreigabe klar und getrennt anzeigen.

**Abnahme:** Mit mindestens drei Teilnehmern testen: gleichzeitiges Sprechen, lokales und entferntes Mute, Wechsel der Audioquellen, Musik-/Systemaudio-Wiedergabe, Bildschirmfreigabe und Wiederverbindung. Bei deaktivierter SofaFunk-Dämpfung darf die Anwendung keine unbeabsichtigte Änderung fremder Audiostreams auslösen. OS-bedingte Einschränkungen belegen und dokumentieren. Tatsächliche Aufnahme und Wiedergabe mit Testsignalen verifizieren.

### Q07 · Diagnose, Fehlermeldungen und Datenschutz

- Fehlerbeschreibung muss die tatsächlich fehlgeschlagene Aktion, verständliche Ursache (falls bekannt), Auswirkung, mögliche Abhilfe und ggf. eine korrelierbare Diagnose-ID enthalten. Keine erfundenen Ursachen oder generischen Fehlermeldungen für andere Funktionen.
- Für sporadische Fehler lokale, begrenzte Diagnosehistorie vorsehen: Zeitstempel, App-Version, Plattform, Ereignistyp, betroffene Komponente und technische Zustandswechsel. Unterstützung mehrerer Geräte durch pseudonyme Korrelations-IDs, soweit notwendig.
- Optionale exportierbare Diagnosepakete mit Vorschau und Redaktion vorsehen. Keine Passwörter, Raumschlüssel, Session-Tokens, privaten Inhalte, vollständigen IP-Adressen oder Zahlungsdaten in öffentlich geteilten Logs. Keine heimliche Daueraufzeichnung oder erzwungene Bildschirmaufnahme.
- Automatisierte Diagnosen und Supportantworten müssen Beobachtung, Vermutung, reproduzierten Befund, Workaround und verifizierte Behebung auseinanderhalten. Keine unnötigen Neuinstallationen, Löschungen oder Abschaltung von Sicherheitsfunktionen als Standardantwort.
- Nutzerberichte und Anhänge vertraulich behandeln, Datenerhebung begrenzen, Aufbewahrung und Zugriff dokumentieren.

**Abnahme:** Reproduzierbare Fehlersimulation und Test eines intermittierenden Ereignisses mit anschließender Diagnose. Prüfen, dass relevante Zustandswechsel korrelierbar sind und Geheimnisse in Exporten fehlen. Ein Nutzer soll einen Fehler melden können, ohne ihn im Voraus filmen zu müssen.

### Q08 · Fehlerverfolgung, Engineering-Eskalation und Support mit Verantwortung

**Auslöser:** Wiederholte Vorgänge wurden als gelöst markiert, obwohl weitere gleichartige Vorfälle gemeldet wurden. Weiterleitungen an interne Teams wurden bestätigt, aber ohne verfügbaren individuellen Fehlerstatus. Mehrfach wurden neue Formulare oder weitere Informationen angefordert, obwohl wesentliche Daten bereits vorlagen. Nicht jede Supportantwort war falsch: sinnvolle Rückfragen und ehrliche Abgrenzungen des Supportumfangs bleiben erwünscht.

- Eine Meldung einmal erfassen und intern zwischen Support, Produktfeedback, Sicherheit und Engineering weiterleiten. Vorhandene Reproduktionsschritte, Plattformdaten, Anhänge, Gegenproben und bisherigen Verlauf übernehmen; kein Formular-Pingpong.
- Wiederkehrende Meldungen einem kanonischen technischen Issue zuordnen und neue Vorfälle als zusätzliche Evidenz erfassen. Unterschiedliche Symptome nicht voreilig als dieselbe Ursache behandeln. Unpassende Kategorien intern korrigieren.
- Supportstatus und technischer Fehlerstatus getrennt führen. Vorgesehene Zustände: eingegangen, in Triage, weitere Evidenz benötigt, reproduziert, in Arbeit, behoben (noch nicht geprüft), verifiziert, veröffentlicht; zusätzlich transparent begründete Zustände für Duplikate, nicht reproduzierbar, geplant oder nicht unterstützt. Administrative Schließung ist keine technische Behebung.
- Offene Fehler nach Priorität und Auswirkung bearbeiten. Sicherheits-/Schutzprobleme, Datenverlust, ungewollte Freigaben und unerwartete Kontoverluste besonders ernst nehmen. Keine unrealistischen ETAs; Status, bekannte Einschränkungen und Workarounds kommunizieren, soweit Datenschutz und Sicherheit es zulassen.
- Nachweis einer Behebung durch reproduzierbaren Test, zugeordneten Commit/PR und getestetes Release; Rückfälle erneut öffnen oder demselben Issue zuordnen.
- KI darf helfen, Fälle zusammenzufassen, fehlende Fakten zu erkennen, relevante Diagnosen vorzuschlagen und Reproduktionspläne zu erstellen. KI-Einsatz transparent kennzeichnen. Kein automatisches Schließen allein wegen einer KI-Antwort; bei komplexen, wiederkehrenden, sicherheitskritischen oder fehlklassifizierten Problemen muss ein realistischer Eskalationsweg zu einem menschlich verantwortlichen Maintainer existieren.
- Support soll den gesamten verfügbaren Kontext verstehen und neue Fragen zielgerichtet begründen. Weder ein menschlicher Name noch ein Bot-Label ist ein Qualitätsnachweis. Ein Verweis auf eine Hilfe-Seite, eine Richtlinie oder einen Workaround ist nicht automatisch eine Lösung.
- Qualität anhand reproduzierter und verifiziert behobener Defekte, Wiedereröffnungen, Wiederholungsaufwand für Betroffene, Zeit bis zur qualifizierten Triage und Transparenz messen, nicht allein anhand der Zahl geschlossener Tickets. Ziele realistisch an Teamkapazität anpassen.
- Öffentlicher Issue-Tracker für nicht vertrauliche Probleme, vertraulicher Kanal für Sicherheitslücken und personenbezogene Daten. Keine Veröffentlichung privater Supporttickets oder unredigierter Anhänge.

**Abnahme:** Einen fiktiven wiederkehrenden, plattformübergreifenden Fehler durch Support, Triage, Engineering, Regressionstest und Release verfolgen. Nachweis, dass kein Kontext verloren geht, keine identischen Pflichtdaten nochmals eingegeben werden müssen, eine Weiterleitung nicht fälschlich als Fix gilt und der Fehler bei erneutem Auftreten wieder verfolgt wird. Keine erfundenen Referenzen oder Statusmeldungen.

### Q09 · Ehrliche Preise, Testphasen, Zahlungsautorisierungen und Erstattungen

**Auslöser:** Bei einem als kostenlos dargestellten Testabo wurde eine vorübergehende Kleinbetragsautorisierung beobachtet. Der Support erklärte, dass die Autorisierung storniert bzw. rückgängig gemacht worden sei und kein Geld eingezogen werde. Die Produktanforderung betrifft insbesondere die Transparenz vor der Zustimmung, nicht die Behauptung eines unrechtmäßigen Zahlungsvorgangs.

- Preis, Währung, Abrechnungsintervall, Testdauer, Verlängerungstermin, Folgekosten, Kündigung und Erstattungsbedingungen vor dem Abschluss verständlich anzeigen.
- Falls eine Zahlungsmethode vorübergehend autorisiert werden muss, Betrag, Zweck, erwartete Freigabe und Unterschied zwischen Reservierung und tatsächlich eingezogener Zahlung vor der Zustimmung offenlegen. Ein als kostenfrei beworbener Test darf keine überraschenden Kosten oder nicht erklärte Reservierungen verursachen.
- Kündigung und Erstattungsanfrage ohne unnötige Hürden ermöglichen. Bestätigung, Status und Referenz liefern. Reservierung, Zahlung, Storno und Rückerstattung klar unterscheiden; niemals eine nicht verifizierte Erstattung versprechen.
- Keine Dark Patterns, künstliche Verschlechterung grundlegender Sicherheit oder Zuverlässigkeit, versteckte Gebühren oder irreführende Countdown- und Upgrade-Mechanismen. Freemium gemäß bestehender Vision; Abrechnung erst nach Bedarf implementieren.

**Abnahme:** Vor Einführung bezahlter Angebote dokumentierte Sandbox-Tests für kostenloses Testen, Autorisierung, Freigabe, fehlgeschlagene Zahlung, ausdrückliche Verlängerungszustimmung, Kündigung, Erstattung und doppelte Zahlungsereignisse. Anzeigen und tatsächlichen Transaktionsstatus abgleichen; keine echten Zahlungen für automatisierte Tests.

### Q10 · Qualitätsnachweis und Release-Gates

- Jede aktive Anforderung erhält eine stabile ID (Q01–Q10, bei Bedarf Unter-IDs), Zuständigkeit, Priorität, Plattformumfang, Testfälle und einen nachvollziehbaren Status. Ein Eintrag in dieser README allein ist kein Implementierungsnachweis.
- Neue Fehlerberichte nach Auswirkung priorisieren: zuerst Sicherheit, Nutzerkontrolle und Daten-/Sitzungsintegrität, danach Kernkommunikation, Zuverlässigkeit und Bedienbarkeit; kosmetische Erweiterungen nachrangig.
- Für jedes Feature vor Freigabe positive, negative, Grenzwert-, Integrations- und Regressionstests definieren. Intermittierende Fehler mit wiederholten Durchläufen, Last, konkurrierenden Aktionen und Fehler-Injektion prüfen. Synthetische Tests und reale Geräte-/Netzwerktests separat dokumentieren.
- Keine Freigabe eines betroffenen Features, wenn dessen kritische Schutz- oder Integritätskriterien fehlschlagen. Nicht getestete Plattformen als solche kennzeichnen; bekannte nichtkritische Einschränkungen mit Begründung, Workaround und Verfolgungsreferenz offenlegen.
- Testergebnisse an tatsächlich geprüfte Version, Build, Umgebung und Zeitpunkt binden. Keine nachträgliche Umdeutung von fehlenden Tests in bestandene Tests. Bestehende WebRTC-, Verbindungs- und Freigabe-Abbruchtests erhalten.
- Zunächst auf den bestehenden Zwei-Personen-Prototyp anwenden: Verbindungszustände, Abbruch, Rejoin, Netzwerk-/VPN-Matrix, Diagnose, Audioisolation und Ton-/Video-Übertragung. Danach Anforderungen für zukünftige Konten, Gruppenräume, Moderation, Dateitransfers, mobile Clients und Abrechnung schrittweise aktivieren.

**Definition of Done:** Implementiert, gegen dokumentierte Akzeptanzkriterien getestet, bekannte Grenzen offengelegt, Regressionen geprüft und für die beanspruchte Plattform nachweislich freigegeben. Eine Absichtserklärung, ein KI-generierter Codevorschlag oder ein geschlossenes Issue genügen nicht.

**Leitsatz:** Schlechte Produkt- und Supporterfahrungen werden in konkrete Anforderungen, überprüfbare Tests und nachvollziehbare Verbesserungen übersetzt. SofaFunk misst sich an der eigenen Umsetzung, nicht daran, wie schlecht andere Produkte bewertet werden.

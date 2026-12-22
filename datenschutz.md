---
title: Datenschutz
permalink: /datenschutz/
---
# Datenschutzerklärung für die App CoreMetrics

Stand: 22.12.2026

## 1. Verantwortlicher

Niklas Julian Thaler  
Hermann-Löns-Straße 10  
89537 Giengen  
Deutschland  
E-Mail: kontakt@patinasouthside.de

Ich bin für die Verarbeitung deiner Daten in der App CoreMetrics verantwortlich (Art. 4 Nr. 7 DSGVO). Einen Datenschutzbeauftragten habe ich nicht benannt, weil keine Pflicht dazu besteht.

## 2. Kurzfassung

- Die App braucht keinen Namen, keine E-Mail-Adresse und kein Passwort.
- Deine Trainings, Einstellungen und, falls du sie nutzt, deine Finanzdaten liegen in deinem Konto bei Google Firebase.
- Daten aus Apple Health bleiben auf deinem iPhone. Sie gehen weder an mich noch an Firebase.
- Deine Antwort auf die Frage, wie erholt du dich fühlst, behandle ich als Gesundheitsdatum. Sie wird nur mit deiner ausdrücklichen Einwilligung gespeichert.
- Kalender, Erinnerungen, die Dateien aus deinem gewählten Ordner und deine Fristen verarbeitet die App nur auf deinem iPhone.
- Keine Werbung, kein Tracking, keine Analyse-Werkzeuge, keine Weitergabe an Dritte zu eigenen Zwecken.
- Du kannst alle Daten in der App exportieren und dein Konto samt Daten in der App löschen.

## 3. Konto ohne Anmeldung

Beim ersten Start legt die App über Firebase Authentication (Google) ein anonymes Konto an. Es besteht aus einer zufälligen Kennung (Nutzer-ID). Ich erfahre daraus nicht, wer du bist. Über diese Kennung sind deine Daten deinem Konto zugeordnet.

Firebase Authentication verarbeitet dabei technisch bedingt deine IP-Adresse und Gerätekennungen des Browsers bzw. der App (User-Agent), um Missbrauch bei Anmeldung und Registrierung zu verhindern. Laut Google werden diese IP-Adressen einige Wochen gespeichert.

Optional: Mit „Mit Apple registrieren“ (Einstellungen, Abschnitt Konto) verknüpfst du das anonyme Konto mit deiner Apple-ID. Die App fragt dabei nur deinen Namen ab, keine E-Mail-Adresse. Apple übermittelt an Firebase ein Anmeldezeichen und, beim ersten Mal, den Namen, den du freigibst.
Firebase speichert den Namen, falls du ihn freigibst, als Anzeigenamen in deinem Konto. Eine E-Mail-Adresse fragt die App bei Apple nicht an.

Rechtsgrundlage: Art. 6 Abs. 1 lit. b DSGVO (Bereitstellung der App, die du nutzen willst) und Art. 6 Abs. 1 lit. f DSGVO (berechtigtes Interesse an Schutz vor Missbrauch).

## 4. Welche Daten die App verarbeitet

### 4.1 Training (immer sichtbar)

In deinem Konto bei Firebase Cloud Firestore gespeichert:

- Trainingseinheiten: Datum, Start- und Endzeit, Pausen, Übungen, Sätze mit Gewicht und je nach Übung Wiederholungen, Dauer oder Strecke, die Uhrzeit, zu der du einen Satz abhakst, deine Notizen zur Einheit
- Trainingsvorlagen und Trainingspläne
- Bestleistungen je Übung, falls eine frühere Fassung der App sie gespeichert hat. Heute berechnet die App sie auf deinem iPhone aus deinen Einheiten
- Notizen zu einzelnen Übungen
- dein Trainingsprofil aus dem Plan-Fragebogen: Trainingstage pro Woche, Minuten pro Einheit, ob du körperlich arbeitest, Lieblingsübungen, Muskelgruppen, die du auslässt
- Zähler, an welchen Tagen welcher Analyse-Hinweis aus deinen Trainingsdaten erschienen ist
- Trainingsdaten, die du aus einer Exportdatei der Apps Strong oder Liftoff importierst. Die Datei liest die App auf deinem iPhone aus, die Datei selbst wird nicht hochgeladen

Nur auf deinem iPhone gespeichert: Einstellungen, eine Warteschlange noch nicht hochgeladener Trainings, eine Zählung der Fingertipps während eines Trainings, die Zähler der Analyse-Hinweise, die auf Daten aus Apple Health beruhen, und die App-Version, in der die App zuletzt bei Apple eine Bewertung angefragt hat.

Zweck: Trainingslog, Vorbelegung aus der Historie, Auswertungen im Tab Analyse.
Rechtsgrundlage: Art. 6 Abs. 1 lit. b DSGVO.

### 4.2 Deine Erholungs-Einschätzung (optional, Gesundheitsdatum)

Solange du dich nicht entschieden hast, bittet dich die App beim Start einer Einheit um deine Einwilligung. Stimmst du zu, fragt sie ab dann zu Beginn jeder Einheit: „Wie erholt fühlst du dich?“ Du kannst antworten oder die Frage überspringen. Deine Antwort ist eine von fünf Stufen zwischen 2 (sehr schlecht erholt) und 10 (sehr gut erholt). Sie wird mit der Trainingseinheit in deinem Konto bei Firebase Cloud Firestore gespeichert.

Die Zahl sagt etwas über deinen körperlichen Zustand aus. Ich behandle sie deshalb als Gesundheitsdatum im Sinne von Art. 9 DSGVO.

Zweck: später vergleichen zu können, ob der berechnete Erholungswert zu deinem eigenen Empfinden passt.
Rechtsgrundlage: deine ausdrückliche Einwilligung (Art. 6 Abs. 1 lit. a und Art. 9 Abs. 2 lit. a DSGVO). Ohne Einwilligung wird keine neue Einschätzung gespeichert, alles andere in der App funktioniert genauso.

Widerruf: Du kannst die Einwilligung jederzeit widerrufen, unter Einstellungen > „Training“ > „Erholungsfrage vor dem Training“. Der Widerruf löscht alle gespeicherten Einschätzungen, sobald die App eine Verbindung hat. Bis dahin können sie noch im Zwischenspeicher der App auf deinem iPhone liegen. Deine Trainingseinheiten bleiben erhalten. „Nein, danke“ bei der ersten Bitte wirkt genauso. Dateien, die du vorher exportiert und an anderer Stelle gesichert hast, kann die App nicht löschen. Nutzt du dasselbe Konto auf einem zweiten iPhone, löscht dieses erst, wenn es wieder online ist und die App dort läuft. Bis dahin kann es eine alte Einschätzung noch übertragen. Läuft die App dort danach nicht mehr, bleibt diese Einschätzung gespeichert, bis du die Frage wieder einschaltest und erneut widerrufst, die App auf deinem iPhone neu installierst und mit Internetverbindung öffnest oder dein Konto löschst. Version 1.0 auf einem zweiten iPhone kennt die Einwilligung nicht und speichert Antworten weiter.

Frühere Antworten: Version 1.0 hat die Frage ohne diese Bitte gestellt. Hast du sie damals beantwortet, gilt deine Entscheidung auch für diese Antworten. Bis du dich entscheidest, bleiben sie gespeichert. Hast du sie damals ohne Internetverbindung beantwortet, kann diese Antwort nach dem Update noch übertragen werden. Bei „Nein, danke“ wird auch sie gelöscht.

Nachweis: Um deine Einwilligung belegen zu können, speichert die App in deinem Konto bei Firestore und auf dem iPhone jede Einwilligung mit ihrem Zeitpunkt, der Fassung des Textes und einer zufälligen Kennung. Dazu kommt der Zeitpunkt, zu dem du zuletzt abgelehnt oder widerrufen hast. Die Kennung steht auch an jeder Einschätzung, die du unter dieser Einwilligung abgibst. Rechtsgrundlage: Art. 6 Abs. 1 lit. c in Verbindung mit Art. 7 Abs. 1 DSGVO.

### 4.3 Apple Health (optional)

Wenn du es erlaubst, liest die App aus Apple Health: Schlafanalyse, Herzfrequenzvariabilität, Ruhepuls, Atemfrequenz, Handgelenkstemperatur im Schlaf, Protein, aufgenommene Energie (Kalorien), Körpergewicht und Taillenumfang. Sie schreibt nur zwei Werte nach Apple Health: Körpergewicht und Taillenumfang, und nur, wenn du sie selbst in der App einträgst.

Diese Daten verarbeitet die App ausschließlich auf deinem iPhone, um den Erholungswert, die Schlafschuld und die Einordnungen in der Analyse zu berechnen. Die Daten aus Apple Health und alles, was die App daraus berechnet, auch der Erholungswert, sind Gesundheitsdaten im Sinne von Art. 9 DSGVO. Auch was daraus abgeleitet wird, etwa an welchen Tagen ein Hinweis zu Schlaf oder Erholung erschien, bleibt auf dem iPhone. Die Daten werden nicht an Firebase, nicht an mich und nicht an Dritte übertragen und nicht für Werbung oder Marketing verwendet. Den Zugriff steuerst du in der Health-App unter Teilen > Apps > CoreMetrics bzw. in den iOS-Einstellungen.

Rechtsgrundlage: deine Einwilligung über den iOS-Freigabedialog (Art. 6 Abs. 1 lit. a und Art. 9 Abs. 2 lit. a DSGVO). Du kannst sie jederzeit in der Health-App widerrufen.

### 4.4 Benachrichtigungen (optional)

Die App erstellt Mitteilungen auf deinem iPhone, sobald du sie in iOS erlaubst. Es gibt keinen Server, der Mitteilungen verschickt. Es sind:

- das Ende der Satzpause
- dein Erholungswert mit einem Trainingstipp, sobald genug Daten aus Apple Health vorliegen, höchstens alle sechs Stunden. Diese Mitteilung ist ab Werk an. Du schaltest sie in den Einstellungen unter „Erholung morgens melden“ aus
- eine Morgen-Mitteilung mit dem Namen, den du in der App eingetragen hast. Sie ist ab Werk aus und gehört zu den persönlichen Bereichen
- Hinweise aus dem Bereich Finanzen (Budget fast oder ganz verbraucht, Abbuchung am nächsten Tag, Kontoauszug fehlt). Sie sind ab Werk aus

Mitteilungen können auf dem Sperrbildschirm sichtbar sein: der Erholungswert als Zahl, dein Name in der Morgen-Mitteilung, bei Finanzen der Name der Zahlung oder des Budgets. Beträge stehen nur darin, wenn du „Beträge zeigen“ einschaltest. Was der Sperrbildschirm zeigt, stellst du in den iOS-Einstellungen ein.

### 4.5 Persönliche Bereiche (optional, ab Werk aus)

Diese Bereiche erscheinen erst, wenn du in den Einstellungen „Persönliche Bereiche“ einschaltest.

Heute: Die App liest auf deinem iPhone deine heutigen Kalendertermine, fällige Erinnerungen aus einer Liste, die du wählst, deinen Schlaf aus Apple Health und Markdown-Dateien aus einem Ordner, den du selbst in der Dateien-App auswählst: eine mit deinem Wochenziel und, wenn du es einschaltest, eine Tagesdatei mit den Namen von Personen, die auf deine Antwort per Mail oder WhatsApp warten. Die App liest diese Dateien auf deinem iPhone vollständig ein. Aus der Tagesdatei verwendet sie nur den Anfang der Zeilen in den Abschnitten für Mail und WhatsApp, in der Regel den Namen des Absenders, und die Uhrzeit des Stands. Den übrigen Inhalt zeigt und speichert sie nicht. Sie greift nicht auf dein Mailkonto und nicht auf WhatsApp zu. Kalender, Erinnerungen und Dateien werden nur gelesen, nicht geändert. Nichts davon wird an Firebase oder an mich übertragen. Rechtsgrundlage: deine Einwilligung über den iOS-Freigabedialog (Art. 6 Abs. 1 lit. a DSGVO).

Fristen und Routinen: Titel, Datum und Wiederholung, die du selbst einträgst, ob eine Frist erledigt ist und wie viele Tage vorher sie in Heute erscheint, speichert die App in einer Datei auf deinem iPhone. Sie werden nicht an Firebase oder an mich übertragen. Rechtsgrundlage: Art. 6 Abs. 1 lit. b DSGVO.

Finanzen: Du wählst Kontoauszüge als PDF aus. Die App liest den Text der PDF auf deinem iPhone aus. Die PDF selbst wird nicht hochgeladen. In deinem Konto bei Firebase Cloud Firestore gespeichert werden:

- Buchungen: Buchungstag, Wertstellung, Betrag, Währung, Gegenpartei, Verwendungszweck, IBAN der Gegenpartei (falls im Auszug), Buchungsart, Kategorie
- Konten: Name, Kontoart, die letzten vier Stellen der IBAN, Saldo und Datum des letzten Auszugs
- deine Kategorien, Kategorie-Regeln, Rücklagen und Finanz-Einstellungen, darunter deine Wochenarbeitszeit und, falls du sie einträgst, die IBAN eines Tagesgeldkontos

Aus den Buchungen berechnet die App auf deinem iPhone Übersichten, zum Beispiel laufende Abos oder wie viele Arbeitsstunden ein Preis kostet. Den Preis, den du dafür eintippst, speichert sie nicht.

Diese Daten enthalten Angaben zu anderen Personen (Gegenparteien). Sie dienen nur deiner eigenen Übersicht.
Zweck: Übersicht über Einnahmen, Ausgaben und Rücklagen. Rechtsgrundlage: Art. 6 Abs. 1 lit. b DSGVO.

Finanzen sperren: Du kannst den Tab Finanzen mit Face ID, Touch ID oder deinem Gerätecode sperren. Die Prüfung macht iOS. Die App erfährt nur, ob sie erfolgreich war, und erhält weder Gesichts- oder Fingerabdruckdaten noch deinen Code. Die Sperre schützt die Ansicht in der App, nicht eine Datei, die du exportierst.

### 4.6 Keine KI-Dienste

Die App sendet keine Daten an KI-Dienste. Im Programmcode stehen noch Funktionen für Google Gemini aus einer früheren Version. Sie sind von keinem Bildschirm aus erreichbar, und die App enthält keinen Zugangsschlüssel für den Dienst.

### 4.7 Daten von Apple

Beim Laden aus dem App Store und bei Absturzberichten verarbeitet Apple Daten in eigener Verantwortung. Absturzberichte und Nutzungsstatistiken erhalte ich von Apple nur, wenn du in den iOS-Einstellungen zugestimmt hast, das Teilen mit App-Entwicklern zu erlauben.

## 5. Google Firebase als Auftragsverarbeiter

Für Konto und Datenspeicherung nutze ich Firebase Authentication und Cloud Firestore der Google Cloud EMEA Limited, 70 Sir John Rogerson’s Quay, Dublin 2, Irland. Google verarbeitet die Daten in meinem Auftrag nach dem „Cloud Data Processing Addendum“ (Art. 28 DSGVO, cloud.google.com/terms/data-processing-addendum). Dabei kann auch die Google LLC, USA, Daten verarbeiten.

Übermittlung in Drittländer: Firebase Authentication wird laut Google nur in Rechenzentren in den USA betrieben. Google LLC ist nach dem EU-US Data Privacy Framework zertifiziert; für die USA besteht damit ein Angemessenheitsbeschluss der EU-Kommission (Art. 45 DSGVO). Quelle: firebase.google.com/support/privacy, abgerufen am 22.12.2026.
Die Firestore-Daten liegen in Rechenzentren in der EU (Multiregion eur3).

Die Verbindung zwischen App und Firebase ist per HTTPS verschlüsselt. Firebase-Sicherheitsregeln sorgen dafür, dass nur dein Konto auf deine Daten zugreifen kann.

## 6. Speicherdauer

- Deine Daten in Firestore speichere ich, bis du sie löschst oder dein Konto in der App löschst.
- Deine Erholungs-Einschätzungen speichere ich, bis du die Einwilligung widerrufst. Ein zweites iPhone mit demselben Konto löscht erst, wenn es wieder online ist und die App dort läuft. Bis dahin kann es eine alte Einschätzung noch übertragen. Läuft die App dort danach nicht mehr, bleibt diese Einschätzung gespeichert, bis du die Frage wieder einschaltest und erneut widerrufst, die App auf deinem iPhone neu installierst und mit Internetverbindung öffnest oder dein Konto löschst. Version 1.0 auf einem zweiten iPhone kennt die Einwilligung nicht und speichert Antworten weiter. Der Nachweis über Einwilligung und Widerruf bleibt, bis du dein Konto löschst.
- Nach dem Löschen des Kontos entfernt Google Authentifizierungsdaten laut eigener Angabe innerhalb von 180 Tagen auch aus Sicherungen.
- Daten, die nur auf deinem iPhone liegen, verschwinden mit dem Löschen der App oder des Kontos in der App.

## 7. Daten exportieren und Konto löschen

Export: Einstellungen > „Deine Daten“ > „Alle Daten exportieren“. Die App holt alle in deinem Konto gespeicherten Daten vom Server, nimmt deine Fristen und Routinen samt ihrem Vorlauf vom iPhone dazu und legt alles als Datei ab. Andere Einstellungen, die nur auf dem iPhone liegen, sind nicht dabei.

Löschen: Einstellungen > „Konto“ > „Konto und Daten löschen“ > „Endgültig löschen“. Die App löscht alle Daten deines Kontos in Firestore und die lokalen Daten auf dem iPhone, danach das Firebase-Konto. Ist der Server nicht erreichbar, wird nichts gelöscht. Daten in Apple Health, Kalender, Erinnerungen und deiner Wochenziel-Datei bleiben unberührt, weil sie dir gehören und nie bei mir lagen.

Ist dein Konto mit „Mit Apple registrieren“ verknüpft, bestätigst du die Löschung einmal mit Apple. Die App widerruft dabei die Anmeldung mit Apple für CoreMetrics.

Eine Einschränkung beim Gastkonto (ohne Apple): Firebase erlaubt das Löschen des Kontos selbst nur kurz nach der Anmeldung. Ist das länger her, löscht die App trotzdem alle deine Daten vollständig, meldet das dann leere Gastkonto auf dem iPhone ab und sagt dir das. Übrig bleibt nur die zufällige Kennung ohne Daten.

## 8. Deine Rechte

Du hast das Recht auf Auskunft (Art. 15 DSGVO), Berichtigung (Art. 16), Löschung (Art. 17), Einschränkung der Verarbeitung (Art. 18), Datenübertragbarkeit (Art. 20) und Widerspruch gegen Verarbeitungen auf Grundlage berechtigter Interessen (Art. 21). Eine Einwilligung kannst du jederzeit mit Wirkung für die Zukunft widerrufen (Art. 7 Abs. 3), bei Apple Health, Kalender und Erinnerungen direkt in den iOS-Einstellungen, bei der Erholungs-Einschätzung in den Einstellungen der App.

Weil ich deine Kennung nicht einer Person zuordnen kann, nutze für Auskunft und Löschung am besten Export und Löschung direkt in der App.

Du kannst dich bei einer Datenschutz-Aufsichtsbehörde beschweren (Art. 77 DSGVO), zum Beispiel beim Landesbeauftragten für den Datenschutz und die Informationsfreiheit Baden-Württemberg.

## 9. Keine automatisierte Entscheidung, keine Weitergabe

Es gibt keine automatisierten Entscheidungen im Sinne von Art. 22 DSGVO. Ich verkaufe keine Daten und gebe sie nicht an Dritte weiter, außer an Google als Auftragsverarbeiter wie oben beschrieben.

## 10. Kinder

Die App richtet sich nicht an Kinder unter 16 Jahren.

## 11. Kontakt und Änderungen

Fragen zum Datenschutz: kontakt@patinasouthside.de

Ich passe diese Erklärung an, wenn sich die App ändert. Es gilt die Fassung mit dem Datum oben.

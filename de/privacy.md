---
title: "Datenschutz · LGTM"
---
# Datenschutz

LGTM hat kein Konto bei uns, keine Werbung und kein Tracking. Wer verantwortlich ist, steht im [Impressum](imprint.md).

## Die App

LGTM lädt deine Pull Requests, Repos, Issues, Boards und Aktivitäten direkt von deinem Gitea. Deine Anmeldung läuft nie über einen Server von uns. Ihr Inhalt auch nicht, außer dem, was in einer Mitteilung steht, und das ist verschlüsselt.

Für deine Aktivitäten braucht LGTM ein Recht, mit dem es auch die E-Mail-Adressen und Einstellungen deines Gitea-Kontos lesen könnte. LGTM ruft sie nie ab.

Deine Anmeldung liegt im Schlüsselbund deines iPhones, deine Einstellungen liegen in der App. Die Anmeldung zum Mergen lässt sich nur nach Touch ID oder Face ID lesen. Die andere kann zuerst nur lesen. Legst du ein Issue an, änderst oder schließt eins, schreibst einen Kommentar, hakst ein Kästchen an, verschiebst eine Karte oder änderst ein Label und erlaubst es in Gitea, kann sie danach auch Issues und Pull Requests ändern, ohne Touch ID oder Face ID, aber nicht mergen. In den Einstellungen nimmst du das zurück. Beim Abmelden wird die Anmeldung vom iPhone gelöscht. Was du für Repos, Labels und Mitteilungen gewählt hast, bleibt dort, bis du die App löschst. So findest du es wieder, wenn du zurückkommst. Ein anderes Konto sieht es nicht.

Was du an einem Issue oder Kommentar gerade schreibst, liegt in der App, bis du es anlegst, sicherst, sendest oder verwirfst. So geht nichts verloren. Auch das wird beim Abmelden gelöscht.

## Mitteilungen {#notifications}

Dieser Abschnitt gilt nur, wenn du in LGTM Mitteilungen einschaltest.

Mitteilungen laufen über einen Server von uns und über Apple. Der Inhalt ist verschlüsselt, nur dein iPhone kann ihn lesen. Unser Server speichert:

- die Kennung, unter der Apple dein Gerät erreicht
- einen Prüfwert deiner Zustelladresse
- wann sich dein iPhone zuletzt angemeldet hat und an welchem Tag sich App und Versender zuletzt gemeldet haben
- wie viele Mitteilungen am letzten Tag angekommen sind
- deine Einstellungen für Mitteilungen und den Stand des Versenders, beides verschlüsselt, wir können es nicht lesen

Der Versender ist das Programm, das du selbst betreibst. Zu deinen Einstellungen gehören auch Namen von Repos und Labels, zum Stand des Versenders auch der Name deines Kontos und die Labels in deinem Gitea. Lesen kann beides nur, wer deinen Einrichtungscode hat. Es ist immer gleich lang, wir sehen also nicht einmal, wie viele Repos du hast.

**Koppeln per QR-Code:** Koppelst du den Versender, indem du seinen Code scannst, läuft dein Einrichtungscode einmal über unseren Server. Er ist verschlüsselt, nur dein Versender kann ihn lesen. Er liegt nur im Arbeitsspeicher und ist nach spätestens etwa 10 Minuten weg. Das Bild der Kamera bleibt auf deinem iPhone.

Deine Anmeldung und die Adresse deines Gitea stehen nicht darin. Auch sonst speichert unser Server weder diese Adresse noch den Inhalt einer Mitteilung.

**Wie lange:** Schaltest du Mitteilungen in LGTM aus oder meldest du dich ab, wird der Eintrag mit allem, was dazugehört, sofort gelöscht. Erreicht LGTM unseren Server dabei nicht, versucht es das beim nächsten Öffnen noch einmal. Schaltest du Mitteilungen in den iOS-Einstellungen aus, wird der Eintrag ebenfalls beim nächsten Öffnen von LGTM gelöscht. Ein neuer Einrichtungscode ersetzt den alten Eintrag.

**Löschst du die App,** bleibt der Eintrag erst einmal stehen, denn iOS sagt uns davon nichts. Das erfahren wir von Apple bei einer der nächsten Mitteilungen und löschen dann die Kennung deines Geräts. Der Rest folgt 90 Tage nach dem letzten Kontakt der App. Kommen gar keine Mitteilungen mehr, wird alles nach 180 Tagen gelöscht.

In verschlüsselten Sicherungen bleibt ein gelöschter Eintrag bis zu etwa vier Monate. Müssen wir eine Sicherung zurückspielen, kann er bis dahin wieder aktiv werden. Sperren wir ein Gerät oder eine Zustelladresse wegen Missbrauchs, behalten wir einen Prüfwert davon, damit die Sperre bestehen bleibt.

**Internetadressen:** Erfolgreiche Anfragen schreibt unser Server nicht mit. Abgelehnte schreibt er 14 Tage lang mit, samt Internetadresse, um Angriffe abzuwehren. Adressen, die den Server angreifen, werden gesperrt und können an CrowdSec gemeldet werden, den Anbieter unserer Schutzsoftware. Gegen Missbrauch merkt sich der Server Adressen außerdem etwa eine Stunde im Arbeitsspeicher.

Der Server steht bei Hetzner in Helsinki, Finnland. Zugestellt werden die Mitteilungen von Apple, dafür bekommt Apple die Kennung deines Geräts. Dort gilt Apples [Datenschutzrichtlinie](https://www.apple.com/legal/privacy/de-ww/).

Wir verarbeiten diese Daten, um dir die eingeschalteten Mitteilungen zuzustellen (Art. 6 Abs. 1 lit. b DSGVO) und um den Server sicher zu betreiben (Art. 6 Abs. 1 lit. f DSGVO).

## TestFlight

LGTM kommt über TestFlight von Apple. Stürzt LGTM ab oder schickst du Feedback, gibt Apple den Bericht an uns weiter. Darin können Angaben zu deinem Gerät und dein Text stehen, bei eingeladenen Testern auch Name und Mailadresse. Wir nutzen ihn nur, um Fehler zu finden.

## Diese Webseite

Diese Webseite setzt keine Cookies, zählt keine Besucher und lädt nichts von anderen Anbietern. Sie liegt bei GitHub Pages. GitHub speichert zur Sicherheit die Internetadressen der Besucher, siehe GitHubs [Datenschutzerklärung](https://docs.github.com/de/site-policy/privacy-policies/github-general-privacy-statement). Grundlage dafür ist unser Interesse an einer sicheren Webseite (Art. 6 Abs. 1 lit. f DSGVO).

## Fragen und Fehler

Ein Issue auf GitHub können alle lesen. Schreibst du uns eine Mail, nutzen wir deine Adresse und deinen Text nur, um dir zu antworten.

## Deine Rechte

Du kannst erfahren, welche Daten wir über dich speichern, und sie berichtigen oder löschen lassen. Du kannst der Nutzung auch widersprechen, sie einschränken lassen und dich bei einer Datenschutzbehörde beschweren (Art. 15 bis 21 und 77 DSGVO). Schreib dafür an die Adresse im [Impressum](imprint.md). Unser Server kennt deinen Namen nicht. Um deinen Eintrag zu finden, brauchen wir Angaben von deinem iPhone. Am einfachsten löschst du ihn selbst, indem du Mitteilungen ausschaltest.

Stand: 28. Dezember 2026

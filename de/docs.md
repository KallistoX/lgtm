---
title: "Hilfe zu LGTM"
---
# Hilfe zu LGTM

<nav class="toc" aria-label="Auf dieser Seite" markdown="1">
Auf dieser Seite

* TOC
{:toc}
</nav>

Du brauchst ein iPhone mit iOS 27.1 oder neuer und ein Gitea ab Version 28, das über `https://` erreichbar ist. Liegt dein Gitea in einem Unterordner, etwa `example.com/gitea`, geht es mit LGTM noch nicht.

## Wie anmelden? {#sign-in}

Gib die Adresse deines Gitea ein und tippe auf „Weiter“. Steht dort danach „Für LGTM eingerichtet“, tippe auf „Anmelden“. Mehr ist nicht zu tun.

Sonst hast du die Wahl:

|  | Automatisch (Beta) | Eigene Client-IDs |
| --- | --- | --- |
| Vorbereitung | keine | einmal zwei Einträge in Gitea anlegen |
| Name, den Gitea anzeigt | „Gitea App“ und „git-credential-oauth“ | der Name, den du vergibst |
| Passt, wenn | du LGTM ausprobieren willst | du auch andere Programme mit Gitea benutzt oder LGTM dauerhaft nutzt |

### Automatisch (Beta)

Gitea bringt fertige Einträge für einige Programme mit. LGTM benutzt zwei davon mit. Darum steht auf der Seite von Gitea nicht „LGTM“:

- **„Gitea App“** steht dort beim Anmelden. Damit sieht LGTM, wer du bist, und darf Repositories und Issues lesen, mehr nicht.
- **„git-credential-oauth“** steht dort, wenn du zum ersten Mal mergst oder in den Einstellungen „Freigeben auf diesem Gerät“ einschaltest. Damit darf LGTM auch in Repositories schreiben, denn ein Recht nur zum Mergen gibt es in Gitea nicht. LGTM benutzt es nur zum Mergen, und jedes Mal erst nach Touch ID oder Face ID.

**Wann du besser eigene Client-IDs nimmst:** wenn noch ein Programm einen dieser Einträge benutzt.

- **„Gitea App“:** Beide teilen sich die Rechte. Erlaubst du dem anderen Programm mehr, darf auch die Anmeldung von LGTM eine Zeit lang mehr. LGTM nutzt das nicht aus und fordert dich auf, dich neu anzumelden, sobald es das merkt. Umgekehrt kann das andere Programm Rechte verlieren, wenn du dich in LGTM anmeldest.
- **„git-credential-oauth“:** Das gleichnamige Programm meldet Git auf dem Computer an. Ab Gitea 28.1 geht beides nebeneinander. LGTM prüft die Rechte vor jedem Merge und mergt nichts, wenn sie nicht stimmen. Mit Gitea 28.0 geht nur eins von beiden: das, dem du zuerst zugestimmt hast.

**Was „Beta“ heißt:** Dieser Weg funktioniert, aber die Einträge sind nicht für LGTM gemacht. Ändert Gitea sie, kann er ausfallen.

## Eigene Client-IDs anlegen {#client-ids}

Du legst in Gitea zwei Einträge an, einen zum Lesen und einen zum Mergen. So kann die Anmeldung, mit der LGTM ständig arbeitet, nichts verändern.

Am einfachsten geht es im Browser auf dem iPhone. Dann kannst du die Client-IDs kopieren und in LGTM einsetzen.

**1. Öffne die Seite für Anwendungen.**

- Wenn du Gitea verwaltest: Klick oben rechts auf dein Bild, dann **Administration > Integrationen > Anwendungen**. Die Einträge gehören dann keinem einzelnen Konto.
- Sonst: Klick oben rechts auf dein Bild, dann **Einstellungen > Anwendungen**. Die Einträge gehören dann zu deinem Konto.

**2. Klapp „Neue OAuth2 Anwendung erstellen“ auf und füll es so aus:**

| Feld in Gitea | Eintrag |
| --- | --- |
| Name der Anwendung | `LGTM` |
| URIs für die Weiterleitung | `http://127.0.0.1` |
| Vertraulicher Client | Haken **entfernen** |
| Autorisierung für öffentliche Clients … überspringen | Haken **nicht** setzen |

Gib die Adresse genau so ein, auch wenn dein Gitea anders heißt. Gemeint ist dein iPhone selbst.

**3. Klick auf „Anwendung erstellen“ und kopiere die Client-ID.** Das Client-Secret darunter brauchst du nicht.

**4. Leg genauso einen zweiten Eintrag an,** mit dem Namen `LGTM Mergen`.

**5. Wähle in LGTM „Eigene Client-IDs“,** setz beide ein und tippe auf „Anmelden“.

{% include shot.html name="signin" alt="Anmelden mit „Eigene Client-IDs“: darunter ein Feld zum Lesen und eins zum Mergen, hier auf Englisch" width="900" height="1309" lazy=true %}

Client-IDs sind nicht geheim. Du kannst sie allen geben, die sich an diesem Gitea mit LGTM anmelden wollen.

**Warum der letzte Haken aus bleiben muss:** Sonst bekommt nach deiner ersten Zustimmung jedes Programm mit dieser Client-ID dieselben Rechte, ohne dass Gitea dich fragt.

## Wenn etwas nicht klappt {#problems}

### Beim Anmelden

Automatisch geht hier nicht.
: Diesem Gitea fehlt der Eintrag „Gitea App“. Es ist älter als Version 28, oder der Eintrag ist abgeschaltet. Ab Version 28 helfen eigene Client-IDs.

Diese Client-ID kennt das Gitea nicht.
: Kopiere die Client-ID noch einmal aus Gitea. Prüfe auch, ob die Adresse des Servers stimmt.

Bei diesem Eintrag ist „Vertraulicher Client“ (Confidential Client) an.
: Öffne den Eintrag in Gitea mit „Bearbeiten“, nimm den Haken weg und speichere.

Bei diesem Eintrag fehlt die Adresse http://127.0.0.1.
: Trag sie in Gitea unter „URIs für die Weiterleitung“ ein, ohne Port und ohne etwas dahinter. `localhost` geht nicht.

Dafür braucht es zwei eigene Einträge.
: Du hast zweimal dieselbe Client-ID eingesetzt oder eine, die Gitea mitbringt. Die mitgebrachten sind in Gitea mit „Gesperrt“ markiert.

Die Einrichtung auf diesem Server hat einen Fehler.
: Das kann nur beheben, wer das Gitea betreibt: siehe [Für alle auf dem Server einrichten](#server).

Dieses Gitea lässt Anmeldungen von Apps nicht zu. …
: Die Anmeldung über OAuth2 ist abgeschaltet, oder eine Firewall oder eine weitere Anmeldung vor dem Gitea hält LGTM auf. Ändern kann das nur, wer das Gitea betreibt.

Eine andere App nutzt „…“ schon mit anderen Rechten. …
: Das kommt nur bei Gitea 28.0 vor. Entweder du [widerrufst](#revoke) den Eintrag, dann ist die andere App abgemeldet. Oder du nimmst eigene Client-IDs, dann bleibt sie angemeldet. Kommt der Satz erst beim Mergen, melde dich dafür in LGTM ab und wähle am Start neu.

Das ist keine Server-Adresse. …
: Gib nur den Namen des Servers ein, bei Bedarf mit Port. Adressen mit `http://` und Unterordner gehen nicht.

Gitea ist nicht erreichbar. Ist das VPN an?
: Prüfe die Adresse. Manche Server erreichst du nur zu Hause oder über ein VPN. Hat dein Gitea ein selbst ausgestelltes Zertifikat, muss dein iPhone ihm vertrauen. Im Browser kannst du die Warnung wegtippen, in LGTM nicht.

LGTM kommt nicht ins Netz. …
: Prüfe, ob dein iPhone Netz hat, etwa ob der Flugmodus aus ist. Steht dein Gitea bei dir zu Hause, erlaube LGTM in den iOS-Einstellungen den Zugriff auf das lokale Netzwerk.

Gitea antwortet mit …
: Dahinter steht eine Zahl. Meist ist unter der Adresse kein Gitea, oder davor sitzt noch eine andere Anmeldung. LGTM braucht den direkten Weg zu Gitea.

Du bist nicht angemeldet. Stand im Fenster ein Fehler, kam er von Gitea.
: Das Fenster ging zu, bevor du zugestimmt hast. Tippe noch einmal auf „Anmelden“.
{: .says}

### Beim Mergen

Nichts, aber Gitea fragt noch einmal, ob LGTM mergen darf
: Das ist in Ordnung. Es passiert, wenn du etwa 30 Tage nichts gemergt oder Touch ID oder Face ID neu eingerichtet hast.

Die Zustimmung zum Freigeben passt nicht mehr zu dem, was LGTM braucht, …
: Ein anderes Programm hat die Rechte des Eintrags geändert. Es wurde nichts gemergt. Merge noch einmal und stimme in Gitea neu zu.

Dieses Gitea kennt den Eintrag „git-credential-oauth“ nicht. …
: Lesen geht, aber der Eintrag zum Mergen ist abgeschaltet. Melde dich in LGTM ab und nimm eigene Client-IDs.

Auf diesem Server ist das Freigeben noch nicht eingerichtet.
: In der Einrichtung des Servers fehlt der Eintrag zum Mergen: siehe [Für alle auf dem Server einrichten](#server).

Die Einrichtung auf diesem Server hat einen Fehler.
: Kommt der Satz erst beim Mergen, stimmt die Client-ID zum Mergen auf dem Server nicht: siehe [Für alle auf dem Server einrichten](#server).

Pflicht-Checks unbekannt
: Du verwaltest dieses Repository nicht. LGTM kann seine Regeln dann noch nicht lesen und zeigt keinen Knopf zum Mergen. Merge solange in Gitea.
{: .says}

### Später

Bitte neu anmelden.
: Die Anmeldung ist abgelaufen oder wurde widerrufen. Von selbst läuft sie meist ab, wenn du LGTM etwa 30 Tage nicht öffnest.

Diese Anmeldung darf mehr, als LGTM verlangt hat, …
: Ein anderes Programm hat die Rechte des Eintrags geändert. Melde dich neu an. Passiert es öfter, nimm eigene Client-IDs.

Dieser Anmeldung fehlt ein Recht, …
: Hier gilt dasselbe.
{: .says}

## Zugriff widerrufen {#revoke}

„Abmelden“ in LGTM löscht die Anmeldung nur auf deinem iPhone. Ganz beenden kannst du sie in Gitea:

1. Klick oben rechts auf dein Bild, dann **Einstellungen > Anwendungen**.
2. Such unter „Autorisierte OAuth2-Anwendungen“ die Einträge von LGTM. Beim automatischen Weg heißen sie „Gitea App“ und „git-credential-oauth“.
3. Klick bei beiden auf „Widerrufen“. Das wirkt sofort.

Benutzt noch ein Programm denselben Eintrag, ist es danach auch abgemeldet. Hast du dein iPhone verloren, mach das gleich an einem anderen Gerät.

## Für alle auf dem Server einrichten {#server}

Betreibst du das Gitea, kannst du die Client-IDs auf dem Server hinterlegen. Dann muss niemand mehr etwas auswählen oder eintippen.

1. Leg die beiden Einträge wie oben unter **Administration > Integrationen > Anwendungen** an.

2. Schreib eine Datei `lgtm.json` mit beiden Client-IDs:

   ```json
   {
     "client_id": "Client-ID von LGTM",
     "merge_client_id": "Client-ID von LGTM Mergen"
   }
   ```

3. Leg sie im Ordner `public/.well-known/` ab. Er gehört in den Ordner, den Gitea unter **Administration > Konfiguration > Übersicht** als „Benutzerdefinierter Root Pfad“ nennt. Fehlt er, leg ihn an. Im üblichen Docker-Image ist es `/data/gitea/public/.well-known/`.

4. Öffne `https://dein-gitea.example.com/.well-known/lgtm.json` im Browser. Siehst du den Inhalt, ist alles bereit. Einen Neustart braucht Gitea nicht.

Nach einer Änderung kann der Browser noch bis zu sechs Stunden den alten Inhalt zeigen.

Meldet LGTM „Die Einrichtung auf diesem Server hat einen Fehler.“, prüfe, ob die Datei vollständig ist, beide Client-IDs stimmen und bei beiden Einträgen „Vertraulicher Client“ aus ist und `http://127.0.0.1` eingetragen ist.

## Kommst du nicht weiter? {#more}

Öffne ein Issue auf [GitHub](https://github.com/KallistoX/lgtm/issues). Alle können es lesen, lass also Adressen, Namen privater Repositories und Bilder davon weg.

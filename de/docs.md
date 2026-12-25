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
| Vorbereitung | keine | einmal [zwei Einträge in Gitea anlegen](#client-ids) |
| Name, den Gitea anzeigt | „Gitea App“ und „git-credential-oauth“ | der Name, den du vergibst |
| Passt, wenn | du LGTM ausprobieren willst | du auch andere Programme mit Gitea benutzt oder LGTM dauerhaft nutzt |

### Automatisch (Beta)

Gitea bringt fertige Einträge für einige Programme mit, und LGTM benutzt zwei davon. Darum steht auf der Seite von Gitea nicht „LGTM“:

- **„Gitea App“** steht dort beim Anmelden. Damit sieht LGTM, wer du bist, und darf Repositories und Issues lesen, mehr nicht.
- **„git-credential-oauth“** steht dort, wenn du zum ersten Mal mergst oder „Freigeben auf diesem Gerät“ einschaltest. Damit darf LGTM auch in Repositories schreiben, denn ein Recht nur zum Mergen gibt es in Gitea nicht. LGTM benutzt es nur zum Mergen, und jedes Mal erst nach Touch ID oder Face ID.

Beta heißt es, weil die Einträge nicht für LGTM gemacht sind. Ändert Gitea sie, kann dieser Weg ausfallen.

<details markdown="1">
<summary>Wenn noch ein Programm dieselben Einträge benutzt</summary>

Dann nimm besser eigene Client-IDs.

- **„Gitea App“:** Beide teilen sich die Rechte. Erlaubst du dem anderen Programm mehr, darf auch die Anmeldung von LGTM eine Zeit lang mehr. LGTM nutzt das nicht aus und fordert dich auf, dich neu anzumelden. Umgekehrt kann das andere Programm Rechte verlieren, wenn du dich in LGTM anmeldest.
- **„git-credential-oauth“:** Das gleichnamige Programm meldet Git auf dem Computer an. Ab Gitea 28.1 geht beides nebeneinander. Mit Gitea 28.0 geht nur das, dem du zuerst zugestimmt hast.
</details>

## Eigene Client-IDs anlegen {#client-ids}

Du legst in Gitea zwei Einträge an, einen zum Lesen und einen zum Mergen. So kann die Anmeldung, mit der LGTM ständig arbeitet, nichts verändern. Mach das im Browser auf dem iPhone, dann kannst du die Client-IDs kopieren und in LGTM einsetzen.

1. Klick in Gitea oben rechts auf dein Bild, dann **Einstellungen > Anwendungen**.

   Verwaltest du das Gitea, nimm stattdessen **Administration > Integrationen > Anwendungen**. Die Einträge gehören dann keinem einzelnen Konto.

2. Klapp „Neue OAuth2 Anwendung erstellen“ auf und füll es so aus:

   | Feld in Gitea | Eintrag |
   | --- | --- |
   | Name der Anwendung | `LGTM` |
   | URIs für die Weiterleitung | `http://127.0.0.1`, genau so. Gemeint ist dein iPhone selbst. |
   | Vertraulicher Client | Haken **entfernen** |
   | Autorisierung für öffentliche Clients … überspringen | Haken **nicht** setzen. Sonst kann jedes Programm mit dieser Client-ID dieselben Rechte bekommen, ohne dass Gitea dich fragt. |

3. Klick auf „Anwendung erstellen“ und kopiere die Client-ID. Das Client-Secret darunter brauchst du nicht.

4. Leg genauso einen zweiten Eintrag an, mit dem Namen `LGTM Mergen`.

5. Wähle in LGTM „Eigene Client-IDs“, setz beide ein und tippe auf „Anmelden“.

{% include shot.html name="signin" alt="Anmelden mit „Eigene Client-IDs“: darunter ein Feld zum Lesen und eins zum Mergen, hier auf Englisch" width="900" height="1309" lazy=true %}

Client-IDs sind nicht geheim. Du kannst sie allen geben, die sich an diesem Gitea mit LGTM anmelden wollen.

## Wenn etwas nicht klappt {#problems}

Tippe auf die Meldung, die LGTM dir zeigt.

### Gitea erreichen

<details markdown="1">
<summary>Das ist keine Server-Adresse. …</summary>

Gib nur den Namen des Servers ein, bei Bedarf mit Port. Adressen mit `http://` und Unterordner gehen nicht.
</details>
<details markdown="1">
<summary>Gitea ist nicht erreichbar. Ist das VPN an?</summary>

Prüfe die Adresse. Manche Server erreichst du nur zu Hause oder über ein VPN.

Hat dein Gitea ein selbst ausgestelltes Zertifikat, muss dein iPhone ihm vertrauen. Im Browser kannst du die Warnung wegtippen, in LGTM nicht.
</details>
<details markdown="1">
<summary>LGTM kommt nicht ins Netz. …</summary>

Prüfe, ob dein iPhone Netz hat. Steht dein Gitea bei dir zu Hause, erlaube LGTM in den iOS-Einstellungen den Zugriff auf das lokale Netzwerk.
</details>
<details markdown="1">
<summary>Gitea antwortet mit …</summary>

Meist ist unter der Adresse kein Gitea, oder davor sitzt noch eine andere Anmeldung. LGTM braucht den direkten Weg zu Gitea.
</details>

### Anmelden

<details markdown="1">
<summary>Automatisch geht hier nicht.</summary>

Dieses Gitea ist älter als Version 28, oder sein Eintrag „Gitea App“ ist abgeschaltet. Ab Version 28 helfen [eigene Client-IDs](#client-ids).
</details>
<details markdown="1">
<summary>Dieses Gitea lässt Anmeldungen von Apps nicht zu. …</summary>

Die Anmeldung über OAuth2 ist abgeschaltet, oder eine Firewall oder eine weitere Anmeldung vor dem Gitea hält LGTM auf. Ändern kann das nur, wer das Gitea betreibt.
</details>
<details markdown="1">
<summary>Eine andere App nutzt „…“ schon mit anderen Rechten. …</summary>

Das kommt nur bei Gitea 28.0 vor. Es gibt zwei Auswege:

- [Nimm eigene Client-IDs](#client-ids). Die andere App bleibt angemeldet.
- [Widerrufe](#revoke) den Eintrag. Die andere App ist danach abgemeldet.

Kommt der Satz erst beim Mergen, melde dich zuerst in LGTM ab, dann kannst du neu wählen.
</details>
<details markdown="1">
<summary>Die Einrichtung auf diesem Server hat einen Fehler.</summary>

Das kann nur beheben, wer das Gitea betreibt, siehe [Für alle auf dem Server einrichten](#server). Kommt der Satz erst beim Mergen, stimmt die Client-ID zum Mergen nicht.
</details>
<details markdown="1">
<summary>Du bist nicht angemeldet. Stand im Fenster ein Fehler, kam er von Gitea.</summary>

Das Fenster ging zu, bevor du zugestimmt hast. Tippe noch einmal auf „Anmelden“.
</details>
<details markdown="1">
<summary>Bitte neu anmelden.</summary>

Die Anmeldung wurde widerrufen oder ist abgelaufen. Von selbst läuft sie meist ab, wenn du LGTM etwa 30 Tage nicht öffnest.
</details>
<details markdown="1">
<summary>Diese Anmeldung darf mehr, als LGTM verlangt hat, …<br>Dieser Anmeldung fehlt ein Recht, …</summary>

Ein anderes Programm hat die Rechte des Eintrags geändert. Melde dich neu an. Passiert es öfter, [nimm eigene Client-IDs](#client-ids).
</details>

### Eigene Client-IDs

<details markdown="1">
<summary>Diese Client-ID kennt das Gitea nicht.</summary>

Kopiere die Client-ID noch einmal aus Gitea. Prüfe auch, ob die Adresse des Servers stimmt.
</details>
<details markdown="1">
<summary>Bei diesem Eintrag ist „Vertraulicher Client“ (Confidential Client) an.</summary>

Öffne den Eintrag in Gitea mit „Bearbeiten“, nimm den Haken weg und speichere.
</details>
<details markdown="1">
<summary>Bei diesem Eintrag fehlt die Adresse http://127.0.0.1.</summary>

Trag sie in Gitea unter „URIs für die Weiterleitung“ ein, ohne Port und ohne etwas dahinter. `localhost` geht nicht.
</details>
<details markdown="1">
<summary>Dafür braucht es zwei eigene Einträge.</summary>

Du hast zweimal dieselbe Client-ID eingesetzt oder eine, die Gitea mitbringt. Die mitgebrachten sind in Gitea mit „Gesperrt“ markiert.
</details>

### Mergen

<details markdown="1">
<summary>Pflicht-Checks unbekannt</summary>

Du verwaltest dieses Repository nicht, und LGTM kann seine Regeln dann noch nicht lesen. Merge solange in Gitea.
</details>
<details markdown="1">
<summary>Auf diesem Server ist das Freigeben noch nicht eingerichtet.</summary>

In der Einrichtung des Servers fehlt der Eintrag zum Mergen. Ergänzen kann ihn nur, wer das Gitea betreibt, siehe [Für alle auf dem Server einrichten](#server).
</details>
<details markdown="1">
<summary>Dieses Gitea kennt den Eintrag „git-credential-oauth“ nicht. …</summary>

Lesen geht, aber der Eintrag zum Mergen ist abgeschaltet. Melde dich in LGTM ab und [nimm eigene Client-IDs](#client-ids).
</details>
<details markdown="1">
<summary>Die Zustimmung zum Freigeben passt nicht mehr zu dem, was LGTM braucht, …</summary>

Ein anderes Programm hat die Rechte des Eintrags geändert. Es wurde nichts gemergt. Merge noch einmal und stimme in Gitea neu zu.
</details>

Gitea fragt noch einmal, ob LGTM mergen darf? Das ist in Ordnung. Es passiert, wenn du etwa 30 Tage nichts gemergt oder Touch ID oder Face ID neu eingerichtet hast.

## Zugriff widerrufen {#revoke}

„Abmelden“ in LGTM löscht die Anmeldung nur auf deinem iPhone. Ganz beenden kannst du sie in Gitea. Hast du dein iPhone verloren, mach das gleich an einem anderen Gerät.

1. Klick oben rechts auf dein Bild, dann **Einstellungen > Anwendungen**.
2. Such unter „Autorisierte OAuth2-Anwendungen“ die Einträge von LGTM. Beim automatischen Weg heißen sie „Gitea App“ und „git-credential-oauth“.
3. Klick bei beiden auf „Widerrufen“. Das wirkt sofort, auch für andere Programme mit demselben Eintrag.

## Für alle auf dem Server einrichten {#server}

Betreibst du das Gitea, kannst du die Client-IDs auf dem Server hinterlegen. Dann muss niemand mehr etwas auswählen oder eintippen.

1. [Leg die beiden Einträge an](#client-ids), unter **Administration > Integrationen > Anwendungen**.

2. Schreib eine Datei `lgtm.json` mit beiden Client-IDs:

   ```json
   {
     "client_id": "Client-ID von LGTM",
     "merge_client_id": "Client-ID von LGTM Mergen"
   }
   ```

3. Leg sie im Ordner `public/.well-known/` ab, im üblichen Docker-Image `/data/gitea/public/.well-known/`. Fehlt der Ordner, leg ihn an.

   Sonst gehört `public` in den Ordner, den Gitea unter **Administration > Konfiguration > Übersicht** als „Benutzerdefinierter Root Pfad“ nennt.

4. Öffne `https://dein-gitea.example.com/.well-known/lgtm.json` im Browser. Siehst du den Inhalt, ist alles bereit. Einen Neustart braucht Gitea nicht.

Nach einer Änderung kann der Browser noch bis zu sechs Stunden den alten Inhalt zeigen.

Meldet LGTM „Die Einrichtung auf diesem Server hat einen Fehler.“, prüfe, ob die Datei vollständig ist und beide Client-IDs stimmen. Bei beiden Einträgen muss „Vertraulicher Client“ aus sein und die Adresse `http://127.0.0.1` stehen.

## Kommst du nicht weiter? {#more}

Öffne ein Issue auf [GitHub](https://github.com/KallistoX/lgtm/issues). Alle können es lesen, lass also Adressen, Namen privater Repositories und Bilder davon weg.

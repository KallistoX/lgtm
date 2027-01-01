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

- **„Gitea App“** steht dort beim Anmelden. Damit sieht LGTM, wer du bist, und darf Repositories, Issues und [deine Aktivitäten](#overview) lesen. Es steht dort noch einmal, wenn du zum ersten Mal etwas in einem Issue oder auf einem Board änderst. Danach darf LGTM auch Issues ändern.
- **„git-credential-oauth“** steht dort, wenn du zum ersten Mal mergst oder „Freigeben auf diesem Gerät“ einschaltest. Damit darf LGTM auch in Repositories schreiben, denn ein Recht nur zum Mergen gibt es in Gitea nicht. LGTM benutzt es nur, um zu mergen und einen Pull Request zu [aktualisieren](#merging), und jedes Mal erst nach Touch ID oder Face ID.

Beta heißt es, weil die Einträge nicht für LGTM gemacht sind. Ändert Gitea sie, kann dieser Weg ausfallen.

<details markdown="1">
<summary>Wenn noch ein Programm dieselben Einträge benutzt</summary>

Dann nimm besser eigene Client-IDs.

- **„Gitea App“:** Beide teilen sich die Rechte. Erlaubst du dem anderen Programm mehr, darf auch die Anmeldung von LGTM eine Zeit lang mehr. LGTM nutzt das nicht aus und fordert dich auf, dich neu anzumelden. Umgekehrt kann das andere Programm Rechte verlieren, wenn du dich in LGTM anmeldest.
- **„git-credential-oauth“:** Das gleichnamige Programm meldet Git auf dem Computer an. Ab Gitea 28.1 geht beides nebeneinander. Mit Gitea 28.0 geht nur das, dem du zuerst zugestimmt hast.
</details>

## Eigene Client-IDs anlegen {#client-ids}

Du legst in Gitea zwei Einträge an, einen zum Lesen und einen zum Mergen. So kann die Anmeldung, mit der LGTM ständig arbeitet, niemals mergen. Mach das im Browser auf dem iPhone, dann kannst du die Client-IDs kopieren und in LGTM einsetzen.

1. Klick in Gitea oben rechts auf dein Bild, dann **Einstellungen > Anwendungen**.

   Verwaltest du das Gitea, nimm im selben Menü stattdessen **Administration > Integrationen > Anwendungen**. Die Einträge gehören dann keinem einzelnen Konto.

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

## Freigeben {#merging}

Beim ersten Mal fragt dich Gitea einmal, ob LGTM mergen darf. Danach reicht Touch ID oder Face ID, jedes Mal.

**„Trotzdem mergen“** steht da, wenn ein Check rot ist oder noch läuft, den der Branch nicht verlangt. Gitea mergt dann trotzdem, und LGTM auch. Welcher Check es ist, steht daneben und noch einmal bei Touch ID. Fehlt ein Pflicht-Check oder ist er rot, gibt es keinen Knopf. Was Pflicht ist, legst du in Gitea in den Einstellungen des Repositorys unter „Branches“ fest. Verlangt ein Branch keine Checks, hält auch keiner den Merge auf.

LGTM liest den Pull Request vor dem Merge noch einmal. Ist inzwischen ein Check rot geworden oder etwas dazugekommen, mergt es nicht und zeigt dir erst den neuen Stand.

**„Aktualisieren“** steht stattdessen da, wenn ein Branch nur Pull Requests auf dem neuesten Stand annimmt und inzwischen neue Commits bekommen hat. Nach Touch ID oder Face ID holt Gitea diese Commits in den Pull Request, und die Checks laufen neu. Sieh dir den neuen Stand an, dann kannst du mergen. Wer das Repository nicht verwaltet, sieht den Knopf oft erst, wenn Gitea einen Merge abgelehnt hat, denn Gitea zeigt ihm die Regel nicht.

**„Neu starten“** steht an einem Check, der gescheitert ist, sobald in seinem Lauf nichts mehr läuft. Nach Touch ID oder Face ID startet Gitea alle gescheiterten Jobs dieses Laufs neu, mit demselben Commit wie vorher. Was grün war, bleibt grün. An abgebrochenen Checks und an Checks anderer Dienste gibt es den Knopf nicht. Ob du neu starten darfst, entscheidet Gitea: Du brauchst dafür das Recht, die Actions des Repositorys zu ändern.

Willst du Pull Requests nur ansehen, schalte in den Einstellungen „Freigeben auf diesem Gerät“ aus.

## Die Übersicht {#overview}

- **Checks:** Unter „Nach dem Merge“ siehst du, ob auf dem Hauptbranch eines Repositorys noch alles funktioniert. Was rot ist, bleibt stehen, bis es behoben ist. Grünes verschwindet nach einer Stunde. Ein Tipp auf eine Zeile zeigt ihre Checks, mit den Schritten und der Fehlermeldung. LGTM sieht in bis zu 15 Repositories nach, in denen in den letzten drei Tagen etwas passiert ist. Unter „Offene PRs“ stehen die Pull Requests, deren Checks gerade laufen.
- **Aktivitäten:** was du zuletzt getan hast und was andere in Repositories getan haben, die du in Gitea beobachtest. Ein Tipp auf eine Zeile öffnet, worum es geht.
- **Repos:** die fünf Repositories, in denen zuletzt etwas passiert ist. Die anderen stehen unter „Alle Repos“.
- **Deine Aktivität:** ein Kästchen je Tag, bis zu einem Jahr zurück. Je kräftiger die Farbe, desto mehr hast du getan. Tippe auf einen Tag, dann siehst du die Zahl.

Die Zahlen kommen von Gitea. Es zählt einen Merge mehrfach, und es zählt auch, was du in Repositories tust, die du in LGTM ausblendest. Fehlen die Kästchen, sind sie in deinem Gitea ausgeschaltet.

### „In Gitea erlauben“ {#activity}

Steht dieser Knopf in deiner Übersicht? Dann hast du dich angemeldet, bevor LGTM deine Aktivitäten zeigen konnte, und Gitea muss dich einmal fragen.

1. Aktualisiere LGTM zuerst auf allen deinen Geräten. Ein älteres LGTM würde sich sonst abmelden.
2. Tippe auf einem davon auf „In Gitea erlauben“. Das gilt für alle deine Geräte.

Gitea hat dafür nur ein einziges Recht. Damit könnte LGTM auch die E-Mail-Adressen und Einstellungen deines Kontos lesen. Das tut LGTM nie, und ändern kann es damit nichts.

Mit Gitea 28.0 geht das erst, wenn du den Eintrag [widerrufst](#revoke) und dich neu anmeldest.

## Boards und Issues {#boards}

Tippe in der Übersicht unter „Repos“ auf ein Repository. Dort findest du sein Board, seine Issues und seine offenen Pull Requests. Zu einem anderen Repository wechselst du mit einem Tipp auf den Namen oben.

- **Board:** erscheint, wenn das Repository ein offenes hat. Gibt es mehrere, tippe zum Auswählen auf den Namen des Boards. Boards legst du in Gitea an, dort heißen sie Projekte.
- **Karten:** Tippe auf eine, um den ganzen Text zu lesen. Ist es ein offener Pull Request, führt „PR ansehen“ zu der Seite, auf der du ihn auch mergen kannst.
- **Das Board-Zeichen in der Übersicht:** Mindestens ein offenes Issue dieses Repositorys liegt auf einem Board.

Boards, die einer Person oder einer Organisation gehören, erscheinen nicht.

### Verknüpfungen und Kommentare {#links}

Unter dem Text eines Issues oder Pull Requests steht, was dazugehört:

- **„Verknüpft“:** die Issues und Pull Requests, die Titel oder Text nennen, und die, die selbst hierher verweisen. Schließt ein Pull Request das Issue beim Mergen, steht „Schließt dieses Issue“ dabei.
- **„Kommentare“:** der älteste zuerst. Bei Pull Requests stehen dazwischen die Reviews, zum Beispiel „Genehmigt“ oder „Änderungen verlangt“. Anmerkungen zu einzelnen Zeilen im Code öffnen sich in Gitea.

Nennt ein Text ein Issue oder einen Pull Request, zum Beispiel mit #12, tippe darauf, um ihn in LGTM zu lesen. Alle anderen Links öffnen den Browser.

## Issues und Boards bearbeiten {#editing}

- **Issue anlegen:** Öffne das Repository und tippe auf das Plus. Nur der Titel muss sein. Labels, Board und Spalte kannst du gleich mit auswählen. Das Issue kommt in dieser Spalte ganz nach unten. Soll es auf kein Board, wähle „Keins“.
- **Text formatieren:** Gitea verwendet Markdown. Schreibst du an der Beschreibung, setzt eine Leiste über der Tastatur Kästchen, Listen, Überschriften, Fettes und Code. Die Zeichen dafür musst du also nicht kennen. Den fertigen Text siehst du, wenn du das Issue öffnest.
- **Titel und Text ändern:** Halte ein Issue gedrückt und wähle „Bearbeiten“, oder öffne es und tippe auf die drei Punkte. Hat jemand anders inzwischen dasselbe geändert, speichert LGTM nicht. Dein Text bleibt stehen, und unter „Jetzt in Gitea“ siehst du die andere Fassung. Tippst du noch einmal auf „Sichern“, kannst du sie ersetzen. Wirst du beim Schreiben unterbrochen, steht dein Text beim nächsten „Bearbeiten“ wieder da. Titel und Text von Pull Requests ändert LGTM nicht.
- **Issue schließen:** Wisch es in der Liste nach links. Oder halte es gedrückt und wähle „Issue schließen“, oder öffne es und tippe auf die drei Punkte. Seine Karte bleibt in ihrer Spalte, außer das Board ist in Gitea so eingestellt, dass es sie verschiebt (ab Version 29). An derselben Stelle steht danach „Wieder öffnen“. Pull Requests schließt LGTM nicht.
- **Kästchen anhaken:** Tippe im Text eines Issues oder eines offenen Pull Requests auf ein Kästchen, zum Beispiel in der Übersicht von Renovate, damit daraus ein Pull Request wird. Noch ein Tipp nimmt den Haken wieder weg.
- **Karten verschieben:** Halte eine Karte gedrückt und zieh sie an ihren Platz, auch zwischen zwei andere oder in eine andere Spalte. Eine Linie zeigt, wo sie landet. Siehst du nur eine Spalte, lass die Karte auf dem Namen einer anderen los, dann kommt sie dort ganz nach oben. Hältst du sie nur gedrückt, öffnet sich ein Menü mit „Spalte“, „Ganz nach oben“, „Eins höher“, „Eins tiefer“ und „Ganz nach unten“. In einer langen Spalte geht ein genauer Platz nur nahe am Anfang oder am Ende, für jeweils etwa zehn Karten. Weiter innen bleibt die Karte liegen, und aus einer anderen Spalte kommt sie ganz nach oben.
- **Kommentieren:** Tippe unter den Kommentaren eines Issues oder Pull Requests auf „Kommentieren“. Was du geschrieben hast, bleibt auf deinem iPhone, bis du es sendest oder verwirfst. Ändern oder löschen kann LGTM Kommentare nicht.
- **Labels ändern:** Halte ein Issue gedrückt und wähle „Labels“, oder öffne es und tippe auf die drei Punkte. Labels legst du in Gitea an. Die einer Organisation erscheinen nicht. An Pull Requests ändert LGTM keine Labels, denn dort können sie etwas auslösen, zum Beispiel einen Merge.

Beim ersten Mal fragt dich Gitea einmal, ob LGTM Issues ändern darf. Danach geht es ohne Nachfrage und ohne Touch ID oder Face ID. Zum Mergen brauchst du sie weiter jedes Mal.

Lösen Kommentare bei dir etwas aus, zum Beispiel einen Bot? Dann schalte in den Einstellungen „Kommentare mit … senden“ ein. Dort steht Touch ID oder Face ID, je nach iPhone. LGTM fragt dann vor jedem Kommentar danach, und auch beim Ausschalten. Das gilt nur für dieses iPhone.

Willst du das nicht, schalte in den Einstellungen „Issues und Boards bearbeiten“ aus. LGTM gibt das Recht dann zurück, dafür zeigt Gitea womöglich noch einmal seine Seite. Das gilt für alle deine Geräte. Schaltest du es wieder ein, fragt Gitea sofort.

Dafür brauchst du Gitea 28.1 oder neuer. Lässt sich etwas nicht ändern, sieh unter [Wenn etwas nicht klappt](#problems) nach.

## Auswählen, was du siehst {#repos}

Unter **Einstellungen > Repos** wählst du für jedes Repository:

- **„Alle PRs“**
- **„Nur was mich betrifft“:** Pull Requests, die du geöffnet hast, die dir zugewiesen sind, die du oder dein Team prüfen soll oder die du schon geprüft hast. So fangen Repositories an, in denen du nicht mergen darfst.
- **„Ausgeblendet“:** Das Repository fehlt überall und wird nicht geladen.

Dort stehen Repositories mit offenen Pull Requests und alle, bei denen du schon etwas umgestellt hast.

## Pull Requests, die von selbst laufen {#automatic}

Mergt bei dir ein Bot oder ein anderer Dienst manche Pull Requests von selbst? Dann wähle unter **Einstellungen > Läuft von selbst** das Label, das er benutzt. Diese Pull Requests stehen in der Liste eingeklappt unter „Läuft von selbst“, solange nichts rot ist.

LGTM mergt dadurch nichts von selbst. Zur Auswahl stehen die Labels an offenen Pull Requests.

## Mitteilungen {#notifications}

LGTM kann dir Bescheid geben, wenn ein Pull Request auf dich wartet. Das schaltest du unter **Einstellungen > Mitteilungen** ein. Die Mitteilungen schickt ein kleines Programm neben deinem Gitea, der [Versender](#sender). Du betreibst es selbst.

Läuft er, wählst du dort, wovon du hören willst. Zu jedem Anlass kannst du außerdem einstellen:

- **„Verzögerung“:** Hat sich die Sache bis dahin erledigt, kommt keine Mitteilung.
- **„Labels“:** nur Pull Requests mit bestimmten Labels oder alle außer diesen.

Ton, Ruhezeiten und die Vorschau auf dem Sperrbildschirm stellst du in den iOS-Einstellungen ein.

### Was in einer Mitteilung steht {#privacy}

Mitteilungen sind auf dem Weg zu deinem iPhone verschlüsselt. Auf dem Sperrbildschirm kann sie jeder lesen. Unter „Datenschutz“ wählst du, wie viel darin steht, von „Neutral“ bis „Alles“. Mehr dazu in der [Datenschutzerklärung](privacy.md#notifications).

### Den Versender einrichten {#sender}

Der Versender schaut in deinem Gitea nach Neuem und gibt deinem iPhone Bescheid. Du betreibst ihn selbst, auf einem Rechner mit Docker oder Podman, der dein Gitea erreicht. Er darf dort nur lesen und öffnet keinen Port.

1. Schalte in LGTM unter **Einstellungen > Mitteilungen** die Mitteilungen ein.
2. Folge der [Anleitung auf GitHub](https://github.com/KallistoX/lgtm-notifier#set-up), sie ist auf Englisch. Sie führt dich durch den Zugang zu Gitea und den Start. Benutzt du einen Coding-Agenten, findest du dort auch einen Text für ihn.
3. Am Ende zeigt der Versender einen QR-Code. Öffne in LGTM unter **Einstellungen > Mitteilungen** den Punkt **Versender**, tippe auf „Versender koppeln“ und scanne ihn dort. Mit der Kamera-App geht es nicht.
4. Lass LGTM offen. Es dauert etwa eine Minute, bis dort „Verbunden“ steht und dir eine Mitteilung sagt, dass alles bereit ist.

Zeig den QR-Code nur deinem eigenen iPhone. Er gilt einmal und zehn Minuten lang. Kannst du ihn nicht scannen, kopiere die Zeile darunter und setze sie an derselben Stelle ein.

Es geht auch ohne QR-Code: Tippe auf „Einrichtungscode teilen“ und lege den Code in eine [Datei für den Versender](https://github.com/KallistoX/lgtm-notifier#without-a-qr-code).

Die Tasten unter **Versender**:

- **„Versender koppeln“:** scannt den QR-Code deines Versenders und übergibt ihm den Einrichtungscode, verschlüsselt.
- **„Einrichtungscode teilen“:** Diesen Code braucht der Versender, um dein iPhone zu erreichen. Behandle ihn wie ein Passwort: Wer ihn hat, kann deinem iPhone Mitteilungen schicken und die Namen deiner Repositories sehen.
- **„Neuen Einrichtungscode erzeugen“:** wenn jemand anderes den Code gesehen hat. Der alte gilt dann sofort nicht mehr, und dein Versender braucht den neuen: Kopple ihn neu, oder ersetze den Code in der Datei.
- **„Testnachricht schicken“:** zeigt, ob Mitteilungen auf deinem iPhone ankommen, auch ohne Versender.

**Den Versender aktualisieren:** Er aktualisiert sich nicht von selbst. Sagt LGTM „Der Versender ist veraltet. Bitte aktualisiere ihn.“, entscheidet er noch nach älteren Regeln und kann einen Pull Request zu früh als bereit melden. Dieser Befehl [aktualisiert ihn](https://github.com/KallistoX/lgtm-notifier#update-move-and-remove):

```bash
docker compose pull && docker compose up -d
```

## Wenn etwas nicht klappt {#problems}

Was passiert gerade? Darin findest du die Meldungen von LGTM und was hilft.

<details markdown="1">
<summary>LGTM erreicht dein Gitea nicht</summary>

Gitea ist nicht erreichbar. Ist das VPN an?
: Prüfe die Adresse. Manche Server erreichst du nur zu Hause oder über ein VPN.

  Hat dein Gitea ein selbst ausgestelltes Zertifikat, muss dein iPhone ihm vertrauen. Im Browser kannst du die Warnung wegtippen, in LGTM nicht.

LGTM kommt nicht ins Netz.
: Prüfe, ob dein iPhone Netz hat. Steht dein Gitea bei dir zu Hause, erlaube LGTM in den iOS-Einstellungen den Zugriff auf das lokale Netzwerk.

Das ist keine Server-Adresse.
: Gib nur den Namen des Servers ein, bei Bedarf mit Port. Adressen mit `http://` und Unterordner gehen nicht.

Gitea antwortet mit …
: Meist ist unter der Adresse kein Gitea, oder davor sitzt noch eine andere Anmeldung. LGTM braucht den direkten Weg zu Gitea.
{: .says}

</details>
<details markdown="1">
<summary>Du kannst dich nicht anmelden</summary>

Automatisch geht hier nicht.
: Dieses Gitea ist älter als Version 28, oder sein Eintrag „Gitea App“ ist abgeschaltet. Ab Version 28 helfen [eigene Client-IDs](#client-ids).

Du bist nicht angemeldet. Stand im Fenster ein Fehler, kam er von Gitea.
: Das Fenster ging zu, bevor du zugestimmt hast. Tippe noch einmal auf „Anmelden“.

Dieses Gitea lässt Anmeldungen von Apps nicht zu.
: Die Anmeldung über OAuth2 ist abgeschaltet, oder eine Firewall oder eine weitere Anmeldung vor dem Gitea hält LGTM auf. Ändern kann das nur, wer das Gitea betreibt.

Eine andere App nutzt „…“ schon mit anderen Rechten.
: Das kommt nur bei Gitea 28.0 vor. [Nimm eigene Client-IDs](#client-ids), dann bleibt die andere App angemeldet. Oder [widerrufe](#revoke) den Eintrag, dann ist sie abgemeldet.

  Kommt der Satz erst beim Mergen, melde dich zuerst in LGTM ab, dann kannst du neu wählen.

Die Einrichtung auf diesem Server hat einen Fehler.
: Das kann nur beheben, wer das Gitea betreibt, siehe [Für alle auf dem Server einrichten](#server). Kommt der Satz erst beim Mergen, stimmt die Client-ID zum Mergen nicht.
{: .says}

</details>
<details markdown="1">
<summary>LGTM nimmt deine Client-IDs nicht an</summary>

Diese Client-ID kennt das Gitea nicht.
: Kopiere die Client-ID noch einmal aus Gitea. Prüfe auch, ob die Adresse des Servers stimmt.

Bei diesem Eintrag ist „Vertraulicher Client“ (Confidential Client) an.
: Öffne den Eintrag in Gitea mit „Bearbeiten“, nimm den Haken weg und speichere.

Bei diesem Eintrag fehlt die Adresse http://127.0.0.1.
: Trag sie in Gitea unter „URIs für die Weiterleitung“ ein, ohne Port und ohne etwas dahinter. `localhost` geht nicht.

Dafür braucht es zwei eigene Einträge.
: Du hast zweimal dieselbe Client-ID eingesetzt oder eine, die Gitea mitbringt. Die mitgebrachten sind in Gitea mit „Gesperrt“ markiert.
{: .says}

</details>
<details markdown="1">
<summary>Du kannst nicht mergen</summary>

Pflicht-Checks unbekannt
: LGTM konnte die Regeln dieses Repositorys nicht lesen. Lade die Liste neu. Hilft das nicht, merge in Gitea.

Du darfst hier nicht mergen
: Bei diesem Branch lässt Gitea nur bestimmte Leute mergen. Frag jemanden, der das Repository verwaltet.

Geschützte Dateien unbekannt
: Diese Dateien zeigt Gitea nur denen, die das Repository verwalten. Mergen kannst du trotzdem. Ändert der Pull Request eine davon, lehnt Gitea ab, und es wird nichts gemergt.

Auf diesem Server ist das Freigeben noch nicht eingerichtet.
: In der Einrichtung des Servers fehlt der Eintrag zum Mergen. Ergänzen kann ihn nur, wer das Gitea betreibt, siehe [Für alle auf dem Server einrichten](#server).

Dieses Gitea kennt den Eintrag „git-credential-oauth“ nicht.
: Lesen geht, aber der Eintrag zum Mergen ist abgeschaltet. Melde dich in LGTM ab und [nimm eigene Client-IDs](#client-ids).

Die Zustimmung zum Freigeben passt nicht mehr zu dem, was LGTM braucht, vielleicht wegen einer anderen App.
: Ein anderes Programm hat die Rechte des Eintrags geändert. Es wurde nichts geändert. Versuch es noch einmal und stimme in Gitea neu zu.

Nicht auf dem neuesten Stand
: Dieser Branch nimmt nur Pull Requests an, die alle seine Commits enthalten. Tippe auf [„Aktualisieren“](#merging). Fehlt der Knopf, gibt es neue Änderungen, die du erst ansehen musst, oder „Freigeben auf diesem Gerät“ ist aus.

Du darfst diesen Branch nicht aktualisieren.
: Das erlaubt Gitea nur denen, die in den Branch des Pull Requests schreiben dürfen. Frag die Person, die ihn geöffnet hat.

Du darfst Checks hier nicht neu starten.
: Das erlaubt Gitea nur denen, die die Actions des Repositorys ändern dürfen. Mergen zu dürfen reicht dafür nicht. Frag die Person, die das Repository verwaltet.

Dieser Check gehört zum Hauptbranch. LGTM startet ihn nicht neu.
: Der Commit liegt auch auf dem Hauptbranch, und der Check kommt von dort. Starte ihn in Gitea neu, wenn du das willst.

Es gibt einen Konflikt mit dem Ziel. Geändert wurde nichts.
: Konflikte lösen kann LGTM nicht. Löse ihn am Rechner.
{: .says}

</details>
<details markdown="1">
<summary>Du kannst ein Issue oder ein Board nicht ändern</summary>

Beim Tippen auf ein Kästchen passiert nichts, an einer Karte öffnet sich kein Menü, oder das Plus oder „Kommentieren“ fehlt? Dann ist das Repository archiviert oder „Issues und Boards bearbeiten“ in den Einstellungen aus. Das Plus fehlt auch, wenn Issues für das Repository in Gitea ausgeschaltet sind. Kästchen bleiben auch, wie sie sind, wenn der Pull Request schon geschlossen oder dein Gitea zu alt ist.

Das geht erst ab Gitea 28.1.
Dafür ist dieses Gitea zu alt.
: Aktualisieren kann es nur, wer das Gitea betreibt. Bis dahin änderst du es in Gitea.

Du darfst das hier nicht ändern.
: Gitea lässt dich nur eigene Issues und Pull Requests ändern und die in Repositories, in die du schreiben darfst.

Der Text wurde inzwischen geändert. Überschrieben wurde nichts.
: Jemand anderes war schneller. LGTM zeigt jetzt den neuen Text, tippe noch einmal.

Dieses Board ist geschlossen.
: In Gitea kannst du es unter Projekte wieder öffnen.

Das Board hat sich inzwischen geändert. Diese Karte oder ihre Spalte gibt es dort nicht mehr.
: Jemand hat die Karte vom Board genommen oder die Spalte gelöscht. LGTM lädt das Board neu.

Es ist mittendrin abgebrochen. Die Reihenfolge der Karten kann jetzt anders sein.
: LGTM konnte nicht alle nötigen Karten verschieben, zum Beispiel weil die Verbindung abbrach. Es lädt das Board neu, danach kannst du die Karte an ihren Platz legen. Keine andere Karte hat ihre Spalte verlassen.

Dieses Label gibt es nicht mehr.
: Jemand hat es in Gitea gelöscht. LGTM lädt die Labels neu.

Dieses Board gibt es nicht mehr.
: Jemand hat es gelöscht, während du geschrieben hast. Angelegt wurde nichts. Wähle ein anderes Board, dein Text ist noch da.

Angelegt, aber nicht vollständig
: Das Issue ist in Gitea, leg es also nicht noch einmal an. LGTM sagt, was fehlt. Labels und Boards gibt es nur für Leute, die in das Repository schreiben dürfen. Stimmt nur die Spalte nicht, verschieb die Karte.

Die Verbindung ist abgebrochen. Dein Text ist noch da, versuch es bitte noch einmal.
: LGTM sieht zuerst nach, ob das Issue oder der Kommentar doch angekommen ist. Selten braucht Gitea länger als das, dann steht es doppelt da.

Der erste Versuch kam doch an, als #…. Was du seitdem geändert hast, steht noch hier.
: Das Issue gibt es mit deinem früheren Text. Brich ab, oder tippe noch einmal auf „Anlegen“, wenn du ein zweites willst.

Der erste Versuch ist doch angekommen. Was du seitdem geändert hast, ist noch da.
: Der Kommentar steht mit deinem früheren Text in Gitea. Brich ab, oder tippe noch einmal auf „Senden“, wenn du einen zweiten willst.

Diese Diskussion ist gesperrt.
: Jemand hat sie in Gitea gesperrt. Kommentieren können dort nur noch Leute, die in das Repository schreiben dürfen. Dein Text ist noch da.

Es hängt von einem Issue ab, das noch offen ist.
: Schließ zuerst das andere. Welches das ist, siehst du in Gitea.
{: .says}

</details>
<details markdown="1">
<summary>Du sollst dich neu anmelden oder neu zustimmen</summary>

Bitte neu anmelden.
: Die Anmeldung wurde widerrufen oder ist abgelaufen. Von selbst läuft sie meist ab, wenn du LGTM etwa 30 Tage nicht öffnest.

Diese Anmeldung darf mehr, als LGTM verlangt hat, vielleicht wegen einer anderen App.
Dieser Anmeldung fehlt ein Recht, vielleicht hat eine andere App es geändert.
: Melde dich neu an. Passiert es öfter, [nimm eigene Client-IDs](#client-ids).
{: .says}

Gitea fragt noch einmal, ob LGTM mergen darf? Das ist in Ordnung. Es passiert, wenn du etwa 30 Tage nichts gemergt oder Touch ID oder Face ID neu eingerichtet hast.
</details>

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

3. Leg sie auf dem Server ab, im üblichen Docker-Image im Ordner `/data/gitea/public/.well-known/` im Container. Fehlt der Ordner, leg ihn an.

   Läuft Gitea anders, sieh dort nach, wo sie hingehört: Klick oben rechts auf dein Bild, dann **Administration > Konfiguration > Übersicht**. Bei „Benutzerdefinierter Root Pfad“ steht ein Ordner, und dort hinein gehört `public/.well-known/`. Einstellen kannst du da nichts.

4. Öffne `https://dein-gitea.example.com/.well-known/lgtm.json` im Browser. Siehst du den Inhalt, ist alles bereit. Einen Neustart braucht Gitea nicht.

Nach einer Änderung kann der Browser noch bis zu sechs Stunden den alten Inhalt zeigen.

Meldet LGTM „Die Einrichtung auf diesem Server hat einen Fehler.“, prüfe, ob die Datei vollständig ist und beide Client-IDs stimmen. Bei beiden Einträgen muss „Vertraulicher Client“ aus sein und die Adresse `http://127.0.0.1` stehen.

## Kommst du nicht weiter? {#more}

Öffne ein Issue auf [GitHub](https://github.com/KallistoX/lgtm/issues). Alle können es lesen, lass also Adressen, Namen privater Repositories und Bilder davon weg.

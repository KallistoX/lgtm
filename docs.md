---
title: "LGTM Help"
---
# LGTM Help

<nav class="toc" aria-label="On this page" markdown="1">
On this page

* TOC
{:toc}
</nav>

You need an iPhone with iOS 27.1 or later and a Gitea, version 28 or later, that you reach over `https://`. LGTM cannot use a Gitea in a subfolder yet, such as `example.com/gitea`.

## How to sign in {#sign-in}

Enter the address of your Gitea and tap “Continue”. If you then see “Set up for LGTM”, tap “Sign in”. That’s all.

Otherwise you have a choice:

|  | Automatic (Beta) | Your own client IDs |
| --- | --- | --- |
| Preparation | none | [create two entries in Gitea](#client-ids), once |
| Name Gitea shows | “Gitea App” and “git-credential-oauth” | the name you choose |
| Good if | you want to try LGTM | you use other programs with Gitea, or plan to keep using LGTM |

### Automatic (Beta)

Gitea comes with ready-made entries for a few programs, and LGTM uses two of them. That is why Gitea’s page does not say “LGTM”:

- **“Gitea App”** appears when you sign in. LGTM can then see who you are and read repositories, issues and [your activity](#overview). It appears once more when you change something in an issue or on a board for the first time. After that, LGTM may also change issues.
- **“git-credential-oauth”** appears when you merge for the first time or turn on “Merge on this device”. LGTM can then also write to repositories, because Gitea has no permission just for merging. LGTM uses it only to merge and to [update](#merging) a pull request, and every time only after Touch ID or Face ID.

It is a beta because these entries were not made for LGTM. If Gitea changes them, this way can stop working.

<details markdown="1">
<summary>If another program uses the same entries</summary>

Then your own client IDs are the better choice.

- **“Gitea App”:** Both programs share their permissions. If you allow the other program more, LGTM’s sign-in can do more for a while, too. LGTM does not use this and asks you to sign in again. The other way round, the other program can lose permissions when you sign in to LGTM.
- **“git-credential-oauth”:** The program of the same name signs Git in on your computer. From Gitea 28.1 on, both work side by side. With Gitea 28.0, only the one you allowed first works.
</details>

## Create your own client IDs {#client-ids}

You create two entries in Gitea, one for reading and one for merging. This way, the sign-in that LGTM uses all the time can never merge. Do it in the browser on your iPhone, then you can copy the client IDs and paste them into LGTM.

1. In Gitea, click your picture at the top right, then **Settings > Applications**.

   If you manage the Gitea, take **Site Administration > Integrations > Applications** from the same menu instead. The entries then belong to no single account.

2. Open “Create a new OAuth2 Application” and fill it in like this:

   | Field in Gitea | Value |
   | --- | --- |
   | Application Name | `LGTM` |
   | Redirect URIs | `http://127.0.0.1`, exactly like this. It means your iPhone itself. |
   | Confidential Client | **clear** the checkbox |
   | Skip authorization for public clients … | leave it **unchecked**. Otherwise every program with this client ID can get the same permissions without Gitea asking you. |

3. Click “Create Application” and copy the client ID. You do not need the client secret below it.

4. Create a second entry the same way, named `LGTM Merge`.

5. In LGTM, choose “Your own client IDs”, paste both and tap “Sign in”.

{% include shot.html name="signin" alt="Signing in with “Your own client IDs”: below it, one field for reading and one for merging" width="900" height="1309" lazy=true %}

Client IDs are not secret. You can give them to everyone who wants to use LGTM with this Gitea.

## Merging {#merging}

The first time you merge, Gitea asks you once whether LGTM may do that. After that, Touch ID or Face ID is enough, each time.

**“Merge anyway”** appears when a check that the branch does not require has failed or is still running. Gitea merges anyway then, and so does LGTM. Which check it is stands next to the button and once more at Touch ID. If a required check is missing or has failed, there is no button. You choose what is required in Gitea, in the settings of the repository under “Branches”. If a branch requires no checks, none of them stops a merge.

LGTM reads the pull request once more before merging. If a check has failed since then or something was added, it does not merge and shows you the new state first.

**“Update”** appears instead when a branch only accepts pull requests that are up to date and new commits have been added to it since. After Touch ID or Face ID, Gitea brings those commits into the pull request, and the checks run again. Look at the new state, then you can merge. Someone who does not manage the repository often only sees this button after Gitea has refused to merge once, because Gitea does not show them the rule.

**“Restart”** appears at a check that has failed, as soon as nothing in its run is still running. After Touch ID or Face ID, Gitea starts all failed jobs of that run again, with the same commit as before. What has passed stays as it is. There is no button at canceled checks and at checks of other services. Gitea decides whether you may restart checks: You need permission to change the Actions of the repository.

If you only want to look at pull requests, turn off “Merge on this device” in the settings.

## The overview {#overview}

- **Checks:** Under “After the merge” you see whether everything still works on the main branch of a repository. What failed stays there until it is fixed, what passed disappears after an hour. Tap a line to see its checks, with their steps and the error message. LGTM looks at up to 15 repositories in which something happened in the last three days. Under “Open PRs” are the pull requests whose checks are running.
- **Activity:** what you did last, and what others did in repositories you watch in Gitea. Tap a line to open what it is about.
- **Repos:** the five repositories in which something happened last. The others are under “All repos”.
- **Your activity:** one square for each day, for up to a year. The stronger the color, the more you did. Tap a day to see the number.

The numbers come from Gitea. It counts a merge several times, and it also counts what you did in repositories that you hide in LGTM. If the squares are missing, they are turned off on your Gitea.

### “Allow in Gitea” {#activity}

Do you see this button in the overview? Then you signed in before LGTM showed your activity, and Gitea has to ask you once.

1. First update LGTM on all your devices. An older LGTM would sign itself out.
2. Tap “Allow in Gitea” on one of them. This applies to all your devices.

Gitea has only one permission for this, and it would also let LGTM read the email addresses and settings of your account. LGTM never does that, and it cannot change anything with it.

With Gitea 28.0, this only works after you [revoke](#revoke) the entry and sign in again.

## Boards and issues {#boards}

In the overview, tap a repository under “Repos”. There you find its board, its issues and its open pull requests. To switch to another repository, tap the name at the top.

- **Board:** appears if the repository has an open one. If there are several, tap the name of the board to choose. You create boards in Gitea, where they are called projects.
- **Cards:** Tap one to read the whole text. If it is an open pull request, “Show PR” takes you to the page where you can also merge.
- **The board symbol in the overview:** At least one open issue of this repository is on a board.

Boards that belong to a person or an organization do not appear.

### Links and comments {#links}

Below the text of an issue or a pull request you see what belongs to it:

- **“Linked”:** the issues and pull requests that the title or the text mentions, and those that mention this one. If merging a pull request closes the issue, it says “Closes this issue”.
- **“Comments”:** the oldest first. On pull requests, reviews appear in between, for example “Approved” or “Changes requested”. Comments on single lines of code open in Gitea.

If a text mentions an issue or a pull request, for example with #12, tap it to read it in LGTM. All other links open the browser.

## Editing issues and boards {#editing}

- **Creating an issue:** Open the repository and tap the plus. Only the title is required. You can also choose labels, the board and its column. The issue goes to the bottom of that column. If you do not want it on a board, choose “No board”.
- **Formatting the text:** Gitea uses Markdown. While you write the description, a bar above the keyboard adds checkboxes, lists, headings, bold and code, so you do not have to know the characters. You see the finished text when you open the issue.
- **Changing title and text:** Touch and hold an issue and choose “Edit”, or open it and tap the three dots. If someone else has changed the same thing in the meantime, LGTM does not save. What you wrote stays, and “Now in Gitea” shows the other version. Tap “Save” again if you want to replace it. If you are interrupted while writing, your text is there again the next time you choose “Edit”. LGTM does not change the title and text of pull requests.
- **Closing an issue:** Swipe it to the left in the list. Or touch and hold it and choose “Close issue”, or open it and tap the three dots. Its card stays in its column, unless the board is set up in Gitea to move it (from version 29). “Reopen issue” is in the same place afterwards. LGTM does not close pull requests.
- **Ticking checkboxes:** Tap a checkbox in the text of an issue or an open pull request, for example in Renovate’s overview so that it opens a pull request. Tap again to take the tick away.
- **Moving cards:** Touch and hold a card, then drag it to where it belongs, also between two others or into another column. A line shows where it will go. If you only see one column, drop the card on the name of another one, then it goes to the top there. If you touch and hold without dragging, a menu opens with “Column”, “Move to top”, “Move up”, “Move down” and “Move to bottom”. In a long column, an exact place only works near the top or bottom, for about ten cards each. Further in, the card stays where it is, and from another column it goes to the top.
- **Commenting:** Tap “Comment” below the comments of an issue or a pull request. What you have written stays on your iPhone until you send or discard it. LGTM cannot change or delete comments.
- **Changing labels:** Touch and hold an issue and choose “Labels”, or open it and tap the three dots. You create labels in Gitea. Those that belong to an organization do not appear. On pull requests LGTM does not change labels, because they can start something there, for example a merge.

The first time, Gitea asks you once whether LGTM may change issues. After that it works without asking and without Touch ID or Face ID. Merging still needs it every time.

Do comments start something at your place, for example a bot? Then turn on “Send comments with …” in the settings. It names Touch ID or Face ID, whichever your iPhone has. LGTM then asks before each comment, and also when you turn it off again. This applies only to this iPhone.

If you do not want this, turn off “Edit issues and boards” in the settings. LGTM then gives the permission back, and Gitea may show its page for that. This applies to all your devices. If you turn it on again, Gitea asks right away.

This needs Gitea 28.1 or later. If you cannot change something, look under [If something does not work](#problems).

## Choose what you see {#repos}

For each repository, you choose under **Settings > Repos**:

- **“All PRs”**
- **“Only what concerns me”:** pull requests that you opened, that are assigned to you, that you or your team should review, or that you have already reviewed. Repositories in which you are not allowed to merge start like this.
- **“Hidden”:** The repository does not appear anywhere and is not loaded.

You find repositories there that have open pull requests or that you have already changed.

## Pull requests that merge automatically {#automatic}

Does a bot or another service merge some of your pull requests by itself? Then choose the label it uses under **Settings > Automatic**. These pull requests are collapsed under “Automatic” in the list, as long as nothing has failed.

LGTM does not merge anything by itself because of this. You can choose from the labels on open pull requests.

## Notifications {#notifications}

LGTM can tell you when a pull request is waiting for you. You turn this on under **Settings > Notifications**. A small program next to your Gitea sends the notifications, the [sender](#sender). You run it yourself.

Once it is running, you choose there what you want to hear about. For each reason you can also set:

- **“Delay”:** If it is settled by then, you get no notification.
- **“Labels”:** only pull requests with certain labels, or all except those.

You set sound, quiet hours and the preview on the Lock Screen in the iOS settings.

### What a notification says {#privacy}

Notifications are encrypted on their way to your iPhone. On the Lock Screen, everyone can read them. Under “Privacy” you choose how much they say, from “Neutral” to “Everything”. More about this in the [privacy policy](privacy.md#notifications).

### Set up the sender {#sender}

The sender looks for news in your Gitea and tells your iPhone. You run it yourself, on a machine with Docker or Podman that can reach your Gitea. It can only read there, and it opens no port.

1. Turn on notifications in LGTM, under **Settings > Notifications**.
2. Follow the [guide on GitHub](https://github.com/KallistoX/lgtm-notifier#set-up). It takes you through the access to Gitea and the start. If you use a coding agent, there is also a text you can give it.
3. At the end, the sender shows a QR code. In LGTM, open **Sender** under **Settings > Notifications**, tap “Pair a sender”, and scan it there. The camera app cannot use it.
4. Leave LGTM open. It takes about a minute until it says “Connected” and a notification tells you that everything is ready.

Only show the QR code to your own iPhone. It works once and for ten minutes. If you cannot scan it, copy the line below it and paste it in the same place.

It also works without a QR code: Tap “Share setup code” and put the code into a [file for the sender](https://github.com/KallistoX/lgtm-notifier#without-a-qr-code).

The buttons under **Sender**:

- **“Pair a sender”:** scans the QR code of your sender and hands over the setup code, encrypted.
- **“Share setup code”:** The sender needs this code to reach your iPhone. Treat it like a password: Anyone who has it can send notifications to your iPhone and see the names of your repositories.
- **“Create a new setup code”:** Do this if someone else has seen the code. The old one stops working right away, and your sender needs the new one: Pair it again, or replace the code in the file.
- **“Send a test notification”:** shows whether notifications reach your iPhone, even without a sender.

**Update the sender:** It does not update on its own. If LGTM says “The sender is out of date. Please update it.”, the sender still decides by older rules, and it can report a pull request as ready too early. This command [updates it](https://github.com/KallistoX/lgtm-notifier#update-move-and-remove):

```bash
docker compose pull && docker compose up -d
```

## If something does not work {#problems}

What is happening? Inside you find the messages LGTM shows, and what helps.

<details markdown="1">
<summary>LGTM cannot reach your Gitea</summary>

Gitea cannot be reached. Is the VPN on?
: Check the address. Some servers can only be reached at home or over a VPN.

  If your Gitea uses a certificate you issued yourself, your iPhone has to trust it. A browser lets you skip the warning, LGTM does not.

LGTM has no network access.
: Check that your iPhone is online. If your Gitea is at home, allow LGTM to access the local network in the iOS settings.

This is not a server address.
: Enter only the name of the server, with a port if needed. Addresses with `http://` and subfolders do not work.

Gitea responded with …
: Usually there is no Gitea at this address, or another sign-in sits in front of it. LGTM needs to reach Gitea directly.
{: .says}

</details>
<details markdown="1">
<summary>You cannot sign in</summary>

Automatic does not work here.
: This Gitea is older than version 28, or its “Gitea App” entry is turned off. From version 28 on, [use your own client IDs](#client-ids).

You are not signed in. If you saw an error in the window, it came from Gitea.
: The window closed before you gave your permission. Tap “Sign in” again.

This Gitea does not allow apps to sign in.
: Sign-in over OAuth2 is turned off, or a firewall or another sign-in in front of the Gitea stops LGTM. Only the person who runs the Gitea can change that.

Another app already uses “…” with different permissions.
: This only happens with Gitea 28.0. [Use your own client IDs](#client-ids), then the other app stays signed in. Or [revoke](#revoke) the entry, which signs the other app out.

  If you only see this when merging, sign out of LGTM first to choose again.

The setup on this server has an error.
: Only the person who runs the Gitea can fix this, see [Set it up for everyone on the server](#server). If you only see it when merging, the client ID for merging is wrong.
{: .says}

</details>
<details markdown="1">
<summary>LGTM does not accept your client IDs</summary>

This Gitea does not know this client ID.
: Copy the client ID from Gitea again. Also check the address of the server.

“Confidential Client” is turned on for this entry.
: Click “Edit” next to the entry in Gitea, clear the checkbox and save.

This entry is missing the address http://127.0.0.1.
: Add it in Gitea under “Redirect URIs”, without a port and with nothing after it. `localhost` does not work.

This needs two entries of your own.
: You pasted the same client ID twice, or one that comes with Gitea. Those are marked “Locked” in Gitea.
{: .says}

</details>
<details markdown="1">
<summary>You cannot merge</summary>

Required checks unknown
: LGTM could not read the rules of this repository. Refresh the list. If that does not help, merge in Gitea.

You are not allowed to merge here
: On this branch, Gitea only lets certain people merge. Ask someone who manages the repository.

Protected files unknown
: Gitea shows these files only to people who manage the repository. You can still merge. If the pull request changes one of them, Gitea refuses and nothing is merged.

Merging is not set up on this server yet.
: The setup on the server has no entry for merging. Only the person who runs the Gitea can add it, see [Set it up for everyone on the server](#server).

This Gitea does not offer the entry “git-credential-oauth”.
: Reading works, but the entry for merging is turned off. Sign out of LGTM and [use your own client IDs](#client-ids).

The permission to merge no longer matches what LGTM needs, perhaps because of another app.
: Another program changed the permissions of the entry. Nothing was changed. Try again and give your permission in Gitea again.

Not up to date
: This branch only accepts pull requests that contain all of its commits. Tap [“Update”](#merging). If the button is missing, there are new changes to look at first, or “Merge on this device” is turned off.

You are not allowed to update this branch.
: Gitea only lets people update it who can write to the branch of the pull request. Ask whoever opened it.

You are not allowed to restart checks here.
: Gitea only lets people do this who can change the Actions of the repository. Being allowed to merge is not enough. Ask whoever manages the repository.

This check belongs to the default branch. LGTM does not restart it.
: The commit is on the default branch too, and the check comes from there. Restart it in Gitea if you want to.

It conflicts with the target branch. Nothing was changed.
: LGTM cannot resolve conflicts. Resolve it on a computer.
{: .says}

</details>
<details markdown="1">
<summary>You cannot change an issue or a board</summary>

Nothing happens when you tap a checkbox, no menu opens on a card, or the plus or “Comment” is missing? Then the repository is archived or “Edit issues and boards” is turned off in the settings. The plus is also missing if issues are turned off for the repository in Gitea. Checkboxes also stay as they are if the pull request is already closed or your Gitea is too old.

This only works from Gitea 28.1 on.
This Gitea is too old for this.
: Only the person who runs the Gitea can update it. Until then, change it in Gitea.

You are not allowed to change this.
: Gitea only lets you change your own issues and pull requests, and those in repositories you can write to.

The text has changed in the meantime. Nothing was overwritten.
: Someone else was faster. LGTM now shows the new text, tap again.

This board is closed.
: You can open it again in Gitea, under projects.

The board has changed in the meantime. This card or its column is no longer there.
: Someone took the card off the board or deleted the column. LGTM loads the board again.

It stopped halfway. The cards may now be in a different order.
: LGTM could not move all the cards it had to, for example because the connection broke off. It loads the board again, then you can put the card in its place. No other card has left its column.

This label no longer exists.
: Someone deleted it in Gitea. LGTM loads the labels again.

This board no longer exists.
: Someone deleted it while you were writing. Nothing was created. Choose another board, your text is still there.

Created, but not complete
: The issue is in Gitea, so do not create it again. LGTM says what is missing. Labels and boards are only for people who can write to the repository. If only the column is wrong, move the card.

The connection dropped. Your text is still here, please try again.
: LGTM first checks whether the issue or the comment did arrive after all. In rare cases Gitea takes longer than that, then it is there twice.

The first attempt did arrive, as #…. What you have changed since then is still here.
: The issue exists with your earlier text. Cancel, or tap “Create” again if you want a second one.

The first attempt did arrive. What you have changed since then is still here.
: The comment is in Gitea with your earlier text. Cancel, or tap “Send” again if you want a second one.

This discussion is locked.
: Someone locked it in Gitea. Only people who can write to the repository can still comment. Your text is still there.

It depends on an issue that is still open.
: Close the other one first. You see in Gitea which one it is.
{: .says}

</details>
<details markdown="1">
<summary>You have to sign in or agree again</summary>

Please sign in again.
: The sign-in was revoked or has expired. It usually expires if you do not open LGTM for about 30 days.

This sign-in can do more than LGTM asked for, perhaps because of another app.
This sign-in is missing a permission, perhaps because another app changed it.
: Sign in again. If it keeps happening, [use your own client IDs](#client-ids).
{: .says}

Gitea asks again whether LGTM may merge? This is fine. It happens if you have not merged anything for about 30 days or have set up Touch ID or Face ID again.
</details>

## Revoke access {#revoke}

“Sign out” in LGTM only removes the sign-in from your iPhone. To end it completely, go to Gitea. If you have lost your iPhone, do this right away on another device.

1. Click your picture at the top right, then **Settings > Applications**.
2. Find LGTM’s entries under “Authorized OAuth2 Applications”. If you signed in automatically, they are called “Gitea App” and “git-credential-oauth”.
3. Click “Revoke” on both. This takes effect immediately, also for other programs that use the same entry.

## Set it up for everyone on the server {#server}

If you run the Gitea, you can store the client IDs on the server. Then nobody has to choose or type anything.

1. [Create the two entries](#client-ids) under **Site Administration > Integrations > Applications**.

2. Write a file `lgtm.json` with both client IDs:

   ```json
   {
     "client_id": "client ID of LGTM",
     "merge_client_id": "client ID of LGTM Merge"
   }
   ```

3. Put it on the server, in the usual Docker image in the folder `/data/gitea/public/.well-known/` inside the container. Create the folder if it does not exist.

   With another setup, look up the right place in Gitea: click your picture at the top right, then **Site Administration > Configuration > Summary**. “Custom File Root Path” shows a folder, and `public/.well-known/` belongs inside it. You cannot change anything there.

4. Open `https://your-gitea.example.com/.well-known/lgtm.json` in a browser. If you see the content, everything is ready. Gitea does not need a restart.

After a change, the browser can show the old content for up to six hours.

If LGTM says “The setup on this server has an error.”, check that the file is complete and both client IDs are correct. Both entries need “Confidential Client” turned off and the address `http://127.0.0.1`.

## Still stuck? {#more}

Open an issue on [GitHub](https://github.com/KallistoX/lgtm/issues). Everyone can read it, so leave out addresses, names of private repositories and screenshots that show them.

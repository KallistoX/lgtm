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

- **“Gitea App”** appears when you sign in. LGTM can then see who you are and read repositories and issues, nothing else.
- **“git-credential-oauth”** appears when you merge for the first time or turn on “Merge on this device”. LGTM can then also write to repositories, because Gitea has no permission just for merging. LGTM uses it only to merge, and every time only after Touch ID or Face ID.

It is a beta because these entries were not made for LGTM. If Gitea changes them, this way can stop working.

<details markdown="1">
<summary>If another program uses the same entries</summary>

Then your own client IDs are the better choice.

- **“Gitea App”:** Both programs share their permissions. If you allow the other program more, LGTM’s sign-in can do more for a while, too. LGTM does not use this and asks you to sign in again. The other way round, the other program can lose permissions when you sign in to LGTM.
- **“git-credential-oauth”:** The program of the same name signs Git in on your computer. From Gitea 28.1 on, both work side by side. With Gitea 28.0, only the one you allowed first works.
</details>

## Create your own client IDs {#client-ids}

You create two entries in Gitea, one for reading and one for merging. This way, the sign-in that LGTM uses all the time cannot change anything. Do it in the browser on your iPhone, then you can copy the client IDs and paste them into LGTM.

1. In Gitea, click your picture at the top right, then **Settings > Applications**.

   If you manage the Gitea, take **Site Administration > Integrations > Applications** instead. The entries then belong to no single account.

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

## If something does not work {#problems}

Tap the message that LGTM shows you.

### Reaching your Gitea

<details markdown="1">
<summary>This is not a server address. …</summary>

Enter only the name of the server, with a port if needed. Addresses with `http://` and subfolders do not work.
</details>
<details markdown="1">
<summary>Gitea cannot be reached. Is the VPN on?</summary>

Check the address. Some servers can only be reached at home or over a VPN.

If your Gitea uses a certificate you issued yourself, your iPhone has to trust it. A browser lets you skip the warning, LGTM does not.
</details>
<details markdown="1">
<summary>LGTM has no network access. …</summary>

Check that your iPhone is online. If your Gitea is at home, allow LGTM to access the local network in the iOS settings.
</details>
<details markdown="1">
<summary>Gitea responded with …</summary>

Usually there is no Gitea at this address, or another sign-in sits in front of it. LGTM needs to reach Gitea directly.
</details>

### Signing in

<details markdown="1">
<summary>Automatic does not work here.</summary>

This Gitea is older than version 28, or its “Gitea App” entry is turned off. From version 28 on, [use your own client IDs](#client-ids).
</details>
<details markdown="1">
<summary>This Gitea does not allow apps to sign in. …</summary>

Sign-in over OAuth2 is turned off, or a firewall or another sign-in in front of the Gitea stops LGTM. Only the person who runs the Gitea can change that.
</details>
<details markdown="1">
<summary>Another app already uses “…” with different permissions. …</summary>

This only happens with Gitea 28.0. You have two ways out:

- [Use your own client IDs](#client-ids). The other app stays signed in.
- [Revoke](#revoke) the entry. This signs the other app out.

If you only see this when merging, sign out of LGTM first to choose again.
</details>
<details markdown="1">
<summary>The setup on this server has an error.</summary>

Only the person who runs the Gitea can fix this, see [Set it up for everyone on the server](#server). If you only see it when merging, the client ID for merging is wrong.
</details>
<details markdown="1">
<summary>You are not signed in. If you saw an error in the window, it came from Gitea.</summary>

The window closed before you gave your permission. Tap “Sign in” again.
</details>
<details markdown="1">
<summary>Please sign in again.</summary>

The sign-in was revoked or has expired. It usually expires if you do not open LGTM for about 30 days.
</details>
<details markdown="1">
<summary>This sign-in can do more than LGTM asked for, …<br>This sign-in is missing a permission, …</summary>

Another program changed the permissions of the entry. Sign in again. If it keeps happening, [use your own client IDs](#client-ids).
</details>

### Your own client IDs

<details markdown="1">
<summary>This Gitea does not know this client ID.</summary>

Copy the client ID from Gitea again. Also check the address of the server.
</details>
<details markdown="1">
<summary>“Confidential Client” is turned on for this entry.</summary>

Click “Edit” next to the entry in Gitea, clear the checkbox and save.
</details>
<details markdown="1">
<summary>This entry is missing the address http://127.0.0.1.</summary>

Add it in Gitea under “Redirect URIs”, without a port and with nothing after it. `localhost` does not work.
</details>
<details markdown="1">
<summary>This needs two entries of your own.</summary>

You pasted the same client ID twice, or one that comes with Gitea. Those are marked “Locked” in Gitea.
</details>

### Merging

<details markdown="1">
<summary>Required checks unknown</summary>

You do not manage this repository, and LGTM cannot read its rules yet. Until then, merge in Gitea.
</details>
<details markdown="1">
<summary>Merging is not set up on this server yet.</summary>

The setup on the server has no entry for merging. Only the person who runs the Gitea can add it, see [Set it up for everyone on the server](#server).
</details>
<details markdown="1">
<summary>This Gitea does not offer the entry “git-credential-oauth”. …</summary>

Reading works, but the entry for merging is turned off. Sign out of LGTM and [use your own client IDs](#client-ids).
</details>
<details markdown="1">
<summary>The permission to merge no longer matches what LGTM needs, …</summary>

Another program changed the permissions of the entry. Nothing was merged. Merge again and give your permission in Gitea again.
</details>

Gitea asks again whether LGTM may merge? This is fine. It happens if you have not merged anything for about 30 days or have set up Touch ID or Face ID again.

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

3. Put it in the folder `public/.well-known/`, in the usual Docker image `/data/gitea/public/.well-known/`. Create the folder if it does not exist.

   With another setup, `public` belongs inside the folder Gitea shows as “Custom File Root Path” under **Site Administration > Configuration > Summary**.

4. Open `https://your-gitea.example.com/.well-known/lgtm.json` in a browser. If you see the content, everything is ready. Gitea does not need a restart.

After a change, the browser can show the old content for up to six hours.

If LGTM says “The setup on this server has an error.”, check that the file is complete and both client IDs are correct. Both entries need “Confidential Client” turned off and the address `http://127.0.0.1`.

## Still stuck? {#more}

Open an issue on [GitHub](https://github.com/KallistoX/lgtm/issues). Everyone can read it, so leave out addresses, names of private repositories and screenshots that show them.

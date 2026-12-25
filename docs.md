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
| Preparation | none | create two entries in Gitea, once |
| Name Gitea shows | “Gitea App” and “git-credential-oauth” | the name you choose |
| Good if | you want to try LGTM | you use other programs with Gitea, or plan to keep using LGTM |

### Automatic (Beta)

Gitea comes with ready-made entries for a few programs. LGTM uses two of them. That is why Gitea’s page does not say “LGTM”:

- **“Gitea App”** appears when you sign in. It lets LGTM see who you are and read repositories and issues, nothing else.
- **“git-credential-oauth”** appears when you merge for the first time or turn on “Merge on this device” in the settings. It also lets LGTM write to repositories, because Gitea has no permission just for merging. LGTM uses it only to merge, and every time only after Touch ID or Face ID.

**When your own client IDs are the better choice:** if another program uses one of these entries.

- **“Gitea App”:** Both programs share their permissions. If you allow the other program more, LGTM’s sign-in can do more for a while, too. LGTM does not use this and asks you to sign in again as soon as it notices. The other way round, the other program can lose permissions when you sign in to LGTM.
- **“git-credential-oauth”:** The program of the same name signs Git in on your computer. From Gitea 28.1 on, both work side by side. LGTM checks the permissions before every merge and merges nothing if they are wrong. With Gitea 28.0, only one of the two works: the one you allowed first.

**What “Beta” means:** This way works, but the entries were not made for LGTM. If Gitea changes them, it can stop working.

## Create your own client IDs {#client-ids}

You create two entries in Gitea, one for reading and one for merging. This way, the sign-in that LGTM uses all the time cannot change anything.

The easiest way is in the browser on your iPhone. Then you can copy the client IDs and paste them into LGTM.

**1. Open the page for applications.**

- If you manage the Gitea: click your picture at the top right, then **Site Administration > Integrations > Applications**. The entries then belong to no single account.
- Otherwise: click your picture at the top right, then **Settings > Applications**. The entries then belong to your account.

**2. Open “Create a new OAuth2 Application” and fill it in like this:**

| Field in Gitea | Value |
| --- | --- |
| Application Name | `LGTM` |
| Redirect URIs | `http://127.0.0.1` |
| Confidential Client | **clear** the checkbox |
| Skip authorization for public clients … | leave it **unchecked** |

Enter the address exactly like this, even though your Gitea has a different one. It means your iPhone itself.

**3. Click “Create Application” and copy the client ID.** You do not need the client secret below it.

**4. Create a second entry the same way,** named `LGTM Merge`.

**5. In LGTM, choose “Your own client IDs”,** paste both and tap “Sign in”.

{% include shot.html name="signin" alt="Signing in with “Your own client IDs”: below it, one field for reading and one for merging" width="900" height="1309" lazy=true %}

Client IDs are not secret. You can give them to everyone who wants to use LGTM with this Gitea.

**Why the last checkbox must stay off:** Otherwise, once you have given your permission, every program with this client ID gets the same permissions without Gitea asking you.

## If something does not work {#problems}

### When you sign in

Automatic does not work here.
: This Gitea has no “Gitea App” entry. It is older than version 28, or the entry is turned off. From version 28 on, use your own client IDs.

This Gitea does not know this client ID.
: Copy the client ID from Gitea again. Also check the address of the server.

“Confidential Client” is turned on for this entry.
: Click “Edit” next to the entry in Gitea, clear the checkbox and save.

This entry is missing the address http://127.0.0.1.
: Add it in Gitea under “Redirect URIs”, without a port and with nothing after it. `localhost` does not work.

This needs two entries of your own.
: You pasted the same client ID twice, or one that comes with Gitea. Those are marked “Locked” in Gitea.

The setup on this server has an error.
: Only the person who runs the Gitea can fix this: see [Set it up for everyone on the server](#server).

This Gitea does not allow apps to sign in. …
: Sign-in over OAuth2 is turned off, or a firewall or another sign-in in front of the Gitea stops LGTM. Only the person who runs the Gitea can change that.

Another app already uses “…” with different permissions. …
: This only happens with Gitea 28.0. Either you [revoke](#revoke) the entry, which signs the other app out. Or you use your own client IDs, and the other app stays signed in. If you only see this when merging, sign out of LGTM first and choose again at the start.

This is not a server address. …
: Enter only the name of the server, with a port if needed. Addresses with `http://` and subfolders do not work.

Gitea cannot be reached. Is the VPN on?
: Check the address. Some servers can only be reached at home or over a VPN. If your Gitea uses a certificate you issued yourself, your iPhone has to trust it. A browser lets you skip the warning, LGTM does not.

LGTM has no network access. …
: Check that your iPhone is online, for example that Airplane Mode is off. If your Gitea is at home, allow LGTM to access the local network in the iOS settings.

Gitea responded with …
: A number follows. Usually there is no Gitea at this address, or another sign-in sits in front of it. LGTM needs to reach Gitea directly.

You are not signed in. If you saw an error in the window, it came from Gitea.
: The window closed before you gave your permission. Tap “Sign in” again.
{: .says}

### When you merge

Nothing, but Gitea asks again whether LGTM may merge
: This is fine. It happens if you have not merged anything for about 30 days or have set up Touch ID or Face ID again.

The permission to merge no longer matches what LGTM needs, …
: Another program changed the permissions of the entry. Nothing was merged. Merge again and give your permission in Gitea again.

This Gitea does not offer the entry “git-credential-oauth”. …
: Reading works, but the entry for merging is turned off. Sign out of LGTM and use your own client IDs.

Merging is not set up on this server yet.
: The setup on the server has no entry for merging: see [Set it up for everyone on the server](#server).

The setup on this server has an error.
: If you only see this when merging, the client ID for merging on the server is wrong: see [Set it up for everyone on the server](#server).

Required checks unknown
: You do not manage this repository. LGTM cannot read its rules yet and shows no button to merge. Until then, merge in Gitea.
{: .says}

### Later

Please sign in again.
: The sign-in has expired or was revoked. It usually expires if you do not open LGTM for about 30 days.

This sign-in can do more than LGTM asked for, …
: Another program changed the permissions of the entry. Sign in again. If it keeps happening, use your own client IDs.

This sign-in is missing a permission, …
: The same applies here.
{: .says}

## Revoke access {#revoke}

“Sign out” in LGTM only removes the sign-in from your iPhone. To end it completely, go to Gitea:

1. Click your picture at the top right, then **Settings > Applications**.
2. Find LGTM’s entries under “Authorized OAuth2 Applications”. If you signed in automatically, they are called “Gitea App” and “git-credential-oauth”.
3. Click “Revoke” on both. This takes effect immediately.

If another program uses the same entry, it is signed out as well. If you have lost your iPhone, do this right away on another device.

## Set it up for everyone on the server {#server}

If you run the Gitea, you can store the client IDs on the server. Then nobody has to choose or type anything.

1. Create the two entries as described above, under **Site Administration > Integrations > Applications**.

2. Write a file `lgtm.json` with both client IDs:

   ```json
   {
     "client_id": "client ID of LGTM",
     "merge_client_id": "client ID of LGTM Merge"
   }
   ```

3. Put it in the folder `public/.well-known/`. This folder belongs inside the one Gitea shows as “Custom File Root Path” under **Site Administration > Configuration > Summary**. Create it if it does not exist. In the usual Docker image it is `/data/gitea/public/.well-known/`.

4. Open `https://your-gitea.example.com/.well-known/lgtm.json` in a browser. If you see the content, everything is ready. Gitea does not need a restart.

After a change, the browser can show the old content for up to six hours.

If LGTM says “The setup on this server has an error.”, check that the file is complete, that both client IDs are correct, and that both entries have “Confidential Client” turned off and `http://127.0.0.1` entered.

## Still stuck? {#more}

Open an issue on [GitHub](https://github.com/KallistoX/lgtm/issues). Everyone can read it, so leave out addresses, names of private repositories and screenshots that show them.

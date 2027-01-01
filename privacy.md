---
title: "Privacy · LGTM"
---
# Privacy

LGTM has no account with us, no ads and no tracking. The person responsible is named in the [imprint](imprint.md).

## The app

LGTM loads your pull requests, repos, issues, boards and activity directly from your own Gitea. Your sign-in never passes through a server of ours. The same goes for their content, except for what a notification contains, and that is encrypted.

To show your activity, LGTM needs a permission that would also let it read the email addresses and settings of your Gitea account. LGTM never loads them.

Your sign-in is stored in the keychain of your iPhone, your settings in the app. The sign-in for merging can only be read after Touch ID or Face ID. The other one can only read at first. If you create, change or close an issue, write a comment, tick a checkbox, move a card or change a label and allow it in Gitea, it can also change issues and pull requests from then on, without Touch ID or Face ID, but not merge. You can take that back in the settings. Signing out removes the sign-in from your iPhone. What you chose for repos, labels and notifications stays there until you delete the app, so that you find it again when you come back. Another account does not see it.

An issue or a comment that you are writing is stored in the app until you create, save, send or discard it, so that nothing is lost. Signing out deletes it as well.

## Notifications {#notifications}

This section only applies if you turn notifications on in LGTM.

Notifications arrive through a server of ours and through Apple. Their content is encrypted, and only your iPhone can read it. Our server stores:

- the identifier Apple uses to reach your device
- a check value of your delivery address
- when your iPhone last registered, and on which day the app and the sender last got in touch
- how many notifications arrived on the last day
- your notification settings and the state of the sender, both encrypted, we cannot read them

The sender is the program you run yourself. Your settings include names of repos and labels, the state of the sender includes your account name and the labels in your Gitea. Only someone with your setup code can read them. Their length is always the same, so we cannot even tell how many repos you have.

**Pairing by QR code:** If you pair the sender by scanning its code, your setup code passes through our server once. It is encrypted, and only your sender can read it. It is only kept in memory and is gone after about 10 minutes at most. The camera picture stays on your iPhone.

They contain neither your sign-in nor the address of your Gitea. Our server does not store that address or the content of a notification anywhere else either.

**How long:** Turning notifications off in LGTM or signing out deletes this entry and everything in it right away. If LGTM cannot reach our server at that moment, it tries again the next time you open it. If you turn notifications off in the iOS settings, the entry is also deleted the next time you open LGTM. A new setup code replaces the old entry.

**If you delete the app,** the entry stays for now, because iOS does not tell us about it. We learn it from Apple with one of the next notifications and then delete the identifier of your device. The rest follows 90 days after the app last got in touch. If no more notifications come at all, everything is deleted after 180 days.

Encrypted backups keep a deleted entry for up to about four months. If we have to restore a backup, the entry can become active again. If we block a device or a delivery address because of misuse, we keep a check value of it so that the block stays in place.

**Internet addresses:** Our server does not log successful requests. It logs rejected ones, including the internet address, for 14 days to fend off attacks. Addresses that attack the server are blocked and may be reported to CrowdSec, the provider of our protection software. To limit misuse, the server also keeps addresses in memory for about an hour.

The server is run by Hetzner in Helsinki, Finland. Apple delivers the notifications and receives your device identifier for this. Apple’s own [privacy policy](https://www.apple.com/legal/privacy/) applies there.

We process this data to deliver the notifications you turned on (Art. 6(1)(b) GDPR) and to keep the server secure (Art. 6(1)(f) GDPR).

## TestFlight

LGTM comes through Apple’s TestFlight. If LGTM crashes or you send feedback, Apple passes the report on to us. It can contain details about your device and what you wrote, and for invited testers also the name and email address. We only use it to find bugs.

## This website

This website sets no cookies, counts no visitors and loads nothing from other providers. It is hosted on GitHub Pages. GitHub stores the internet addresses of visitors for security, see GitHub’s [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). We rely on our interest in a secure website for this (Art. 6(1)(f) GDPR).

## Questions and bugs

If you open an issue on GitHub, everyone can read it. If you write us an email, we use your address and message only to answer you.

## Your rights

You can ask us which data we store about you, and have it corrected or deleted. You can also object to its use or have it restricted, and complain to a data protection authority (Art. 15 to 21 and 77 GDPR). Write to the address in the [imprint](imprint.md). Our server does not know your name. To find your entry, we need details from your iPhone, so deleting it yourself by turning notifications off is easiest.

Last updated: December 28, 2026

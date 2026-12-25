---
layout: home
title: "LGTM: unofficial Gitea app for iPhone"
heading: Unofficial Gitea app for iPhone
lead: See which pull requests are waiting for you, check what changed, and merge with Touch ID or Face ID.
button: Read the help
list_alt: The list of pull requests, with the ones waiting for you at the top
open_alt: The list of pull requests next to an open one, on an unfolded iPhone
---
## What you need

iOS 27.1 or later and your own Gitea, version 28 or later. LGTM is still being tested and comes through TestFlight. You can look at sample data in the app without signing in.

## Where your data goes

LGTM loads your pull requests directly from your Gitea, with no server of ours in between. Only notifications take a different path: if you turn them on, they travel encrypted through a server of ours and through Apple. For this, our server stores the identifier Apple uses to reach your device. [More on privacy](privacy.md)

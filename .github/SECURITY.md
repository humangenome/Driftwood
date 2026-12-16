# Security Policy

## Reporting a vulnerability

Report privately through GitHub's private vulnerability reporting:

**https://github.com/HumanGenome/Driftwood/security/advisories/new**

There is no security email address for this project. Please don't open a public issue for a vulnerability.

## What this repo is

This repo publishes the Windows app players install, and its documentation. The server has its own policy at [DriftwoodServer](https://github.com/HumanGenome/DriftwoodServer/security/policy).

## In scope

- Anything that lets a published Driftwood download be replaced, spoofed or downgraded: the
  installer, the auto-update package, or the signed update manifest the app polls.
- Signature or version checks in the app's updater that can be bypassed, including an update the
  app accepts without checking its signature against the key built into the app.
- Anything a hostile server can do to the PC of a player who adds its address or connects to it.
- Local privilege escalation through the installer, or through a path the app writes.

## Out of scope

- Cheating, item duplication or other in-game exploits in How to Fish itself. Report those to the
  game's developer.
- Vulnerabilities in the game's own code, in BepInEx, or in Avalonia. Report those upstream.
- A server operator doing anything they like to their own server.
- Denial of service against a server you have been given the address of.

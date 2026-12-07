---
id: "mp-20261207-bc2e9d0257"
kind: "episode"
title: "Public SSH forwarding verified; intermittent pre-banner closes also reproduced locally"
scope: "project"
status: "approved"
created_at: "2026-12-07T16:50:19.047611Z"
author: "Kilo"
confidence: 1.0
approved_at: "2026-12-07T16:50:19.061743Z"
reviewer: "Kilo"
source_refs:
  - "live ssh and ssh-keyscan probes on 2026-12-07; docker ps; runtime events.jsonl metadata; FunnyPot/Program.cs:383-385"
tags:
  - "ssh"
  - "deployment"
---

# Public SSH forwarding verified; intermittent pre-banner closes also reproduced locally

From the host on the LAN, the WAN port 22 completed a key scan with the honeypot banner and matching local RSA key prefix; the application logged the router-sourced session at the same instant. Prior WAN probes and multiple direct host port 22722 probes accepted TCP then closed before the banner. Local port 22 returned the distinct host OpenSSH banner. The public forwarding path is functional from the LAN at least intermittently; off-LAN behavior and precise cause of closures were not verified. Health checks the SSH readiness flag, not negotiation.

---
id: "mp-20261207-7ab454bd00"
kind: "episode"
title: "Fixed delayed SSH slot release after peer EOF"
scope: "project"
status: "approved"
created_at: "2026-12-07T16:56:23.186911Z"
author: "Kilo"
confidence: 1.0
approved_at: "2026-12-07T16:56:23.200946Z"
reviewer: "Kilo"
supersedes: "mp-20261207-bc2e9d0257"
source_refs:
  - "FunnyPot/Program.cs; FunnyPot.Tests/UnitTests.cs; live SSH application logs; isolated and deployed Docker probes"
tags:
  - "ssh"
  - "deployment"
---

# Fixed delayed SSH slot release after peer EOF

Live app logs confirmed capacity rejections because MAX_SESSIONS=1 and FxSsh 1.3.0 retained the transport for about 30 seconds after some EOFs. Added a bounded non-consuming EOF check and idempotent cleanup; retained the configured cap. The loopback regression, all 201 .NET tests, eight consecutive reconnects 450ms apart in isolated Docker, and three post-deploy authentication-stage probes to the public address from inside the LAN passed. Recreated the app container and verified the original SSH host key hash was preserved. Off-LAN access not independently verified.

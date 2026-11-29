---
id: "mp-20261129-d8316922f4"
kind: "decision"
title: "Stable Origin Vectors hover and inline Attack Mind Map replies"
scope: "project"
status: "approved"
created_at: "2026-11-29T12:46:55.327542Z"
author: "Forge"
confidence: 0.99
approved_at: "2026-11-29T12:46:55.337681Z"
reviewer: "Forge"
source_refs:
  - "frontend-main/index.html"
  - "scripts/test-ollama-frontend.mjs"
tags:
  - "frontend"
---

# Stable Origin Vectors hover and inline Attack Mind Map replies

Origin Vectors highlights stationary dots and uses a dedicated fixed SVG circle for pointer hit-testing; lines, labels, and visual dots do not receive pointer events. Attack Mind Map reply cards show a bounded escaped preview of the paired captured output, distinguish empty from unrecorded responses, and retain complete escaped output in the inspector. Verified by the Node dashboard regression suite and diff checks. Browser replay was unavailable because Chrome is not installed. Changes are local, not deployed.

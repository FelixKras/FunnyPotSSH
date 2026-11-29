---
id: "mp-20261129-24350dfa79"
kind: "decision"
title: "Origin Vectors and Attack Mind Map reply fixes deployed"
scope: "project"
status: "approved"
created_at: "2026-11-29T12:50:28.793199Z"
author: "Forge"
confidence: 1.0
approved_at: "2026-11-29T12:50:28.801211Z"
reviewer: "Forge"
supersedes: "mp-20261129-d8316922f4"
source_refs:
  - "frontend-main commit d54f8a97"
  - "https://felixkras.github.io/FunnyPot.ai/"
  - "scripts/test-ollama-frontend.mjs"
tags:
  - "frontend"
  - "deployment"
---

# Origin Vectors and Attack Mind Map reply fixes deployed

Origin Vectors uses a fixed SVG hit area and highlights markers without moving or pulsing. Attack Mind Map reply cards show a bounded escaped preview of paired captured output, distinguish empty output from missing replies, and retain complete escaped output in the inspector. The Node frontend suite passed. Frontend main commit d54f8a97 was pushed and deployed via GitHub Pages; a cache-busted request returned HTTP 200 and the exact committed index.html bytes (SHA-256 1d53464bfb367e67043ccff0128a9a5ff297cf7a2b2ca0a733e063ec58c7d6a9). This was a frontend-only release; no backend rebuild or restart. Browser interaction replay was unavailable because Chrome is not installed.

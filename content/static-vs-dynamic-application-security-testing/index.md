---
title: Static Vs Dynamic Application Security Testing
date: 2026-12-20T09:57:45+00:00
draft: false
tags:
  - Tech
language: en
---
In security testing, Static Application Security Testing (SAST) is scanning the source code before the app runs while the Dynamic attacks a live, running application from outside to find exploitable flaws. SAST focus on code content of the application, which is a white-box testing. In SDLC, SAST is performed early in the development process and at code level, while DAST is performed during QA-testing, staging, or production. 

Stuff that are tested in SAST includes insecure coding patterns, logic/data-flow flaws, and hardcoded secrets. In DAST, something like runtime misconfigurations, exposed endpoints, auth/session issues are checked.

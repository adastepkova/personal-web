---
layout: page
title: Re3ver
description: A software verifier that integrates program reversing with symbolic execution.
img:
importance: 2
category: projects
---

Re3ver (pronounced *retriever*) is a software verification tool that reverses programs before their verification. This makes it easier to reason about safe programs where the reason for safety is close to the error locations. The tool is composed of two main components: [Reverser](/projects/reverser), which reverses programs, and the verification framework [Symbiotic](https://staticafi.github.io/symbiotic/index.html), which wraps Reverser and provides the remaining functionality, including verification with symbolic execution.

Re3ver participated in the International Competition on Software Verification [SV-COMP 2026](https://sv-comp.sosy-lab.org/2026/). You can read more about the implemented technique in the short paper [Re3ver: Reverse and Verify (Competition Contribution)](https://doi.org/10.1007/978-3-032-22749-2_32).
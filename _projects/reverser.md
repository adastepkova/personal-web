---
layout: page
title: Reverser
description: A tool for reversing LLVM IR programs for error reachability analysis.
img: 
importance: 1
category: projects
---

Reverser is a tool for that reverses LLVM IR programs to enable backward-style analysis using standard forward verification techniques. It takes a program in LLVM IR and produces a new version where execution conceptually starts from error locations and proceeds toward the original entry point. The transformation guarantees that the reversed program is safe if and only if the original program is safe, and makes it easier to reason about safe programs where the reason for safety is close to the error locations.

Reverser is a standalone tool that can be integrated with virtually any verifier that accepts LLVM IR on input. In particular, we integrated it with the verification framework [Symbiotic](https://staticafi.github.io/symbiotic/index.html) to create the software verifier [Re3ver](/projects/re3ver). 

The tool is written in C++ over the LLVM library and available at [GitLab](https://gitlab.fi.muni.cz/xstepkov/reverser). You can read more about the implemented technique in our short paper [Re3ver: Reverse and Verify (Competition Contribution)](https://doi.org/10.1007/978-3-032-22749-2_32).
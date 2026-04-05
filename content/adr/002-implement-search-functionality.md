---
title: "Implement Full-Text Search"
date: 2026-04-04
status: "Accepted"
context: "Users need to quickly find relevant ADRs in growing documentation"
decision: "Implement Lunr.js for client-side full-text search"
consequences: "Fast search without backend, privacy-friendly, works with static hosting"
author: "Frontend Team"
relatedTo: ["001"]
---

Client-side search using Lunr.js provides instant results.

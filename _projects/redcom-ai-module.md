---
order: 1
title: "REDCOM Artificial Intelligence Module"
timeframe: "Aug. 2026 – Present"
current: true
description: "Added modular AI features to REDCOM's Sigma Command & Control platform using Azure Cognitive Services for translation with automatic offline fallback for disconnected environments."
tech:
  - "Azure AI"
  - "REST APIs"
  - "TTS"
  - "FFmpeg"
  - "Whisper.cpp"
---

## Overview

The **REDCOM Artificial Intelligence Module** extends REDCOM's Sigma Command & Control platform with modular voice and translation capabilities engineered to remain operational even in disconnected, tactical environments.

## Key Contributions

- **Hybrid Online / Offline AI Translation:** Integrated Azure Cognitive Services for real-time translation with an automatic offline fallback when external connectivity is unavailable.
- **Hands-Free Voice Radio Control:** Connected directly to the Sigma REST API to query contact directories automatically, enabling operators to route and control radio paths hands-free by voice.
- **Real-Time Audio Stream Processing:** Built an FFmpeg pipeline to convert static RTP audio streams into formats consumable by local speech-to-text models such as `Whisper.cpp`.
- **CI/CD & Automated Verification:** Improved automated build-and-test pipelines and authored test suites validating voice-control workflows end-to-end.

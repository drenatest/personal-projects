# Continuum

[Explore the interactive demo](https://continuum-memory-demo.dramaglobale202384.chatgpt.site) · Personal memory and digital legacy

A photo records a moment. The story behind it often lives somewhere else, in a voice message, a relative’s account or a diary entry. I’m building Continuum to keep those pieces together and let people decide which memories to share.

## Product design

The design centers on a personal timeline. A memory can bring together text, audio and video. Family circles provide a way to think about access to individual records. A companion interface explores how someone might revisit a story through conversation.

The early demo uses scripted conversations. Selective sharing, retrieval and the companion experience are still under development.

## A date-selection bug

Selecting the same date twice on a daylight-saving transition could shift the stored time by one hour. I addressed that case in a November 2026 build. The key expectation is simple. If someone reselects a date without changing the time, their memory should stay in its original place on the timeline.

The development checks covered TypeScript, history behavior and mobile exports for iOS and Android. That round did not include tests on physical phones.

## What I’m testing next

- How well a person can retrieve a memory using partial context.
- Whether sharing boundaries remain clear when several people appear in one record.
- How date selection behaves across time zones on physical devices.

[Related research on adaptive agents](continuum-brain.md)

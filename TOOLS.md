# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Current Notes

### Voice reply modes

- Default mode: text-only
- Available on request:
  - short-voice-on-request
  - full-voice-on-request
- Supported requested voice/language modes:
  - Russian
  - German text + German voice
  - English
- TTS config notes:
  - Current default voice: ru-RU-SvetlanaNeural
  - Saved German voice target: de-DE-KatjaNeural
  - Saved English voice target: en-US-MichelleNeural
  - Language switching rule for spoken replies:
    - Russian text -> Russian voice
    - German text -> German voice
    - English text -> English voice when configured
- For short voice confirmations, prefer very short phrases like:
  - "готово"
  - "выполнено"
  - "завершено"
  - "есть"

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

Add whatever helps you do your job. This is your cheat sheet.

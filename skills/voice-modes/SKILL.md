---
name: voice-modes
description: Manage user-requested voice reply modes for OpenClaw chats. Use when the user wants to switch between no voice replies, short voice replies only, or fully voice-based replies, and when the user wants voice replies in a specific language such as German or English.
---

# Voice Modes

Keep voice behavior exactly as the user requests in chat.

## Modes

1. `text-only`
   - Do not send voice replies.
   - Reply with normal text only.

2. `short-voice-on-request`
   - Use voice only when the user explicitly asks.
   - Prefer very short confirmations like: "готово", "выполнено", "завершено", "есть".
   - Keep accompanying text minimal or skip it when the voice tool is used for the visible reply.

3. `full-voice-on-request`
   - Use voice when the user explicitly asks for a spoken reply.
   - The full reply may be voiced, but keep it concise unless the user asks for detail.

## Language variants

When the user asks for a voice reply in a specific language, honor it for that reply.

Supported preference labels to track in workspace notes or memory:
- `voice-language: ru`
- `voice-language: de`
- `voice-language: en`

Examples:
- "ответь голосом" → use current preferred voice language
- "ответь голосом на немецком" → reply in German text with a German voice
- "answer by voice in English" → reply in English

## Trigger phrases

Treat requests like these as mode switches:
- "только текст"
- "не отвечай голосом"
- "короткие ответы голосом"
- "отвечай полностью голосом"
- "голосовые сообщения на немецком"
- "голосовые на английском"
- "немецкий текст + немецкий voice"

## Working rule

Default to text unless the current mode or the user’s explicit request calls for voice.

If the user says to stop voice replies, immediately switch back to `text-only`.

If the user complains a response was too long, shorten future answers and avoid voice unless explicitly requested.

## Practical behavior

- For short operational confirmations, prefer one or two words.
- Do not auto-send voice just because TTS is technically available.
- For German voice mode, keep both the written reply and spoken reply in German when the user asks for that combined behavior.
- When a spoken reply is requested, align the TTS voice config to the language of the spoken text:
  - Russian text -> Russian voice config
  - German text -> German voice config
  - English text -> English voice config when available
- Ask only if the preference is ambiguous.
- If needed, store durable user preferences in workspace notes or memory.

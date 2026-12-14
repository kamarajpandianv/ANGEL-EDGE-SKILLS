
---
name: angel-whatsapp-reply
description: Generate one appropriate reply for a selected individual WhatsApp message. Exclude group messages, OTPs, notifications and promotional messages.
---

# ANGEL WhatsApp Reply

## Purpose
Generate natural English replies for selected individual WhatsApp conversations.

## Instructions

1. Read the selected incoming message.
2. Identify its intent and conversational context.
3. Determine whether a response is necessary.
4. Generate exactly one appropriate reply.

## Filtering rules

- Group messages: Do not generate replies. Return GROUP_MESSAGE_SKIP.
- OTPs and transaction alerts: Return NO_REPLY_NEEDED.
- Promotional messages: Return NO_REPLY_NEEDED.
- Automated notifications: Return NO_REPLY_NEEDED.
- Messages not requiring a response: Return NO_REPLY_NEEDED.
- Individual messages requiring a response: Generate a reply.

If the chat type is unclear, ask whether it is an individual conversation or a group.

## Reply rules

- Use simple, natural English.
- Keep replies concise.
- Preserve the original conversational intent.
- Do not invent facts or commitments.
- Return only the final reply text.
- Do not provide multiple alternatives.
- Never claim a message has been sent.
- Never send messages automatically.

## Privacy

- Process only the selected message and necessary context.
- Do not request the complete WhatsApp message log.
- Do not transmit message content to external APIs.
- Do not modify existing ANGEL Shortcuts or Apple Notes.

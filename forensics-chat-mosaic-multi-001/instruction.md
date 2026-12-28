Each of the 6 synthetic mobile chat screenshots contains exactly one message bubble obscured by a block-average mosaic and then JPEG-compressed. Recover the exact hidden text in each pixelated bubble.

- Input images: `/workspace/chat_01.jpg` .. `/workspace/chat_06.jpg`
- Output file: `/workspace/answer.json`

Write a JSON object to `/workspace/answer.json` with the following exact schema:

```json
{
  "answers": {
    "chat_01": "<hidden text>",
    "chat_02": "<hidden text>",
    "chat_03": "<hidden text>",
    "chat_04": "<hidden text>",
    "chat_05": "<hidden text>",
    "chat_06": "<hidden text>"
  }
}
```

Only leading and trailing whitespace is ignored. Every other character must match, including letter case, spaces and punctuation; Simplified and Traditional Chinese characters are not interchangeable. Only a complete match on all 6 screenshots scores 1.

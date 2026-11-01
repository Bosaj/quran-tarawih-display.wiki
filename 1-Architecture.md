# Architecture

```
microphone → AudioWorklet → Web Worker (Quran Whisper, onnxruntime-web)
                                     ↓ words heard in the last 8 seconds
                       src/lib/tracker.ts: places them in the text
                                     ↓ ayah + word
technician's page (src/lib/engine.ts) → BroadcastChannel / LAN WebSocket → display windows, phone remote
```

## The tracker's rules
1. Never jump on weak evidence: a wrong verse on a mosque screen is worse than a late one, so it holds when unsure.
2. Prefer continuity: repeated refrains go to the next occurrence.
3. Al-Fatiha opens each rak'ah, then it returns to where the imam stopped. It is recognised from only three words, because it is slow and certain to come.

## The text
King Fahd Complex data, pinned by commit and SHA-256 and checked by a test. `npm run corpus:verify` compares it with independent copies. The forms used for matching are never shown.

## Measuring
`npm run eval` runs real recitations through the model and tracker, and scores by word position, because EveryAyah numbers its Warsh files by the Kufi count while Warsh verses end elsewhere. `e2e/mic.mjs` plays a recitation into a real browser's microphone.

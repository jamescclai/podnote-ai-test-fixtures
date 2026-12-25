# Paper Boat Observatory | 紙舟氣象臺

These original fixtures and their documentation are dedicated under
[CC0 1.0 Universal](LICENSE). They contain no third-party podcast material,
recorded speech, music or private personal content. The dedication covers
both fixture sets and this README. It excludes PodNote AI application code.

## Phase 2B - RSS and WebVTT

Use the original bilingual feed to test transcript retrieval, cue timing,
pagination and caching. The thirteen bridges and four boats are fictional.

- https://jamescclai.github.io/podnote-ai-test-fixtures/feed.xml
- https://jamescclai.github.io/podnote-ai-test-fixtures/episode-001.vtt

### Expected transcript results

- One RSS 2.0 item with one Podcasting 2.0 transcript. No enclosure.
- UTF-8, LF, WebVTT, zh-TW (internal key zh-tw), 52 two-line cues.
- First start 0 ms, last end 415625 ms. Each cue lasts 7625 ms.
- 4122 Unicode characters including internal line breaks.
- PodNote canonical v1 SHA-256 (not the raw file checksum):
  `36311bc7b8ff91e490c22f125e5faf71975fe71328f783cc5be7c1c90b0e913e`
- Hash input starts with "podnote:1" plus LF. Append one compact UTF-8 JSON
  array [start_ms,end_ms,text] and LF per cue, without ASCII escaping.
- Use format vtt, language zh-TW and refresh false. Expect 201 created,
  revision 1, then 200 cached without a second source fetch.
- With limit 50 expect 50 + 2 items, next offsets 50 and null.
  Verify sequence, timestamps, text and hash against a temporary database.

## Phase 3B-2 - RSS and silent PCM WAV

The rights holder dedicates `audio-fixtures/feed.xml`,
`audio-fixtures/episode-001.wav` and their documentation to the public
domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).

Use this separate RSS 2.0 feed to test selection of a single audio enclosure,
bounded streaming, checksum calculation and strict WAV validation.

- https://jamescclai.github.io/podnote-ai-test-fixtures/audio-fixtures/feed.xml
- https://jamescclai.github.io/podnote-ai-test-fixtures/audio-fixtures/episode-001.wav

The single episode contains five seconds of synthesized silence. Its RIFF/WAVE
file has a 44-byte header and 160,000 bytes of signed 16-bit little-endian PCM.
All 80,000 mono frames are zero at 16,000 Hz. The enclosure declares
`audio/wav` and 160,044 bytes. Both values should match the file.

### Raw SHA-256 checksums

- `audio-fixtures/feed.xml`
  `8f4a1468f1f1216ca3f6cb7f4e7f26c270e206ab1d04a774b5fe4c87890465ce`
- `audio-fixtures/episode-001.wav`
  `262d1f34f300560a4c82ba8127ddea9e1d72946f187fdbd3e8f70ee096077aec`

## Hosting requirements

Both feeds should return XML. The WAV should return `audio/wav` directly
without redirects or partial responses.

Serve feed.xml as application/rss+xml or application/xml and episode-001.vtt
as text/vtt with optional UTF-8 charset. Require public HTTPS, valid TLS,
HTTP 200 and identity encoding. No credentials, query strings or fragments.
Check actual headers only after separate authorization. Never weaken the client
to accommodate a host. Do not fetch these URLs during offline tests.

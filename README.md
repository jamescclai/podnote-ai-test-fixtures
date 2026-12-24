# Paper Boat Observatory | 紙舟氣象臺

Original bilingual RSS and WebVTT test data. No audio, third-party podcast
material or live dependencies. The thirteen bridges and four boats are fictional.

## License and test URLs

The original fixtures and README are dedicated under [CC0 1.0 Universal](LICENSE).
PodNote AI application code and third-party materials are excluded.

- https://jamescclai.github.io/podnote-ai-test-fixtures/feed.xml
- https://jamescclai.github.io/podnote-ai-test-fixtures/episode-001.vtt

## Expected results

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

## Hosting requirements

Serve feed.xml as application/rss+xml or application/xml and episode-001.vtt
as text/vtt with optional UTF-8 charset. Require public HTTPS, valid TLS,
HTTP 200 and identity encoding. No credentials, query strings or fragments.
Check actual headers only after separate authorization. Never weaken the client
to accommodate a host. Do not fetch these URLs during offline tests.

# Changes

## 2026-11-28 (22:50 MY) Growth: search topics and search-first titles (owner: "topic and title change kar ke dekho yar isko grow karo")
- Data (19 Shorts): views come mostly from YouTube search (141) not the Shorts feed (59); avg view ~200% (people rewatch).
  Best: Student Pass Renewal 41, Visa Fee Hidden Truths 35, Documents Checklist 34. Weakest were question titles:
  "Can International Students Work Part Time...?" 4, Foundation 7, "Can You Bring Family...?" 8, "Do You Need Malay...?" 8.
- 4 new topics with sourced facts (checked 28 Nov): visa_time (EMGS ~14 working days, tracker, 5% = unpaid, no paid speed-up),
  english_ielts, rejection_reasons, tuition_fees. They come first.
- Weak topics (language, foundation, dependants, full_time_only) now wait at the end of the rotation.
- Title prompt: start with the exact search phrase ("Malaysia Student Visa ...", "Study in Malaysia ..."), no question titles.
- Tested on branch msl-test with upload off: "Malaysia Student Visa Processing Time & Tracking 2026", voice 34 s, fine.

## 2026-11-24 (16:30 MY) More topics, better titles (owner: "is ma khuch change karna hai to karo")
- Only 12 topics meant repeats from 26 Nov (on Empire Maps repeats got 3-7x fewer views). Added 8 new fact-checked
  topics: graduate_pass, mis_scholarship, visa_fees, foundation, muslim_friendly, dependants, insurance, language
  (sources listed in facts.json, checked 24 Nov). New/popular ones are first among the unused topics.
- Title prompt: use words Pakistani/Indian students search ("from Pakistan", "2026") when natural, vary the format,
  and differ from the last 9 titles.

## 2026-11-22
- Channel "Malaysia Student Life" (@malaysiastudentlife1), owner request: 3 Shorts a day like the approved demo
  (Urdu voice, Roman Urdu captions, numbered cards on a Malaysia map, WhatsApp card at the end).
- Facts only from msl/facts.json (checked against EMGS, Immigration Department of Malaysia and university pages on 22 Nov).
  Gemini writes the lines from those facts; a second pass checks them; numbers that are not in the facts are rejected.
- Daily run 17:20 MY (backup 19:50 MY, skips if done). Uploads are private and go public at 12:00, 15:00, 17:30 UTC
  (5 pm, 8 pm, 10:30 pm Pakistan time).
- Shared engine: empire-maps-pipeline at a pinned commit (src/gemini.js, voice.js, youtube.js, geo.py, fonts). Nothing of
  Empire Maps is changed by this repo.

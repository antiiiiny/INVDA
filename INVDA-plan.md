# INVDA: research and build plan

INVDA is an Indian-language layer for the NVDA screen reader. It makes NVDA read Indian text correctly and naturally, and translates English content into the user's language on demand.

Research date: December 2026. Anything marked *verify* needs a re-check before you rely on it.

---

## 1. Summary

- **Indian voices for NVDA already exist.** Hear2Read NG gives free neural voices for 11 Indian languages, and Hima Hindi is a fast offline Hindi add-on. Building one more Hindi voice won't help users much.
- **What's still broken is everything around the voice.** Mixed Hindi-English text gets dropped or mispronounced. Hinglish typed in English letters is read as gibberish. Old Hindi fonts and scanned PDFs can't be read at all. Switching voices is fiddly. Translation tools are generic and out of date for Indian languages.
- **So INVDA should be the layer that ties all this together.** It sits between NVDA and whichever voice the user has. It cleans up the text, works out which language each piece is in, sends each piece to the right voice, and adds an Indian-language translation command.
- **Two implementation routes, one add-on:**
  - **Route A: Sarvam APIs.** Good quality fast. Used for the proof of concept and as a paid "premium" voice.
  - **Route B: open, offline models.** Existing open voices plus fine-tuned models only where there are gaps. This is the free product.

---

## 2. What already exists

### 2.1 Voices for NVDA in Indian languages
| Product | What it is | Strengths | Weaknesses / gaps |
|---|---|---|---|
| **eSpeak NG** (built into NVDA) | Rule-based voice, 120+ languages | Very fast, stays clear at high speed | Hindi/Tamil/Kannada voices are "basic" and robotic (CIS India report) |
| **Windows OneCore voices** (NVDA default) | Microsoft voices: Hindi (Kalpana/Hemant), Indian English (Heera/Ravi) | Free, built in | Users report that the Indian English voice **skips Hindi text entirely** in mixed content (NVDA forum, 2021) |
| **Hear2Read NG** | Free NVDA add-on, built on **Piper**. 11 Indian languages + Indian English (Assamese, Bengali, Gujarati, Hindi, Kannada, Malayalam, Nepali, Odia, Punjabi, Tamil, Telugu). Volunteer project, v2.0.8 (July 2026), on the NVDA add-on store | Free, offline, natural-sounding, actively maintained. Their team has dropped Android to focus on NVDA | One voice per language, so mixed-language text depends on NVDA's switching. Users report **NVDA going silent** when switching to it from the speech settings, and setup errors. Marathi has been dropped from the list |
| **Hima Hindi** | New NVDA add-on (GPL code). Uses a 62M-parameter Hindi+English model on ONNX Runtime, offline, 6 voices | **About 0.16 s to first sound** on a normal laptop. Reads numbers, dates, times and amounts as Hindi words. One voice reads both Hindi and English. Rate up to 5× | Hindi only. Needs 64-bit NVDA 2026.1+. One commit, no community yet |
| **Saksham Vocalizer/Eloquence South Asia** | Paid commercial voices sold by Saksham Trust | Familiar to JAWS users | Paid, closed source |
| **JAWS Hindi/Marathi** | Paid screen reader + localisation via an Indian distributor | Polished | Expensive. Most Indian users run NVDA because it's free (MSR study) |
| **Azure / Microsoft neural Hindi** (5 hi-IN voices) | Cloud voices; NaturalVoiceSAPIAdapter bridges them into Windows | High quality | Online, paid. The adapter's README says newer Narrator natural voices no longer work with it |

### 2.2 Add-ons that already handle part of our problem
| Add-on | What it does | What we learn from it |
|---|---|---|
| **Sonata (mush42)** | NVDA voice driver for Piper neural voices, written in Rust. Runs TTS in a separate process | How to make a neural voice responsive in NVDA: separate process and "fast" voice variants |
| **Dialingo** | Detects the language of untagged text and **speaks each language with its own synthesizer** | Closest prior art to INVDA's routing. Its author notes that short mixed phrases can't be split by simple rules |
| **Dual Voice** | Two voices, one per language (modified eSpeak) | An older workaround for the same mixed-language problem |
| **Instant Translate** | Translates selected or clipboard text using Google/Yandex | Translation inside NVDA already works. But its language list was last synced in 2015, and it isn't designed for Indian languages or offline use |
| **Vision Assistant Pro** | Gemini-powered AI helper for NVDA, including translation | Users accept cloud AI add-ons when they're useful |
| **TesseractOCR, NAO, NVDA's built-in OCR** | Read text from images and scanned PDFs | Tesseract can download Indian language packs. Whether Windows OCR supports Indian languages is unconfirmed (*verify*) |

### 2.3 Earlier academic and government work
- **IIT Madras (2011):** built TTS for Hindi, Tamil, Marathi, Bengali, Malayalam and Telugu so blind users could train on NVDA/Orca in their own language instead of JAWS in English.
- **RAVI** (multilingual screen reader research): named the core obstacles. These were limited voices, **text in old non-Unicode fonts**, text normalisation, and mixing languages. Most are still unsolved.
- **Sparsha:** a government-funded Indian-language toolkit for the blind (Hindi and Bengali reader).
- **C-DAC:** localised the Orca screen reader (Linux) for Indian users.

### 2.4 What users say
- **Microsoft Research India (ICTD 2012):** surveys and interviews with Indian screen reader users. Audio quality strongly affects which screen reader people stick with, and cost pushes people to NVDA.
- **ALT study (India, Bangladesh, Pakistan, reported in The Wire):** users "overwhelmingly want to use technology in their local languages" but keep being forced back to English. The specific blockers were **text in old non-Unicode fonts** that screen readers can't read, and **inaccessible PDFs** (quoted from a Saksham Trust trainer). In Bangladesh, only 6% could access all content in Bangla.
- **NVDA issue #14417:** NVDA reads out punctuation symbols in Indian-language text even with punctuation turned off. A fix landed in 2022, but a tester later still heard it in Hindi.
- **AccessIndia mailing list:** users run workarounds like eSpeak for Indian languages plus IBM TTS for English through a multi-language add-on. Switching to Hear2Read can make NVDA go silent.

---

## 3. The gaps INVDA fills

| # | Gap | Who's affected | Does anything solve it today? |
|---|---|---|---|
| G1 | **Mixed Indian-English text** (e.g. "आज meeting 4 PM को है") is dropped, mispronounced or switches voices jarringly | Nearly every user: WhatsApp, news, government sites | Partly: Hima for Hindi only, Dialingo in general |
| G2 | **Romanised Indian text** ("kal milte hain bhai") is read by an English voice as gibberish | Everyone using WhatsApp or social media | **No** |
| G3 | **Old non-Unicode fonts** (Kruti Dev, Chanakya…) in government PDFs and Word files read as random letters | Students, government job aspirants | **No** (converters exist, but none built into NVDA) |
| G4 | **Indian formats**: lakh/crore, ₹, dates, Indian abbreviations, punctuation noise | Everyone | Partly: Hima (Hindi only) |
| G5 | **English to Indian-language translation** inside the screen reader | Users more comfortable in their own language | Partly: Instant Translate (generic, outdated language list, online only) |
| G6 | **Scanned documents in Indian languages** → speech, optionally translated | Students, people dealing with government paperwork | Partly: OCR add-ons exist, but nothing combines Indian OCR, translation and speech |
| G7 | **Setup friction**: installing and switching Indian voices | New and non-technical users | **No** |

**INVDA's core is G1 + G2 + G4 + G5.** G3 is cheap and high-value, so it goes in early. G6 and G7 come later.

---

## 4. What we're building

### 4.1 Architecture
```
NVDA (unchanged)
  │ text to speak
  ▼
INVDA voice driver ("INVDA" appears as a voice in NVDA's settings)
  1. Fix-ups        old-font → Unicode, strip punctuation noise
  2. Split          into chunks by script (Devanagari, Tamil, Latin…)
  3. Identify       language per chunk; romanised Hindi vs real English (IndicLID)
  4. Convert        romanised Indian text → native script (IndicXlit)
  5. Normalise      numbers (lakh/crore), ₹, dates, abbreviations, per language
  6. Route          each chunk → chosen engine
  │
  ├── Route A: Sarvam Bulbul (online, streaming)
  ├── Route B: local voices — Hear2Read NG (Piper) / Hima / our fine-tuned Piper
  └── Fallback: eSpeak NG (always works, offline, instant)
  ▼
audio → NVDA's audio output (nvwave)

INVDA commands (keyboard shortcuts)
  - Translate focused/selected text → speak in my language (Sarvam or IndicTrans2)
  - Read/translate the current page or document
  - OCR the screen or image (Indian languages) → speak / translate     [later]
```

Steps 1–5 (the "text front-end") are plain Python with no NVDA dependency. They can be built and unit-tested on any laptop, and they're shared by both routes.

### 4.2 Speed rule
A screen reader speaks on every keypress, so speech must start in **under ~200 ms** and stop instantly when interrupted.
- Short navigation speech ("button", "link", menu items, single keys) → the fastest local voice. Never the network.
- Content (paragraphs, messages, documents) → the user's chosen quality engine (Sarvam or local neural).
- Cache everything already spoken, so repeated menus and labels cost nothing.

### 4.3 Route A: Sarvam (proof of concept + premium tier)
- **Speech:** Bulbul v3 over WebSocket streaming. Sarvam advertises under 250 ms to first audio. 11 languages: Hindi, Bengali, Tamil, Telugu, Gujarati, Kannada, Malayalam, Marathi, Punjabi, Odia, Indian English. 30+ voices, 24 kHz when streaming. Keep messages under ~500 characters for the lowest delay.
- **Translation:** Sarvam's translation API for the translate command.
- **Cost:** about ₹30 per 10,000 characters after the free credits (*verify* on Sarvam's pricing page). A heavy user hearing 1 lakh characters a day would cost about ₹300/day if *everything* went to Sarvam. So the speed rule and caching above aren't optional: send only content to Sarvam.
- **Key handling:** the user pastes their API key into INVDA's settings and it's stored in NVDA's config. Never write it into the code or the repo.
- **Weaknesses:** needs internet, sends screen contents to a server (privacy: bank pages, OTPs), and costs money. Keep eSpeak as the automatic fallback when offline.

### 4.4 Route B: open, offline models
- **Use what exists first:** route chunks to **Hear2Read NG** (11 languages) or **Hima** (Hindi) when the user has them installed. Don't bundle their voices without checking the licences (*verify* Hear2Read's licence on its GitHub).
- **Fine-tune only where there's a real gap.** Benchmark existing voices with users first, then pick one or two of:
  1. **A natural mixed-language voice.** Fine-tune Piper on Hinglish (or Tanglish…) sentences so one voice reads both languages without switching. This is the most useful voice we could train, because nothing like it exists outside Hindi.
  2. **Missing languages:** Marathi (Hear2Read dropped it), Konkani, Urdu, Bhojpuri, Maithili. Use **DhVaani-0.5** (IISc, 27 languages) to generate training audio, then train a fast Piper voice from it. DhVaani itself runs ~3–4× slower than real time on a 2-core CPU, so it can't be the live voice. Its licence is unclear (CC-BY-NC on Hugging Face vs MIT on the Vaani site), which is fine for non-commercial use.
  3. Data sources: AI4Bharat **IndicTTS** / **IndicVoices-R**, IISc **SYSPIN**. Training runs on free Colab/Kaggle GPUs. Users only run the final ~60 MB ONNX file.
- **Translation:** AI4Bharat **IndicTrans2** distilled (~200M params, MIT, 22 languages), converted with CTranslate2 int8 for CPU. Expect seconds per paragraph, which is fine because it runs only on demand.
- **Romanised text:** AI4Bharat **IndicLID** (language ID, including romanised text) + **IndicXlit** (conversion to native script). Cache results, because these are transformer models.

### 4.5 Fix-up modules (both routes)
- **Old-font converter:** detect Kruti Dev/Chanakya-style text (Latin characters in odd patterns inside Hindi documents) and map it to Unicode with a lookup table. Open-source mapping tables exist.
- **Number reader:** Indian grouping (1,50,000 → "डेढ़ लाख" / "one lakh fifty thousand"), ₹, phone numbers digit by digit, dates.
- **Punctuation filter:** drop the symbol noise from issue #14417.

### 4.6 Will it run on a normal laptop? (4-core, 8 GB RAM, no GPU)
| Component | Verdict |
|---|---|
| NVDA + INVDA front-end | ✅ Negligible |
| eSpeak / Hima / Piper (Hear2Read, ours) | ✅ Real-time. Hima: ~0.16 s to first sound |
| Sarvam | ✅ Laptop does nothing. Needs internet |
| IndicLID + IndicXlit | ⚠️ Fine if used only on romanised chunks + cached |
| IndicTrans2 distilled, int8 | ⚠️ Seconds per paragraph, on demand only |
| Tesseract OCR | ✅ 1–3 s per screen, on demand |
| DhVaani / IndicF5 | ❌ Not live. Use them to generate training audio only |

---

## 5. How to build it

### 5.1 Setup
- **Target NVDA 2026.1+ only.** It's now 64-bit with Python 3.13 (Hima does the same). Any compiled dependencies (onnxruntime, ctranslate2, numpy) must be **64-bit wheels for Python 3.13**, bundled inside the add-on, because NVDA's Python can't pip install.
- **Start from** NV Access's AddonTemplate (builds a `.nvda-addon` with `scons`).
- **Study before coding:** Dialingo (routing to multiple voices), Sonata (neural voice responsiveness), Hima (normaliser, ONNX in 64-bit NVDA), Instant Translate (translate command UX).

### 5.2 Repository layout
```
INVDA/
  addon/
    manifest.ini
    synthDrivers/invda/        # the INVDA voice driver: routing + engines
      engines/sarvam.py
      engines/local.py         # Piper/ONNX, delegates to Hear2Read/Hima if installed
      engines/espeak.py        # fallback
      lib/                     # bundled 64-bit wheels
    globalPlugins/invda/       # translate / OCR commands, settings panel
  frontend/                    # text front-end: fix-ups, split, identify, convert, normalise
  tests/                       # pytest on real Indian text samples
  training/                    # Colab notebooks for Piper fine-tunes
  eval/                        # user test scripts, results
```

### 5.3 Phases
| Phase | Build | Done when |
|---|---|---|
| **0. Groundwork** | Install NVDA 2026.1, Hear2Read NG, Hima. Collect 200+ real text samples (WhatsApp, news, government sites, bank SMS). Talk to the community contact | Know which language(s) and problems come first |
| **1. Front-end** | `frontend/`: split, identify, normalise numbers, convert old fonts, convert romanised text. pytest suite on the samples | Samples come out as clean, correctly tagged chunks |
| **2. Route A demo** | INVDA voice driver with Sarvam + eSpeak fallback, speed rule, cache. Translate command via Sarvam | Usable demo to show the community and professors |
| **3. Route B** | Local engine: delegate to Hear2Read/Hima, IndicTrans2 offline translation | Full INVDA works with no internet |
| **4. Fine-tune** | One gap voice (mixed-language or missing language) via Colab | New voice beats the current best in listening tests |
| **5. Extras** | Indian-language OCR + translate, one-click setup (portable NVDA with INVDA preinstalled) | Based on what users asked for |

### 5.4 Testing with users
- **Same tasks for every setup:** read a WhatsApp Web chat, a Hindi news article, a government PDF, fill a form, and translate an English page.
- **Compare:** eSpeak vs Hear2Read/Hima vs INVDA-A (Sarvam) vs INVDA-B (local).
- **Measure:** task completion, time taken, how many words users understood correctly, a 1–5 rating, and time to first audio. The Route A vs Route B comparison is a strong result for the service-learning report.

---

## 6. Risks
| Risk | Mitigation |
|---|---|
| Sarvam delay or cost makes everyday use impractical | Speed rule, caching, content-only routing, eSpeak fallback |
| Romanised Hindi vs English detection is unreliable on short phrases (Dialingo's author hit the same wall) | Only convert chunks above a confidence/length threshold. Otherwise leave them as English. Let the user toggle it |
| 64-bit binary dependencies are painful in NVDA | Prove a "hello world" with onnxruntime inside NVDA in week 1 |
| Licences of voices and data (Hear2Read, DhVaani NC, IndicTTS) | Don't bundle third-party voices. Delegate to installed add-ons. Keep the project non-commercial unless licences are cleared |
| NVDA API changes yearly | Pin to 2026.1+, test each NVDA beta |
| Name contains "NVDA" (NV Access trademark) | Fine for a college project. Check NV Access's naming rules before publishing to the add-on store |

---

## 7. Open questions
1. Which language(s) do the community contact's users need first?
2. Team size and submission deadline: these decide how far past Phase 3 we go.
3. Sarvam credits: will the department or professor fund an API key for the demo?
4. Things to *verify*: Sarvam pricing, Hear2Read NG licence, whether Windows OCR supports Indian languages, Instant Translate's current Indian language list.

---

## Sources
**Existing voices and add-ons**
- [NVDA ExtraVoices wiki](https://github.com/nvaccess/nvda/wiki/ExtraVoices)
- [Hear2Read](https://hear2read.org/)
- [Hear2Read NG on the add-on store](https://nvda-addons.org/addon.php?id=415)
- [Hima Hindi TTS](https://github.com/bazzingacoder/himaHindiTTS)
- [Sonata NVDA add-on](https://awesome.ecosyste.ms/projects/github.com%2Fmush42%2Fsonata-nvda)
- [Dialingo](https://github.com/rashadnaqeeb/nvda-dialingo)
- [Dual Voice](https://github.com/Mahmood-Taghavi/dual_voice)
- [Instant Translate](https://addons.nvda-project.org/addons/instantTranslate)
- [Vision Assistant Pro](https://www.applevis.com/comment/199953)
- [TesseractOCR add-on](https://addons.nvda-project.org/addons/tesseractOCR.ar.html)
- [NaturalVoiceSAPIAdapter](https://github.com/gexgd0419/NaturalVoiceSAPIAdapter)
- [Azure Indian voices](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/announcing-ga-of-new-indian-voices/4247044)
- [JAWS Hindi](https://karishmaenterprises.com/Jaws_Hindi.htm)

**User reports**
- [NVDA groups: mixed Hindi/English drop-outs](https://nvda.groups.io/g/nvda/topic/85416865)
- [AccessIndia: Hear2Read NG announcement](https://www.mail-archive.com/accessindia@accessindia.org.in/msg144901.html)
- [AccessIndia: Hear2Read video thread](https://www.mail-archive.com/accessindia@accessindia.org.in/msg147038.html)
- [NVDA issue #14417](https://github.com/nvaccess/nvda/issues/14417)

**Research**
- [Indian Language Screen Readers (IIT Madras, 2011)](https://aclanthology.org/W11-2307.pdf)
- [RAVI multilingual screen reader](https://www.researchgate.net/publication/224124268_A_multilingual_screen_reader_in_Indian_languages)
- [Sparsha](https://www.researchgate.net/publication/221652386_Sparsha_a_comprehensive_indian_language_toolset_for_the_blind)
- [MSR: Analysis of screen reader use in India](https://microsoft.com/en-us/research/?p=162503)
- [The Wire / ALT study](https://thewire.in/rights/bridging-the-digital-divide-for-visually-impaired-south-asians-language-technology-and-inclusion)
- [CIS India: eSpeak for NVDA](https://cis-india.org/accessibility/blog/nvda-espeak.pdf/at_download/file)
- [Screen Reading Software for Indian Users (IJERT)](https://www.ijert.org/screen-reading-software-for-indian-users-a-challenge)
- [Samadhan ICT workshop report (C-DAC Orca)](https://samadhanindia.org/wp-content/uploads/2026/01/ICT-workshop-report-final.pdf)

**Models and APIs**
- [Sarvam TTS API](https://www.sarvam.ai/apis/text-to-speech.md)
- [Sarvam Bulbul docs](https://docs.sarvam.ai/api/getting-started/models/bulbul)
- [DhVaani-0.5](https://huggingface.co/ARTPARK-IISc/DhVaani-0.5)
- [DhVaani-0.5 ONNX](https://huggingface.co/Bbkblo/DhVaani-0.5-ONNX)
- [IndicF5](https://huggingface.co/ai4bharat/IndicF5)
- [IndicTrans2](https://www.microsoft.com/en-us/research/publication/indictrans2/)
- [IndicConformer](https://github.com/AI4Bharat/IndicConformerASR)
- [Indic OCR tessdata](https://indic-ocr.github.io/tessdata)
- [CTranslate2](https://github.com/OpenNMT/CTranslate2/)

**NVDA platform**
- [NVDA 2026.1 add-on API changes](https://groups.google.com/a/nvaccess.org/g/nvda-api/c/5D3vpkSnQYg)
- [64-bit add-on porting guide](https://groups.google.com/a/nvaccess.org/g/nvda-users/c/z_TOySDuatE)
- [NVDA developer guide](https://download.nvaccess.org/documentation/developerGuide.html)

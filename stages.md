# INVDA: stages

INVDA is an Indian-language layer for NVDA. It cleans up Indian text, works out which language each part is in, sends each part to the right voice, and adds Indian-language translation. There are two routes inside one add-on: **Route A** uses Sarvam APIs and **Route B** uses open, offline models.

Each stage builds on the ones before it.

---

## Stage 0: Groundwork
- [ ] Install NVDA 2026.1 (64-bit) and try the existing Indian voices: eSpeak NG, Hear2Read NG, Hima Hindi
- [ ] Try the related add-ons and note what works and what doesn't: Dialingo, Instant Translate (whether its list includes Indian languages: *not confirmed*), TesseractOCR
- [ ] Talk to the community contact: which languages they use and the screen reader problems they face daily
- [ ] Choose the first language based on that conversation
- [ ] Collect 200+ real text samples in that language: WhatsApp chats, news articles, government sites and PDFs, bank SMS, Hinglish messages
- [ ] Write down the baseline: how today's voices handle those samples (dropped text, mispronunciations, gibberish)

## Stage 1: Project setup
- [ ] Create the repo structure: `addon/`, `frontend/`, `tests/`, `training/`, `eval/`
- [ ] Set up the add-on skeleton from NV Access's AddonTemplate and build an empty `.nvda-addon` with `scons`
- [ ] Prove a 64-bit dependency loads inside NVDA (onnxruntime "hello world") by bundling a Python 3.13 wheel in the add-on
- [ ] Read the code of Dialingo (routing to several voices), Sonata (responsive neural voices) and Hima (text normaliser, ONNX in 64-bit NVDA)

## Stage 2: Text front-end (plain Python, no NVDA needed)
- [ ] **Splitter:** break text into chunks by script (Devanagari, Tamil, Latin…)
- [ ] **Language ID:** tag each chunk; detect romanised Indian text vs real English (IndicLID)
- [ ] **Romanised → native script:** convert Hinglish-style text with IndicXlit, and cache results
- [ ] **Number reader:** lakh/crore grouping, ₹ amounts, dates, phone numbers digit by digit
- [ ] **Old-font converter:** detect Kruti Dev / Chanakya text and map it to Unicode
- [ ] **Punctuation filter:** remove symbol noise in Indian-language text
- [ ] pytest suite run on the Stage 0 samples

## Stage 3: INVDA voice driver + Route A (Sarvam)
- [ ] INVDA voice driver that appears in NVDA's speech settings and runs every utterance through the front-end
- [ ] eSpeak NG engine as the always-available fallback
- [ ] Sarvam Bulbul engine over WebSocket streaming, with chunks kept under ~500 characters for low delay (Sarvam advertises under 250 ms to first audio. Cost: ~₹30 per 10,000 characters, *not confirmed*)
- [ ] Speed rule: short navigation speech (buttons, links, menus, keys) goes to the fast local voice, and content goes to Sarvam
- [ ] Cache for already-spoken text
- [ ] Interruption: speech stops instantly on a keypress
- [ ] Settings panel: choose an engine per language and paste the Sarvam API key (stored in NVDA's config, never in code)
- [ ] Automatic fallback to eSpeak when there's no internet

## Stage 4: Translation command (Route A)
- [ ] Keyboard shortcut: translate the focused or selected text and speak it in the user's language
- [ ] "Read page/document translated" mode
- [ ] Translation through Sarvam's translation API

## Stage 5: Demo and first user feedback
- [ ] Package the Route A build as a `.nvda-addon`
- [ ] Demo to the community contact and professors
- [ ] Gather feedback and update the priority of the remaining stages

## Stage 6: Route B (offline)
- [ ] Local engine that hands chunks to Hima (Hindi) or Hear2Read NG (other languages) when the user has them installed. Don't bundle their voices: Hear2Read's licence is *not confirmed*
- [ ] Piper/ONNX engine for INVDA's own voices
- [ ] Offline translation: IndicTrans2 distilled, converted with CTranslate2 int8, on demand only
- [ ] Engine choice in settings: Sarvam / local / eSpeak

## Stage 7: Fine-tuning
Goal: one Piper voice that reads mixed Indian-English text (e.g. Hinglish) naturally, without switching voices.
- [ ] Build the training data: Hindi and English recordings from IndicTTS / IndicVoices-R / SYSPIN, plus code-mixed sentences from the Stage 0 samples
- [ ] Fine-tune a Piper voice on Colab and export it to ONNX
- [ ] Plug it into the Route B engine
- [ ] Listening test against Hima and Hear2Read on mixed-language text

## Stage 8: Evaluation
- [ ] Same tasks for every setup: read a WhatsApp Web chat, a news article, a government PDF, fill a form, translate an English page
- [ ] Compare eSpeak vs Hear2Read/Hima vs INVDA Route A vs INVDA Route B
- [ ] Measure task completion, time taken, how many words users understood correctly, a 1–5 rating, and time to first audio
- [ ] Write up the results for the service-learning report

## Stage 9: Extras (based on feedback)
- [ ] Indian-language OCR for images and scanned PDFs with Tesseract Indic models → speak or translate (whether Windows' built-in OCR supports Indian languages is *not confirmed*)
- [ ] One-click setup: portable NVDA with INVDA preinstalled
- [ ] Voices for languages current voices miss (e.g. Marathi, Konkani): generate training audio with DhVaani-0.5, then train Piper voices on it (DhVaani's licence is *not confirmed*: CC-BY-NC on Hugging Face, MIT on the Vaani site)

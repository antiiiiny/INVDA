# Hidden everyday problems for Deaf, hard-of-hearing (DHH) and speech-impaired people in India

Research date: 17 Dec 2026. Researcher budget was ~15 tool calls. Coverage is wide but shallow, and several key questions are partly unanswered (see Gaps). Older findings are marked [OLD: year].

## 1. Daily friction: voice-only systems, uncaptioned video, classrooms, hospitals, transport, emergency

### Takeaway
India's public and commercial interfaces still assume a hearing, speaking user. 112 emergency, bank IVRs, station announcements, hospital front desks and interviews are all voice-first. Fixes so far are single pilots (one railway station, one city police helpline, a proposed 112 relay), not national services. Because the gap is systemic and repeats across many places, it suits a shared software layer more than another standalone app.

### Cited Findings
**Emergency (112 / 100 / 101 / 102 / 1098)**
- An Indian petition to the Union Social Justice minister argues that emergency numbers 100, 101, 102 and 1098 cannot be used by deaf people. Campaign tag: #HelplinesForAll. — [change.org petition](https://www.change.org/p/drvirendrakum13-smritiirani-emergency-helplines-should-be-accessible-to-deaf-helplinesforall/u/31216024)
- [OLD: Jan 2023] Indore Police Commissionerate and Young Indians Indore announced a deaf-accessible emergency helpline with video calling and text. It is the only local deployment found. — [change.org update](https://www.change.org/p/drvirendrakum13-smritiirani-emergency-helplines-should-be-accessible-to-deaf-helplinesforall/u/31180784)
- Fractal's "Emergency Accessibility Relay (EAR)" case study (published Dec 2026) says ERSS-112 has "multiple access channels", but PwDs still face barriers: no real-time sign language support, weak AI interpretation in multilingual or high-stress calls, high operator cognitive load, and poor reliability in low-connectivity areas. EAR proposes STT/TTS, a conceptual sign avatar, intent classification and API-based integration with ERSS-112. It is **still at proposal stage**: a pilot target of 500 users in one city and 10+ Indic languages planned. — [Fractal case study](https://fractal.ai/casestudies/emergency-accessibility-relay/); also listed on [IndiaAI AIKosh](https://aikosh.indiaai.gov.in/home/use-cases/details/emergency_accessibility_relay_ear_ai_driven_multimodal_bridge_for_emergency_communication.html)
- A Mumbai founder (via News4Deaf) launched an SOS app for the speech and hearing impaired, saying "the nationalised 112 helpline is not accessible to specially abled people." — [Free Press Journal](https://www.freepressjournal.in/amp/mumbai/mumbai-tech-pioneer-launches-sos-app-to-bridge-communication-gap-for-speech-and-hearing-impaired-community)
- For comparison, other countries use SMS to 112, Real-Time Text (Ireland 112), and video relay with remote interpreters (UK 999 BSL). — [EENA 112 accessibility](https://eena.org/wp-content/uploads/112-Accessibility-for-people-with-disabilities.pdf); [112.ie RTT](https://112.ie/realtimetext/)

**Banking, IVR, OTP, customer care**
- Bank IVRs and ATM guidance are audio- and keypad-driven. Bank of Baroda's ATM audio instructions use an IVR format. Bank accessibility pages focus on blind users. — [Bank of Baroda PwD services](https://bankofbaroda.in/customer-support/services-for-customers-with-disabilities); [Indian Bank ATM RFP, OLD 2013](https://www.indianbank.in/wp-content/uploads/oldTender/pdfs/tender/ATM_RFP_453_2013_14_10102013.pdf)
- CIS India: RBI directives require non-discriminatory banking for PwDs, but they "have not been fully implemented". A recent court direction reportedly asked RBI to issue time-bound accessibility instructions. — [CIS banking report](https://cis-india.org/accessibility/blog/banking-and-accessibility-in-india-report); [IDR](https://idronline.org/?p=73218)
- Accessibility complaints about bank OTP pages and apps circulate on the AccessIndia list, but they are about blind users. **No source was found that documents voice-OTP calls or delivery calls failing deaf users specifically.** — [AccessIndia archive](https://mid.mail-archive.com/accessindia@accessindia.org.in/msg149641.html)

**Railways / public announcements**
- 8 July 2026: Indian Railways installed an AI system at **Badshahnagar station (Lucknow area), Platform 1 only**. It converts live English/Hindi PA announcements into ISL avatar animation on LED screens. It was built by the division's S&T department with Techtron Infotech and trialled with a Noida deaf organisation and 4 certified interpreters. No expansion plan or deaf-user feedback was reported. — [Disability Insider](https://disabilityinsider.com/2026/07/08/technology/indian-railways-launches-ai-powered-sign-language-announcement-system/)
- Public transport announcements, TV broadcasts and directional signage generally lack sign language or visual alternatives. — [Cambridge news on Sharma 2025 policy paper](https://www.cam.ac.uk/research/news/make-indian-sign-language-official-language-and-open-more-schools-for-deaf-and-hard-of-hearing)

**Hospitals**
- Most Indian hospitals lack interpreters. Deaf patients struggle to communicate with staff, and a 2024–25 study of barriers to speech and hearing services recommends deaf-awareness training for staff. These are secondary or overview sources, not primary hospital data. — [ForumIAS overview](https://forumias.com/blog/status-of-deaf-and-hard-of-hearing-dhh-individuals-in-india/); [AVR/TUMS study](https://avr.tums.ac.ir/index.php/avr/article/view/1323/606)

**Classrooms / education**
- There are only **387 schools for DHH children in all of India**. Most teachers use oralism, which is linked to high dropout. The paper calls for ISL to be made an official language. — [Cambridge, Sharma 2025, *Language Policy*](https://www.cam.ac.uk/research/news/make-indian-sign-language-official-language-and-open-more-schools-for-deaf-and-hard-of-hearing)
- NIOS ISL module: most teachers of deaf learners use the oral method. In mainstream settings live captions "are only available in developed settings". — [NIOS ISL Ch-3](https://www.nios.ac.in/media/documents/230-ISL/Ch-3.pdf)
- Oct 2025: a court took suo motu cognisance of the lack of government-recognised interpreters in inclusive and special schools, and directed RCI and ISLRTC to expand DISLI/DTISL courses. — [Court document PDF](https://cdnbbsr.s3waas.gov.in/s39fb7b048c96d44a0337f049e0a61ff06/uploads/2025/10/2025102245316135.pdf)
- [OLD: 2016] "99% of people with hearing disabilities in India are not matriculates" (YourStory, reporting a 2016 analysis). — [YourStory](https://yourstory.com/2016/12/hearing-disabilities-india)

**Elections / civic**
- A 2024 general election piece flags DHH inclusion gaps (no ISL in voter information). — [Legacy IAS](https://www.legacyias.com/general-election-2024-and-inclusion-of-deaf-and-hard-of-hearing/)

### Inferences
- **Recurring pattern:** each sector (rail, police, banks, hospitals) is building or proposing its own one-off ISL or text solution: the Badshahnagar avatar, Indore helpline, EAR 112 relay. A common open "voice-to-accessible-output" API layer could serve all of them. It would take audio announcements or IVR prompts in and send out text, simplified text or ISL gloss/avatar. That is the niche, API-first gap.
- **Hidden friction likely normalised (not evidenced in sources found):** deaf users probably miss OTP voice calls, courier and delivery calls, doctor tele-consults and IVR-only customer care. The usual workaround is asking a hearing family member. This matches the general pattern but needs primary validation through interviews. Do not state it as fact.
- Emergency access is the highest-stakes gap and has policy momentum (EAR on AIKosh), but a student team cannot touch ERSS-112 itself. A realistic angle would be a pre-composed text/ISL "emergency card" generator, or SMS/WhatsApp to local police where it exists.

### Gaps
- No source quantifies how often DHH people miss OTP or delivery calls, or how they handle IVRs. The 2023 IIT Madras/Microsoft Research paper (below) likely covers this, but its PDF could not be parsed.
- Whether ERSS-112 currently accepts SMS or video from deaf users nationally is unconfirmed. Fractal says "multiple channels" without naming them.
- No data on caption availability for regional-language TV news or YouTube, or on DD News ISL bulletin coverage.
- Doorbells, alarms and pressure-cooker whistles: no India-specific source found on vibration or flash alerting devices and their cost.

## 2. Indian Sign Language: interpreters, dictionary, literacy gap, AI recognition/translation, apps

### Takeaway
There are roughly 250–500 certified ISL interpreters for 5–18 million deaf people. Many deaf adults learned through oralist schooling and have weak written English or Hindi, so captions alone don't close the gap. ISL AI has public datasets (INCLUDE, iSign, ISLTranslate), but production-grade continuous ISL translation does not exist. Government deployments are avatar demos and single pilots.

### Cited Findings
**Population and interpreter numbers (sources conflict)**
- Deaf population estimates: 2011 Census "more than 5 million" hearing-impaired ([Devex, OLD](https://www.devex.com/news/deaf-and-hearing-impaired-indians-push-for-official-sign-language-recognition-93911)). The National Association of the Deaf estimates 18 million, about 1% of the population ([The World, OLD 2017](https://theworld.org/stories/2017/01/03/deaf-community-millions-hearing-india-only-just-beginning-sign); [IMPRI](https://www.impriindia.com/insights/policy-update/sign-language-accessibility/)).
- Certified interpreters: ~250 ([The World, 2017](https://theworld.org/stories/2017/01/03/deaf-community-millions-hearing-india-only-just-beginning-sign); [NPR, 2018](https://www.npr.org/sections/goatsandsoda/2018/01/14/575921716/a-mom-fights-to-get-an-education-for-her-deaf-daughters); [GSMA](https://www.gsma.com/mobilefordevelopment/blog/making-sign-language-interpretation-accessible-for-all-through-mobile-assistive-technology/)). 310 per ISLRTC via [Devex](https://www.devex.com/news/deaf-and-hearing-impaired-indians-push-for-official-sign-language-recognition-93911). 400–500 per [India Currents](https://indiacurrents.com/?p=139427) (undated). **All of these figures are old (2017–2018); there is no current national count.**
- Training pipeline: 42 institutes run DISLI (interpretation diploma) and 13 run DTISL (Parliament answer, Dec 2024). — [PIB](https://pib.gov.in/PressReleasePage.aspx?PRID=2080565)
- Jan 2025: ISLRTC began compiling a directory of qualified interpreters. Mar 2025: contract interpreter hiring. Aug 2025: SODA/CODA interpretation course with 17 graduates. — [ISLRTC docs Jan 2025](https://cdnbbsr.s3waas.gov.in/s3f7e2b2b75b04175610e5a00c1e221ebb/uploads/2025/01/202501032123199677.pdf); [Mar 2025](https://cdnbbsr.s3waas.gov.in/s3f7e2b2b75b04175610e5a00c1e221ebb/uploads/2025/03/202503261730505642.pdf); [PIB](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2178048)

**Dictionary**
- The government ISL dictionary app ("Sign Learn") has 10,000 words (PTI report). — [OneIndia](https://oneindia.com/india/what-the-government-s-new-mobile-app-sign-learn-for-indian-sign-languages-3465788.html)

**Literacy gap: why captions are not enough**
- ISLRTC teacher guidance recommends bilingual teaching with ISL as L1 and English text paired with ISL discussion, implying text alone is insufficient. — [ISLRTC teacher resource 2025](https://cdnbbsr.s3waas.gov.in/s3f7e2b2b75b04175610e5a00c1e221ebb/uploads/2025/05/2025052338378352.pdf)
- Lancaster/UCLan "Peer to Peer Deaf Literacy" projects in India: deaf peer tutors teaching in ISL improved English literacy. ISL is "essential to improving English literacy." — [UK gov policy report](https://assets.publishing.service.gov.uk/media/5b3e22d140f0b678bc5d018a/policy-report-p2pdl_revised.pdf); [Lancaster paper](https://eprints.lancs.ac.uk/id/eprint/78055/1/Deaf_literacy_submitted_LLT.pdf)
- 387 deaf schools nationally and an oralist pedagogy (see Section 1) are the structural cause of the literacy gap. — [Cambridge](https://www.cam.ac.uk/research/news/make-indian-sign-language-official-language-and-open-more-schools-for-deaf-and-hard-of-hearing)

**AI datasets and state of the art**
- **INCLUDE** (IIT Madras / AI4Bharat, 2020): 4,287 videos, 263 isolated word signs. Best model: 94.5% on INCLUDE-50, 85.6% on the full set. It covers isolated words only, not sentences. — [Zenodo](https://zenodo.org/records/4010759)
- **iSign** (IIT Kanpur, ACL Findings 2024): 118k+ ISL–English video-sentence pairs, with sign-to-text and text-to-sign tasks. — [arXiv](https://arxiv.org/html/2407.05404); [ACL Anthology](https://aclanthology.org/2024.findings-acl.643.pdf)
- **ISLTranslate** (2023): ~31k continuous ISL–English pairs with a transformer baseline. — [arXiv](https://arxiv.org/html/2307.05440v1)
- 2026 preprint pairing isolated-sign recognition with NLLB-200 to output Indian regional languages. — [arXiv 2606.22494](https://arxiv.org/pdf/2606.22494)
- Many small static alphabet/digit datasets exist (e.g., an English+Marathi Mendeley set, a 35-gesture set), but they have limited real-world value. — [Mendeley](https://data.mendeley.com/datasets/2tj6c7pzfk/1); [arXiv 2507.20414](https://arxiv.org/pdf/2507.20414)

**Government and industry deployments**
- At the India AI Impact Summit 2026, an AI avatar rendered the PM's speech in ISL live on stage. The source is a non-authoritative blog, and its claimed future mandate is speculation. — [StartupFeed](https://startupfeed.in/?p=4672)
- Bhashini covers text, speech and video translation in 22+ languages. A Nov 2026 PIB release does not mention sign language. An IMPRI overview lists a "Sign assistive app" in Bhashini's education apps without detail. — [PIB](https://pib.gov.in/PressReleasePage.aspx?PRID=2341811); [IMPRI](https://www.impriindia.com/insights/policy-update/bhashini-bhasha-interface-for-india/)
- TCS published a white paper on AI sign language for inclusive communication. — [TCS](https://www.tcs.com/what-we-do/research/white-paper/how-ai-sign-language-enable-inclusive-communication-experiences)
- Bleetech Innovations (Pune) offers 1,000+ ISL educational videos. — [NITI Frontier Tech](https://frontiertech.niti.gov.in/story/innovative-isl-technology-empowers-indias-deaf-community-through-accessible-education/)
- **"Sign Bharat" could not be verified as an existing app or programme.**

### Inferences
- The realistic AI frontier is **text/speech → ISL output** (avatar or gloss), as in the railway and summit demos, plus **ISL simplification of text**. Robust continuous **ISL → text** in the wild is not production-ready (INCLUDE is 263 isolated words; iSign is a benchmark, not a deployed system).
- A "plain-language / ISL-gloss" layer over captions is an under-served niche. It would turn ASR captions or official text into simplified Hindi/English plus ISL gloss or dictionary-clip sequences, using the ISLRTC dictionary. It addresses the literacy gap that captions ignore and is buildable on Bhashini ASR plus the open datasets.
- Interpreter scarcity (~1 per 20,000–70,000 deaf people on old figures) means human VRS cannot scale. AI triage (routine scripted interactions by AI, humans for high stakes) is a defensible design.

### Gaps
- No current (2025–26) national count of certified interpreters or RCI CRR-registered interpreters was found.
- No India-specific study quantifying deaf adults' reading level or caption comprehension.
- AI4Bharat's current ISL work beyond INCLUDE (any 2025–26 releases or models) was not confirmed.
- Licensing and openness of iSign/ISLTranslate for commercial or API use was not checked.

## 3. Speech impairments (dysarthria, stuttering, CP, aphasia, laryngectomy): voice tech and AAC in Indian languages

### Takeaway
Voice interfaces (assistants, voice UPI, IVR speech recognition) are trained on typical speech. Indian-language dysarthric speech data is tiny: tens of speakers per language. Avaz, the main Indian AAC app, is picture and text based and does not recognise impaired speech. Its Indian-language support is claimed by the vendor but not reflected in its App Store listing.

### Cited Findings
- **Avaz** (Invention Labs, Chennai, IIT Madras incubated): picture-based AAC that speaks selections aloud. It targets cerebral palsy, autism, aphasia and apraxia. Founder Ajit Narayanan won a National Award in 2010. — [Wikipedia: Avaz](https://en.wikipedia.org/wiki/Avaz_app); [Avaz support](https://avazapp.freshdesk.com/support/solutions/articles/11000047641-what-is-avaz-)
- The vendor claims 6 Indian languages (Hindi, Tamil, Kannada, Malayalam, Telugu, Marathi, plus personalisable Bengali), **but the Apple App Store listing shows only English.** Treat Indian-language depth as unverified. — [Avaz site](https://avazapp.com/?p=319); [App Store](https://apps.apple.com/in/app/avaz-aac/id909574843)
- Indian dysarthric speech datasets are very small:
  - Hindi Dysarthric Speech Database (IIT Roorkee, 2025): 60 speakers. — [IITR](https://www.iitr.ac.in/manojtripathy/Advertisement/database_info-MT.pdf)
  - DAU-KDAH (APSIPA 2025): Hindi, Marathi, Gujarati, Indian English; only 5 dysarthric speakers for cross-lingual work. — [APSIPA 2025](https://webdev.apsipa.org/proceedings/2025/papers/APSIPA2025_P502.pdf)
  - SSNCE Tamil corpus: ~8 hours, 20 dysarthric + 10 control speakers, LDC-licensed (paid). — [LDC2021S04](https://catalog.ldc.upenn.edu/LDC2021S04)
  - AIKosh Indian-English dysarthric set: 1 speaker, 8.5 minutes. — [AIKosh](https://aikosh.indiaai.gov.in/home/datasets/details/indian_english_dysarthric_speech_dataset.html)
  - IIT Madras NLTM "Assistive Speech Technologies": a planned Tamil/Hindi/Indian-English dysarthric DB with 20 speakers per language (plan, not confirmed release). — [NLTM IITM](https://nltm.iitm.ac.in/show.php?id=11)

### Inferences
- With so little data, mainstream ASR in Hindi or Tamil will likely fail dysarthric users of voice UPI (e.g., UPI 123Pay/Hello UPI voice flows) and speech-recognition IVRs. This is inferred from data scarcity, not measured. No India source found tests it.
- Opportunity: **personalised, few-shot ASR adaptation** for an individual speaker in Indian languages (Project Relate-style, but open and Indic), exposed as an API that other apps such as AAC tools, UPI voice and IVRs can call. The other opportunity is a **text/AAC-to-IVR bridge**: the user types or taps, and a TTS voice handles the call.

### Gaps
- **Google Project Relate's availability in India or Indic languages was not confirmed.** No source was returned. Verify before citing.
- No India data found on stuttering, laryngectomy (electrolarynx) or post-stroke aphasia and voice tech.
- No source tested voice UPI or Indian voice assistants with impaired speech.
- No information found on Avaz pricing or uptake in Indian government or special schools.

## 4. Invisible costs: dependence on family, missed information, isolation, employment

### Takeaway
Employment shows the clearest data. Deaf workers are concentrated in low-skill roles, and only about half get an interpreter at interviews. Family dependence and isolation are widely asserted, but few systematic Indian studies were found.

### Cited Findings
- Centum Foundation survey of 500+ employees (92.1% Deaf): only **56% had access to an ISL interpreter during interviews**. Many Deaf people avoid jobs or quit them because of poor inclusion. Jobs are concentrated in retail, housekeeping, waiting and data entry. — [DQ India](https://www.dqindia.com/centum-foundation-unveils-report-working-experiences-deaf-employees-india/); [Tribune](https://www.tribuneindia.com/news/archive/features/hearing-impaired-sidelined-at-workplaces-512346)
- 2025 study of mock interviews at a Mumbai Deaf livelihood fair (167 Deaf candidates, 8 interpreters, 18 employers): interpreters shape how employers judge candidates, employers misread non-verbal cues and "simplify" questions. — [IAFOR KAMC2025](https://papers.iafor.org/submission100254/)
- 2023 IIT Madras + Microsoft Research INTERACT paper on Indian DHH employees and smartphone telephony accessibility (15 interviews, 131 survey responses). **Findings not extracted** because the PDF failed to parse; read it directly, as it is the best primary source for phone-call friction. — [PDF](https://mohitjaindr.github.io/pdfs/c44-interact-2023.pdf)
- Example of informal workarounds: a deaf student passed exams only because a friend took notes and interpreted. — [Scroll](https://scroll.in/article/1045994/scroll_in)

### Inferences
- The typical workaround in every sector is a **hearing proxy** (parent, sibling, friend, colleague). That costs privacy (bank OTPs, medical history), autonomy and time, and users likely don't report it as a "problem". This is a hypothesis to validate in interviews.
- Interview interpretation quality affects outcomes, so an ISL-to-text-plus-interpreter tool for structured interviews is a possible niche. Pre-shared question text with signed responses is another.

### Gaps
- No quantitative Indian data on how often DHH people depend on family for calls, or on loneliness and isolation.
- No first-person 2025–26 accounts were collected. Deaf-led sources (ISH News, Deaf Enabled Foundation, NAD) were not reached within budget.

## 5. Existing tools and where they fall short in India

### Takeaway
Live human ISL interpretation exists (SignAble) but is limited by interpreter supply. Picture-based AAC exists (Avaz). Government ISL output is limited to demos and one station. India-specific gaps not addressed by any tool found: IVR/OTP/delivery calls, ISL-aware captioning for low-literacy users, Indic dysarthric ASR, and accessible 112.

### Cited Findings
- **SignAble Communications** (Bengaluru, co-founded by deaf founder Rupmani Chhetri): billed as India's first on-demand ISL interpretation via VRI/VRS, letting deaf users call hearing people through an interpreter. GSMA Innovation Fund grant (July 2021) for two-way calling and lower-bandwidth video. Onboarding is done by phone calls and WhatsApp groups. Current pricing and scale are unknown. — [GSMA](https://www.gsma.com/mobilefordevelopment/digital-grantees-portfolio/signable-communications/); [The Better India](https://thebetterindia.com/367935/signable-app-for-deaf-people-rupmani-chhetri-startup-bengaluru)
- **Avaz** (AAC): see Section 3. Language claims conflict.
- **Sign Learn / ISLRTC dictionary**: 10,000 words, a lookup tool rather than a communication tool. — [OneIndia](https://oneindia.com/india/what-the-government-s-new-mobile-app-sign-learn-for-indian-sign-languages-3465788.html)
- **Railway ISL avatar**: one station. **Fractal EAR for 112**: proposal only. **Indore video helpline**: one city, 2023. (Sources in Section 1.)
- **Bhashini**: strong Indic ASR, MT and TTS infrastructure, but no confirmed public ISL API. — [PIB Nov 2026](https://pib.gov.in/PressReleasePage.aspx?PRID=2341811)

### Inferences
- The best-fit "open, extensible, API-first" project combines existing Bhashini ASR/MT with the ISLRTC dictionary and open ISL datasets. It would be a niche **"accessible output" API**: audio or text in; captions, simplified text and ISL gloss/clip sequence out. A demo client in one domain (railway announcements, hospital OPD token/queue calls, or college lectures) would show it working, and others such as railways, hospitals, banks and EAR-like 112 relays could build on it.
- A second candidate is an **outbound-call proxy API**: a deaf or speech-impaired user types, AI TTS places the IVR, OTP or delivery call and transcribes the other side. It targets the hidden, normalised "ask family to call" dependence. Legal and telecom constraints on automated calls in India need checking.

### Gaps
- **Google Live Transcribe and Project Relate**: Indian-language accuracy, offline support, and how DHH Indians use them was not researched within budget. Do not assume coverage.
- No India relay-service regulation (TRAI/DoT) on text or video relay was found.
- Other Indian ISL apps and startups beyond SignAble and Bleetech were not surveyed, so this list is not exhaustive.
- No user reviews or ratings were analysed for any tool.

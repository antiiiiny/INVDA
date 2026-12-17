# Hidden everyday accessibility gaps for blind and low-vision people in India

Scope: everyday friction outside screen-reader basics, India only, as of December 2026. Older findings are marked [OLDER]. Research budget: about 18 tool calls. Two full papers were read in full text: Kameswaran & Hulikal Muralidhar CSCW 2019, and ORBIT-India CHI 2026. Everything else comes from search snippets or short page fetches, so treat those details as less verified.

## 1. Which daily tasks in India still need sighted help?

### Takeaway
Sighted help is still built into handling cash (identifying notes, checking change), banking onboarding and authentication, reading medicine labels and expiry dates, identifying buses, crossing roads, writing exams (scribes), getting past CAPTCHAs on government portals, and finding personal objects. Many of these are "solved" in theory: MANI exists, and audio CAPTCHA and scribe guidelines exist. In real time-pressured situations those fixes fail, so users fall back on trusting a sighted person.

### Cited Findings

**Cash and change**
- [OLDER, 2019] 30 totally blind participants (24 men, 6 women, aged 24–53) from 8 metro cities were interviewed (Bengaluru n=11, Delhi n=10). 25 of 30 used Android. — [Kameswaran & Hulikal Muralidhar, CSCW 2019](https://www.microsoft.com/en-us/research/uploads/prod/2022/07/cash-digital-access-vk-shm-cscw19.pdf)
- Notes and coins are hard to tell apart by touch. Users measured note length side by side. After demonetisation, note length was "no longer proportional to the denomination". Only 1 participant, a bank official, knew about the embossed identification marks. One participant called them "braille lines", though Indian notes have no braille. — [same](https://www.microsoft.com/en-us/research/uploads/prod/2022/07/cash-digital-access-vk-shm-cscw19.pdf)
- Note-scanner apps (Moneytell was named) were "simply impractical" at the moment of paying. Scanning one note at a time is slow, and the whole process has to be repeated when change comes back. So users "were invariably dependent on drivers". Quote: "If there are some 5-6 notes being given back to me, I don't really sit and cross check." Another user handed over a Rs 500 note instead of Rs 100. Some drivers "just accept it and run away." — [same](https://www.microsoft.com/en-us/research/uploads/prod/2022/07/cash-digital-access-vk-shm-cscw19.pdf)
- The hidden preparatory work: family members sort notes into different pockets or wallet folders by denomination before a trip ("my mom used to give me exact cash… put money in the shirt pocket"). Users also use the ride app's fare estimate to set aside exact cash in advance, and when no change is available they get out of the cab to ask shops for it. — [same](https://www.microsoft.com/en-us/research/uploads/prod/2022/07/cash-digital-access-vk-shm-cscw19.pdf)
- RBI's MANI app, launched 1 Jan 2020, works offline and identifies denominations of the MG and MG (New) series. It does **not** detect counterfeits, and accuracy varies with lighting, soiled notes and nearby objects. — [RBI press release](https://rbi.org.in/scripts/BS_PressReleaseDisplay.aspx?prid=49022); [Play Store listing](https://play.google.com/store/apps/details?id=com.rbi.mani)
- In a small pilot (30 students at a blind school), MANI was the **slowest** of three methods. The hardware device Notex was most effective. Tactile identification was fast but inaccurate. — [pilot study via search summary](https://library.kab.ac.ug/Record/doaj-art-abdeacd16e8e44fe9ba8e95d7eb51a8a/Description) (small, preliminary)
- A Change.org petition criticised MANI as unrealistic because many blind Indians have no smartphone. — [Change.org](https://www.change.org/p/support-us-in-making-indian-currency-accessible-for-the-blind/u/25552331)

**Banking, UPI, OTPs**
- 15 visually impaired users tested Google Pay, PhonePe and Paytm. Despite the apps' accessibility features, the study found problems with screen-reader compatibility, navigation and button labelling. — [IEEE Access, Jan 2024](https://doaj.org/article/9c55f65ecb864c5ab1ead14e43c5c18b)
- A small UPI survey (n=32, mostly students) reports two workarounds: memorising where buttons sit, and calling sighted helpers for simple transactions. — [IJRASET](https://www.ijraset.com/best-journal/accessibility-challenges-in-upibased-mobile-payment-applications) (weak sample)
- In interviews with 30 visually impaired people across India, bank officials often refused to authorise digital banking, seeing them as "incapable and illiterate". Users had to advocate for themselves just to get access. — [CSCW blog, "Advocacy as Access Work"](https://medium.com/acm-cscw/advocacy-as-access-work-how-people-with-visual-impairments-gain-access-to-digital-banking-in-india-a1b5323d9f12)
- A 2026 systematic review names authentication methods, interface labelling and navigation as persistent cross-platform barriers. — [JMIR 2026](https://www.jmir.org/2026/1/e82315/PDF)
- [OLDER, 2019] PocketATM surveyed 107 ATMs in 4 Indian cities and tested a phone-based, OTP-authorised, pre-approved withdrawal flow with 19 visually impaired users. — [ICTD 2019 paper](https://people.eecs.berkeley.edu/~rcs/research/ictd19.pdf); [MSR page](https://www.microsoft.com/en-us/research/?p=556233)
- [OLDER] Prior work (Ahmed et al., cited in CSCW 2019) found privacy problems at ATMs. Users felt safer when told who was nearby. — [cited in Kameswaran 2019](https://www.microsoft.com/en-us/research/uploads/prod/2022/07/cash-digital-access-vk-shm-cscw19.pdf)
- In April 2025 the Supreme Court directed RBI to issue time-bound instructions making the services of banks, NBFCs and fintechs fully accessible. The petition described a person who could not bank independently because every digital option was inaccessible. — [IDR](https://idronline.org/bn/article/diversity-inclusion/do-banks-account-for-persons-with-disabilities/)

**Medicines**
- Blind people cannot read the name, dosage or expiry date on foil strips or cartons. — [Change.org petition](https://www.change.org/p/mandate-universal-braille-on-medicine-packaging-in-india); [The Leaflet](https://theleaflet.in/equality/lack-of-braille-embossed-packaging-on-medicines-hampers-accessibility-among-indias-visually-impaired-population)
- In 2025 CDSCO proposed Braille embossing, Braille cards in secondary packs of more than 10 units, and **voice-enabled QR codes** on medicines. Injectables and vaccines would be exempt. It also proposed that retailers be told to read out name, dosage, use and expiry to visually impaired buyers. It sought stakeholder comments; I found no evidence the proposal is final. — [Medical Dialogues](https://medicaldialogues.in/news/industry/pharma/braille-labels-qr-code-voice-assistance-on-drugs-cdsco-seeks-stakeholder-comments-155027); [Packaging Insights](https://www.packaginginsights.com/news/braille-label-qr-code-pharma-india.html)
- A Supreme Court PIL asks whether Braille can be added to currency and medicine labels. — [MedBound Times](https://medboundtimes.com/amp/story/medbound-blog/supreme-court-seeks-input-on-braille-for-currency-and-medicine-labels)

**Buses**
- [OLDER, 2010–2013] Route numbers are shown only visually, so blind riders "miss 3-4 buses on a daily basis" or board the wrong bus. Saksham Trust and IIT Delhi (OnBoard, 14 users aged 15–35) built a system where the rider presses a button and only the matching bus announces itself. Projected cost was under USD 25 per unit. — [OnBoard TRANSED 2010](https://mrugipanchal.github.io/project/media/Onboard/OnBoard-TRANSED-2010.pdf); [IIT Delhi Assistech](https://assistech.iitd.ac.in/onboard.php)
- A survey of visually impaired people in India named finding the bus door and reading route numbers as the main sub-problems. A 2023 camera-based system recognises bus route numbers. — [TELKOMNIKA](https://telkomnika.uad.ac.id/index.php/TELKOMNIKA/article/view/19811); [Springer 2023](https://link.springer.com/chapter/10.1007/978-981-99-3656-4_8)

**Roads and walking**
- [ASSETS 2021] 14 legally blind people in an Indian metro described these problem scenarios: crossing busy highways, the monsoon, needing others' help at night, and older public transport. The authors argue that the newest assistive tech does not fit Indian infrastructure. — [Nagraj et al., Investigating the Navigational Habits of People who are Blind in India](https://mdsoar.org/items/0faf9a5d-97c3-4f5f-88f2-cb2bdab669cb)
- Medium-sized Indian towns have heavy traffic with few or ignored signals. The INDRA dataset contains pedestrian-viewpoint Indian road videos labelled for crossing safety, intended for a wearable crossing assistant. — [arXiv 2211.07916](https://arxiv.org/abs/2211.07916v2)
- AccessIndia posts list these hazards: no audible signals, **silent electric two-wheelers**, and footpaths broken, taken over by vendors, or interrupted by open drains. — [AccessIndia archive](https://www.mail-archive.com/accessindia@accessindia.org.in/msg150118.html) (anecdotal)

**Exams and scribes**
- 2013 central guidelines say scribes should face no age or qualification limits. Colleges and exam boards still impose them, such as requiring the scribe to be younger and in a lower class. Students rely on NGOs, relatives or friends. — [The News Minute](https://www.thenewsminute.com/article/visually-impaired-bengaluru-students-struggle-find-scribes-colleges-play-their-own-rules); [DNA](https://dnaindia.com/delhi/report-visually-impaired-students-struggle-to-find-scribes-to-write-exams-2588815/amp)
- Students pay Rs 200–500 out of pocket to find scribes. Scribes make mistakes: one music paper was left blank. One student lost a year when a scribe could not be found. Many teachers do not know about the extra hour blind students are entitled to. — [IDR Ground Up](https://idronline.org/ground-up-stories/the-challenge-for-blind-students-to-find-good-scribes/); [The News Minute](https://www.thenewsminute.com/article/why-exam-season-nightmare-students-visual-impairments-and-scribes-126425)
- In Tamil Nadu, scribes are paid Rs 300 for school exams but only Rs 100 for college exams. — [The Statesman](https://www.thestatesman.com/india/dearth-scribes-visually-impaired-students-tn-face-difficulties-writing-exams-1503085842.html)
- [OLDER, 2019] An IIT Kanpur questionnaire found most computer-based tests do not meet visually impaired users' needs. — [arXiv 1905.01825](https://arxiv.org/pdf/1905.01825)

**Government portals and CAPTCHAs**
- On UIDAI's portal, the audio CAPTCHA button cannot be reached by keyboard. NTA's UGC-NET site uses image CAPTCHAs. — [Newslaundry, Sept 2024](https://www.newslaundry.com/2024/09/06/why-does-india-fail-to-address-digital-accessibility-gaps)
- An audio CAPTCHA that does not say which letters are capitals "is rendered ineffective". The complaint is in a 2026 government document. — [s3waas gov PDF, Apr 2026](https://cdnbbsr.s3waas.gov.in/s39fb7b048c96d44a0337f049e0a61ff06/uploads/2026/04/202604061589859667.pdf)
- [OLDER] In an IRCTC case before the Chief Commissioner for Persons with Disabilities, an inaccessible CAPTCHA was removed from the reservation form. A CAPTCHA that stays even after OTP login has also been reported. — [AccessIndia](https://www.mail-archive.com/accessindia@accessindia.org.in/msg90129.html); [AccessIndia](https://mid.mail-archive.com/accessindia@accessindia.org.in/msg149722.html)
- The EPFO portal "has many blind spots". — [Moneylife](https://www.moneylife.in/article/epfo-portal-has-many-blind-spots-for-the-visually-challenged/66035.html)

**Finding personal objects**
- "The greater hardship a visually impaired faces is to find his own things. And one cannot always depend on someone else…" Lookout and Google Lens "cannot identify particular items" that belong to the user. — [ORBIT-India, CHI 2026](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/02/ORBIT-India-CHI-2026-Final.pdf)

### Inferences
- The common thread is **time pressure combined with a sighted counterparty**: a cab driver, shopkeeper, bank clerk, bus conductor or pharmacist. Single-item scanning tools fail here because they are too slow, not because they are inaccurate. A tool that answers "what did I just receive?" in one shot, such as recognising a fan of several notes or verifying a change total, is a different product from MANI.
- Many tasks need sighted help only at a **single checkpoint** (a CAPTCHA, a KYC step, reading the expiry date). Users likely don't count these as "problems" because a family member handles them routinely.
- The Rs 2000 note mentioned in the 2019 paper is no longer issued. Since the denomination set has changed again, the CSCW details about note length are dated, but the dependence pattern is unlikely to have changed. (Unverified inference.)

### Gaps
- I found no recent quantitative survey of how often blind Indians need sighted help for each task, such as weekly counts.
- A study reports that 51 blind smartphone users aged 18–40 in an Indian metro used coping strategies around PINs, pattern locks and passwords. It appeared in search results, but I could not confirm which URL it came from or what it found, so I can't cite it as evidence of **PIN/OTP sharing**. Kameswaran's 2024 dissertation ([Deep Blue](https://deepblue.lib.umich.edu/bitstream/handle/2027.42/193363/vaikam_1.pdf?sequence=1)) probably covers this, but it could not be fetched.
- I found no India-specific studies on cooking, grocery and product identification, queues and token displays, or signage in metro and railway stations. The CSCW paper only mentions shopping as a "collaborative act" with sighted companions.

## 2. Which costs are invisible to users themselves (time, dependence, privacy, missed information)?

### Takeaway
The costs that go unspoken: preparatory work, often done by family (sorting cash, pre-arranging fares); trusting strangers with money and credentials; missing buses every day; paying for scribes and depending on their quality; and losing the social context in WhatsApp, which is blind users' most-used app. Users frame these as habits ("I have this habit…"), not as problems, which fits the advisor's observation.

### Cited Findings
- Users describe sorting notes into a fixed order as a habit ("I invariably have this habit of keeping the highest denomination note at the back"). Family members do this preparation, and users limit how much cash they carry because they fear theft by drivers or co-passengers. — [CSCW 2019](https://www.microsoft.com/en-us/research/uploads/prod/2022/07/cash-digital-access-vk-shm-cscw19.pdf)
- Users "neither liked the fact that they had little choice but to trust the driver". They lean on the ride app's customer support as recourse after fraud. — [same](https://www.microsoft.com/en-us/research/uploads/prod/2022/07/cash-digital-access-vk-shm-cscw19.pdf)
- [OLDER] Evidence that blind people on mobile money share PINs, with resulting fraud, comes from Kenya's M-PESA. The CSCW paper cites it as related work, not as an India finding. — [cited in CSCW 2019](https://www.microsoft.com/en-us/research/uploads/prod/2022/07/cash-digital-access-vk-shm-cscw19.pdf)
- Blind riders miss 3–4 buses a day and lose time and work opportunities. — [OnBoard, OLDER](https://mrugipanchal.github.io/project/media/Onboard/OnBoard-TRANSED-2010.pdf)
- [CHI 2021] For expert blind smartphone users, WhatsApp is the most-used app at about 42 min/day, ahead of Phone and YouTube. Sighted friends and family are a main way they learn new features. — [Jain et al. CHI 2021](https://homes.cs.washington.edu/~mohitj/pdfs/c32-chi-2021.pdf); [MSR](https://www.microsoft.com/en-us/research/?p=744259)
- [ASSETS 2025] In WhatsApp, typing indicators, animations and colour-coded status signals either do not reach blind users or arrive as noise. The social context of group chats is inaccessible. Users depend on peer networks and have to relearn the app after each UI update. Infrastructure matters too: shared devices, low-end phones, and screen readers that announce private content aloud. — [Bhowmick et al., "Crippin' WhatsApp's Interaction Design", ASSETS 2025 (summary)](https://a11y-paradise.onrender.com/reviews/69aad7fe93a93151e1c5d695)
- Over 82% of images sent to visual Q&A platforms by blind or low-vision users had errors such as framing or blur (Brady et al., cited). Facebook groups and loved ones are a common channel for remote sighted help. — [Swansea India object-recognition diary study (CHI 2025)](https://cronfa.swan.ac.uk/Record/cronfa68876)
- [SOUPS 2026] Many images blind users capture contain private information. This matters whether the image is shared with volunteers, paid assistants or AI. — [Akter et al., SOUPS 2026](https://www.usenix.org/system/files/soups2026-akter.pdf)
- ORBIT-India participants avoided recording keys in case "the key number" was visible. Several recorded away from family members. — [ORBIT-India CHI 2026](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/02/ORBIT-India-CHI-2026-Final.pdf)
- Most Indian streaming platforms offer little audio description, and films have the largest gap (The Hindu review, as reported). Blind fans follow cricket through **radio commentary**. — [inkl/news report](https://www.inkl.com/news/cricket-goes-inclusive-indian-sign-language-and-audio-descriptive-feed-for-t20-world-cup); [Free Press Journal](https://www.freepressjournal.in/amp/sports/they-are-extremely-excited-mumbai-indians-esa-initiative-gives-blind-children-their-first-live-ipl-experience-at-wankhede)
- Disney Star ran an audio-descriptive feed for only 10 matches of the T20 World Cup 2024 (India matches, semis and final). It was a one-off and not standard. — [Disney Star newsroom](https://disneystar.com/newsroom/disney-star-to-include-an-indian-sign-language-and-audio-descriptive-feed-for-the-icc-men-s-t20-world-cup-2024?page=251); [Outlook](https://www.outlookindia.com/sports/cricket/icc-t20-world-cup-2024-broadcasters-announce-special-feed-for-hearing-visually-impaired-fans)
- **Camera framing and visibility on calls:** a blind participant said no app tells you "whether it is exactly in the frame… in center or… right hand side… upper side." With guided cues, another participant recorded video on his own for the first time. — [ORBIT-India CHI 2026](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/02/ORBIT-India-CHI-2026-Final.pdf)
- [Not India-specific, W4A 2022] In remote sessions with 12 blind participants, a laptop camera fully captured the activity in only 3.7% of frames, compared with 58.7% for smart glasses. — [Lee, Hong et al.](https://par.nsf.gov/servlets/purl/10344788) (cited via search summary). Video-call framing for blind users is described as an unsolved problem: without seeing the field of view, a user "cannot determine whether their face is correctly framed". — [arXiv 2605.19638](https://arxiv.org/pdf/2605.19638)

### Inferences
- **Missed information** is the largest cost and the least visible one. Images, memes and forwarded posters in WhatsApp groups, live cricket visuals beyond the commentary, the visual parts of films, signboards, and one's own appearance on video calls are all unseen. Users who have never had access to this content are unlikely to say they miss it, which matches the advisor's point that "users may not know what experiences are possible".
- Privacy loss is largely structural: helpers see OTPs, balances and messages, and screen readers speak aloud in shared homes. On-device processing and selective redaction are therefore design requirements, not extras.

### Gaps
- I found no India-specific study on how blind people deal with WhatsApp **images, forwards and memes**. The ASSETS 2025 summary did not cover them.
- I found no India study on blind users' visibility, lighting or appearance on video calls, including for online interviews and classes.
- I found no quantified time-cost study comparable to the 3–4 missed buses figure for other tasks.

## 3. What do NGOs, forums and Indian research groups report?

### Takeaway
Indian evidence comes mainly from a small set of groups: the MSR India / Kameswaran line (cash, ride-hailing, banking), IIT Delhi Assistech with Saksham (OnBoard, SmartCane), Swansea with MSR (object recognition, ORBIT-India), XRCVC (banking), and the AccessIndia list for CAPTCHA, portal and street-hazard complaints. NGO output centres on hardware launches and advocacy rather than published studies of everyday needs.

### Cited Findings
- XRCVC published "Banking on Accessibility" in June 2022 [OLDER]. — [XRCVC PDF](https://www.xrcvc.org/docs/Banking%20on%20Accessibility%20by%20XRCVC%20June%202022.pdf) (not read in full)
- Saksham Trust, IIT Delhi and Phoenix Medical Systems produced SmartCane and the Tacread Braille device. Saksham co-ran a distribution of AI smart glasses to more than 300 blind students in Delhi. — [Careers360](https://news.careers360.com/iit-delhis-ncaht-launches-assistive-technology-products-for-visually-impaired/amp); [VOSAP](https://www.voiceofsap.org/event/vosap-enablement-of-blind/)
- On 7 July 2026, the Blind Relief Association and Torchit launched Jyoti AI Vision Glasses, Jyoti AI Web, a foldable smart cane and the EnableMart resource centre. AIIMS Delhi ran user evaluations. The news coverage gives no features, languages or price. — [webindia123, Jul 2026](https://news.webindia123.com/news/articles/India/20260707/4472088.html)
- Vision-Aid worked with Shroff's Charity Eye Hospital on smart vision glasses (Apr 2023) [OLDER]. — [Business Standard](https://www.business-standard.com/india-news/delhi-hospital-launches-smart-vision-glasses-for-visually-impaired-blind-123040600662_1.html)
- India's AIKosh lists "AISee" as an accessibility use case. — [AIKosh](https://aikosh.indiaai.gov.in/home/use-cases/details/aisee_from_accessibility_tool_to_intelligent_companion.html) (not read)
- AccessIndia list threads cover CAPTCHA, IRCTC, railway concession policy and road hazards. — [mail-archive](https://www.mail-archive.com/accessindia@accessindia.org.in/msg149708.html)
- An AccessIndia thread argues that medicine labels are "the real accessibility concern of blind people". — [AccessIndia](https://www.mail-archive.com/accessindia@accessindia.org.in/msg101838.html)

### Inferences
- NGOs are putting resources into **smart glasses and hardware**. Open, software-only, pluggable layers for Indian contexts appear underserved.

### Gaps
- I did not reach the public outputs of Mitra Jyothi, Enable India or NAB on everyday-needs research. The searches surfaced only product launches.
- I did not search AppleVis for India-specific threads. Note that most Indian blind users are on Android: 25 of 30 in the CSCW study.

## 4. Existing tools and where they fall short in India

### Takeaway
Seeing AI, Lookout, Be My Eyes and Envision are in use in India. Their gaps for Indian users are: training data that doesn't match Indian objects, low light and low-end Android cameras, limited Indian-language coverage (especially in the AI features), no recognition of personal items, slowness in time-pressured transactions, and privacy concerns. The Indian tools are MANI (currency only, single note, no counterfeit check), Kibo (document reading in Indian languages) and new smart glasses.

### Cited Findings
- Models are "trained on data from high-resource contexts, not… India's material culture". Examples of Indian objects: steel glasses, hair oil, bangles, belan (rolling pin), bindi, almirah, and toothbrushes kept by the kitchen sink. Indian photos come with frequent low light and lower-end Android cameras. — [ORBIT-India CHI 2026](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/02/ORBIT-India-CHI-2026-Final.pdf)
- ORBIT-India contains 105,243 images from 587 videos covering 76 objects, collected by 12 blind or low-vision collectors. The protocol was available only in Hindi and English, and the authors flag 121+ Indian languages plus local-language packaging, newspapers and signage as uncovered. — [same](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/02/ORBIT-India-CHI-2026-Final.pdf)
- Users name objects in local or idiosyncratic ways ("belan", "Cain" for cane). One user typed "lamps" for eyeglasses to get around TalkBack typing problems. — [same](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/02/ORBIT-India-CHI-2026-Final.pdf)
- Be My Eyes lists 185 languages for volunteers, but the Be My AI feature is listed at 36 languages. Indian-language coverage of the AI feature is unconfirmed. Be My Eyes' own Gujarat story credits Indian-language volunteer matching, which is promotional. — [App Store](https://apps.apple.com/in/app/apple-store/id905177575); [Be My Eyes Gujarat](https://www.bemyeyes.com/?p=21190397)
- Kibo (Trestle Labs, Bengaluru) reads printed and handwritten text in 12–15 Indian languages. Sources conflict, citing 22 or 60 languages. It reports more than 193,000 users and over 650 institutions as of 2024. — [TCS Pace](https://tcs.com/what-we-do/pace-innovation/article/kibo-xs-accessibility-solutions-visually-impaired); [Zero Project](https://zeroproject.org/view/project/6d808d89-4caa-ef11-b8e9-0022489c2733); [YourStory 2024](https://yourstory.com/herstory/2024/06/100-emerging-women-leaders-assistive-tech-kibo-visually-impaired)
- For MANI's limits, see Q1: offline, single note, no counterfeit check, slowest in a pilot.
- Lookout's directional framing cues ("move your phone right…") were valued and transfer to other tasks. — [ORBIT-India](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/02/ORBIT-India-CHI-2026-Final.pdf)

### Inferences
- The gap is less about recognition and more about **context**: Indian objects and languages, fast multi-item transactions, personal items, privacy, and low-end phones.

### Gaps
- I did not verify current (2026) Indian-language support in Seeing AI, Lookout or Envision, or whether Lookout has a rupee currency mode. Check the product pages.
- I did not check Sugamya Bharat app reviews.
- The Swansea CHI 2025 India diary study PDF returned 403, so I could not extract its detailed failure modes.

## 5. Which gaps suit a niche, open (pluggable, API-first) student project?

### Takeaway
The best candidates share four traits. They hit a recurring Indian checkpoint, today's tools fail on speed or context there rather than on core capability, the parts are pluggable (recognisers, languages, data sources), and a student team can build a slice in one semester. Ranked by fit for the team, these are my inferences from the evidence above.

### Cited Findings
- The OnBoard architecture is user-triggered, so only the bus the rider selected announces itself. A cheap, protocol-level approach has precedent. — [OnBoard](https://mrugipanchal.github.io/project/media/Onboard/OnBoard-TRANSED-2010.pdf)
- CDSCO's proposed voice-enabled QR codes on medicines would need a reader and a lookup service. — [Medical Dialogues](https://medicaldialogues.in/news/industry/pharma/braille-labels-qr-code-voice-assistance-on-drugs-cdsco-seeks-stakeholder-comments-155027)
- Personalised, teachable recognition of one's own objects is valued, and the Indian dataset now exists. — [ORBIT-India](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/02/ORBIT-India-CHI-2026-Final.pdf)
- Non-visual framing guidance enabled independent recording. — [same](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/02/ORBIT-India-CHI-2026-Final.pdf); [Rochester PortraitFramer](https://cs.rochester.edu/hci/pubs/pdfs/supporting-blind-photography.pdf)

### Inferences (candidate niches)
1. **"Am I visible?" self-view assistant for video calls and interviews.** It would report framing, face centring, lighting, eye line, background clutter and camera-off status. This is a confirmed unsolved gap with no India tool, and the advisor suggested it. It can be built on-device with face detection. It extends naturally to plugins for Meet, Zoom and the browser, and to selfies and ID-photo capture for KYC.
2. **WhatsApp media describer in Indian languages.** It would describe forwarded images, posters, memes and screenshots via the Android share sheet, with pluggable model backends (local, Sarvam, other LLMs) and language packs. WhatsApp is blind users' most-used app, and missed visual information is a cost users don't name.
3. **Live sports and media "commentary layer".** It would supply event-driven descriptions for cricket from live scorecards and ball-by-ball APIs, plus plugins for other sports and shows. AD feeds are one-offs and blind fans already rely on radio, so it fits an open API design (sources in, narration out, in any language).
4. **Transaction-mode cash helper.** One shot would read several notes ("you are holding 2×500, 1×100") and verify change against the expected total. This targets the documented failure of single-note scanning, though competition from MANI and Lookout and the shift to UPI reduce the novelty.
5. **Medicine and product label reader.** It would extract name, dose and expiry from Indian strips and cartons, with a plugin interface for CDSCO voice-QR codes if they are mandated. It is regulation-aligned, but OCR on foil strips is hard.
6. **Bus identification.** The team could revisit OnBoard as software: camera route-number recognition plus city GTFS or live-bus APIs such as BMTC. It is high-impact, but real-world testing is harder for a student team.
7. **CAPTCHA and portal friction logger.** A crowdsourced registry of inaccessible government flows, with an API others can extend, would support advocacy. Solving CAPTCHAs automatically is ethically and legally risky.
- Recommendation for the team to validate with the advisor: #1 or #2. Both are niche, both can be built in a semester, both are pluggable by nature, both match the advisor's "users don't know what's possible" framing, and neither competes directly with MANI or Kibo.

### Gaps
- None of these has India-specific user validation yet. Interviews through the advisor's training network, or posts on AccessIndia, should confirm the priority order.
- I did not check API availability for Indian cricket ball-by-ball feeds or BMTC live data.

# Hidden everyday barriers for people with cognitive, intellectual, learning, neurodevelopmental and psychosocial disabilities (and low literacy) in India

Research date: 17 Dec 2026. 15 tool calls, mostly search snippets plus a few primary documents (W3C, RBI, CBSE circulars, PMC papers). Older findings are marked [OLD: year]. Anything in "Inferences" is my reasoning and is not a cited fact.

## 1. Complex language (forms, legal/medical/bank text, exam papers) and whether India has an easy-read or plain-language standard or tool

### Takeaway
India has **no national easy-read or plain-language standard**. The RPwD Act 2016 requires "easy to read" formats, and IS 17802 (ICT accessibility, mandated by gazette) mentions cognition. But IS 17802 only tells you to see a cognitive annex. It is adapted from the EU EN 301 549 standard, and its changes for India are limited to the RPwD Act and script processing. Easy-read material in Indian languages exists only as scattered one-off documents, for example an Odia easy-read version of the RPwD Act. This is a clear gap where open software could help.

### Cited Findings
- The RPwD Act (Chapter VIII, s.42) requires all content in audio, print and electronic media to be accessible, **including in easy-to-read formats**, and calls for signage in easy read and Braille — [Easy Read of RPwD Act 2016, Commonwealth Disability Peoples' Forum (Odia translation, Dr. Sruti Mahapatra)](https://commonwealthdpf.org/wp-content/uploads/2024/02/Easy-Read-of-RPwD-Act-2016-2.pdf)
- That easy-read RPwD Act guide is one of the few Indian easy-read documents I found. It exists in English and Odia, not Hindi, and covers only parts of the Act — [CDPF PDF](https://commonwealthdpf.org/wp-content/uploads/2024/02/Easy-Read-of-RPwD-Act-2016-2.pdf)
- IS 17802 Part 1 (2021) covers ICT functional performance for users with "limited cognition, language and learning". It is based on the European CEN/CENELEC/ETSI requirements, and its India-specific changes are limited to referencing the RPwD Act and official languages. Cognitive guidance is only an informative annex (Annex D, "further resources") — [IS 17802-1:2021 PDF](https://broadbandindiaforum.in/wp-content/uploads/2022/08/IS-17802_1_2021.pdf?utm_source); [BIS standard details](https://www.services.bis.gov.in/php/BIS_2.0/bisconnect/knowyourstandards/Indian_standards/isdetails/MjY3NTI=)
- A 2023 amendment to the RPwD Rules requires ICT products and services to comply with IS 17802 Parts 1 and 2 — [RPwD Amendment Rules 2023, NIEPMD](https://www.Niepmd.Tn.Nic.In/documents/RPwdAmaid_17052023.pdf)
- A 2023 subcommittee report on Indian-language accessibility notes that the standard covers only Indian-language *script processing*. It says text and speech processing need development in the next version — [Indian Language Resources Accessibility Subcommittee report (GlobalSpec listing)](https://standards.globalspec.com/std/14628794/indian-language-resources-accessibility-subcommittee-report)
- In Sept 2025 the government issued **draft** accessibility standards for everyday products. They ask for large-print labels, easy-to-open packaging and **simplified instructions** for cognitive accessibility. They are still a draft — [Business Standard](https://www.business-standard.com/india-news/govt-issues-new-draft-with-accessibility-standards-for-everyday-products-125090600256_1.html); [Tribune](https://www.tribuneindia.com/news/india/easy-access-for-persons-with-disabilities-centre-issues-draft-standards-for-everyday-products)
- The NHRC has published a plain-language overview of the RPwD Act and the National Trust Act. It is a booklet, not a standard — [NHRC Disability Rights](https://nhrc.nic.in/sites/default/files/DisabilityRights.pdf)
- W3C COGA ("Making Content Usable for People with Cognitive and Learning Disabilities", Working Group Note, 2021) is the main international design guide. It groups design patterns under objectives such as "Help users understand what things are and how to use them" and "Ensure processes do not rely on memory" (it calls out long passwords and voice menus that require remembering a term), and it asks designers to involve users in research and testing. It is supplemental guidance, **not required for WCAG conformance** — [W3C COGA](https://www.w3.org/TR/coga-usable/)

### Inferences
- There is a three-layer gap. (a) The RPwD Act requires easy-read. (b) No Indian standard says what easy-read in Hindi, Tamil or other languages looks like: sentence length, vocabulary, icons, numerals, or how to handle formal Hindi and Sanskritised official vocabulary. (c) No tool produces it. An open, API-first "easy-read in Indian languages" service fits this gap closely. It could offer a rewrite endpoint plus a readability or "easy-read conformance" checker, with templates for government forms, bank terms and prescriptions, and the rules would need validating with users. This inference is backed by the absence of any standard or tool in my searches. It is not proof that none exists.
- COGA patterns are written for English web content. Adapting them to Indic-language UI and IVR (for example, IVR menus that require remembering numbers) would be new, citable work.

### Gaps
- I could not access IS 17802 Annex D itself.
- I found no Indian readability metric or validated easy-read guideline for Hindi or other Indian languages, and no peer-reviewed evaluation of LLM simplification for Indian-language government text. The absence is real, but my search was limited (1–2 queries).
- I did not check whether Bhashini or other government language-AI efforts offer text simplification. This needs a direct check.
- I found no hard data on how often exam papers or legal and medical documents are misread.

## 2. Undiagnosed learning disabilities: prevalence, exam accommodations (RPwD / CBSE), scribes, extra time, stigma

### Takeaway
Screening studies put specific learning disorder (SLD) at about **8% of Indian schoolchildren** (range 3–10%+). Official census counts are far lower. Accommodations exist but depend on certification: scribe or reader, 20 min/hour extra time, and exemption from the third language. Families have to know the accommodations exist, get an assessment from an authorised body, and file paperwork through the school. The disability is "invisible", so many children go undetected or are labelled lazy.

### Cited Findings
- A 2023 systematic review and meta-analysis (6 screening studies, 8,133 children) estimates SLD prevalence in India at **8% (95% CI 4–11%)**. Indian estimates range from 3% to 10% — [PMC10159575](https://pmc.ncbi.nlm.nih.gov/articles/PMC10159575)
- The 2011 Census used a single screening question that likely undercounts disability. Direct questions about disability status tend to underestimate prevalence — [PMC5587327](https://pmc.ncbi.nlm.nih.gov/articles/PMC5587327) [OLD: census 2011]
- A 2005 Indian Pediatrics paper (Karande & Kulkarni) calls SLD an "invisible handicap" — [Springer chapter citing it](https://link.springer.com/10.1007/978-981-13-0077-6_19) [OLD: 2005]. A 2018 paper argues that LD's hidden nature makes prevalence hard to estimate and puts it near 10% — [Springer 2018](https://link.springer.com/article/10.1007/s42087-018-0035-5/fulltext.html)
- A 2025 sociology conference paper frames children with LD in India as marginalised along intersecting lines (caste, religion, gender, disability) — [ISA Forum 2025](https://isaconf.confex.com/isaconf/forum2025/webprogram/Paper159396.html)
- CBSE allows candidates with RPwD Act disabilities a scribe, extra time, or both. Compensatory time is **60 min for a 3-hour paper** (20 min/hour) — [CBSE PwD notification](https://www.cbse.gov.in/cbsenew/bylawspdf/PWD%20NOTIFICATION.pdf); [CBSE CWSN circular 12.4.2019](https://cbse.gov.in/newsite/attach/6.CR-%20CWSN%2012.4.2019.pdf) [OLD: 2019]
- Class X candidates with RPwD disabilities are exempt from the third language. A 2016 CBSE consolidated circular let students with LD study only one compulsory language — [CBSE consolidated circular 2016](https://www.cbseacademic.nic.in/web_material/Circulars/2016/06_Consolidated_Circular_regarding_differntly_abled.pdf) [OLD: 2016]; [Indian Kanoon filing](https://future.indiankanoon.org/doc/188524345)
- Requests need a "specific recommendation by the competent medical authority / qualified psychological consultants" and go through the school to the CBSE Regional Office — [CBSE CWSN circular 2019](https://cbse.gov.in/newsite/attach/6.CR-%20CWSN%2012.4.2019.pdf) [OLD: 2019]
- NIOS has its own separate provisions for learners with disabilities, a common route for students who leave mainstream boards — [NIOS provisions for LwD](https://www.nios.ac.in/media/documents/PWD/provisionforlwd.pdf)
- A Dec 2024 government compilation of AICTE, CBSE, MoE, NCERT, UGC and DEPWD orders says institutions must **detect** SLD and provide reasonable accommodations — [DEPwD compilation, Jan 2025 upload](https://cdnbbsr.s3waas.gov.in/s3e58aea67b01fa747687f038dfde066f6/uploads/2025/01/20250106758413473.pdf)

### Inferences
- Taking 8% of India's roughly 250M school-age children (my rough denominator, not sourced) gives about 20M children with SLD. Board-exam accommodation numbers are almost certainly a small fraction of that. The hidden problem is the chain from detection to certification to an accommodation request, not the rules themselves.
- Possible software points: (a) a screening-awareness tool for parents and teachers in Indian languages (not a diagnosis). (b) An "accommodation navigator" that turns CBSE, state-board and NIOS rules into a checklist with deadlines and certificate formats. (c) Reading supports during study, such as text-to-speech, dyslexia-friendly rendering and simplified question paraphrase for practice papers.
- Scribe quality is a hidden friction. Scribes are often strangers with varying skill, and the student must dictate the whole paper. I found **no source** on this, so treat it as a hypothesis to test in interviews.

### Gaps
- I found no 2025–26 CBSE circular. Current certificate formats and deadlines are unverified.
- State boards (Karnataka SSLC and others) have different rules that I did not cover. Maharashtra Dyslexia Association and Madras Dyslexia Association material was not retrieved.
- I found no data on how many students actually receive accommodations, on dropout rates linked to LD, or on adult undiagnosed dyslexia in the workplace.

## 3. Autism (sensory overload, communication / AAC such as Avaz, routines and visual schedules) and ADHD (task management)

### Takeaway
India has a home-grown AAC app (Avaz, from IIT Madras) with several Indian-language vocabularies, but price and device access are barriers. Sensory and hidden-disability support in public places is starting at a few airports through the Hidden Disabilities Sunflower scheme (BLR, DEL, HYD, TRV). It does not extend to everyday places such as hospitals, government offices, trains or markets. ADHD is common in screening studies (child pooled about 7%, adult screen-positive 5–26%) and is underdiagnosed, especially in girls and women.

### Cited Findings
- Avaz is described as India's first successful AAC intervention. It started as a tablet developed at IIT Madras and is now an Android/iPad app — [Wikipedia: Avaz app](https://en.wikipedia.org/wiki/Avaz_app); [TechCrunch on seed funding](https://techcrunch.com/?p=990320)
- Avaz India vocabulary covers several Indian languages. The store listing says 7, naming Tamil, Hindi, Telugu, Kannada, Malayalam and Marathi (plus presumably English) — [App Store: Avaz India](https://appadvice.com/app/avaz-india-communication-app/568584776)
- Sources conflict on cost. An older news report puts it at about US$100–110 in India vs $200 in the US — [The News Minute](https://www.thenewsminute.com/atom/how-startup-chennai-helping-kids-autism-communicate-66158) [OLD: date not confirmed, likely ~2017]. The current Apple India listing is free with in-app purchases — [App Store India](https://apps.apple.com/in/app/avaz-aac/id909574843)
- Kempegowda International Airport, Bengaluru, joined the Hidden Disabilities Sunflower network in Dec 2022. Lanyards are available at "Care by BLR" kiosks — [HD Sunflower: BLR](https://hdsunflower.com/eg/insights/post/kempegowda-international-airport-becomes-sunflower-friendly)
- Delhi Airport (DIAL) became Sunflower-friendly and trained passenger-facing partners — [HD Sunflower: Delhi](https://hdsunflower.com/insights/post/delhi-airport). Hyderabad (GHIAL) also joined — [HD Sunflower: Hyderabad](https://hdsunflower.com/insights/post/hyderabad-international-airport). Thiruvananthapuram became the first Kerala airport to join in Feb 2026 — [Onmanorama, Feb 2026](https://www.onmanorama.com/travel/travel-news/2026/02/12/thiruvananthapuram-airport-autism-assistance.html)
- The Sunflower lanyard is a signal, not a guaranteed service (no guaranteed fast track). Listed hidden disabilities include autism, dementia and intellectual disability — [Islands.com explainer](https://www.islands.com/1681700/what-means-sunflower-lanyard-traveling-airport-disability/)
- ADHD in adults: a 2024 systematic review plus a cross-sectional study found prevalence of **5.48–25.7%** across general and specific Indian populations. **14%** of young adults screened in Delhi-NCR were positive (screening, not diagnosis) — [PMC11271988](https://pmc.ncbi.nlm.nih.gov/articles/PMC11271988)
- ADHD in children: 9.57% (67/700) of primary schoolchildren in Hyderabad — [Annals of Child Neurology, Oct 2024](https://doaj.org/article/88192e9f4a5447ed947c0c69165cf642). A review cited in a 2025 commentary gives point prevalence of 1.3–28.9%, pooled **7.1%**. Underdiagnosis persists in females and minorities because of cultural and systemic barriers — [Univ. of Greenwich, Morgan 2025](https://gala.gre.ac.uk/id/eprint/48880/); [CodeBlue 2025](https://codeblue.galencentre.org/2025/06/a-silent-struggle-for-people-suffering-from-attention-disorder/) (the two disagree on the review's date)

### Inferences
- **Hidden friction: "not knowing what is possible".** Families of autistic children often do not know that AAC, visual schedules, social stories or sensory accommodations exist or can be requested. This matches the advisor's point. A low-cost, open AAC and visual-schedule backend would let NGOs and therapists build their own front-ends. It would need open Indian-language symbol sets and TTS voices (Indian-language TTS is now widely available).
- The Sunflower scheme reaches only airports. An open "hidden-disability passport" or "sensory map" layer for crowd-sourced quiet hours and sensory ratings of hospitals, offices and metro stations is an idea with **no Indian equivalent found**. It is unvalidated.
- For ADHD, the everyday frictions are deadlines on government and college portals, multi-step forms that time out, and lost documents. A "life-admin copilot" that breaks bureaucratic tasks into steps and sends reminders on WhatsApp could serve ADHD, LD and low literacy users alike. This is hypothetical.

### Gaps
- I found no Indian data on sensory overload in public places, on AAC adoption rates, or on autism prevalence (the searches did not return India autism prevalence). I did not retrieve Action for Autism material.
- I found no source on visual-schedule or routine tools built for India.
- I found no Indian study of adult ADHD workplace or task-management problems.

## 4. Dementia and elderly users: medication adherence, scams and fraud (UPI, "digital arrest"), wayfinding and wandering

### Takeaway
About **8.8 million** Indians aged 60+ (7.4%) have dementia (LASI-DAD 2023), projected at 16.9M by 2036. Fewer than 10% are diagnosed or treated. Older people are the main targets of "digital arrest" and similar frauds. The MHA told the Supreme Court about ₹3,000 crore had been lost, mostly by the elderly. Wandering and going missing is a known, under-supported risk. I found **no data linking dementia specifically to fraud susceptibility**, and none on medication adherence.

### Cited Findings
- LASI-DAD: dementia prevalence among adults 60+ in India is **7.4%**, about **8.8 million** people. Rates are higher in women and rural areas, and range from 4.5% (Delhi) to 11.0% (J&K) — [Lee, Meijer, Langa et al., Alzheimer's & Dementia 2023, PMC10338640](https://pmc.ncbi.nlm.nih.gov/articles/PMC10338640/); [FIC/NIH summary](https://www.fic.nih.gov/News/GlobalHealthMatters/march-april-2023/Pages/new-estimate-dementia-prevalence-magnitude-india-challenge.aspx); [Newslaundry Jul 2025](https://www.newslaundry.com/2025/07/28/indias-dementia-emergency-9-million-cases-set-to-double-by-2036-but-systems-unprepared)
- This is higher than the 5.3M estimate in the Dementia in India 2020 report — [FIC/NIH](https://www.fic.nih.gov/News/GlobalHealthMatters/march-april-2023/Pages/new-estimate-dementia-prevalence-magnitude-india-challenge.aspx)
- Fewer than 10% of people with dementia in many LMICs, including India, ever get a diagnosis, care or appropriate treatment. About 90% in India get no basic evidence-based care — [The News Minute](https://www.thenewsminute.com/delve/sheltering-wandering-mind-why-india-needs-more-daycares-people-dementia-82892); [Citizen Matters](https://citizenmatters.in/articles/how-to-deal-with-dementia-patients-guide-bangalore) (secondary, advocacy-grade)
- More than 13,200 elderly people went missing in 2016 (NCRB). One tracking initiative estimates 80% involve dementia, but that is an advocate's estimate, not an official figure — [Citizen Matters](https://citizenmatters.in/articles/how-to-deal-with-dementia-patients-guide-bangalore) [OLD: 2016 data]
- Wandering raises the risk of falls, injury and going missing. Indian caregivers rarely get structured training to manage it — [Indian Journal of Psychological Medicine, Sep 2021](https://doaj.org/article/1d050753f0e2473b81c538968e0c03d6) [OLD: 2021]
- Of 60 active "digital arrest" cases studied by Delhi Police IFSO, 45 targeted the elderly. The MHA told the Supreme Court that digital arrest scams, mostly against the elderly, have stolen about ₹3,000 crore — [ThePrint](https://theprint.in/feature/india-elderly-losing-savings-scams-health-problems/2651557)
- Fraud causes fear, paranoia and **cognitive decline** in older victims (Safer Internet India report) — [ThePrint](https://theprint.in/feature/india-elderly-losing-savings-scams-health-problems/2651557)
- Seniors are the fastest-growing target group. The RBI's proposed payment "kill switch" helps only if seniors can find and activate it quickly — [Moneylife](https://moneylife.in/article/fraud-alert-why-seniors-are-in-the-crosshairs/80241.html)
- "Digital arrest" has no legal basis under the Bharatiya Nyaya Sanhita, and the RBI has publicly warned that it is not real — [The Leaflet](https://theleaflet.in/amp/story/digital-rights/can-indias-legal-system-combat-the-rising-threat-of-digital-arrest-scams); [Outlook Money](https://www.outlookmoney.com/news/digital-arrest-scams-why-senior-citizens-are-being-targeted-and-what-to-do)
- An elderly couple lost ₹2.4 crore in one digital-arrest scam — [Digit](https://digit.in/news/general/elderly-couple-loses-rs-2-4-cr-in-digital-arrest-scam-heres-what-happened-and-how-to-stay-safe.html)
- Age-tech startups present senior fraud as a "silent crisis" in 2026 — [YourStory Feb 2026](https://yourstory.com/2026/02/how-age-tech-can-solve-indias-silent-crisis-digital-fraud-targeting-seniors)
- The RBI's Oct 2024 circular (RBI/2024-25/83) asks all payment system participants to review their systems and devices for accessibility for PwDs, follow the Finance Ministry's "Accessibility Standards and Guidelines for Banking Sector" (Feb 2024), and file action plans. Coverage focuses on POS devices and physical access. **Cognitive accessibility and UPI-app UX are not specifically mentioned** in the results I saw — [RBI notification](https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=12741); [ThePrint](https://theprint.in/economy/rbi-directs-payment-service-providers-to-enhance-accessibility-for-persons-with-disabilities/2309740)

### Inferences
- **Scam-defence layer.** People with dementia, intellectual disability, acquired brain injury and low literacy share the vulnerability that drives digital-arrest and UPI "collect request" fraud. These are trust in authority, trouble holding context across a long call, and difficulty spotting urgency manipulation. A "trusted-circle second opinion" API is one option. The user forwards a suspicious message, call summary or payment request and gets a plain-language verdict in their language, plus an optional alert to a trusted family member. NGOs, banks or messaging bots could build on it. It fits an open API model, but it needs care with false negatives and liability.
- The RBI and Finance Ministry accessibility rules give a regulatory hook for proposing cognitive-accessibility guidance for payment apps: confirmation screens in plain language, cooling-off periods, and supported decision-making with a trusted contact.
- Wayfinding and wandering: the low-tech workaround today is ID bracelets or cards and police missing-person reports. An open "return-me-home" QR or ID card service that is privacy-preserving and works without a smartphone is a buildable service-learning prototype. I found no Indian evaluation of such tools.
- Medication adherence for people with dementia, who often take several drugs for other conditions, is likely a significant friction. I have **no Indian source** for it. Pictorial, voice-first reminders in the local language are a candidate feature.

### Gaps
- I found no ARDSI guidance or data on fraud or adherence. Dementia-specific fraud data for India is missing.
- I found no Indian medication-adherence data for dementia or cognitive impairment.
- I did not research acquired brain injury (TBI or stroke) separately. Prevalence and rehabilitation gaps were not covered.
- NPCI/UPI-specific accessibility or fraud-safety features for cognitively impaired users were not checked.

## 5. Psychosocial disability: overwhelming interfaces, crisis services, access to entitlements

### Takeaway
The treatment gap for mental disorders in India is **70–92%**, with about 0.3 psychiatrists per lakh people. Tele-MANAS, the government tele-mental-health line, has scaled (about 30 lakh calls since launch, 20 languages). It is the main crisis-adjacent service. Getting disability entitlements requires a certificate assessed with the IDEAS scale and a benchmark of 40%+ disability, a process that is contested, poorly understood and heavy on paperwork.

### Cited Findings
- NMHS 2015–16: **10.6%** of Indian adults have a mental disorder — [Advancing Mental Healthcare in India, MoHFW](https://mohfw.gov.in/press-info/8322) [OLD: survey 2015–16]
- The treatment gap is **70–92%** (MoHFW policy document, 2025) — [PIB Feb 2025 backgrounder](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/feb/doc202527497201.pdf); [Deccan Herald gives "about 70–90%"](https://deccanherald.com/health/healthcare/british-journal-recognises-indias-tele-manas-as-worlds-largest-govt-led-mental-health-initiative-4079475). I could not source an "83%" figure.
- India has about **0.3 psychiatrists per lakh** people vs the WHO minimum of 3 per lakh — [The Week, Dec 2025](https://www.theweek.in/news/health/2025/12/11/why-are-mental-health-services-still-out-of-reach-for-millions-in-india.html)
- Tele-MANAS handled 12,33,399 calls in 2025 and more than **29.82 lakh** since launch. 53 cells in 36 States/UTs offer services in **20 languages** (as of 27 Nov 2025) — [PIB, Dec 2025](https://pib.gov.in/PressReleasePage.aspx?PRID=2199421)
- Tele-MANAS has been called the world's largest government-led mental health initiative (British Journal of Psychiatry recognition) — [Deccan Herald](https://deccanherald.com/health/healthcare/british-journal-recognises-indias-tele-manas-as-worlds-largest-govt-led-mental-health-initiative-4079475)
- A disability certificate is needed for most central and state social protection schemes. Only people with benchmark disability (40%+) qualify — [PMC11293286](https://pmc.ncbi.nlm.nih.gov/articles/PMC11293286)
- Mental illness is assessed with the IDEAS scale. Most certificates go to people with severe mental illness, though the gazette does not restrict them to that group — [Indian J Psychol Med / SAGE](https://journals.sagepub.com/doi/pdf/10.1177/0253717621997180)
- An advocate quoted by ThePrint says about 90% of people do not know about the online disability certificate and about 60% do not know about the UDID card. Applicants confuse the UDID card with the certificate, and the burden of proof across welfare, medical board and department checks falls on the individual — [ThePrint ground report](https://theprint.in/ground-reports/verification-disabled-udid-system/2922267/) (advocate estimate, not a survey)
- A cited 2020 Pune study reportedly found that **fewer than 5%** of people with common mental disorders who sought certification received benchmark status. This is a secondary citation I could not verify — [HPNLU essay](https://hpnlu.ac.in/PDF/ec0a7dbd-50d4-4e35-9b68-84cc30c3b433.pdf)
- A Dehradun population survey found that people with psychosocial disability report unmet needs, negative social attitudes and **lack of information** as barriers — [LSHTM](https://researchonline.lshtm.ac.uk/id/eprint/4653522). Stigma reduces service use even where services are reachable — [BMJ Open, PMC5855246](https://pmc.ncbi.nlm.nih.gov/articles/PMC5855246)
- During the pandemic, out-of-pocket costs and inadequate disability pensions pushed people with mental illness toward institutionalisation and homelessness — [Scroll/IndiaSpend](https://scroll.in/article/983281/coronavirus-indias-inadequate-disability-pensions-pushed-its-mental-health-patients-to-the-brink) [OLD: 2020–21]

### Inferences
- The hidden friction is less about crisis lines and more about what happens after a call or diagnosis. It includes understanding prescriptions and side-effects, follow-up appointments, and the UDID and certificate process. All of these involve dense text and multi-step bureaucracy, which are hard during episodes of low concentration (depression, psychosis, medication side-effects). A "plain-language entitlement navigator" for UDID, pensions and Niramaya health insurance overlaps with the easy-read layer in section 1.
- Overwhelming interfaces: no source covers this for India. COGA patterns (calm design, no time-outs, undo, no memory load) apply directly.
- Any AI or chatbot layer must **not** present itself as crisis support. It should hand off to Tele-MANAS (14416). This is a design constraint, not a feature.

### Gaps
- I found no Indian research on cognitive load or UI overwhelm in government apps (UMANG, DigiLocker, UDID portal) for people with psychosocial disability.
- I did not check the status of the older KIRAN helpline or NGO crisis lines (iCall, Vandrevala).
- Supported decision-making and advance directives under the Mental Healthcare Act 2017 (a possible software angle) were not researched.

## 6. Invisible costs: dependence on family for paperwork, being scammed, education dropout; intellectual disability and low literacy

### Takeaway
Adults with intellectual disability depend structurally on family. Banks often require a **legal guardianship certificate** (from a National Trust Local Level Committee or a court) before a guardian can open or run an account, which adds a bureaucratic layer and removes the person's own agency. Low digital literacy is widespread, mainly in rural areas: in national surveys roughly 1 in 5 rural youth can send an email, and overall computer literacy is about 25%. This group faces the same text-heavy, multi-step barriers as people with cognitive disabilities.

### Cited Findings
- The RBI tells banks to accept guardianship certificates from a District Court (under the Mental Health Act) or a National Trust **Local Level Committee** to open or operate accounts for persons with autism, cerebral palsy, intellectual disability or multiple disabilities. Banks should guide families "so they do not face difficulties" — [RBI notification Id=1320](https://rbi.org.in/Scripts/Notification.aspx?Id=1320) [OLD: 2007 circular, reiterated 2013–14: [RBI 2014 PDF](https://website.rbi.org.in/documents/87730/39710850/CIRBC13012014.pdf)]
- *Sushma Sharma vs State Bank of India* (Delhi HC, 2009) dealt with a bank refusing a guardian's account-opening request. Refusals have needed court action — [Indian Kanoon](https://future.indiankanoon.org/doc/14530672/) [OLD: 2009]
- A legal toolkit describes a parent of a 20-year-old with intellectual disability being told by a bank to show proof of legal guardianship — [Legal Guardianship Toolkit (Scribd, authority unverified)](https://www.scribd.com/document/514630448/Legal-Guardianship-Toolkit)
- Parents or relatives can apply to the National Trust LLC to appoint a guardian (National Trust Citizens Charter 2025–26) — [National Trust Citizens Charter PDF](https://cdnbbsr.s3waas.gov.in/s3300891a62162b960cf02ce3827bb363c/uploads/2025/07/20250714307376563.pdf)
- An NSSO-based survey found that only about **19.2%** of rural youth could send an email vs 45.2% urban (UP: 14.5%), and **73%** of youth lacked routine email skills — [ThePrint](https://theprint.in/india/india-has-1-trillion-digital-dream-but-73-youth-lack-basic-email-skills-shows-nsso-survey/1467605)
- Comprehensive Modular Survey: Telecom 2025: only **43.4%** of respondents (15+) could send or receive email, and about 56% could not. Reported rural and urban splits look internally inconsistent, so check the original — [ThePrint 2025](https://theprint.in/india/50-of-indias-internet-users-dont-know-how-to-send-email-a-third-know-online-banking-govt-survey/2308129); [MoSPI CAMS report](https://mospi.gov.in/sites/default/files/publication_reports/CAMS%20Report_October_N.pdf)
- Computer literacy is **24.7%** overall and 18.1% rural (NSS 2024, as cited in an advocacy submission) — [ICANN public-comment submission, Mar 2026](https://itp.cdn.icann.org/public-comment/proceeding/Draft%20Guidelines%20for%20Advancing%20UA%20Adoption%20-23-02-2026/submissions/chauhan-garv/india_digital_literacy_human_rights-14-03-2026.pdf) (secondary)
- Older adults are especially vulnerable to fraud because of lower digital literacy and a tendency to trust authority figures — [Outlook Money](https://www.outlookmoney.com/news/digital-arrest-scams-why-senior-citizens-are-being-targeted-and-what-to-do); [CyberPeace](https://www.cyberpeace.org/resources/blogs/trapped-deceived-and-scammed---how-cyber-scams-target-senior-citizens)
- UNESCO's 2019 State of the Education Report for India covers exclusion of children with disabilities from schooling, including cognitive disabilities — [UNESCO N for Nose 2019](https://unesdoc.unesco.org/ark:/48223/pf0000368780) [OLD: 2019; specific dropout figures not extracted]

### Inferences
- The guardianship model is substitute decision-making. The UNCRPD and the RPwD Act's language favour *supported* decision-making. An open "supported decision" pattern is one option: the person acts, and a trusted supporter co-signs or is notified on high-risk actions such as large payments or new payees. It could be built as an API that banks and NGOs adopt. That would address both dependence and scams. I found no Indian implementation.
- Low-literacy users are the largest population that would benefit from the same layer: easy-read, voice-first, Indian-language, step-by-step form help. Designing for cognitive accessibility therefore also serves hundreds of millions of people, which is a strong scale argument for the project. The magnitude is my inference from the literacy figures above.
- A practical workaround already in use is the CSC operator, cyber café or "agent" who fills forms for a fee. This creates cost, privacy exposure and fraud risk. I did not research this, so it is a hypothesis.

### Gaps
- I found no quantitative data on time or money spent by families of people with intellectual disability on paperwork.
- I found no Indian dropout statistics specific to LD, autism or ADHD.
- NIEPID (now NIEPID, Secunderabad) material was not retrieved.
- I have no evidence on CSC or agent intermediaries as a fraud vector for disabled users.

## 7. Existing tools and India-specific gaps; what an open, API-first software/AI layer could address

### Takeaway
The tools that exist are product-shaped and single-purpose: Avaz (AAC), Tele-MANAS (helpline), the Sunflower lanyard (airports only), and an occasional easy-read PDF. No open, shared infrastructure exists for easy-read Indian-language text, scam second opinions, supported decision-making or accommodation navigation. Standards (IS 17802, RBI/MoF banking guidelines) mandate accessibility but give little cognitive-specific guidance. That leaves room for a domain-focused, API-first layer that NGOs, banks and government apps could plug into.

### Cited Findings
- AAC: Avaz is India-built with multiple Indian languages, but it is a commercial app and pricing has varied — [Wikipedia](https://en.wikipedia.org/wiki/Avaz_app); [App Store India](https://apps.apple.com/in/app/avaz-aac/id909574843)
- Crisis/mental health: Tele-MANAS covers 20 languages and about 30 lakh calls — [PIB Dec 2025](https://pib.gov.in/PressReleasePage.aspx?PRID=2199421)
- Public places: the Sunflower scheme is at BLR, DEL, HYD and TRV airports only — [Onmanorama 2026](https://www.onmanorama.com/travel/travel-news/2026/02/12/thiruvananthapuram-airport-autism-assistance.html)
- ICT standard: IS 17802 adapts the EU standard with minimal Indian-language and cognitive adaptation — [IS 17802-1 PDF](https://broadbandindiaforum.in/wp-content/uploads/2022/08/IS-17802_1_2021.pdf?utm_source); [subcommittee report](https://standards.globalspec.com/std/14628794/indian-language-resources-accessibility-subcommittee-report)
- Payments: the RBI's 2024 accessibility directive centres on devices and POS, and cognitive or UPI-flow guidance was not evident — [RBI](https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=12741); [Inc42](https://inc42.com/buzz/make-pos-devices-accessible-to-persons-with-disabilities-rbi-to-fintechs)
- International design reference: W3C COGA patterns (not mandatory under WCAG) — [W3C](https://www.w3.org/TR/coga-usable/)

### Inferences — consolidated friction list (with addressability by an open software/AI layer)
Legend: **H** = high fit for an open API layer; **M** = partial (software helps but people or policy dominate); **L** = mainly non-software.

| # | Friction point (often invisible to the person or family) | Who | Evidence strength | Current workaround | Fit |
|---|---|---|---|---|---|
| 1 | Government, bank, legal and medical text in dense English or formal Hindi; no easy-read version in their language | ID, LD, dementia, ABI, psychosocial, low literacy | Strong for the gap (RPwD requires easy-read; no standard or tool found) | Ask a family member, CSC agent or cyber café | **H**: easy-read rewrite + checker API, Indic, with glossary and pictograms |
| 2 | Not knowing which accommodations or entitlements exist (exam scribe or extra time, third-language exemption, UDID, guardianship, pensions) | LD, ADHD, autism, psychosocial families | Medium (low UDID awareness, advocate estimate; accommodations depend on certification) | Word of mouth, NGO counsellors | **H**: rules-as-data "entitlement navigator" API |
| 3 | Undiagnosed SLD or ADHD (8% / ~7% screening prevalence) means the child gets labelled lazy and the family never applies | LD, ADHD | Strong (meta-analyses) | Teachers' intuition, private assessment (cost) | **M**: screening-awareness and referral tool. Not diagnosis |
| 4 | Multi-step bureaucratic tasks with deadlines and time-outs (forms, renewals) | ADHD, ABI, dementia, psychosocial | Weak in India (COGA "don't rely on memory" is the general principle) | Family does it | **H**: step-breakdown and reminder engine (WhatsApp/IVR) |
| 5 | Scams: digital arrest, UPI collect requests, impersonation | Dementia/elderly, ID, low literacy | Strong for the elderly (₹3,000 cr, 45/60 IFSO cases); none dementia-specific | Family vigilance, RBI awareness ads | **H**: "second-opinion" scam explainer + trusted-contact alert API |
| 6 | Bank access needs a legal guardian; substitute rather than supported decision-making | ID, autism, multiple disabilities | Medium (RBI circulars, HC case) [OLD] | National Trust LLC guardianship | **M**: supported-decision co-sign API; policy-dependent |
| 7 | Communication without speech; AAC costs money and needs a device | Autism, ID, ABI (aphasia) | Medium | Picture cards, Avaz (paid) | **H**: open Indic symbol set + TTS AAC backend |
| 8 | Sensory overload in hospitals, offices and transport; no hidden-disability recognition outside airports | Autism, ADHD, dementia, psychosocial | Weak (only airport Sunflower data) | Avoid outings | **M**: open sensory/quiet-hours map data layer |
| 9 | Wandering and going missing | Dementia, ID, autism | Medium (NCRB 2016 missing elderly; advocate's 80% estimate) | ID bracelets, police complaints | **M**: QR "return-me-home" ID service |
| 10 | Medication routines (multiple drugs, illegible or English prescriptions) | Dementia, psychosocial, ABI | **No Indian source found** | Family pill boxes | **H** (hypothesis): prescription to easy-read pictorial schedule plus voice reminders |
| 11 | After diagnosis, the disability certificate process (IDEAS, 40% benchmark, layered verification) | Psychosocial, ID | Medium (PMC review, ThePrint) | Repeated visits, NGO help | **M**: plain-language walkthrough + document checklist |
| 12 | Overwhelming app interfaces (UMANG, DigiLocker, bank apps) | All of the above | **No Indian source found**; COGA general | Avoid, delegate | **M**: COGA-for-India audit checklist / testing API |

- **Recommendation signal for the team (inference):** rows 1, 2, 5 and 10 combine strong or clear-gap evidence, high software fit, and the "users don't know what's possible" theme. A single open "plain-language + next-step" API for Indian languages could underpin all four, with a validated easy-read rule set as the core contribution. Rows 5 and 10 need legal and medical caution.

### Gaps
- I did not survey existing Indian startups or NGO tools for easy-read, scam protection or reminders. For example, I did not check whether Sarvam, Bhashini or AI4Bharat offer simplification.
- I did not check Maharashtra Dyslexia Association, Madras Dyslexia Association, Action for Autism, ARDSI or NIEPID sites directly for their tools or resources.
- I have no user-research evidence of what people with these disabilities in India say their top frictions are. The table rests on secondary data plus inference and should be validated through interviews or NGO partners before committing.

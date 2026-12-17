# Open, interoperable "layer" / DPI approaches to accessibility (India focus)

Research date: 17 Dec 2026. Items dated before 2025 are marked [older]. Search results were sometimes thin or secondary. Where a claim rests on a secondary explainer, the note says so.

---

## 1. India's DPI and accessibility: what exists (Bhashini, AI4Bharat, UDID, Sugamya Bharat, RPwD Act and rules, GIGW 3.0, IS 17802, DPDP)

### Takeaway
India already has the parts at the bottom of an accessibility stack: open Indic language AI (Bhashini, AI4Bharat), a disability identity registry (UDID, linked to DigiLocker) and a technical ICT standard (IS 17802, which is close to EN 301 549). It is now moving toward a mandatory, machine-readable conformance regime (draft RPwD Amendment Rules, July 2026). What it lacks is an open data or API layer in the middle. Government apps such as Sugamya Bharat are closed complaint portals with low throughput, and UDID data sits behind MoUs.

### Cited Findings
**Bhashini (MeitY language DPI)**
- Bhashini hosts 300+ AI language models: ASR, machine translation, TTS, OCR, transliteration and text language detection. It also has a dataset repository and a crowdsourcing platform. — [PIB/MeitY](https://pib.gov.in/PressReleasePage.aspx?PRID=2239132); [Schemes in India explainer](https://schemesinindia.in/central/bhashini-digital-india-language-ai-platform)
- Developer access: you register on the Bhashini onboarding dashboard, DIBD reviews the account, you get an inference API key, and calls go to the compute endpoint `dhruva-api.bhashini.gov.in`. — [ProductGrowth integration guide (secondary)](https://productgrowth.in/insights/ai-ml/bhashini-api-integration-guide-indian-languages/)
- Sources conflict on cost and terms. Some explainers call the APIs "free for developers". The Terms of Use, as quoted in an integration guide, prohibit unauthorised commercial use without prior written approval, and some services need an access agreement. — [ProductGrowth guide](https://productgrowth.in/insights/ai-ml/bhashini-api-integration-guide-indian-languages/)
- A government deck lists a Bhashini OCR service (Lekhanuvaad) and in-app OCR enablement. — [Govt deck PDF, Dec 2024 [older]](https://cdnbbsr.s3waas.gov.in/s316026d60ff9b54410b3435b403afd226/uploads/2024/12/202412302014853321.pdf)

**AI4Bharat and other open Indic models**
- Sep 2026: IIT Madras-backed Bodhan AI and AI4Bharat released four open models, including ASR for 27 languages, OCR for 23 and TTS for 23, positioned as digital public goods. — [Analytics Vidhya, Sep 2026](https://www.analyticsvidhya.com/blog/2026/09/bodhan-ai-indic-models/); [Careers360](https://news.careers360.com/iit-madras-bodhan-ai-ai4bharat-launches-four-open-models-indian-languages-digital-public-goods-sovereign-ai-student-teacher-bot)
- An IndicConformer ASR model is listed on the government AIKosh model repository. — [AIKosh](https://aikosh.indiaai.gov.in/home/models/details/indic_conformer_model_for_asr.html)

**UDID (Unique Disability ID)**
- DEPwD shares UDID data through two-way APIs. Integration needs an umbrella MoU between DEPwD and a state or UT nodal department, then API whitelisting. A "SOP for sharing UDID data through API" was published 24 Oct 2025. — [DEPwD SOP PDF](https://cdnbbsr.s3waas.gov.in/s3e58aea67b01fa747687f038dfde066f6/uploads/2025/10/20251024443258643.pdf); [DEPwD UDID page](https://depwd.gov.in/?p=6562)
- UDID cards and certificates have been in DigiLocker since Oct 2020. DigiLocker partner APIs use OAuth 2.0, and onboarding goes through API Setu. — [SarkariYojana [older]](https://sarkariyojana.com/?p=11150); [DigiLocker Partner API spec](https://img1.digitallocker.gov.in/assets/img/Digital%20Locker%20Authorized%20Partner%20API%20Specification%20v1.11.pdf); [DigiLocker onboarding FAQ](https://www.digilocker.gov.in/assets/FAQ%20DL%20EL_onboarding.pdf)
- An OpenAPI spec for the Swavlamban card service is listed on API Setu, via a third-party catalogue. — [APIs.guru](https://apis.guru/apis/apisetu.gov.in/swavlambancard)

**Sugamya Bharat app and the Accessible India Campaign**
- An RTI covering 2021–2024 found 1,441 complaints in total and 1,081 addressed, about 75%. In 2023-24 only 123 of 264 were resolved. — [Business Standard, Sep 2024 [older]](https://www.business-standard.com/india-news/over-1-4k-accessibility-related-complaints-filed-on-govt-app-75-solved-124090800118_1.html); [Republic World [older]](https://www.republicworld.com/news/over-1400-accessibility-related-complaints-filed-on-govt-app-since-2021-launch-75-pc-solved-data)
- In Aug 2025, nearly half of 1,000+ complaints were unresolved: 528 open and 567 cleared. These totals do not reconcile with the 2024 RTI figures. — [ThePrint](https://theprint.in/india/nearly-half-of-over-1000-accessibility-complaints-filed-on-sugamya-bharat-app-remain-unresolved/2724170); [Devdiscourse](https://www.devdiscourse.com/article/law-order/3546069-pending-accessibility-complaints-a-nationwide-challenge-for-sugamya-bharat)
- The app accepts only complaints about buildings and transportation, not digital accessibility. It was later revamped with an AI chatbot, built with Mission Accessibility and I-STEM. — [MyGov](https://www.mygov.in/task/sugamya-bharat-accessible-india); [Outlook India](https://www.outlookindia.com/national/accessibility-first-sugamya-bharat-app-upgraded-for-users-with-disabilities)
- As of Mar 2025, DEPwD had empanelled 10 web/digital accessibility auditors. — [Rajya Sabha PQ, 19 Mar 2025](https://rsdebate.nic.in/bitstream/123456789/757531/1/PQ_267_19032025_U2192_p359_p360.pdf)

**RPwD Act 2016, the Supreme Court and the new rules**
- *Rajive Raturi v. Union of India* (8 Nov 2024, 2024 INSC 858) struck down Rule 15 of the RPwD Rules 2017 as ultra vires. The Court said the rule turned recommendatory guidelines into "mandatory" rules in name only, and ordered the Union to frame mandatory, non-negotiable accessibility rules within 3 months. [older, but foundational] — [SC judgment PDF](https://api.sci.gov.in/supremecourt/2005/9321/9321_2005_1_1503_56986_Judgement_08-Nov-2024.pdf); [SCC Online](https://www.scconline.com/blog/post/2024/11/12/union-mandate-rules-under-rpwd-act-ensure-accessibility-of-public-places-supreme-court/); [Bar & Bench](https://www.barandbench.com/news/supreme-court-orders-rpwd-rules-made-mandatory-accessibility-disabled)
- DEPwD consulted on draft ICT accessibility standards from 27 Jun to 11 Jul 2025, framed as non-negotiable rules under the RPwD Act. — [MyGov consultation](https://secure.mygov.in/hi/node/360568)
- **Draft RPwD (Amendment) Rules 2026, S.O. 3962(E), dated 16 Jul 2026, gazetted 20 Jul 2026, 30-day comment window:**
  - Mandates IS 17802 Part 1 (2021) and Part 2 (2022) for ICT.
  - Every establishment must publish a free Accessibility Conformance Report (ACR) in a VPAT-like format, in both human-readable (accessible HTML or PDF) and machine-readable (JSON or XML) form. Publishing only one form counts as non-compliance.
  - The ACR must be re-tested after major changes and reviewed at least every 2 years, by qualified evaluators whose credentials are published.
  - BIS must notify the reporting format within 90 days.
  - Deadlines: firms with turnover of Rs 500 cr or more get 1 year, smaller firms 18 months, and everyone must fully comply within 2 years.
  - Government procurement cannot buy non-compliant items.
  - Scope covers "every establishment, whether in India or abroad", including websites, apps, e-documents, ICT kiosks and hardware.
  - Penalties include fines under s.89 and suspension or cancellation of registration.
  - Source: [IndiaLaw](https://www.indialaw.in/blog/regulatory/rpwd-amendment-rules-2026/); [Mondaq](https://www.mondaq.com/india/compliance/1824050/the-new-accessibility-conformance-regime-key-takeaways-from-the-draft-rpwd-amendment-rules-2026); [ThePrint on global tech firms (page not retrievable, bot-blocked)](https://theprint.in/tech/global-tech-firms-to-come-under-indias-mandatory-disability-access-rules-face-fines-licence-risk/2997906/)
- A PTI item dated Jul 2026 says the SC posted a 2025 Raturi PIL on implementation roadblocks for hearing in "January next year", which would be Jan 2027. The date could not be confirmed. — [Deccan Chronicle](https://www.deccanchronicle.com/amp/legalnews/sc-asks-centre-to-consider-suggestions-to-make-disabled-friendly-rules-more-robust-1974930); [ThePrint compliance hearing](https://theprint.in/judiciary/has-landmark-sc-order-on-accessibility-for-disabled-translated-on-ground-compliance-hearing-bares-gaps/2859044)

**IS 17802 and GIGW 3.0**
- IS 17802 Part 1 (2021, requirements) is "Modified/Technically Equivalent" to EN 301 549 (CEN/CENELEC/ETSI). Part 2 (2022) covers determination of conformance. Amendment No. 2 to Part 1 was issued May 2024. — [BIS listing](https://www.services.bis.gov.in/php/BIS_2.0/bisconnect/knowyourstandards/Indian_standards/isdetails/MjY3NTI=); [IS 17802-1 PDF](https://broadbandindiaforum.in/wp-content/uploads/2022/08/IS-17802_1_2021.pdf)
- A BIS standard is not binding by itself. It becomes enforceable through RPwD rules that reference it, such as the 2023 amendment and the 2026 draft. — [NIEPMD RPwD amendment 2023](https://www.Niepmd.Tn.Nic.In/documents/RPwdAmaid_17052023.pdf); [Deque blog](https://www.deque.com/blog/how-the-rights-of-persons-with-disabilities-act-rpwd-impacts-digital-accessibility-in-india)
- GIGW 3.0 (NIC/MeitY, 2023) requires WCAG 2.1 Level AA and significantly expands guidance on mobile apps, including touch gestures. Wikipedia counts 17 new success criteria. A secondary explainer cites "88 mandatory rules", which is unverified. — [guidelines.india.gov.in](https://guidelines.india.gov.in/scope-and-objective/); [Digit explainer](https://www.digit.in/features/general/what-is-gigw-3-0-indian-govts-design-guidelines-for-official-websites-and-apps.html); [Wikipedia](https://Www.wikipedia.org/wiki/Guidelines_for_Indian_Government_Websites)

**DPDP Act / Rules 2025**
- The DPDP Rules were notified 14 Nov 2025. One rule covers verifiable consent for a person with a disability who has a lawful guardian. It is numbered Rule 11 in the final text and Rule 10 in the draft. The data fiduciary must do due diligence to confirm the guardian was appointed by a court or a designated authority. — [PIB backgrounder](https://pib.gov.in/PressReleasePage.aspx?PRID=2190655); [dpdpa.com Rule 11](https://www.dpdpa.com/dpdparules/rule11.html); [DSCI brief](https://www.dsci.in/files/content/knowledge-centre/2025/Insight-Brief-on-DPDP-Rules.pdf)
- One compliance brief says these obligations take effect 13 May 2027, 18 months after notification. — [DSCI brief](https://www.dsci.in/files/content/knowledge-centre/2025/Insight-Brief-on-DPDP-Rules.pdf)
- Critics say the rule equates disability with inability to consent, and that "lawful guardian" is undefined. — [ThePrint opinion](https://theprint.in/opinion/dpdp-act-special-protection-disability-data-pwds-vulnerable/2592145); [Mondaq](https://www.mondaq.com/india/privacy-protection/1568836/verifiable-consent-for-processing-personal-data-of-children-and-persons-with-disabilities-under-rule-10-of-the-proposed-dpdp-rules-2025)

### Inferences
- The machine-readable ACR mandate in JSON or XML is the clearest "UPI-style" opening in Indian accessibility right now. Once BIS sets the format, there will be thousands of conformance documents a year with no public registry, validator or aggregator. An open ACR schema, a validator and a public registry API sit exactly in the middle-layer gap the advisor described. This depends on the draft being finalised roughly as written.
- UDID is not an open layer. Access needs a state MoU, so a student project should not depend on it. At most, it can accept a user-presented DigiLocker credential.
- Sugamya Bharat shows the failure mode of a closed government app: complaints go into a silo, there is no public data, and resolution is low and getting worse. An open, federated issue-report format (Open311-like, for accessibility) that feeds Sugamya Bharat and municipal grievance systems would complement it rather than compete with it.
- Any design handling disability status falls under DPDP. Disability data is sensitive and the guardian-consent rules apply. The safest reference design stores accessibility data about places, documents and services, not about people.

### Gaps
- The final notification status of the 2026 draft amendment and of the 2025 ICT standards could not be confirmed. Check the Gazette or DEPwD.
- No current Bhashini rate limits, SLA or changelog were found, and the commercial-use terms are ambiguous.
- No source confirms whether BIS has published the ACR machine-readable format yet.
- Accessible India Campaign (Sugamya Bharat Abhiyan) outcome figures for 2025–26 were not retrieved.
- Easy-to-read standards in Indian languages: no source found.

---

## 2. Open accessibility standards and protocols elsewhere (OpenSidewalks, GTFS-Pathways, OSM wheelchair tags, Wheelmap, W3C WAI-Adapt, AAC symbols, GPII, Beckn)

### Takeaway
The proven global pattern is an open schema plus an aggregator API plus a crowdsourced or reference app. Examples are OpenSidewalks/TDEI/AccessMap, A11yJSON/accessibility.cloud/Wheelmap and GTFS-Pathways. Each succeeded by building on an existing commons (OSM, GTFS) rather than a new silo. India has almost no adoption: only Kochi Metro has a known GTFS feed, and no Indian OpenSidewalks deployment was found. Beckn and ONDC have no accessibility profile at all.

### Cited Findings
**OpenSidewalks / TDEI / AccessMap (Taskar Center, Univ. of Washington)**
- OpenSidewalks (OSW) is an in-development schema for pedestrian networks: sidewalks, crossings and curbs. It is built to be human- and machine-readable, and is "heavily inspired by OpenStreetMap". Mapping paths in OSM by its rules yields OSW-compatible data. — [OpenSidewalks about](https://sidewalks.washington.edu/about); [TCAT OpenSidewalks](https://tcat.cs.washington.edu/projects/opensidewalks)
- The Transportation Data Exchange Initiative (TDEI) is the tooling around it: a workspace editor, a mobile contribution app and the AccessMap trip planner for sidewalk preferences. It is funded by USDOT ITS4US. Data for six demonstration regions is on data.gov, and downloads need a free TDEI account. — [TDEI GitHub](https://github.com/TaskarCenterAtUW/TDEI-Deployment-Project); [data.gov ITS4US TDEI](https://catalog.data.gov/dataset/its4us-uw-transportation-data-exchange-initiative-tdei)

**GTFS accessibility (transit)**
- GTFS records wheelchair access at stop level (`wheelchair_boarding` in stops.txt) and trip level (`wheelchair_accessible` in trips.txt). GTFS-Pathways adds `pathways.txt` and `levels.txt` for station internals such as elevators, stairs and fare gates. — [gtfs.org accessibility](https://gtfs.org/getting_started/features/accessibility); [gtfs.org pathways example](https://gtfs.org/schedule/examples/pathways/)
- An open-source `gtfs-accessibility-validator` npm package checks these fields. — [npm](https://www.npmjs.com/package/gtfs-accessibility-validator)
- India: in Mar 2018, Kochi Metro was the first Indian metro to publish a GTFS feed. MobilityDatabase lists it with a "stops wheelchair accessibility" feature, but its service dates end 31 Dec 2025, so the feed is possibly stale. — [New America, Open Transit Data in India [older]](https://www.newamerica.org/insights/anthology-working-papers-new-americas-us-india-fellows/open-transit-data-in-india-richard-abisla/); [MobilityDatabase](https://mobilitydatabase.org/feeds/gtfs/tld-1031)

**Wheelmap / accessibility.cloud / A11yJSON (Sozialhelden, Germany)**
- Wheelmap.org is an open map of wheelchair-accessible places built on OSM `wheelchair=*` tags. — [OSM wiki: Wheelmap](https://wiki.openstreetmap.org/wiki/Wheelmap)
- accessibility.cloud aggregates accessibility data from many partners into one API. It held 2M+ places in 2020 and draws on about 90 partner sources (UN presentation). HERE Technologies uses it. — [OSM accessibility mailing list, Oct 2020 [older]](https://lists.openstreetmap.org/pipermail/accessibility/2020-October/000419.html); [UN / Krauthausen presentation [older]](https://www.un.org/disabilities/documents/idpd/Krauthausen-un-inclusive-cities.pdf); [HERE blog](https://www.here.com/learn/blog/accessibility-cloud-berlin)
- A11yJSON is an open standard built on GeoJSON (RFC 7946) for exchanging accessibility information about places, with an npm package. — [A11yJSON docs](https://sozialhelden.github.io/a11yjson); [npm](https://www.npmjs.com/package/@sozialhelden/a11yjson); [accessibility.cloud README](https://github.com/sozialhelden/accessibility-cloud/blob/master/README.md)
- Its contributing docs openly ask for volunteer developers, a sign of the maintenance burden on a small NGO. — [A11yJSON contributing](https://www.github.com/sozialhelden/a11yjson/blob/main/docs/x-contributing.md)

**W3C WAI-Adapt (personalization semantics) and AAC symbols**
- WAI-Adapt Symbols Module has been a W3C Candidate Recommendation since Jan 2023, and no later advancement was found. It lets authors tag content with Blissymbolics (BCI) concept IDs. A separate Symbols Registry maps those concepts to a user's preferred AAC symbol set. — [W3C CR Symbols](https://www.w3.org/TR/2023/CR-adapt-symbols-20230105/); [WAI-Adapt overview](https://www.w3.org/WAI/adapt)
- On implementation (Dec 2024): Bliss SVGs are freely available from BCI, but "ARASAAC does not at this time make SVG versions of their symbols freely available", which is a friction point for open symbol mapping. — [public-adapt list, Dec 2024 [older]](https://lists.w3.org/Archives/Public/public-adapt/2024Dec/0006.html)

**GPII (Global Public Inclusive Infrastructure)**
- GPII's architecture had users store accessibility preference sets as JSON on a cloud preferences server. A flow manager applied them automatically to any device or platform. The code is open on GitHub (GPII/universal), and the Fluid Project reused the preferences server. [older] — [GPII/universal GitHub](https://www.github.com/GPII/universal); [Fluid: Preferences for Global Access architecture](https://fluidproject.atlassian.net/wiki/spaces/fluid/pages/11633696/Preferences+for+Global+Access+Architecture)

**Beckn / ONDC**
- Beckn is an open, decentralized, domain-agnostic transaction protocol: discovery, order, fulfilment, post-fulfilment. It was created by FIDE in 2018 and is used for ONDC and mobility networks. — [becknprotocol.io](https://becknprotocol.io/); [IIMB Digest](https://digest.iimb.ac.in/?p=22376)
- No source was found describing accessibility attributes, disability features or inclusion programmes within Beckn or ONDC. — (search gap; see [Beckn search context](https://becknprotocol.io/))
- India's digital payments boom shows "partial inclusion" for PwDs: inaccessible interfaces, screen-reader incompatibility, and accessibility not consistently required in digital-finance rules. — [FinDev Gateway, Jun 2026](https://www.findevgateway.org/blog/2026/06/indias-digital-payments-boom-is-leaving-persons-with-disabilities-behind)

### Inferences
- "UPI-style" for accessibility means a shared schema plus open APIs that any app can produce to or consume from, with the reference app as only one client. Two cheap options can be extended for India rather than invented: A11yJSON for place and venue accessibility, and OSW or GTFS-Pathways for routes and stations. Both build on OSM and GTFS, which Indian cities already partly use.
- Beckn has catalogue item attributes, so an "accessibility tags" extension for Beckn mobility or retail catalogues (step-free venue, ISL-capable staff, audio-described content) is a plausible spec-only contribution. No one appears to have done it. This is unverified and inferred from the absence of results.
- WAI-Adapt has stalled at CR for nearly 4 years. Personalization standards are hard to drive to adoption without browser or vendor uptake, so avoid making a student project depend on them.

### Gaps
- The final outcomes and reasons for GPII/Morphic winding down were not found in sources. Searches returned nothing usable, so do not assert "GPII failed" without a source.
- Current Wheelmap/accessibility.cloud place counts, API terms and licence for 2026 are not verified. The 2M figure is from 2020.
- ARASAAC licence specifics (commonly cited as CC BY-NC-SA) are not verified in this session.
- Captioning standards (WebVTT, TTML/IMSC, India's broadcast captioning rules) were not researched due to the tool budget.
- Easy-to-Read standards (Inclusion Europe, ISO/IEC 23859) were not researched in this session.
- OSM `wheelchair=*` tag coverage in Indian cities was not measured. It could be pulled directly via Overpass/taginfo.

---

## 3. Successful open accessibility projects that others extended, and failures or why

### Takeaway
Successes share three traits: they piggyback on an existing commons (OSM, GTFS, GeoJSON), they publish a small schema separately from the app, and an aggregator API lets third parties consume and contribute. Weak spots are NGO maintenance burden (Sozialhelden asking for volunteers), standards stuck without vendor uptake (WAI-Adapt at CR since 2023), closed government silos (Sugamya Bharat), and gated identity data (UDID).

### Cited Findings
- Wheelmap became "the world's largest open online map for wheelchair accessible places" by writing into OSM rather than its own database. accessibility.cloud then federated about 90 sources, and commercial players such as HERE consume it. — [OSM wiki Wheelmap](https://wiki.openstreetmap.org/wiki/Wheelmap); [UN presentation [older]](https://www.un.org/disabilities/documents/idpd/Krauthausen-un-inclusive-cities.pdf); [HERE blog](https://www.here.com/learn/blog/accessibility-cloud-berlin)
- OpenSidewalks made its schema OSM-compatible, so data contributed through OSM tools works for OSW. Government funding (USDOT ITS4US) then paid for a full tool ecosystem and regional deployments. — [sidewalks.washington.edu](https://sidewalks.washington.edu/about); [TDEI GitHub](https://github.com/TaskarCenterAtUW/TDEI-Deployment-Project)
- GTFS accessibility fields are extended by validators and trip planners because they live inside a feed format agencies already publish. — [gtfs.org](https://gtfs.org/getting_started/features/accessibility); [npm validator](https://www.npmjs.com/package/gtfs-accessibility-validator)
- AI4Bharat's ISL work: the INCLUDE dataset has 263 signs and 4,287 videos (Zenodo, about 56.8 GB, with code on GitHub). OpenHands curated 1,129 hours of ISL video for pose-based pretraining. Others built on these, for example the CISLR and iSign benchmarks. [older, 2020–2024] — [Zenodo INCLUDE](https://zenodo.org/records/4010759); [AI4Bharat/INCLUDE GitHub](https://github.com/AI4Bharat/INCLUDE); [OpenHands ACL 2022](https://aclweb.org/anthology/2022.acl-long.150.pdf)
- iSign (IIT Kanpur, with ISLRTC as co-author) has 118,228 ISL–English video-sentence pairs. CISLR is built from the ISLRTC dictionary: 4,765 words in 7,050 videos, with v1.5 referenced in a 2026 paper. — [iSign arXiv 2407.05404](https://arxiv.org/html/2407.05404); [CISLR EMNLP 2022](https://aclweb.org/anthology/2022.emnlp-main.707.pdf); [Sign language retrieval 2026 arXiv](https://arxiv.org/pdf/2611.16621)
- Failure or weakness signals:
  - Sugamya Bharat had about 50% of complaints unresolved by Aug 2025. — [ThePrint](https://theprint.in/india/nearly-half-of-over-1000-accessibility-complaints-filed-on-sugamya-bharat-app-remain-unresolved/2724170)
  - The SC found that pre-2024 accessibility "rules" were recommendatory in substance. — [SC judgment](https://api.sci.gov.in/supremecourt/2005/9321/9321_2005_1_1503_56986_Judgement_08-Nov-2024.pdf)
  - WAI-Adapt has seen no advancement since its 2023 CR. — [W3C](https://www.w3.org/TR/2023/CR-adapt-symbols-20230105/)
  - A11yJSON is calling for volunteer developers. — [A11yJSON contributing](https://www.github.com/sozialhelden/a11yjson/blob/main/docs/x-contributing.md)

### Inferences
- Lesson for the team: make the spec and the open dataset the product, and the app a demo client. Reuse OSM, GTFS or GeoJSON so the work survives after the students graduate. Contributions to an existing commons outlive standalone apps.
- A small project's sustainability risk is real, as A11yJSON's volunteer call shows. The team should design so that maintenance can be handed to an NGO partner, possibly the INVDA service-learning partner, or upstreamed into OSM.

### Gaps
- No documented post-mortem of a failed Indian open accessibility platform was found.
- Licences for INCLUDE, CISLR and iSign were not verified, and ISLRTC has no public API or machine-readable dictionary export.

---

## 4. Gaps where an open data standard + reference app + API would let others build

### Takeaway
The strongest India-specific openings, ranked by fit for a "layer":
1. An open machine-readable Accessibility Conformance Report (ACR) schema, validator and public registry, aligned to IS 17802 and the 2026 draft rules.
2. An open place and transit accessibility data profile for Indian cities (A11yJSON/OSM/GTFS-Pathways) with an Indic-language reporting app that can forward to Sugamya Bharat.
3. An Indic "accessible document" API, covering OCR, alt-text, easy-read and TTS, that chains Bhashini/AI4Bharat models.

ISL tools have rich datasets but no open dictionary API. They suit a later layer, not a 2-person MVP.

### Cited Findings
- Machine-readable ACRs (JSON or XML) will be mandatory for every establishment, including foreign ones, under the draft 2026 rules. BIS has to notify the format, and the stated purpose is "monitoring and automated verification". No public registry is mentioned. — [IndiaLaw](https://www.indialaw.in/blog/regulatory/rpwd-amendment-rules-2026/)
- Sugamya Bharat covers only buildings and transport, has no published open data and a falling resolution rate. — [MyGov](https://www.mygov.in/task/sugamya-bharat-accessible-india); [Republic World [older]](https://www.republicworld.com/news/over-1400-accessibility-related-complaints-filed-on-govt-app-since-2021-launch-75-pc-solved-data)
- Indian open transit accessibility data is minimal. Kochi was the only Indian metro GTFS feed found, and it is possibly stale. — [MobilityDatabase](https://mobilitydatabase.org/feeds/gtfs/tld-1031)
- Indic ASR, TTS, OCR and translation building blocks exist openly (Bhashini; Bodhan/AI4Bharat Sep 2026 models for 23–27 languages) but are not packaged for accessibility use cases. — [PIB](https://pib.gov.in/PressReleasePage.aspx?PRID=2239132); [Analytics Vidhya](https://www.analyticsvidhya.com/blog/2026/09/bodhan-ai-indic-models/)
- ISL: large research datasets exist (INCLUDE, CISLR, iSign, OpenHands), but no ISLRTC public API or machine-readable dictionary was found. — [Zenodo](https://zenodo.org/records/4010759); [iSign](https://arxiv.org/html/2407.05404)
- Digital finance and UPI-style DPI leave PwDs with "partial inclusion", and accessibility is not embedded in the rules. — [FinDev Gateway, Jun 2026](https://www.findevgateway.org/blog/2026/06/indias-digital-payments-boom-is-leaving-persons-with-disabilities-behind)
- WAI-Adapt's symbol registry depends on AAC symbol sets, and ARASAAC SVGs are not freely downloadable. There are no Indian-language AAC symbol mappings in evidence. — [public-adapt list [older]](https://lists.w3.org/Archives/Public/public-adapt/2024Dec/0006.html)

### Inferences
- **Gap A: ACR layer (highest leverage, most "UPI-like").** Thousands of establishments will soon have to publish JSON or XML ACRs. Open infrastructure would help:
  - a JSON Schema for IS 17802 ACRs,
  - a validator,
  - a crawler or registry that indexes published ACRs,
  - an API that lets procurement teams, NGOs and journalists query "which bank apps declare IS 17802 conformance".
  
  Others could plug in: auditors as producers, procurement portals such as GeM as consumers, and watchdogs. Risk: BIS's format is pending, so design to be adaptable.
- **Gap B: Place and transit accessibility.** Use an India profile of A11yJSON/OSW tags, plus a WhatsApp or PWA reporter in Indian languages built on Bhashini ASR. It writes to OSM and exposes an API, and can export complaints in a format Sugamya Bharat or a municipality could ingest.
- **Gap C: Accessible-document API.** Input is an Indian government PDF or image. The pipeline runs Bhashini/AI4Bharat OCR, then LLM alt-text and easy-read simplification in the same language, then TTS. Output is a tagged accessible HTML or audio file. Others could plug in better models at any stage.
- **Gap D: Accessibility attributes for Beckn/ONDC catalogues.** This is spec-only and cheap, but has no evidence of demand. Treat it as stretch.

### Gaps
- No evidence was found on Indian easy-read or simplified-language standards, or on alt-text coverage of Indian government sites. Both are inferred gaps, not measured.
- The INVDA partner's actual priorities, such as which disability group they serve, should decide between Gaps A, B and C. That was not researched here.

---

## 5. What a 2-student team could realistically build as a reference implementation

### Takeaway
Recommendation: build one thin, spec-first layer. The best fit is Gap B (place/transit accessibility profile + Indic voice reporter + open API) or Gap A (ACR schema + validator + registry). Ship four things: (1) a versioned JSON Schema on GitHub, (2) a small FastAPI service with OpenAPI docs, (3) one reference client (a PWA or WhatsApp bot), and (4) a seed dataset of about 100–300 records from one campus or neighbourhood. All of it builds on OSM, A11yJSON or IS 17802 rather than new formats.

### Cited Findings
- Reusable open specs: A11yJSON (GeoJSON-based, npm package), OpenSidewalks schema (OSM-compatible), GTFS-Pathways and an existing open-source accessibility validator. — [A11yJSON](https://sozialhelden.github.io/a11yjson); [OpenSidewalks](https://sidewalks.washington.edu/about); [gtfs.org](https://gtfs.org/schedule/examples/pathways/); [npm validator](https://www.npmjs.com/package/gtfs-accessibility-validator)
- Reusable Indic AI: Bhashini inference API (key after DIBD approval; commercial-use limits) and open AI4Bharat/Bodhan models for self-hosting. — [ProductGrowth guide](https://productgrowth.in/insights/ai-ml/bhashini-api-integration-guide-indian-languages/); [Careers360](https://news.careers360.com/iit-madras-bodhan-ai-ai4bharat-launches-four-open-models-indian-languages-digital-public-goods-sovereign-ai-student-teacher-bot)
- The regulatory hook for an ACR project is IS 17802 plus the machine-readable ACR mandate. — [IndiaLaw](https://www.indialaw.in/blog/regulatory/rpwd-amendment-rules-2026/)
- Constraints to avoid:
  - UDID API needs a state MoU. — [DEPwD SOP](https://cdnbbsr.s3waas.gov.in/s3e58aea67b01fa747687f038dfde066f6/uploads/2025/10/20251024443258643.pdf)
  - Disability-status data triggers DPDP guardian-consent duties. — [dpdpa.com Rule 11](https://www.dpdpa.com/dpdparules/rule11.html)

### Inferences
- Realistic scope for one semester at a few hours a week each:
  - Week 1–2: pick the layer and write the schema v0.1 by extending A11yJSON or modelling the ACR on IS 17802 clauses.
  - Week 3–6: build the FastAPI CRUD/query API, validator endpoint and OpenAPI docs.
  - Week 6–9: build the reference client, either a PWA form or a WhatsApp/voice reporter using Bhashini ASR in Kannada, Hindi and English.
  - Week 9–12: collect seed data with the INVDA partner, write a "how to plug in" README, and add one third-party integration demo, such as an OSM export or a GTFS validator report.
- Don't build: ISL translation models (data- and compute-heavy), anything storing users' disability status, a closed mobile app, or a new standard where A11yJSON, OSW or IS 17802 already fit.
- "Others can plug in" should be shown concretely. Have a documented producer API (anyone can submit data or ACRs), a consumer API (anyone can query), a CC-BY or ODbL data licence, and an MIT or Apache code licence.

### Gaps
- No examples were found of Indian student teams shipping open accessibility DPI-style projects, so there is no benchmark for feasibility.
- Bhashini approval turnaround for student or non-commercial keys is unknown. Self-hosted AI4Bharat models are the fallback, but compute needs were not assessed.

# Meeting prep: community contact

**Goal of the meeting:** understand his community's real problems first, then see if INVDA solves them. We're here to listen more than to pitch. A good meeting ends with:
1. A clear picture of who the users are and what they struggle with
2. His honest reaction to INVDA (or a different problem worth solving)
3. An agreed next step: user testing, sample texts, or a follow-up meeting

---

## 1. INVDA in simple words

### 1.1 The background (to understand it ourselves)
- **Screen reader:** software that reads out everything on the screen (text, buttons, menus) so a blind person can use a computer with the keyboard. As they move around with arrow keys or Tab, it speaks whatever they land on.
- **NVDA:** the most used screen reader in India because it's free. JAWS is the main paid one and is expensive, so most people can't afford it.
- **Voice (TTS, text-to-speech):** the part that turns text into sound. NVDA can use different voices. The default voice for Indian languages (eSpeak) sounds robotic.
- **Hear2Read and Hima:** free add-ons that give NVDA better, more natural Indian voices. Hear2Read covers 11 languages; Hima covers Hindi. These already exist and work.
- **The problem that's left:** the voices are better now, but the *text* they're given is still messy. Real Indian content mixes languages, scripts, fonts and number formats. The voice can only read what it's handed, so it skips or garbles these parts.

### 1.2 The four problems, with examples
| Problem | Example | What the user hears today |
|---|---|---|
| **Mixed languages** | "आज meeting 4 PM को है" | Parts skipped, or the English said in a Hindi accent (or the reverse) |
| **Hinglish in English letters** | "kal milte hain bhai" (WhatsApp) | An English voice trying to say "kal milte hain" as English words: gibberish |
| **Old fonts** | Government PDF typed in Kruti Dev font | Random English letters, because the Hindi is stored as Latin characters |
| **English-only content** | A scholarship page in English | They can hear it, but may not fully understand it |
| Bonus: **Indian numbers** | ₹1,50,000 | "one hundred fifty thousand" instead of "one lakh fifty thousand" |

### 1.3 The explanation to say out loud
> "Most blind people in India use a free screen reader called NVDA on their computers. It reads out everything on the screen. It works well in English, but it struggles with Indian languages. Some good Indian voices exist now, like Hear2Read, but there are still problems with the text itself.
>
> When a message mixes Hindi and English, parts get skipped or mispronounced. Hindi typed in English letters, like 'kal milte hain', comes out as gibberish. Many government PDFs use old Hindi fonts and are read as random letters. And there's no easy way to hear an English page in your own language.
>
> We want to build an add-on for NVDA, called INVDA, that fixes this. Before anything is read out, INVDA cleans up the text: it works out which part is Hindi and which is English, converts Hinglish into proper Hindi, fixes old fonts, and reads numbers the Indian way, like lakhs and crores. Then it sends each part to the right voice. It also adds one key that translates any English text into your language and reads it aloud.
>
> We'd build two versions. One uses a paid Indian voice service called Sarvam. It sounds very natural but needs internet. The other is completely free and works offline, using open-source Indian voices. We'd test both with your community and keep whatever works better for them."

### 1.4 How the two versions differ (if he asks)
| | Version A: Sarvam | Version B: free/offline |
|---|---|---|
| Voice quality | Very natural | Good (Hear2Read / Hima / our own voice) |
| Internet | Needed | Not needed |
| Cost | Paid per use (someone has to pay for it) | Free |
| Privacy | Screen text goes to Sarvam's servers | Everything stays on the laptop |
| Translation | Sarvam's translation | Open-source translation (slower, a few seconds) |

Version A gets built first because it's quicker, so we can show something working soon. Version B is the one that can be given to everyone for free.

### 1.5 The demo clip
Before the meeting, record 2 short clips on a phone of the same sentence, e.g. "आज meeting 4 PM को है, ₹1,50,000 जमा करना है":
1. Read by NVDA's default voice (eSpeak)
2. Read by Sarvam (free demo on their website)

Play both and ask: "Which one would you rather listen to all day?" It shows the problem and the idea in 20 seconds.

---

## 2. Meeting flow (step by step, with lines to use)

### Step 1: Intro
- Introduce everyone by name, year and course.
- Mention the referral: *"[Prof's name] ma'am suggested we speak with you."*
- Explain why we're here: *"We're doing a service-learning project on making technology easier to use in Indian languages for visually impaired people. Before building anything, we want to understand the real problems from people who face them."*
- Ask permission: *"Is it okay if we take notes / record this conversation?"*

### Step 2: Listen first (before explaining INVDA)
Why: if we pitch first, he'll react to our idea instead of telling us his real problems.
- Start broad: *"Could you tell us a bit about yourself and the people you work with?"*
- Then: *"What do they mostly use, a computer or a phone?"*
- Then: *"Where does technology let them down most often?"*
- Use the questions in section 3A–3C. Ask follow-ups: *"Can you give an example?"* / *"What do they do when that happens?"*
- Don't correct or explain while he talks. Just note it down.

### Step 3: Explain INVDA
- Link it to what he just said if possible: *"You mentioned PDFs not reading properly. That's one of the things we were thinking of fixing."*
- Use the explanation in 1.3. Play the demo clips.

### Step 4: His reaction
- *"Would something like this help your community?"*
- *"What's missing? What would you change?"*
- *"If you could fix only one thing, what would it be?"*
- If he's lukewarm or says no, go to section 5. Don't push.

### Step 5: Specifics
- Section 3D–3E: internet, cost, privacy, laptops, translation.

### Step 6: Next steps
- Section 3F: testers, sample texts, how to meet, how often.
- Agree on **one concrete next action** before leaving, e.g. *"Can we come and meet 5 users at the centre next time?"*

### Step 7: Close
- Recap in 2–3 lines: *"So what we heard is: most people use ___, the biggest problem is ___, and the next step is ___. Did we get that right?"*
- Thank him. Send a follow-up message the same day.

**Roles:** one person leads, one takes notes, others listen. Don't all talk at once.

**If he uses a screen reader himself:**
- Describe things out loud, don't point at screens or say "as you can see".
- Say who's speaking when the speaker changes.
- Send any follow-up as plain text, WhatsApp text or a Word file, not a scanned PDF or image.

---

## 3. Everything we need to clear up

For each question: why it matters and what we do with the answer.

### A. About him and the community
| Ask | Why it matters | What we do with the answer |
|---|---|---|
| What's his role (user, trainer, NGO, teacher)? Does he use a screen reader himself? | Tells us how much he knows first-hand vs second-hand | If he's a trainer, he knows many users' problems. If he's a user, his own experience is our first test case |
| How many people, and who are they (students, working people, elders)? | Students need study material and exams; working people need office tools and banking; elders need simple setup | Decides which features come first |
| How comfortable are they with technology and English? | A low-tech group needs very simple setup; low English means translation matters more | Shapes the design and whether translation is a priority |

### B. Devices and current setup ⚠️ **most important**
| Ask | Why it matters | What we do with the answer |
|---|---|---|
| **Do they mainly use computers or phones?** | INVDA only works on Windows computers. Many blind users in India mainly use Android phones with TalkBack | Mostly computers → continue with INVDA. Mostly phones → move to the Android option in section 5 |
| Which screen reader (NVDA, JAWS) and which voice (eSpeak, Hear2Read, Vocalizer, Microsoft)? | Tells us what INVDA has to work with and what they're used to | If they already use Hear2Read, INVDA works on top of it. If JAWS, we need to check they'd switch to NVDA |
| Have they tried Hear2Read? What's good and bad about it? | Hear2Read is the closest existing tool | Its weak points are where INVDA should focus |

### C. Problems they face
| Ask | Why it matters |
|---|---|
| What do they use the computer for most (WhatsApp, studies, exams, banking, government forms, jobs)? | Tells us which kind of text to test with |
| Where does the screen reader let them down? Real examples. | The real problems may be different from what we assumed |
| Do they hit: mixed Hindi-English, Hinglish in English letters, old-font PDFs, English content they'd like translated? | Confirms (or rules out) each INVDA feature |
| Which languages do they read in, and which do they prefer to listen in? | Decides our **first language** |

### D. Practical constraints
| Ask | Why it matters | What we do with the answer |
|---|---|---|
| Is their internet reliable? | Version A needs internet | Poor internet → Version B becomes the main version |
| Would anyone pay for a premium voice, or must it be free? | Sarvam costs money per use | Free only → Sarvam is just for the demo; the real product is Version B |
| Any concern about screen contents being sent online? | Bank pages and messages would go to Sarvam's servers | If yes, Version B by default and Sarvam as an opt-in |
| What laptops do they have? | Old laptops may struggle with offline translation | Decides how heavy Version B can be |

### E. Translation
| Ask | Why it matters |
|---|---|
| Would a "translate this and read it to me" key be used? For what? | If nobody wants it, we drop it and save effort for other features |

### F. Working together
| Ask | Why it matters |
|---|---|
| Can we get 5–8 people to try our versions and give feedback? | Without testers we can't evaluate anything, and the service-learning report needs real results |
| Can they share example texts that cause problems (nothing private)? | We build and test on real content, not made-up examples |
| Where and how do we meet them (centre, online, phone)? | Planning |
| How often can we check in with him? | Keeps him involved as a partner, not just a one-time interview |
| Does the organisation need anything from us (letter, consent forms)? What does our college need from them (confirmation for service-learning hours)? | Avoids paperwork problems later |

---

## 4. Questions he might ask us

| He asks | We answer |
|---|---|
| "Why not just use Hear2Read?" | "Please do, it's good! We'd build on top of it. Hear2Read gives the voice; we fix the text before it reaches the voice: mixed languages, Hinglish, old fonts, numbers, and translation." |
| "Will it be free?" | "The offline version will be completely free. The Sarvam version costs money per use, so we'd use it for the demo, and only keep it if people want it and someone can pay for it." |
| "Will it work on phones?" | "This version is for NVDA on Windows computers. If most of your people use phones, tell us. That would change what we build." |
| "What happens after your semester ends?" | "Everything will be open source and free, so anyone can keep using it. We'll make sure it's simple to install." (Only promise ongoing support if the team actually plans to continue.) |
| "Is our data safe?" | "The offline version keeps everything on the laptop. The Sarvam version sends text to Sarvam to be read out, so we'll make that clear and optional." |
| "What do you need from us?" | "Your guidance on the real problems, a few people to try it out and give feedback, and some example texts that cause trouble." |

---

## 5. If he doesn't want INVDA

### 5.1 How to respond
Don't defend the idea. What we care about is **access for blind users in Indian languages**. INVDA is just one way to get there.

> "That's really helpful, thank you. This is exactly why we wanted to hear from you first. What would make the biggest difference for your community?"

Then:
1. Listen and note down exactly what he says.
2. Ask follow-ups: *"How often does that happen? Who does it affect most?"*
3. Mention one or two alternatives below that match what he said, to show we can adapt.
4. Don't commit on the spot: *"Let us discuss this with our professor and come back to you with a proposal."*

### 5.2 Alternative projects
Most reuse the parts we've already researched (Indian voices, translation, OCR, old-font conversion), so switching doesn't waste our work.

**A. Android reading helper** (if: *"they mostly use phones"*)
- **What:** an Android app that reads documents, screenshots and copied text in the user's language. It fixes mixed text and Hinglish, reads numbers correctly, and translates English.
- **How:** Kotlin app using Android's accessibility features + Sarvam or open models for voice and translation.
- **Reuses:** all the text cleanup, translation and voice work.

**B. Accessible document converter** (if: *"documents and PDFs are the real problem"*)
- **What:** send a PDF, a photo of a page, or an old-font document to a WhatsApp or Telegram number and get back clean text or an audio file in your language.
- **How:** OCR (reading text from images) + old-font fix + translation + voice, running on a server, with a chat bot as the front door.
- **Reuses:** OCR, font conversion, translation, voice.
- **Plus:** works on any phone and needs nothing installed.

**C. Textbooks and notes to audio** (if: *"study material is the problem"*)
- **What:** convert syllabus books, notes and question papers into audio in regional languages for students.
- **How:** same pipeline as B, run in bulk and organised by subject and chapter.
- **Reuses:** OCR, font conversion, voice.

**D. Website accessibility audit** (if: *"websites they need don't work"*)
- **What:** test the sites they use most (college, government, bank) with a screen reader, document the problems, and share the findings with the site owners, with suggested fixes.
- **How:** manual testing with NVDA + automated tools, plus a written report.
- **Reuses:** NVDA knowledge.

**E. Training and setup** (if: *"people don't know how to set things up"*)
- **What:** install and configure NVDA + Hear2Read on members' laptops and make simple guides (audio or text) in their language.
- **How:** sessions at the centre + recorded guides.
- **Reuses:** NVDA and voice research.
- **Note:** less technical. Check with the professor that it counts as the project.

If none of these fit, his answer to *"what would make the biggest difference?"* becomes the new project, and we research it the same way.

---

## 6. Before the meeting
- [ ] Replace "[Prof's name]" with the professor's name
- [ ] Record the two demo clips (eSpeak vs Sarvam)
- [ ] Decide who leads and who takes notes
- [ ] Everyone reads sections 1 and 3

## 7. After the meeting
- [ ] Send a thank-you message the same day with a 3-line summary of what we agreed
- [ ] Write up the notes: answers to section 3 + anything surprising
- [ ] Decide: continue with INVDA, or switch to an alternative
- [ ] Update `stages.md` (first language, phone vs computer, priorities)
- [ ] Brief [Prof's name] ma'am

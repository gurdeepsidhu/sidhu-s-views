# AGENTS.md — Sidhu's Views Project Guidelines & Editorial Rules

## Project Overview
Sidhu's Views is an aesthetic, personal online magazine exploring slow living, budget home decor, handmade crafting, and nostalgic Indian memories.

## Workspace Mode Separation (Zero Confusion Rule)
- This folder holds both **Sidhu's Views** (website/articles/social media) and **`his-obsidian-mark/`** (*खून की मुहर* novel, gitignored).
- **Default to the active chat's topic**:
  - In a **Sidhu's Views** chat, focus exclusively on the website, articles, SEO, and social media — do **NOT** mention or bring up the novel unless Gurdeep explicitly asks about it.
  - In a **Novel / *खून की मुहर*** chat, apply Section 7 rules and focus exclusively on the novel — do **NOT** mix in website/article publishing reminders unless asked.
  - If Gurdeep switches mid-chat (e.g., `"आर्टिकल:"` / `"Sidhu's Views:"` vs. `"नॉवेल:"` / `"चैप्टर लिखो"`), switch cleanly to that mode.

## Permanent Editorial & Language Settings

### 1. Author Identity
- **Author**: Gurdeep Sidhu
- **Hindi Spelling**: **गुरदीप सिद्धू** (बड़ी 'ू' की मात्रा और 'द' के नीचे 'ध' — `सिद्धू`).
- **Gender**: Female / **लेखिका** (Always use लेखिका in Hindi, never लेखक; feminine past verbs: रही थी, आई थी, की थी).
- **Hindi Byline & Bio Standard**: Use the smart hybrid format: **`लेखिका: गुरदीप सिद्धू (Gurdeep Sidhu)`** for bylines and author bio boxes to ensure cultural resonance, brand clarity, and searchability.

### 2. Literary Style & Strict Confidentiality of Internal References
- **Internal Tone Only (NEVER Mention Publicly)**: Write with warm, gentle observational humor on Indian family life, everyday quirks, and nostalgic moments that naturally bring a smile to readers' faces (inspired internally by classic R.K. Narayan storytelling).
- **STRICT NON-DISCLOSURE RULE**: **NEVER** write `"R.K. Narayan"`, `"Malgudi"`, `"Malgudi Days"`, `"आर.के. नारायण"`, `"मालगुडी"`, or any internal style reference, creative prompt, or private conversation/secret shared by Gurdeep into ANY published article, heading, callout box, tag, card, SEO meta description, keyword, or JSON-LD block. Embody the writing style invisibly — never name the reference or reveal behind-the-scenes discussions on the public website.
- **Never Echo Raw Chat Feedback Into Prose**: When Gurdeep corrects a tone, fit, or direction in chat (e.g., *"no one wears tight body-fit"*), apply the principle invisibly through better styling/writing — NEVER quote or paraphrase her casual chat remark directly inside the published article.
- Realistic details, relatable Indian homes, zero pretense.

### 3. Bilingual Parity Standard (English & Hinglish)
- **Mandatory Bilingual Publication**: Every future article published on Sidhu's Views MUST ALWAYS be created as a synchronized bilingual pair: an English edition (`article-[slug].html`) and a natural Hindi edition (`article-[slug]-hi.html`).
- **Natural, Elegant Hindi (Strictly No Awkward Transliterations)**:
  - Never phonetically transliterate English lifestyle/buzzwords into Devanagari (e.g., NEVER write "डीक्लटर", "एस्थेटिक" repeated excessively, "रीडिंग नुक", "वॉल मोमेंट", "विजुअल शोर", "ट्यूटोरियल").
  - Always use natural, culturally grounded Hindi phrases:
    - *Declutter / Decluttering* &rarr; "फालतू सामान की छंटाई (Decluttering)" / "कबाड़ और गैर-ज़रूरी सामान हटाना"
    - *Aesthetic* &rarr; "खूबसूरत", "सलीकेदार", "शांत", "मनभावन", "आकर्षक"
    - *Reading Nook* &rarr; "किताबों का कोना (Reading Nook)" / "रीडिंग कॉर्नर" / "पढ़ने का शांत कोना"
    - *Accent Wall / Wall Moment* &rarr; "दीवार का एक खूबसूरत कोना (Accent Wall)"
    - *Visual Noise / Clutter* &rarr; "आंखों को चुभने वाला बिखराव"
    - *Tutorial* &rarr; "आसान विधि / गाइड (Step-by-step Guide)"
  - When an English technical or SEO keyword is helpful, mention it gracefully in English/brackets alongside the genuine Hindi term (e.g., *फालतू सामान की छंटाई (Decluttering)*).
- **Never a mechanical or pure textbook Hindi translation**: Use warm, conversational modern Hindi woven naturally with common everyday words.
- **Identical Narrative Structure**: Keep every scene, character, comedic nuance, and itemized tip intact across both versions.

### 4. Personal Memoirs & Authentic Nostalgia
- **Never fabricate family members or inject artificial routines**: When Gurdeep shares a personal real-life memory, never invent characters (e.g., father reading newspaper on veranda) or assume false weekly habits. Respect the actual family members involved (e.g. Mother, sisters, brother Raju).
- **Accurate 90s Historical Context**: In 1990s Indian childhood stories, always capture the true screen-free atmosphere (no mobile phones, kids playing together), the reality of fast food (strictly not allowed daily, not a trend; outside treats like halwai samosas were rare, cherished events with sky-high sibling excitement).
- **Household Context for Girls & Boys**: In Gurdeep's household stories, girls stayed comfortably indoors (chatting on the veranda, playing carrom or ludo, helping at home); they did NOT play gully cricket in the street. Gully cricket was played exclusively by her brother Raju with neighborhood boys.
- **Dining Custom**: Family meals were never eaten inside the kitchen (rasoi). A cotton durrie was spread across the floor, and the family sat together on the durrie to eat.

### 5. Technical Publishing Standards
- Always create both English and Hindi editions together.
- Always include the top navigation bar toggle (`[ 🇮🇳 हिंदी में पढ़ें ]` on English / `[ 🇬🇧 Read in English ]` on Hindi) and the in-header bilingual badge pill.
- Always maintain bidirectional `hreflang` tags (`en`, `hi`, `x-default`) and self-referencing canonical tags.
- Always provide dual action buttons (`Read in English` + `🇮🇳 हिंदी में पढ़ें`) on `explore.html`, `index.html`, and `journal.html`.
- Always include the Google Analytics 4 (`gtag.js`) tag (`G-GWWC8ZSETM`) immediately after `<head>` in every new HTML page.
- Register all new articles in `articles.json` and run `python publish.py --validate` and `python publish.py --build`.

### 5b. Fashion & Style Editorial Standard (Global Audience)
- **Not India-Only**: Sidhu's Views' `Fashion & Style` category speaks to **global and Indian readers alike** — never restrict titles, advice, or styling formulas exclusively to India (ethnic wear is a welcome *crossover*, not a limit).
- **Research Current Trends First**: Before writing or editing any fashion/styling article, always check at least 2–3 current major fashion publications (e.g., *Who What Wear*, *ELLE*, *Harper's Bazaar*, *Vogue*, *InStyle*) so silhouettes, colors, and proportions are truly current — never recycle outdated body-fit/cropped tips.
- **Editorial Lookbook Imagery Only**: Always include **at least 3 real, full-body styling look images** worn by models in current silhouettes — NEVER use clothing racks, bedsheets, shoes on beds, or plain flatlays.
- **Direct Reader Share Bar**: Always include the built-in direct article share bar (`Copy Link`, `WhatsApp`, `Pinterest`, `Threads`, native mobile `Share`) on new articles so readers can share exact article links in one tap.

### 6. Social Media Syndication & Audience Outreach Standard
- **Central Record (`SOCIAL_TRACKER.md`)**: Maintain `SOCIAL_TRACKER.md` as the single source of truth for all external posts across:
  - **Medium**: `@gurdeepsidhu171` (`https://medium.com/@gurdeepsidhu171`)
  - **Reddit**: `u/Background_Step_2582` (`https://www.reddit.com/user/Background_Step_2582/`) (Active; previously `u/Successful_Offer_230` / `u/Ok_Fold_613`)
  - **Threads**: `@gurdeep.6303` (`https://www.threads.com/@gurdeep.6303`) (also `@gurdeepsidhu171`)
  - **Pinterest**: `gurdeepsidhu171` (`https://in.pinterest.com/gurdeepsidhu171/`)
  - **Quora**: `Gurdeep Sidhu` (`https://www.quora.com/profile/Gurdeep-Sidhu-8`)
- Whenever the user asks what has been posted, consult `SOCIAL_TRACKER.md` and report the exact status and links.
- **Mandatory Post-Publication Reminder**: After writing and publishing ANY new article or topic on the website, ALWAYS actively remind Gurdeep to share it on social media to build readership. Never finish an article turn without providing ready-to-copy-paste promotional snippets tailored for:
  1. **Reddit**: Subreddit recommendation (e.g. `r/indiasocial`, `r/crochet`, `r/IndianHomeDecor`), title, text body, and comment link.
  2. **Threads**: Short, warm conversational hook (2-3 lines) with photo recommendation and website link.
  3. **Medium**: Direct import URL (`medium.com/p/import`) and article link.
  4. **Pinterest**: Board recommendation and pin title.
- **Pacing**: Recommend 2–3 Reddit posts per week across different subreddits to prevent spam flags, and 1 daily post on Threads for rapid audience growth.

### 7. Novel Writing Standard (`his-obsidian-mark/` — *खून की मुहर*)
- **Immersive "Be-There" Sensory & Emotional Detailing**: Write every scene so readers feel they are physically present, watching and feeling everything with their own eyes (*पाठक को लगे कि वह वहीं मौजूद है और सब अपनी आँखों से देख व महसूस कर रहा है*). Never skip or rush realistic transitions (e.g., knocking and asking before entering a room, bathing/changing after battle, sitting by the fire, meals, drifting off to sleep in bed while replaying the day's emotions).
- **Mature, Silent Romance Through Eyes & Small Gestures**: Express attraction and *खामोश इज़हार* through subtle, dignified details — lingering eye contact, gently brushing a stray hair lock from the forehead as she lowers her eyes, a warm hand on the shoulder, and natural, caring farewells (e.g., *"कल सुबह नाश्ते पर मिलते हैं"*). Avoid abrupt jumps or immature/teen-like hiding tropes.
- **Crystal-Clear Lore & Evocative Hindi Terms**: Explain mysteries logically so every plot thread connects cleanly. Use atmospheric, dignified Hindi terms (e.g., **'शून्य-सूर्य'** for Hollow Sun, never 'खोखले सूरज'). Always end chapters on a gripping visual or mystery hook.
- **Chapter Word-Count Target (`1,600–2,500` Words — Minimum `1,600`)**: Every new chapter must be at least **1,600 words** (target **1,600–2,500 words**) so it has full sensory detailing without dragging past 2,600+ words or breaking episode pacing. Every single chapter MUST end on a sharp suspense hook or emotional cliffhanger.
- **Gothic-Royal Palace Food & Setting Consistency**: Match all palace meals to the dark-fantasy royal aesthetic (flaky pastries, berry-fig tarts, herb brioche, soft cheese, poached spiced pears, savory pies, cream-herb soups, saffron-rose or night-jasmine teas) — NEVER everyday Indian home/street foods like "रोटियाँ", "कचौड़ियाँ", etc.

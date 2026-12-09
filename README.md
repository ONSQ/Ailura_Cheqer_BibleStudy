# Cheqer

**Cheqer** (חֵקֶר, KHAY-ker: "searching out, deep inquiry") is a word-study Bible app built on open-licensed scholarly data, powered by [Ailura](https://ailura.net). Read in English, tap any word to see the Hebrew or Greek behind it, follow that word through every occurrence in Scripture, hear it pronounced, and see how the Septuagint, the Targum, Josephus, Philo, 1 Enoch, and other Second Temple writings carry the same idea.

> "It is the glory of God to conceal a matter, but the glory of kings is to search out a matter." (Proverbs 25:2)

**Live app:** https://cheqer.vercel.app

## Using the app

### Reading

The **Reader** opens in Genesis 1 with the English text above the tagged original. The header controls, left to right:

- **‹ ›** step to the previous or next chapter (buttons also appear at the bottom of every chapter)
- **Book chip** (e.g. `Gen`) opens the book grid; picking a book opens the chapter grid, and picking a chapter opens a verse grid, so you can land on an exact verse in three taps. Each picker also has a **Go to reference** box: type `John 3:16`, `psalm 23:4`, or `1 cor 13` and press Go.
- **Version chip** (`BSB`) cycles the English translation: BSB → KJV → WEB → English off
- **Heb/Grk chip** hides or shows the original-language line

### Word study

Tap any English word in a verse. A sheet shows the original word behind it: root, gloss, morphology, and a syllable-by-syllable pronunciation with a 🔊 button that says it aloud. Tap the word again to open the full **Word Study** screen:

- **Word anatomy**: the word taken apart from the lexicon and the tagging. Its root or derivation (λόγος from λέγω; אֱלֹהִים from the root אלה), the family of words on the same root (tap one to study it), the Hebrew a Greek word stood for in the Septuagint, the lexicon's own layout of senses (BDB for Hebrew, Abbott-Smith for Greek), and the forms the text attests (Qal 39 · Niphal 10 · Piel 5; aorist passive, present participle). Nothing here is generated.
- **How translators render it**: every English gloss with counts
- **Sod · Word-study brief**: an AI-written summary that opens by taking the word apart from the lexicon entry and the attested forms, then traces it from the Torah through the prophets into the Septuagint, with a citation for every claim. Written once per word, then kept for everyone.
- **Sod · How the Septuagint renders it**: the Greek words the LXX translators chose for a Hebrew word; tap one to follow it into the Greek scriptures
- **Sod · Septuagint usage**: the same Greek word at work centuries before the NT
- **Sod · Second Temple usage**: passages in Josephus, Philo, 1 Enoch, Jubilees, and other period writings closest to the word's field of meaning, found by meaning rather than exact wording
- **Occurrences**: every tagged occurrence in Scripture; tap one to jump to that verse
- **Save study** keeps the word in your Studies tab

### Asking questions

- **Tap a verse** to open it in a sheet, add neighboring verses if you want a passage, and ask anything in plain English: "what is it really saying here?", "what are the themes?", "how does this connect with the rest of Scripture?", "how would this apply to me?" Answers are grounded in the passage's own words and witnesses, never in the model's memory, and every reference is tappable.
- **Ask ✨** in the header opens the general question box: "where does Scripture talk about the sons of God?" The answer comes back with the verses it found and the Hebrew/Greek words behind them.
- Both can draw on the Second Temple writings when the question touches that world. Those sources are always named ("Josephus writes...") and never treated as Scripture.
- **Save note** and **Share** under every answer keep it in your Studies tab or send it to someone.

### Library

The **Library** tab holds the period writings as readable books: Josephus (Antiquities, Jewish War, Life, Against Apion), all thirty-one works of Philo, and the Second Temple collection (1 Enoch, Jubilees, the Testaments of the Twelve Patriarchs, Ben Sira, Maccabees, the Letter of Aristeas, and more). Everything is in English with a Show original toggle where Greek or Hebrew is loaded. These are period witnesses, not Scripture, and the app labels them that way.

### Studies

The **Shared Studies** tab needs a sign-in (email and password). Saved word studies and notes live here; each note can be edited, built up over time, and either kept private or shared with the whole group. Tapping a study's reference jumps back to the verse or word it came from.

### Settings

**About** (top right of the Reader) has the appearance switch (Auto follows your device's light/dark setting), pronunciation-voice guidance for computers, and data credits.

## What is here

| Path | Purpose |
|---|---|
| `schema.sql` | Supabase Postgres schema: word tokens, lexemes, translations, period documents with pgvector, shared word studies, and the retrieval/library RPCs |
| `ingest/ingest_stepbible.py` | Parses STEPBible TAHOT (Hebrew OT) and TAGNT (Greek NT) into SQLite or Postgres |
| `ingest/ingest_helloao.py` | Imports translation text (BSB, KJV, WEB) from the helloao Free Use Bible API |
| `ingest/ingest_lexicon.py` | Word anatomy: Abbott-Smith (Greek) and BDB (Hebrew) lexicon entries |
| `ingest/ingest_tipnr.py` | STEPBible TIPNR proper names: who/where cards for people and places |
| `ingest/build_lxx_map.py` | Maps English-numbered OT verses to their Septuagint (Rahlfs) verses |
| `ingest/ingest_lxx.py` | Tagged Septuagint (CenterBLC, Rahlfs 1935) into period_docs |
| `ingest/ingest_targum.py` | Targum Onkelos via the Sefaria API |
| `ingest/ingest_josephus.py` | Josephus from Perseus TEI: Greek with Whiston's English |
| `ingest/ingest_philo.py` | Philo from First1KGreek: Cohn's Greek with Yonge's English |
| `ingest/ingest_apocrypha.py` | Second Temple works via the Sefaria API |
| `ingest/ingest_enoch.py` | 1 Enoch (Charles 1917) via Wikisource |
| `ingest/ingest_witness_en.py` | English under the witnesses: Brenton LXX and Etheridge Targum |
| `ingest/embed_period.py` | Batch-embeds period passages for semantic retrieval |
| `app/` | Expo React Native app (TypeScript, expo-router, React Query) |
| `supabase/functions/` | Edge functions: ask, ask-verse, sod-brief, sod-search, entity-brief, tester-request, and lexicon-load (one-off lexicon loader guarded by `LOADER_TOKEN`) |
| `tools/dev_server.py` | Local API bridge serving `wordstudy.db` during development |
| `tools/load_supabase.py` | Copies the finished local `wordstudy.db` into Supabase Postgres |
| `tools/accuracy_checks.sql` | Read-only sanity checks to run before each release |
| `tools/make_brand_assets.py` | Builds every icon, splash and logo from the masters in `app/assets/brand/` |
| `site/` | cheqer.io front page (static, deployed as its own Vercel project) |
| `docs/eval/` | Retrieval evaluation for the UTSA independent study |

## Data sources and licenses

| Source | Content | License | Status |
|---|---|---|---|
| STEPBible TAHOT/TAGNT | Tagged Hebrew OT + Greek NT | CC BY 4.0 | Loaded |
| helloao Free Use Bible API | BSB, KJV, WEB English text | Free use / public domain | Loaded |
| CenterBLC LXX (Rahlfs 1935) | Tagged Septuagint | MIT | Loaded |
| Sefaria | Targum Onkelos, Second Temple apocrypha | Public domain versions | Loaded |
| Perseus Digital Library | Josephus, Greek + Whiston English | CC BY-SA 4.0 | Loaded |
| OpenGreekAndLatin First1KGreek | Philo, Greek + Yonge English | CC BY-SA 4.0 | Loaded |
| Wikisource (Charles 1917) | 1 Enoch | Public domain | Loaded |
| STEPBible TBESG | Abbott-Smith Greek lexicon, edited | CC BY 4.0 | Loaded (word anatomy) |
| OpenScriptures HebrewLexicon | Brown-Driver-Briggs text + Lexical Index with roots | Public domain text, CC BY 4.0 index | Loaded (word anatomy) |
| STEPBible TBESH | Hebrew forms, grammar codes, glosses, name relations | CC BY 4.0 (its Meaning column is Online Bible's and is not used) | Loaded (word anatomy) |
| ETCBC DSS | Dead Sea Scrolls transcriptions | CC BY-NC 4.0 | Planned; non-commercial only, kept isolated |

Original-language tagging data is from [Tyndale House, Cambridge](https://www.TyndaleHouse.com) and [STEP Bible](https://www.STEPBible.org), licensed CC BY 4.0. This repo does not redistribute their raw data files; the ingest script clones them from the [STEPBible-Data repo](https://github.com/STEPBible/STEPBible-Data).

## Architecture

```
Expo React Native app (web, Android, and iOS from the same codebase)
        |
Supabase: Postgres + pgvector + Auth + Row Level Security + edge functions
        |
  ol_words / lexemes   <- STEPBible tagging (448k tokens, 13.9k lexemes)
  translations         <- helloao (BSB, KJV, WEB)
  period_docs          <- LXX, Targum, Josephus, Philo, Second Temple (43k passages, embedded)
  word_studies         <- readers' notes behind Auth + RLS
  edge functions       <- Claude for grounded answers and briefs; OpenAI embeddings for retrieval
```

The AI layers follow one rule: no claim without a retrievable citation. Hybrid retrieval uses exact lemma matching where tagging exists (OT, NT, LXX, Targum) and semantic search over embeddings where it does not (Josephus, Philo, Second Temple). Briefs and answers are written from retrieved passages only.

## Android and iOS builds

The phone apps come from the same `app/` code as the web app, built in the cloud by [EAS](https://docs.expo.dev/build/introduction/). Both use the identifier `net.onsq.cheqer`. Profiles live in `app/eas.json`.

```bash
cd app
npm install -g eas-cli && eas login     # once; app.json is already linked to the EAS project @onsq27/cheqer

# Android: an APK testers can install from a link
eas build --platform android --profile preview

# Android: Play Store bundle
eas build --platform android --profile production
eas submit --platform android

# iOS: needs an Apple Developer account; the first run signs in to Apple
# and creates the certificates, so run it in a terminal you can type in
eas build --platform ios --profile production
eas submit --platform ios               # uploads to TestFlight
```

For iPhone testers, TestFlight is the simplest path: one build, then invite testers by email. The `preview` profile on iOS is ad hoc and needs each phone registered first (`eas device:create`).

### Over-the-air updates

The phone apps include `expo-updates`, so changes to the app's own code (screens, text, fixes) reach installed phones on the next launch, with no rebuild and no store upload:

```bash
cd app
eas update --channel production --environment production --message "what changed"
```

Store builds listen on the `production` channel and the tester APK on `preview`. An update only reaches builds with the same runtime version, which is the `version` in `app.json`. Anything native (a new Expo library, the icon, the splash image, permissions) still needs a store build, and that build must bump `version` first so older installs do not receive code they cannot run.

### Get the app page

https://cheqer.vercel.app/get-the-app offers the phone apps to web visitors (a dismissible banner under the Reader header points there). The form posts to the `tester-request` edge function, which stores the request in `tester_requests` and then: for iPhone, adds the address to the TestFlight external group through the App Store Connect API so Apple sends the invite; for Android, returns the Play opt-in link when one anyone can use exists. The function needs these secrets on the Supabase project: `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_PRIVATE_KEY` (the .p8 file contents), `ASC_BETA_GROUP_ID`, and `PLAY_TEST_URL`. Until they are set, requests are stored with status `received` for handling by hand. The TestFlight group also has a public link, https://testflight.apple.com/join/AnQq5Zr5 (`TESTFLIGHT_PUBLIC_URL` in `app/src/lib/links.ts`), which the page shows iPhone visitors as a direct button; it works for any build Apple has passed through Beta App Review. Android visitors get a direct button to the Play listing, https://play.google.com/store/apps/details?id=net.onsq.cheqer (`PLAY_TEST_URL` in the same file). During the closed test Google opens it only for accounts on the tester list, so the email form stays under it, and the function's `PLAY_TEST_URL` secret stays unset so those requests remain `received`.

Android is a closed test for now. Google grants production access (and with it open testing, where anyone can opt in) only after a closed test has run with at least 12 opted-in testers for 14 days. The closed track "Alpha" uses the Play email lists, and Google offers no API for those lists, so Android requests stay `received` until the address is pasted into the list in Play Console (Test and release, Closed testing, Testers). Pull the waiting addresses with `select email from tester_requests where platform = 'android' and status = 'received';`.

To make Android signup self-serve, give the closed track a Google Group as its tester list. Create a group at groups.google.com (for example "Cheqer testers") with "Who can join" set to anyone and member lists visible only to managers. In Play Console, add the group's address under Closed testing, Alpha, Testers, beside the email lists. Then set `PLAY_TESTER_GROUP_URL` in `app/src/lib/links.ts` to the group's page. The Get the app page then shows Android visitors three steps (join the group, opt in at https://play.google.com/apps/testing/net.onsq.cheqer, install), and nobody has to add addresses by hand. Group members count toward the 12 testers Google requires.

Both stores ask for two links, and the app serves them: the privacy policy at https://cheqer.vercel.app/privacy and account deletion at https://cheqer.vercel.app/account. The policy describes what the code stores and sends; when that changes (`schema.sql`, `supabase/functions/`), update `app/src/app/privacy.tsx` in the same commit.

To try a change on an Android emulator without EAS: `npx expo prebuild --platform android`, then `cd android && ./gradlew assembleRelease`. On Windows, do this from a short path outside OneDrive (for example `C:\tmp\cq\app`); the native build exceeds the 260-character path limit otherwise. The generated `android/` and `ios/` folders are not committed.

### Front page: cheqer.io

`site/` is the public front page: a static page (no build step) that introduces the app, carries a tap-a-word sample with real lexicon rows, links the web app and the phone test tracks, takes newsletter sign-ups through the same consent-gated `capture_email` RPC the app uses, and asks for support with a plain cost table and the Buy Me a Coffee link. It deploys as its own Vercel project, `cheqer-site` (`cd site && vercel deploy --prod --yes`), on `cheqer.io` and `www.cheqer.io`; `app.cheqer.io` points at the app project.

### Cheqer Champions

Supporters on the Buy Me a Coffee membership (buymeacoffee.com/ONSQ/membership) are named on the app's About screen and on cheqer.io. The names live in the `champions` table (name, since, note, visible); add one from the Supabase table editor or with SQL:

```sql
insert into champions (name, since) values ('Jane Doe', '2026-10-20');
```

Set `visible = false` to take a name down without deleting the row. Membership never changes what anyone can see or do in the app.

## Remaining roadmap

- Store listings (Play Console, App Store Connect) once testers have tried the builds
- Dead Sea Scrolls (ETCBC, non-commercial) into period_docs
- Evaluation harness (UTSA independent study): precision/recall of semantic retrieval vs. concordance baseline over a gold-standard lemma set

## UTSA independent study framing

The defensible research question is retrieval, not app-building: how well does embedding-based semantic retrieval surface diachronically related usages of a lemma across MT, LXX, DSS, and Second Temple corpora, compared against exact concordance lookup as the baseline? Deliverables map cleanly: literature review (biblical NLP, MACULA, Text-Fabric ecosystem), a gold-standard evaluation set of 20-30 lemmas with expert-verified related passages, precision/recall comparison of retrieval strategies, and the app as the working artifact. Budget is near zero: all data is free, Supabase free tier holds it, and embedding the whole period corpus cost about fifteen cents.

## Quick start (developers)

```bash
# 1. Get the data (sparse clone keeps it to ~100MB)
git clone --depth 1 --filter=blob:none --sparse https://github.com/STEPBible/STEPBible-Data.git data/STEPBible-Data
cd data/STEPBible-Data && git sparse-checkout set --no-cone "/Translators Amalgamated OT+NT" && cd ../..

# 2. Build the local database
python3 ingest/ingest_stepbible.py --data-dir "data/STEPBible-Data/Translators Amalgamated OT+NT" --sqlite wordstudy.db

# 3. Add English text
python3 ingest/ingest_helloao.py --sqlite wordstudy.db
python3 ingest/ingest_helloao.py --sqlite wordstudy.db --version eng_kjv --as KJV
python3 ingest/ingest_helloao.py --sqlite wordstudy.db --version ENGWEBP --as WEB

# 4. Period witnesses (each script prints its own source setup)
python3 ingest/ingest_josephus.py
python3 ingest/ingest_philo.py
python3 ingest/ingest_apocrypha.py
python3 ingest/ingest_enoch.py

# 5. Run the app against the local database
python3 tools/dev_server.py            # serves wordstudy.db on :8787
cd app && npm install && npm run web   # or npm start for a device

# To run against Supabase instead, set in app/.env:
#   EXPO_PUBLIC_SUPABASE_URL=...
#   EXPO_PUBLIC_SUPABASE_ANON_KEY=...
```

Verified queries against the built database: H0430 (elohim) returns 2,603 occurrences with pointed Hebrew and transliteration; G3056 (logos) returns 332 occurrences with per-gloss counts; John 1:1 renders as a complete interlinear with Robinson morphology codes.

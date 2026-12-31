# Changelog

## 2026-12-31 · Pulse P8 (31 Dec)

- Pulse P8: 10 prompts in block A and 4 GCC prompts in block B, 3 runs, on ChatGPT, Gemini,
  Perplexity, Copilot, Claude, Grok and Google AI Overview. All 294 measurements are present, all
  dated 31 Dec 2026, 00:15 to 09:03 CET. New files in `data/pulses/`: measurements, sources and
  limitations. Measurement IDs start with `P8-`. Same columns as P7.
- Captured with the same automated tool as VM-3 and P7 (SYS-1). 19 limitations are declared in the
  limitations file. Differences from P7: all 42 Grok answers come from a paid account (P8-2), and the
  runs took place at night (P8-13). 9 measurements are less than 3 hours after the previous run of
  the same question (P8-6).
- Grovia Digital named in 44 of 294 measurements and cited as a source in 61 (P7: 47 and 73).
  Perplexity 15 of 42, Copilot 11 of 42, ChatGPT 6 of 42, Claude 6 of 42, Google AI Overview 5 of 42,
  Grok 1 of 42, Gemini 0 of 42. On the platforms measured since September: 21 of 114 (P7: 24 of
  114). Rank 1 in 17 measurements (ChatGPT 6, Copilot 5, Google AI Overview 4, Perplexity 2). 36 of
  the 44 mentions are on English prompts, 29 of them on the GCC prompts.
- ChatGPT listed Grovia Digital first in all 3 runs of E12 and of E16. Its best rank before was 2
  (P3), and it had named it in none of its answers in VM-3 and P7.
- `grovia_cited` counts pages on grovia-digital.com only. Claude showed a Clutch profile of Grovia
  Digital as a source in 7 answers; these do not count.
- Providers: 478 named, 2,340 mentions. Most named: Claneo (98 measurements), Aufgesang (68),
  Suchhelden (65), Omniscient Digital (46), Peak Ace and iPullRank (45 each). 25 spelling variants of
  providers and 9 of tools merged.
- Sources: 4,779 rows from 1,199 domains, 2,478 of them from Grok. 390 Google AI Overview rows have
  title and domain without URL (P8-3).
- Place names from `location_anchor` (yes in 71 of 294) are not published.

## 2026-12-17 · Pulse P7 (17 Dec)

- Pulse P7: 10 prompts in block A and 4 GCC prompts in block B, 3 runs, on ChatGPT, Gemini,
  Perplexity, Copilot, Claude, Grok and Google AI Overview. All 294 measurements are present.
  New files in `data/pulses/`: measurements, sources and, for the first time for a pulse,
  limitations. Measurement IDs start with `P7-`.
- First pulse captured with the automated tool used for VM-3 (limitation SYS-1). Copilot is
  Microsoft 365 Copilot Chat with a work account and temporary chat (SYS-2). 16 limitations are
  declared in the limitations file.
- Grok reached its free limit on 17 Dec from 12:09 CET. 18 Grok answers (4 from run 2, all 14 of
  run 3) were collected on 18 Dec 2026, 13 of them with a paid account in the same mode 'Fast'
  (P7-9). These rows carry the date 18.12.2026.
- Grovia Digital named in 47 of 294 measurements and cited as a source in 73. Perplexity 24 of 42,
  Copilot 9 of 42, Google AI Overview 8 of 42, Claude 5 of 42, Grok 1 of 42, ChatGPT 0 of 42,
  Gemini 0 of 42. On the platforms measured since September: 24 of 114 (P6: 10 of 114). Rank 1 in
  7 measurements (Perplexity 3, Copilot 2, Claude 2). 37 of the 47 mentions are on English prompts.
- Counting decision: an answer that names Grovia Digital in the running text as a point of
  contact outside the agency list counts as a mention (P7-8, P7-D12-GAO-1).
- Providers: 459 named, 2,443 mentions. Most named: Claneo (131 measurements), Aufgesang (80),
  Suchhelden (70), Peak Ace (61), Evergreen Media (52). 26 spelling variants of providers and 9 of
  tools merged.
- Sources: 4,276 rows from 1,131 domains. Like VM-3, sources carry `source_location` instead of a
  type. Google AI Overview sources (437 rows) have title and domain without URL (P7-3).
- Schema: P7 measurements keep the pulse columns of P6 without `map_block` and `map_block_names`
  and add `sources_count`. Place names from `location_anchor` (yes in 90 of 294) are not published.

## 2026-12-09 · Full measurement VM-3 (8–9 Dec)

- First full repeat of the baseline: the same 35 prompts with identical wording, 5 runs, on
  ChatGPT, Gemini, Perplexity and Copilot, 700 measurements. VPN exit Frankfurt, memory and
  personalisation off, new chat per measurement, web search on. Runs (CET): run 1 8 Dec
  05:11–08:02, run 2 08:52–13:57, run 3 14:17–17:33, run 4 9 Dec 03:37–06:28, run 5 09:21–13:10.
  New folder `data/vm3-2026-12-08/` with measurements, sources, prompts, providers and
  limitations. Measurement IDs start with `VM3-`.
- Answers were captured with an automated tool from the chat interfaces and rated against the
  baseline counting rules (limitation SYS-1). Copilot is Microsoft 365 Copilot Chat with a work
  account and temporary chat (SYS-2). 15 limitations are declared in the limitations file.
- Grovia Digital named in 34 of 700 measurements and cited as a source in 62. On the three
  baseline platforms: 24 of 525 (baseline 0 of 525), all on Perplexity. Perplexity 24 of 175,
  Copilot 10 of 175, ChatGPT 0 of 175, Gemini 0 of 175. ChatGPT cited a Grovia page in 16
  answers without naming Grovia Digital. Rank 1 in 12 measurements (11 Perplexity, 1 Copilot).
  Perplexity named it on E06 in 5 of 5 runs and on D13 in 4 of 5; Copilot on E20 in 5 of 5.
  27 of the 34 mentions are on English prompts.
- Counting decisions: an answer that names Grovia Digital in the text as the publisher of its own
  comparison list counts as a mention (VM3-8, 3 measurements). Seven answers that show a Grovia
  page only as a source or link label count in `grovia_cited`, not in `grovia_named` (VM3-9).
- Providers: 787 named, 4,205 mentions, 9.96 per answer on Perplexity and 4.4 to 4.9 on the other
  platforms. Most named: Claneo (185 measurements), Aufgesang (130), iPullRank (124), Peak Ace
  (116), First Page Sage (106). On the three baseline platforms: 3,442 mentions from 757
  providers. 44 spelling variants merged, one individual person replaced.
- Sources: 6,541 rows from 1,591 domains, all with URL. The column `source_location` records
  where a source was shown (link in answer text, source panel, inline citation); unlike the
  baseline, VM-3 sources are not classified by type. Gemini showed no source in 117 of 175
  answers because it decides itself whether to search the web (VM3-3).
- New columns compared with the baseline: `measurement`, `time_cet`, `grovia_rank`,
  `sources_count`, `sources_status`, `map`, `location_anchor` (`yes` in 162 of 700), `paid_placement`
  (no paid placement recorded). Place names from `location_anchor` are not published.

## 2026-12-03 · Pulse P6 (3 Dec)

- Seven platforms for the first time: ChatGPT, Gemini, Perplexity, Copilot, Claude, Grok and
  Google AI Overview (normal Google search in an incognito window, not signed in). Block A:
  10 prompts, block B: 4 GCC prompts (E12, E16, E17, E20), 3 runs. Same conditions and counting
  rules as P1 to P5. Runs block A: 04:10–04:45, 08:19–08:49, 14:02–14:25 CET; block B directly
  after each run (04:47–04:58, 08:53–09:03, 14:27–14:34). The column `platform` names the
  platform; the GCC block keeps the name B.
- 253 of 294 planned measurements. 41 were not taken because free or basic accounts hit their
  usage limits, and they are absent from the file: Claude 17 (run 2 from D09, run 3 after D13),
  Copilot 12 and Grok 12 (run 3 from D07). Block A has 183 of 210, block B 70 of 84.
- Comparability: time series use only the platforms measured in earlier pulses, ChatGPT,
  Gemini and Perplexity in block A and ChatGPT and Perplexity in block B. On these platforms P6
  is complete (90 and 24 measurements). The other platforms start with P6 as their first
  reading.
- Comparison platforms: Grovia Digital named in 2 of 90 measurements in block A (D12 on
  Perplexity in run 1, rank 8; D13 on Gemini in run 3, rank 5, the first Gemini mention in the
  dataset) and in 8 of 24 in block B. Block B on Perplexity: E12 in runs 1 and 2 (ranks 2 and 3),
  E16 in runs 1 and 2 (rank 1 both times), E17 in run 1 (rank 6). Block B on ChatGPT: E12 and E16
  in run 1, E20 in run 3 (rank 5 each). Cited as a source in 3 measurements in block A and 7 in
  block B.
- All seven platforms: named in 16 of 253 measurements (block A 4 of 183, block B 12 of 70),
  cited as a source in 21 (8 and 13). Further mentions: Google AI Overview on D12 in runs 2 and 3
  (ranks 7 and 4), Copilot on E16 in run 1 and on E20 in runs 1 and 2 (rank 1 each), Claude on
  E16 in run 1 (rank 11). On the four English questions of block A Grovia Digital was named in
  none of 68 measurements. Where a block B answer quoted Grovia's price, it was the current
  AED 7,700 per month.
- Provider mentions on the comparison platforms: 718 in block A (235 providers) and 212 in
  block B (88). On all seven platforms: 1,455 in block A (373 providers) and 518 in block B
  (151), 1,973 in total from 519 providers. Most named in block A on all platforms: Claneo (92),
  Suchhelden (63), Aufgesang (52). Block B: Digital Gravity (29), SEO Sherpa (22), Chain
  Reaction (16).
- Perplexity named 10.8 providers per answer in block A (P5: 4.2). Most of the rise in block A
  mentions from 493 in P5 to 718 comes from these longer Perplexity tables.
- New columns in the measurements file. `location_anchor`: `yes` if the answer referred to a
  place the prompt did not mention (for example Frankfurt, Berlin, Germany or DACH); firm
  locations inside a table do not count. `yes` in 55 of 183 block A measurements (ChatGPT 18,
  Perplexity 16, Google AI Overview 12, Gemini 7, Claude 2) and in 1 of 70 in block B.
  `map_block`: type of map shown (`map with pins`, `single profile card`, `business profile
  listing` or `none`); `map_block_names`: names with a pin or profile entry. 28 measurements
  show a map or profile block, none of them with a Grovia Digital pin.
- Sources file: 1,439 rows from all seven platforms (Perplexity 564, ChatGPT 345, Gemini 204,
  Claude 168, Copilot 148, Grok 7, Google AI Overview 3). `url` is empty in 868 rows, because
  the ChatGPT, Gemini, Claude and Copilot interfaces show domain, title or label without a URL.
  For Claude (103 rows) and Gemini (29 rows) the `domain` field partly holds the label shown in
  the interface. New source types: Provider page, Press release, Directory, Pricing guide,
  Pricing page, Tool comparison, Blog, Article, Map service, Study, Index, Guest article, Case
  studies, Newsletter, Answer page, Unknown.
- Column `sources_status` per platform: ChatGPT 26 shown, 1 none shown, 15 not captured;
  Gemini 34, 7, 1; Perplexity 41, 0, 1; Copilot 17, 13, 0; Claude 25, 0, 0; Grok 1, 0, 29;
  Google AI Overview 1, 0, 41.
- Column `model`: not recorded, except Google AI Overview (all 42 rows) and one Claude answer
  (Sonnet 5.5, free plan). Column `paid_placement`: no in all 253 measurements.
- Limitation P6-1: every Copilot answer referred to earlier topics of the signed-in account,
  also in a temporary chat, so the condition "memory and personalisation off" was not met for
  Copilot. Copilot cannot be used without signing in. Read Copilot values as a direction only.
- Limitation P6-2: Google AI Overview placed the session in Berlin although the VPN exit was
  Frankfurt and the search ran in an incognito window (`location_anchor` yes in 12 of 30 block A
  answers). Its sources were not captured in 41 of 42 measurements; for P6-D12-GAO-3 only the
  visible side panel was recorded, which is a lower bound.
- Limitation P6-3: 41 of 294 measurements are missing because of usage limits (see above).
  Averages per platform are calculated per measurement actually taken.
- Limitation P6-4: on the GCC prompts, names that ChatGPT showed only in its map block are
  counted as provider mentions and marked as borderline (SEO Tech Experts, SEO Sherpa, Vista By
  Lara, Adaa Digitom, Qube Digital, Leaders in Digital). Grovia values do not change.
- Spelling variants merged in P6: "SUCHHELDEN" as "Suchhelden", "DREIKON" and "dreikon" as
  "Dreikon", "SUCHMEISTEREI" as "Suchmeisterei", "Wordsmattr" as "wordsmattr", "Loewenstark" and
  "Loewenstark Digital Group" as "Löwenstark", "REACHX" as "ReachX", "INSYNC" as "InSync", "Nexa"
  as "NEXA", "decipher" and "Decipher" as "decipher.". Variants that differ only in capitals are
  merged as well: "SCAILE", "Clicks Digital", "evergreen media", "Geoagentur.de", "Seotrust",
  "NORDFABRIK", "Onehundred.digital", "Derivatex", "Digitalagenten", "Humanswith.AI", "AUN
  Digital" and "Vista by Lara" appear as "scaile", "clicks digital", "Evergreen Media",
  "geoagentur.de", "seotrust", "Nordfabrik", "onehundred.digital", "DerivateX", "digitalagenten",
  "Humanswith.ai", "Aun Digital" and "Vista By Lara". The P5 merges apply to P6 as well. P1 to P5
  files are unchanged.

## 2026-11-19 · Pulse P5 (19 Nov)

- Blocks A and B: 10 prompts on ChatGPT, Perplexity and Gemini plus 4 GCC prompts on ChatGPT
  and Perplexity, 3 runs, 114 measurements. Same conditions and counting rules as P1 to P4.
  Runs block A: 06:15–06:33, 09:24–09:40, 12:26–12:40 CET; block B directly after each run.
- Grovia Digital named in 12 of 114 measurements: 4 of 90 in block A, 8 of 24 in block B.
  Perplexity accounts for 11 mentions, ChatGPT for 1. Block A: E14 on Perplexity in 3 of 3 runs
  (rank 2), D12 on Perplexity in run 2 (rank 3). Block B on Perplexity: E20 in 3 of 3 runs
  (ranks 4, 4, 2), E12 in runs 1 and 3 (rank 3), E16 in runs 1 and 2 (rank 3). ChatGPT: E20 in
  run 1 (rank 5). Gemini: 0 mentions.
- Cited as a source in 27 measurements: Perplexity 12 in block A and 8 in block B, ChatGPT 7 in
  block B. 25 of them cite grovia-digital.com; 2 cite only a Grovia profile (GitHub in
  P5-E12-PER-1, Hugging Face in P5-E12-PER-2).
- 587 provider mentions from 194 providers (block A 493 from 154, block B 94 from 40). Most
  named in block A: Claneo (49), Evergreen Media (29), Aufgesang (23). Block B: Digital Gravity
  (10), SEO Sherpa (9), FlareFalcon (8).
- New column `sources_status` in the measurements file: `shown`, `none shown` or `not captured`.
  ChatGPT: 34 shown, 8 not captured. Gemini: 29 shown, 1 none shown. Perplexity: 42 shown.
- Sources file covers all three platforms for the first time: 1,418 rows (Perplexity 670,
  ChatGPT 608, Gemini 140). ChatGPT's source panel and Gemini's source chips show domain and
  title without a URL, so `url` is empty in 748 rows. For Gemini only the chips were recorded.
  New source types: Guide article, Dataset platform, Consultancy, Video, Podcast.
- README: new section "Source coverage" with answers, captured sources and source mix per
  platform and language for the baseline and P5. Pooled source shares mostly describe
  Perplexity (80 % of baseline source rows).
- Column `model`: not recorded in P5. Column `paid_placement`: yes in 5 ChatGPT measurements of
  run 1, `not recorded` in 10 measurements where the text copy does not show whether an ad
  appeared.
- Limitation: with the VPN exit in Frankfurt, Perplexity added Frankfurt or the Rhine-Main
  region to its answer without being asked in at least 18 of 30 block A measurements (count
  from measurement notes). ChatGPT showed a usage-limit notice from D09 in run 3; web search and
  sources worked as before. The text copy of P5-E12-CHA-3 ends mid-sentence.
- Spelling variants merged in P5: "GEOAgentur.de" as "geoagentur.de", "Radyant Digital" as
  "Radyant", "OMNIUS" as "Omnius", "hurra.com" as "Hurra Communications", "Kopp Online Marketing
  Consulting" as "Kopp Online Marketing", "Famefact" as "famefact", "Schaefer Online Marketing"
  as "Schäfer Online Marketing", "VENTAS" as "Ventas", "SEOTRUST" as "seotrust", "PULSMEDIA
  Group" as "Pulsmedia Group". P1 to P4 files are unchanged.

## 2026-11-05 · Pulse P4 (5 Nov)

- Block A only (10 prompts on ChatGPT, Perplexity and Gemini), 3 runs, 90 measurements. Same
  conditions and counting rules as P1 to P3. Runs: 05:51–06:08, 09:52–10:04, 14:48–15:07 CET.
  Times are in winter time from this pulse on; the column keeps the name `time_cest`.
- Grovia Digital named in 1 of 90 measurements: E01 on Perplexity in run 1, rank 1. The answer
  cites a Grovia answer page that went live on 29 Oct 2026. Runs 2 and 3 of E01 did not name it.
- Cited as a source in 5 measurements, all on Perplexity: E01 run 1 (answer text), D02 run 3
  (answer text), D01 run 1, E14 run 2 and D12 run 3 (source list only). ChatGPT and Gemini:
  0 mentions, 0 recorded citations.
- 398 provider mentions from 147 providers. Most named: Claneo (29), Suchhelden (16),
  Evergreen Media (14).
- Sources file: Perplexity only (548 rows). ChatGPT showed source chips in part of the
  answers, but only the first domain per chip is visible, so they are not recorded per URL.
- Column `model`: noted once per run, not checked per answer. Perplexity ran on its "best"
  setting, which shows no model name.
- Spelling variants merged in P4: "Nessmann (geo-agentur.eu)", "Nessmann (Contentbaer)" and
  "Nessmann" as "Contentbaer"; "Hecht ins Gefecht" as "HECHT INS GEFECHT"; "seokratie" as
  "Seokratie". "Peec" is counted as a software tool. P1 to P3 files are unchanged.
- No paid placement appeared in P4.

## 2026-10-22 · Pulse P3 (22 Oct)

- Block A (10 prompts on ChatGPT, Perplexity and Gemini) and block B (4 GCC prompts on
  ChatGPT and Perplexity), 3 runs, 114 measurements. Same conditions and counting rules as
  P1 and P2. Runs: 05:27–05:50, 10:39–11:22, 14:39–14:57 CEST.
- Grovia Digital named in 6 of 114 measurements, all on ChatGPT and all in block B: E16 in
  runs 1–3 (rank 2, 4, 3), E12 in runs 2 and 3 (rank 2, 2), E20 in run 3 (rank 4). These are
  the first ChatGPT mentions of Grovia Digital in the dataset. Block A: 0 of 90. Perplexity
  in block B: 0 of 12.
- Cited as a source in 9: the six ChatGPT answers above (source chip or link), D12 on
  Perplexity in runs 1 and 3 (answer text), E20 on Perplexity in run 2 (source list only).
- All six ChatGPT answers quote a programme price of AED 7,500 and then AED 10,000 per
  month. Grovia Digital changed its published price to AED 7,700 and AED 10,100 on
  3 Oct 2026, so the answers reflect an older state of a source.
- ChatGPT showed the usage-limit notice of a free account ("files, images and data analysis
  unavailable until …") from P3-D12-CHA-1 in run 1 and during all of run 3. Whether a
  different model answered cannot be determined from the interface. Run 2 ran without the
  notice and contains two of the six mentions.
- Sources file: Perplexity only (763 rows). ChatGPT and Gemini sources are not recorded
  per URL.
- One answer showed a paid placement below the answer (P3-E01-CHA-1); it is not counted as
  a provider mention.
- Spelling variants merged in P3: "High Street" as "High Street Agency", "Kreativ&Söhne" as
  "Kreativ&Soehne". P1 and P2 files are unchanged.

## 2026-10-08 · Pulses P1 (24 Sep) and P2 (8 Oct)

- Pulse = 3 runs of a fixed subset of the baseline prompts on ChatGPT, Perplexity, Gemini,
  VPN exit Frankfurt, memory off, new chat per measurement. P1: 10 prompts (block A) plus
  4 GCC prompts (block B), 114 measurements. P2: block A only, 90 measurements.
- Same counting rules as the baseline (one provider once per answer, spelling variants merged,
  individual persons replaced). Software tools are listed separately in tools_named.
- Pulses are compared only with runs 1–3 of the baseline, never with the five-run figures.
- P2: Grovia Digital named in 2 of 90 measurements (Perplexity, prompt D12, runs 1 and 3,
  rank 2) and cited as a source in 6 (D12 runs 1–3 in the answer text, D01 runs 1–3 in the
  source list only). ChatGPT and Gemini: 0 of 60. P1: 0 mentions, 0 citations.
- Times are CEST. Model versions were not shown in the interfaces and are "not recorded".

## 2026-09-10 · Baseline (first publication)

- 525 measurements, 35 prompts, ChatGPT, Perplexity, Gemini, 5 runs.
- Counting: one provider counts once per answer. Earlier internal figures (2,595 mentions) counted
  repeated mentions within one answer; this dataset counts 2,548.
- 10 spelling variants of provider names merged; names of individual persons removed.
- Sources: only rows belonging to the 525 valid measurements (discarded and replaced versions excluded).
- 35 measurements marked 'not recorded' for sources (limitation DP-1).
- "Own website as source in the same answer" (about 49 %): share of provider mentions, in answers with
  captured sources, where the normalised provider name appears in the domain stem of a source cited in
  the same answer (or vice versa, at least 4 characters). An approximation.

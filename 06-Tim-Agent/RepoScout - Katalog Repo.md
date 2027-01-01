# 🔍 RepoScout — Katalog Repo Berguna

> Hasil riset repo GitHub yang berguna buat proyek Webuild.
> Cara kerja ada di skill `reposcout`. **Update tiap RepoScout jalan.**

---

## 📋 Format

`| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik (agent) | Status |`

---

## 🎮 Proyek 4 — Virtual Office / Visualisasi Agent

| Nama | URL | Fungsi | Stack | Pemilik |
|---|---|---|---|---|
| **pixtuoid** | github.com/IvanWng97/pixtuoid | Terminal pixel-art office buat AI coding agent | Rust | MotionAgent/WebBuilder |
| **agent-office** | github.com/harishkotra/agent-office | Agent AI jalan ke meja, kolaborasi, hire intern | TypeScript | WebBuilder |
| **Claude-Office** | github.com/W17ant/Claude-Office | Pixel-art virtual office, visualisasi agent real-time | TypeScript | WebBuilder |
| **opencode-visualiser** | github.com/psinetron/opencode-visualiser | Log terminal AI → 2D pixel office | HTML | WebBuilder |
| **AgentFleet** | github.com/DBell-workshop/AgentFleet | Pixel-art RPG workspace multi-agent | Python | WebBuilder |
| **agent-monitor** | github.com/ruiqili2/agent-monitor | Dashboard visualisasi + monitoring agent | TypeScript | OpsAgent |
| **claw3d** | github.com/dacoburchenson/claw3d | 3D AI agent office visualization | TypeScript | MotionAgent |

## 📱 SocialAgent — Auto-Posting Sosmed

| Nama | URL | Fungsi | Stack | Pemilik |
|---|---|---|---|---|
| **brightbean-studio** | github.com/brightbeanxyz/brightbean-studio | Platform manajemen sosmed self-hosted | Python | SocialAgent |
| **trypost** | github.com/trypostit/trypost | Sosmed scheduling open-source | PHP | SocialAgent |
| **Free-AI-Social-Media-Scheduler** | github.com/Anil-matcha/Free-AI-Social-Media-Scheduler | Alternatif Postiz self-hosted | JavaScript | SocialAgent |
| **cogsend** | github.com/deepakness/cogsend | Scheduler self-hosted, publish ke banyak platform | TypeScript | SocialAgent |
| **Post4U** | github.com/ShadowSlayer03/Post4U-Schedule-Social-Media-Posts | Auto-jadwal & posting | Python | SocialAgent |

## 🤖 Proyek 2 & 3 — Agentic / Autonomous AI

> Riset 2026-10-08 — **5 repo terbaik: framework/builder agen + memori agen**.
> Prioritas buat kita: yang **menambah kemampuan tim agent Webuild** (memori, orkestrasi, builder), bukan framework yang cuma dipakai nulis agen dari nol.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **mem0** | github.com/mem0ai/mem0 | **Memory layer buat agen** — memori jangka panjang yang persisten (unify memory + RAG), drop-in buat agen & app | Python / API + SDK | Apache-2.0 ✅ | 66.774 | RepoScout + OpsAgent | ✅ REKOMENDASI — paling langsung nambah "ingatan" tim agent |
| **Langflow** | github.com/langflow-ai/langflow | Builder visual agen & workflow AI (drag-drop), deploy jadi API | Python / React Flow | MIT ✅ | 155.569 | OpsAgent + RepoScout | ✅ PAKAI (prototipe cepat alur agen) |
| **Sim** | github.com/simstudioai/sim | Workspace kolaboratif buat build/deploy/monitor agen & workflow (100k+ builder) | TypeScript / Bun / Next.js / Turborepo | Apache-2.0 ✅ | 29.790 | OpsAgent + WebBuilder | ✅ PAKAI — stack sama (Next.js), cocok jadi panel orkestrasi |
| **Ekko Studio** (dulu *Hermes Studio / Hermes Web UI*) | github.com/EKKOLearnAI/ekko-studio | Web console + desktop buat **Hermes Agent** & multi-agent: chat, voice, file, device, workflow visual | TypeScript / Vue3 / npm | ⚠️ **BSL-1.1** | 11.320 | OpsAgent + WebBuilder | ⚠️ PELAJARI — paling nyambung ke Hermes kita, tapi **Business Source License**: cek batasan produksi komersial + Change Date sebelum dipakai |
| **agenticSeek** | github.com/Fosowl/agenticSeek | "Manus AI lokal" — agen otonom yang mikir, browsing, & ngoding tanpa API berbayar | Python | ⚠️ GPL-3.0 | 27.446 | RepoScout | ⚠️ CADANGAN — GPL-3.0 (hati-hati kalau produk kita nyampur kodenya) |

### 🔎 Catatan lisensi (hati-hati)
| Repo | Catatan |
|---|---|
| `license.spdx_id` bisa balikin **`NOASSERTION` / `Other`** walau repo aktif — artinya lisensi campur/kustom. **Wajib baca file LICENSE** (`gh api repos/O/R/contents/LICENSE --jq .content \| base64 -d`). Contoh nyata 2026-10-08: edge-tts ternyata **LGPLv3** (bukan MIT), index-tts pakai **bilibili Model Use License**, ekko-studio pakai **BSL-1.1**. |

## 🧠 RepoScout + OpsAgent — Agent Skills, MCP & Context (infrastruktur tim agent)

> Riset **2026-10-12** — rotasi topik: **agentic AI lanjutan → ekosistem AGENT SKILLS + MCP + kompresi konteks** (katalog sudah punya framework agen & memori, tapi belum punya skill/MCP/context).
> Kenapa penting: cara kerja tim kita = **skill-based** (skill `reposcout`, `newswatch`, dst). Repo skill yang **nyebut Hermes Agent** langsung bisa dipakai — bukan cuma dibaca.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Superpowers** | github.com/obra/superpowers | **Framework metodologi + set skill komposabel** buat coding agent: paksa alur *spec → rencana → subagent-driven TDD → review*, disiplin YAGNI/DRY | Shell / Markdown — plugin buat Claude Code, Codex, Gemini CLI, **Hermes Agent** (ada bagian khusus di README) | MIT ✅ | 297.655 | Orchestrator + semua agent | ✅ **REKOMENDASI** — paling nyambung dgn pola skill kita; pelajari metodologinya buat bikin skill tim sendiri |
| **Headroom** | github.com/headroomlabs-ai/headroom | **Layer kompresi konteks buat agen**: kompres output tool/log/file/RAG **sebelum** masuk LLM (contoh README: 55.957 → 24.340 token, baris penting utuh) — ada PyPI + npm + MCP | Python | Apache-2.0 ✅ | 75.065 | OpsAgent + semua agent | ✅ **PAKAI** — hemat token & hemat RAM VPS (kita ketat memori); cek dulu akurasinya di prompt kita |
| **codebase-memory-mcp** | github.com/DeusData/codebase-memory-mcp | **MCP code intelligence**: index repo (162 bahasa, tree-sitter + Hybrid LSP) → knowledge graph fungsi/kelas/route + 17 tool MCP; klaim **10× lebih hemat token** & 2,1× lebih sedikit tool call vs baca file satu-satu | C (native, **tanpa runtime/API key**) | MIT ✅ | 46.369 | WebBuilder + RepoScout + OpsAgent | ✅ PAKAI — bikin agen "paham" repo klien tanpa baca file satu-satu (ada preprint arXiv:2603.27277) |
| **Graphify** | github.com/Graphify-Labs/graphify | Ubah **codebase + docs + skema SQL + config + PDF** → knowledge graph yang bisa di-query agen | Python | Apache-2.0 ✅ | 125.538 | RepoScout + OpsAgent | ✅ PAKAI — pelengkap codebase-memory-mcp (kita banyak PDF dokumen desa) |
| **FastMCP** | github.com/PrefectHQ/fastmcp | Cara **Pythonic bikin MCP server & client** (standar de-facto) | Python | Apache-2.0 ✅ | 28.043 | OpsAgent | ✅ PAKAI — jalur kita sendiri buat expose layanan Webuild (vault, kanban, desa) sebagai MCP |
| **Figma-Context-MCP** | github.com/GLips/Figma-Context-MCP | MCP server kirim **info layout Figma** ke agent coding (REST API Figma resmi) | TypeScript / MCP | MIT ✅ | 15.970 | DesignerBot | ✅ PAKAI — pasangan/alternatif `figma-mcp-bridge` (yang itu tanpa limit API lewat plugin desktop) |
| **Playwright MCP** | github.com/microsoft/playwright-mcp | MCP server browser Microsoft — buka halaman, ambil struktur, klik | TypeScript / Playwright | Apache-2.0 ✅ | 38.028 | OpsAgent + RepoScout | ✅ PAKAI — alternatif resmi buat `browser_exec` kalau perlu di dalam agen lain |
| **ECC** | github.com/affaan-m/ECC | "Agent harness performance optimization": skills + instincts + memory + security + research | JavaScript (plugin Claude Code + npm `ecc-universal`) | MIT ✅ | 277.165 | OpsAgent + Orchestrator | ⚠️ PELAJARI — banyak ide bagus (instincts/security) tapi ⭐ sangat tinggi, watchers 1.376 → cek dulu isinya sebelum dipasang |
| **Skills (mattpocock)** | github.com/mattpocock/skills | Skill engineering kecil & komposabel ("bukan vibe coding"), update otomatis via `skills.sh` | Shell / Markdown | MIT ✅ | 286.097 | Semua agent | ⚠️ CADANGAN — bahan perbandingan gaya nulis skill |

### 🎨 Skill-pack siap pakai (desain & marketing)

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Hallmark** | github.com/Nutlope/hallmark | **Skill anti-AI-slop** (dibuat Together AI): pilih *macrostructure*, 21 tema, 4 perintah — `build` · `audit` (skor kode existing) · `redesign` · `study` (ekstrak **DNA desain** dari URL/screenshot → `design.md`, menolak pixel-clone) + 57 gate "slop test" | CSS / Markdown (Claude Code, Cursor, Codex) | MIT ✅ | 29.909 | DesignerBot + WebBuilder | ✅ **PELAJARI/ADAPTASI** — persis prinsip **ANTI-TEMPLATE** Webuild; ⚠️ muda (created 2026-04) & push terakhir 2026-08-06 |
| **Marketingskills** | github.com/coreyhaines31/marketingskills | Skill marketing buat agen: CRO, copywriting, SEO, analytics | JavaScript / Markdown | MIT ✅ | 54.194 | ContentWriter + SalesAgent | ✅ PAKAI — bahan jualan & konten desa/UMKM |
| **Archify** | github.com/tt-a1i/archify | Ide/rencana/codebase → **diagram interaktif** (agent skill) | JavaScript | MIT ✅ | 82.028 | ContentWriter + WebBuilder | ✅ PAKAI — bikin diagram penjelasan buat klien (non-teknis) |

### 🔎 Catatan agent-skills / MCP
- **Rasio ⭐ vs watchers wajib dicek di kategori ini.** Skill-pack viral muda bisa ⭐ ratusan ribu dengan watchers kecil: `Graphify` 125.538⭐/397 subs, `Archify` 82.028⭐/227, `Hallmark` 29.909⭐/**61** — bandingkan proyek sehat (`FastMCP` 28.043⭐/124). **Yang watchers-nya belasan** → jangan jadi fondasi, cukup referensi.
- **Hasil `search/repositories` bisa balikin `subscribers_count: null`** walau detail repo punya nilainya → selalu ambil dari endpoint detail `repos/O/R`, jangan dari hasil search.
- **Repo skill untuk agen = kategori tersendiri sekarang.** Query tajam: `agent+skills+in:name,description+NOT+awesome`, `claude+skills`, `+pushed:>2025-06-01`. Nilai tertinggi = yang README-nya **menyebut Hermes Agent** (Superpowers) → nol porting.

## 🌐 WebBuilder — Web Modern / Desa

> Riset 2026-10-07 (task t_05f9b201) — **5 repo terbaik: template/komponen Next.js (landing page modern & UI kit)**.
> Prinsip Webuild = modern & ANTI-TEMPLATE → prioritas: **komponen yang masuk ke repo kita (copy-paste/shadcn registry)**, bukan theme jadi yang kelihatan generik.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **shadcn/ui** | github.com/shadcn-ui/ui | UI kit fondasi — komponen aksesibel, source-nya di-copy ke repo kita (bukan dependency) → gampang dikustom biar nggak template | React 19 / Next.js / Tailwind / Radix & Base UI | MIT ✅ | 125.223 | WebBuilder + DesignerBot | ✅ REKOMENDASI UTAMA (dipakai semua proyek) |
| **Magic UI** | github.com/magicuidesign/magicui | Library komponen **beranimasi** buat landing page (bento grid, marquee, particle, shimmer) — copy-paste via shadcn CLI → landing langsung berasa "mahal" | Next.js / React / Tailwind / Framer Motion | MIT ✅ | 22.484 | WebBuilder + MotionAgent | ✅ PAKAI (bahan hero/animasi landing) |
| **Cult UI** | github.com/nolly-studio/cult-ui | 150+ komponen animasi shadcn registry (dynamic island, shift card, texture) — CLI nyalin source ke project, jadi kode milik kita | Next.js / React 19 / Tailwind / Motion | MIT ✅ | 6.364 | WebBuilder + MotionAgent | ✅ PAKAI (varian desain anti-monoton) — ⚠️ repo ±222 MB (monorepo), jangan full clone |
| **Launch UI** | github.com/launch-ui/launch-ui | Landing page kit copy-paste (section hero/fitur/harga/FAQ) — **stack paling fresh** dari semua kandidat | Next.js 16 / React 19 / Tailwind 4 / TypeScript | MIT ✅ | 862 | WebBuilder | ✅ PAKAI (paling up-to-date, `isTemplate=true`) |
| **Next.js Landing Page Starter (ixartz)** | github.com/ixartz/Next-JS-Landing-Page-Starter-Template | Starter landing page lengkap: dark mode, ganti warna/tema, SEO, i18n — tinggal ganti konten | Next.js 14 / React 18 / Tailwind 3.4 / TS 5 | MIT ✅ | 2.140 | WebBuilder | ⚠️ CADANGAN — stack agak ketinggalan (Tailwind 3, Next 14), update terakhir 2026-01 |

### 🔎 Cadangan & yang perlu hati-hati

| Repo | ⭐ | Catatan |
|---|---|---|
| github.com/cruip/open-react-template | 4.707 | Kualitas bagus, tapi **lisensi GPL-3.0 + dilarang redistribusi/resell template** → boleh dipakai buat klien, jangan dijual ulang sebagai template. Banyak dipakai orang = kelihatan template. |
| github.com/cruip/tailwind-landing-page-template | 4.510 | Sama seperti di atas (GPL-3.0, no redistribusi). |
| github.com/vercel/next-forge | 7.670 | Template Turborepo production-grade (Clerk, Stripe, PostHog) — MIT, `isTemplate=true`. Lebih ke fondasi SaaS, bukan landing page. |
| github.com/imskyleen/animate-ui | 4.756 | Komponen animasi bagus, tapi lisensi **"MIT + Commons Clause License Condition"** (bukan MIT murni) → boleh dipakai di situs klien berbayar, **dilarang menjual/meredistribusi komponennya**. Detail = **jebakan lisensi ke-32** di seksi *🧩 Blok Marketing & Editor Visual* (31 Okt). |
| github.com/nobruf/shadcn-landing-page | 1.290 | MIT, template landing shadcn+Tailwind — **stale** (push terakhir 2025-01). |

**Kesimpulan buat Webuilder:** pakai **shadcn/ui sebagai fondasi**, tambah **Magic UI + Cult UI + Launch UI** sebagai sumber komponen/section animasi → hasilnya modern dan tidak kelihatan "theme beli". Hindari menyerahkan template cruip apa adanya (lisensi + terlalu umum).

## 🎨 DesignerBot / WebBuilder — Design & UI/UX (desain, token, Figma)

> Riset **2026-10-10** — rotasi topik: **design/UI-UX** (belum ada di katalog).
> Prinsip Webuild = **ANTI-TEMPLATE** → yang paling berharga di sini: alat yang **membaca design system situs referensi → jadi token milik kita sendiri** (bukan nyalin template jadi).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **design-extract** (`designlang`) | github.com/Manavarya09/design-extract | Headless browser baca design system situs LIVE lewat DOM → 17+ file: **DTCG tokens, Tailwind config, shadcn theme, Figma variables, motion tokens**, prompt-pack siap-tempel (v0/Lovable/Cursor) + grade/report card, drift-check | Node / JS (`npx designlang <url>`) | MIT ✅ | 4.194 | DesignerBot + WebBuilder | ✅ REKOMENDASI — senjata anti-template: "rasa" desain referensi → token resmi kita |
| **Dembrandt** | github.com/dembrandt/dembrandt | URL → **W3C design tokens (DTCG)** satu perintah: warna, tipografi, spacing, border, shadow, motion, komponen + `--shadcn`, `--dtcg`, `--wcag`, `--design-md` (buat agen); bisa **dienforce di CI** | TypeScript / Node 18+ / Playwright | MIT ✅ | 3.620 | DesignerBot | ✅ PAKAI — token paling rapi + guard CI |
| **Design DNA** | github.com/zanwei/design-dna | **Agent skill**: ekstrak & terapkan identitas visual jadi JSON "Design DNA" 3 dimensi (tokens · gaya kualitatif · efek Canvas/WebGL/3D) dari screenshot/URL → generate UI | Agent skill (`npx skills add`) | MIT ✅ | 1.923 | DesignerBot + RepoScout | ✅ PAKAI — formatnya skill agen, gampang diadaptasi ke pola skill Hermes |
| **Designer Skills Pack** | github.com/Owl-Listener/designer-skills | 273 skill + 76 command / 33 plugin: riset desain, design system, UX strategy, UI, interaksi, prototyping, critique + koleksi khusus **"AI product design"** (UX buat agen) | Markdown (Claude Code / Gemini CLI plugin) | MIT ✅ | 2.865 | DesignerBot | ✅ PELAJARI/ADAPTASI — bahan kurikulum desain buat tim |
| **UX/UI Agent Skills (XIAS)** | github.com/plugin87/ux-ui-agent-skills | Kit "senior design architect": DTCG tokens, **138 design system**, 52 gate objektif, WCAG 2.2 AA→AAA, 16 adapter framework | Markdown + HTML statis | MIT ✅ | 1.560 | DesignerBot + WebBuilder | ✅ PAKAI — rujukan gate kualitas & aksesibilitas |
| **Figma MCP Bridge** | github.com/gethopp/figma-mcp-bridge | Plugin Figma + **MCP server** → streaming data dokumen Figma ke agen **tanpa kena limit API Figma** (free cuma 6 request/BULAN) | TypeScript / MCP / `npx` | MIT ✅ (file `LICENSE.md`) | 725 | DesignerBot + OpsAgent | ✅ PAKAI — jembatan Figma→agent; butuh **Figma desktop app** (user Windows ✅) |

|| **tweakcn** | github.com/jnsahaj/tweakcn | Editor tema shadcn/ui **visual tanpa koding**: Tailwind 4 + CSS vars, preset, copy-paste theme code | Next.js / TS / Tailwind 4 | Apache-2.0 ✅ (`LICENSE`) | 10.569 (subs 16) | DesignerBot | ⚠️ **BEKU — jadikan referensi/alat sekali-pakai**: 0 commit/60d (commit terakhir 3 Sep 2026, tanpa rilis), push_at menipu (Sep 2026), 1 kontributor dominan (648/709). Situs tweakcn.com masih hidup |
|| **tablecn** | github.com/sadmann7/tablecn *(paket komponennya = `sadmann7/diceui` — Dice UI)* | Komponen **data-table/grid** siap-tempel shadcn: sorting, filter "Notion/Airtable-like", pagination server-side, virtual scroll | React / TS / TanStack Table / shadcn | MIT ✅ (`LICENSE.md`) | 6.391 (repo) · diceui 2.122⭐ (subs 6 → uji dulu) | WebBuilder | ✅ PAKAI — **100 commit/60d, push 24 Nov 2026**, satu-satunya di kelas ini yang hidup; komponen di-copy ke project, tapi diceui repo 75 MB → jangan full clone |
### 🔎 Cadangan & referensi desain

| Repo | ⭐ | Catatan |
|---|---|---|
| github.com/**cosscom/ui** *(dulu `cosscom/coss`)* | 10.720 | Design system resmi **Cal.com** (dulu Origin UI) — kualitas tinggi & sangat aktif, **tapi AGPL-3.0** → hati-hati kalau masuk produk tertutup. ⚠️ **URL diperbarui 2026-10-19:** repo `cosscom/coss` sekarang ⭐3 (kosong/dipakai ulang) — jangan pakai URL lama |
| github.com/radix-ui/primitives · mui/base-ui · chakra-ui/ark · unovue/reka-ui | 19.375 · 11.107 · 5.409 · 6.859 | Semua **MIT** — komponen "unstyled" (fondasi shadcn/ui). **reka-ui = versi Vue**, ark = React/Vue/Solid. Pakai kalau mau primitif sendiri |
| github.com/tsparticles/tsparticles | 8.991 | MIT — partikel/confetti/efek background buat landing (MotionAgent) |

## 🚀 WebBuilder — Astro (stack utama kita)

> Riset **2026-10-10** — stack Webuild = **Next.js/Astro + Tailwind**, tapi katalog baru isi Next.js. Demo "Desa Pamekaran" kita pakai **Astro 5** → Astro dapat bagiannya.
> Catatan: semua kandidat di bawah sudah **Astro 7 + Tailwind 4** (2016-10 = versi terkini), jadi demo kita perlu rencana upgrade.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **AstroWind** | github.com/arthelokyo/astrowind *(dulu `onwidget/astrowind` — cuma rename org, repo sama)* | Theme Astro **paling banyak ⭐ & fork 2022–2025**: landing + blog, skor **Lighthouse 100 semua**, ada Docker + nginx + `AGENTS.md`/`CLAUDE.md` (siap-dipakai agen) | Astro 7 / Tailwind 4 / TS 5.9 | MIT ✅ (`LICENSE.md`) | 6.027 | WebBuilder | ✅ REKOMENDASI — basis landing desa/UMKM, sekelas stack kita |
| **ScrewFast** | github.com/mearashadowfax/ScrewFast | Template bisnis lengkap dalam 1 repo: landing + blog + halaman produk + **docs site** (Starlight) + view-transition | Astro 7 / Tailwind 4 / Preline UI | MIT ✅ | 1.420 | WebBuilder + ContentWriter | ✅ PAKAI — kalau klien butuh sekaligus website + dokumentasi |
| **Accessible Astro Starter** | github.com/incluud/accessible-astro-starter | Starter fokus **SEO + aksesibilitas WCAG 2.2 AA** (ada juga package komponen aksesibel terpisah) | Astro 7 / Tailwind 4 | MIT ✅ | 1.187 | WebBuilder + DesignerBot | ✅ PAKAI — situs desa/pemerintah wajib aksesibel → ini rujukannya |
| **Starwind UI** | github.com/starwind-ui/starwind-ui | Komponen UI shadcn-style **portabel**: satu set jalan di **Astro, React, Vue, Svelte** (mono-repo: `packages/astro|react|vue|svelte|cli|runtime`) — di-copy ke repo kita | Astro / TS / Tailwind | MIT ✅ | 744 | WebBuilder | ✅ PAKAI — 1 set komponen buat **dua stack** kita (Astro + Next) |
| **Fulldev UI** | github.com/fulldotdev/ui | Komponen + **block shadcn-compatible khusus Astro**, vanilla Astro (tanpa framework JS), content-first (section, tiles) | Astro 7 / Tailwind 4 / TS 6 | MIT ✅ (file `LICENCE`) | 610 | WebBuilder | ✅ PAKAI — push 2026-10-09 (paling fresh dari semua kandidat) |
| **Bearnie** | github.com/michael-andreuzza/bearnie | Komponen aksesibel Astro + Tailwind, source **di-copy ke project** biar jadi milik kita (docs: bearnie.dev) | Astro 7 / Tailwind 4 / MDX | MIT ✅ | 354 | WebBuilder + DesignerBot | ✅ PAKAI — bahan varian desain non-monoton |

### 🔎 Cadangan (web/Astro)

| Repo | ⭐ | Catatan |
|---|---|---|
| github.com/surjithctly/astroship | 1.982 | Populer & aktif (push 2026-10-05) **tapi GPL-3.0** + disponsori Web3Templates → hindari buat produk yang dijual |
| github.com/CuteLeaf/Firefly | 2.566 | **MIT** (file `LICENSE` dibaca) · **27 commit/60d, push 2026-12-11** — tema blog Astro paling aktif di kelasnya. ⚠️ repo 132 MB (banyak aset demo) → clone selektif. Referensi desain, bukan fondasi |
| github.com/saicaca/fuwari | 5.220 | **MIT** tapi **0 commit/60d** (push terakhir Mar 2026) — REVISI dari catatan lama "aktif"; beku |
| github.com/RyanFitzgerald/devportfolio | 5.007 | MIT · 0 commit/60d — beku |
| github.com/jktrn/astro-erudite | 888 | **MIT** (file `LICENSE` dibaca) · v2.0.1 (Jun 2026) · **UNSTYLED: no UI framework, no CSS framework, minimal deps** — paling cocok prinsip anti-template kita; tinggal buang semua gaya bawaan & pasang token sendiri. ⚠️ 1 commit/60d → status "uji dulu", bukan fondasi |

**Kesimpulan buat Webuilder:** (1) kumpulkan *token* dari situs referensi pakai **designlang/Dembrandt** (bukan jiplak template) → jaga prinsip anti-template; (2) fondasi Astro pakai **AstroWind**, komponen dari **Starwind UI + Fulldev UI + Bearnie**, jamin aksesibilitas pakai **Accessible Astro Starter**.

## 🎙️ VoiceAgent — TTS / Voice / Audio

> Riset 2026-10-08 — **6 repo terbaik: TTS, voice cloning & voice studio self-hosted**.
> Konteks VPS kita: **tanpa GPU** → utamakan yang ringan/CPU atau yang bisa dicolok sebagai API gratis.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Voicebox** | github.com/jamiepine/voicebox | **Voice studio AI open-source**: clone suara, generate speech, dikte ke app apa pun — full voice I/O lokal | Python / Qwen3-TTS / Whisper / CUDA+MLX / Docker + MCP server | MIT ✅ | 56.590 | VoiceAgent | ✅ REKOMENDASI UTAMA (ada `docker-compose.yml` + MCP → gampang dihubungkan ke agent) |
| **GPT-SoVITS** | github.com/RVC-Boss/GPT-SoVITS | Voice cloning few-shot — 1 menit data suara cukup buat bikin TTS baru | Python | MIT ✅ | 62.476 | VoiceAgent | ✅ PAKAI (kalau butuh suara kustom klien/desa) — butuh GPU biar nyaman |
| **RealtimeTTS** | github.com/KoljaB/RealtimeTTS | TTS **streaming realtime** (teks→suara kayak lagi ngomong) — buat balasan suara live | Python | MIT ✅ | 4.038 | VoiceAgent | ✅ PAKAI (basis voice assistant realtime) |
| **openai-edge-tts** | github.com/travisvn/openai-edge-tts | Endpoint **`/v1/audio/speech` kompatibel OpenAI** pakai edge-tts (GRATIS) — bisa dicolok jadi provider TTS custom Hermes | Python / FastAPI / Docker | ⚠️ GPL-3.0 | 2.120 | VoiceAgent + OpsAgent | ✅ PAKAI SELF-HOST (gratis, tanpa API key) — GPL aman buat internal, hati-hati kalau distribusi ulang |
| **edge-tts** | github.com/rany2/edge-tts | Pakai layanan TTS Microsoft Edge dari Python — tanpa Edge/Windows/API key | Python (CLI + lib) | ⚠️ **LGPLv3** (+MIT 1 file) | 12.186 | VoiceAgent | ✅ referensi/backup — **catatan: Hermes sudah punya provider TTS `edge` bawaan**, jadi ini buat keperluan luar Hermes |
| **IndexTTS** | github.com/index-tts/index-tts | Zero-shot TTS industrial-grade, controllable (emosi/durasi), cross-lingual | Python / PyTorch | ⚠️ **bilibili Model Use License** | 24.345 | VoiceAgent | ⚠️ PELAJARI lisensinya dulu (kustom, belum tentu bebas komersial) sebelum dipakai |

### 🎤 Tambahan **2026-10-12** — STT & Voice Agent realtime (sisi "mendengar", belum ada di katalog)

> Rotasi topik TTS/voice, tapi **sudut baru**: katalog 2026-10-08 cuma isi *pembuat* suara (TTS/clone). Yang belum ada: **pengenal suara (STT)** & **rangkaian percakapan realtime** (voice agent).
> Konteks VPS: **tanpa GPU** → menang yang jalan di CPU/offline.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **sherpa-onnx** | github.com/k2-fsa/sherpa-onnx | Toolkit **offline/on-device**: STT, TTS, speaker diarization, VAD, language ID, speech enhancement — **tanpa internet & tanpa GPU**, binding Python/JS/Android/iOS/Windows/Linux, jalan di web (WASM) | C++ / ONNX Runtime | Apache-2.0 ✅ | 15.224 | VoiceAgent + OpsAgent | ✅ **REKOMENDASI** — paling cocok VPS kita (CPU, offline, gratis); sekaligus **pengganti piper** (runtime piper ada di dalamnya) |
| **Pipecat** | github.com/pipecat-ai/pipecat | Framework Python buat **voice & multimodal agent realtime**: rangkai STT + LLM + TTS, transport audio/video, multi-agent handoff | Python | BSD-2-Clause ✅ | 16.365 | VoiceAgent + OpsAgent | ✅ PAKAI — basis "agen suara" layanan desa/UMKM (aktif: push 2026-10-11) |
| **LiveKit Agents** | github.com/livekit/agents | Framework realtime voice AI agent di atas **WebRTC** (ada versi JS: `agents-js`) | Python / TypeScript | Apache-2.0 ✅ | 14.697 | VoiceAgent | ✅ PAKAI — kalau butuh jalur telepon/WebRTC, bukan cuma file audio |
| **Moonshine** | github.com/moonshine-ai/moonshine | STT **latensi sangat rendah** + intent recognition + TTS, dirancang buat voice agent | C++ / Python | ⚠️ **MIT + pengecualian per-model** | 11.212 | VoiceAgent | ⚠️ BACA LISENSI DULU — **model legacy non-streaming non-Inggris** (Arab, Jepang, Korea, Mandarin, Spanyol, Ukraina, Vietnam) = **Moonshine Community License (NON-KOMERSIAL)**; model TTS/G2P ikut lisensi pihak ketiga |
| **Handy** | github.com/cjpais/Handy | Aplikasi desktop **STT offline** (dikte ke app apa pun), bisa diperluas | Rust | MIT ✅ | 33.537 | VoiceAgent (buat user) | ⚠️ CADANGAN — butuh desktop/GUI (PC user Windows ✅), bukan service di VPS |

### 🔎 Cadangan & catatan voice/STT
| Repo | ⭐ | Catatan |
|---|---|---|
| github.com/rhasspy/piper | 11.297 | TTS lokal cepat — **ARCHIVED** (push terakhir 2025-08-26) → **jangan dipakai**; ambil runtime piper dari **sherpa-onnx** |
| github.com/coqui-ai/TTS | 46.107 | **MPL-2.0**, tapi melambat (push terakhir 2024-08) → legacy |
| github.com/PaddlePaddle/PaddleSpeech | 12.695 | **Apache-2.0**, ASR + TTS + streaming (push 2026-08) — toolkit besar, berat buat VPS kita |
| github.com/streamcoreai/streamcore-server | 234 | Server voice agent realtime (Go, WebRTC/WHIP, barge-in) — kecil & belum teruji, cuma referensi |

🚨 **KABAR BURUK 2026-11-04 — `edge-tts` MATI di VPS ini.** Diuji ulang hari ini: **7.2.7** dan **7.3.1** → `edge-tts --list-voices` masih mengeluarkan **2 suara `id-ID`**, tapi **sintesis gagal** (`403 WSServerHandshakeError` di 7.2.7, `NoAudioReceived` di 7.3.1, berkas **0 byte**). Jadi "daftar suara tampil" **BUKAN bukti TTS hidup** — tes harus **menghasilkan berkas > 0 byte** lalu diputar. Sementara: pakai **Kokoro-FastAPI / sherpa-onnx** (offline, CPU) buat voice-over; `openai-edge-tts` ikut terdampak karena bergantung layanan yang sama.

**Kesimpulan buat VoiceAgent:** (1) **bikin suara** → GPT-SoVITS / Voicebox (riset 10-08); (2) **dengar suara** → **sherpa-onnx** (offline, CPU, gratis) atau **Moonshine** (latensi rendah, cek lisensi); (3) **rangka jadi percakapan** → **Pipecat** / **LiveKit Agents**. Jalur WhatsApp-desa: pesan suara masuk → STT sherpa-onnx → agen → TTS → balas via WAHA.

---

## ✍️ ContentWriter / SocialAgent — Content Creation (konten & video AI)

> Riset **2026-10-09** — rotasi topik: **content creation** (belum ada di katalog).
> Konteks VPS **tanpa GPU** + tim butuh bikin konten promosi (video pendek, caption, copy) buat Webuild & klien desa/UMKM.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Open-Generative-AI** | github.com/Anil-matcha/Open-Generative-AI | Studio AI image+video "open-source", 600+ model (14 studio), tanpa filter | JS / Next.js | MIT ✅ | 29.887 | SocialAgent + MotionAgent | ⚠️ PELAJARI — kodenya MIT, **tapi model-nya lewat API MuAPI berbayar** (bukan lokal); value tergantung langganan |
| **short-video-factory** | github.com/YILS-LIN/short-video-factory | Desktop app: prompt + storyboard → video pendek marketing **otomatis** (AI copy + TTS + auto-edit + subtitle + batch) | TypeScript / Electron | ⚠️ AGPL-3.0 | 5.566 | SocialAgent + ContentWriter | ✅ PAKAI INTERNAL — pas buat bulk konten UMKM; hati-hati AGPL kalau distribusi |
| **VANTA** | github.com/itsjwill/vanta | **AI video engine berbasis Remotion (React/TS)**: voice cloning (GPT-SoVITS), avatar talking-head, caption animasi (WhisperX), T2V, music gen, 100+ transisi GPU | TypeScript / React / Remotion | MIT ✅ | 134 | MotionAgent + VoiceAgent | ✅ PAKAI — render programatik, **stack kita (React/TS)**; bintang kecil tapi integrasi terdokumentasi |
| **OpenChatCut** | github.com/0xsline/OpenChatCut | Video editor AI conversational, local-first, multi-track timeline | TypeScript | ⚠️ AGPL-3.0 | 2.201 | MotionAgent | ⚠️ PANTAU — repo baru (created 2026-07) |
| **ai-video-editor** | github.com/MartinDelophy/ai-video-editor | Editor video local-first; **manusia & AI agent edit timeline yang sama** | JavaScript | MIT ✅ | 905 | MotionAgent | ⚠️ PANTAU — konsep pas buat agent, repo masih muda |
| **CartCut** | github.com/cartesiancs/cartcut | Video editor desktop fokus **motion effects**, animasi, sound mixing, ekstensi library | TypeScript | MIT ✅ | 797 | MotionAgent | ⚠️ PANTAU |

### 🔎 Catatan (content)
- **Hati-hati "open-source" palsu:** repo bisa berlisensi MIT tapi fungsinya **front-end ke API berbayar** (contoh: Open-Generative-AI → **MuAPI**, white-label $49/mo). Baca README, cari kata *"powered by / API key / subscription"*.
- **Waspada star-farm:** topik niche (AI video editor) banyak repo **created 2026 dengan bintang tinggi mendadak** & nama mirip-mirip (cartcut, OpenChatCut, WeftCut) → cek `created_at` + rasio fork/⭐ + commit asli sebelum dipakai.

## ⚙️ OpsAgent — Automation / No-Code

> Riset **2026-10-09** — rotasi topik: **automation / no-code**.
> Kegunaan: otomatisasi kerja tim (posting, sync, backup) + builder buat klien. **Perhatian lisensi** — banyak "open-source" di sini sebenarnya *fair-code*.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **n8n** | github.com/n8n-io/n8n | Platform automation workflow visual + AI native (400+ integrasi) — standar de-facto | TypeScript / Node | ⚠️ **Sustainable Use License** (fair-code) + EE Enterprise | 206.729 | OpsAgent | ⚠️ PAKAI INTERNAL — **BUKAN open source OSI**: dilarang jual ulang/host jadi layanan; file `.ee.` butuh lisensi Enterprise |
| **Activepieces** | github.com/activepieces/activepieces | Alternatif Zapier open-source (TypeScript), self-host, AI-first | TypeScript | ✅ **MIT** (base) + dir `ee/` | 24.956 | OpsAgent | ✅ REKOMENDASI — inti MIT, paling aman buat dipakai/dijual; fitur EE terpisah |
| **Kestra** | github.com/kestra-io/kestra | Orchestrator workflow event-driven (YAML deklaratif), skala besar | Java / YAML | ✅ **Apache-2.0** | 29.427 | OpsAgent | ✅ PAKAI — lisensi paling bersih, cocok orkestrasi jadwal/backup |
| **ToolJet** | github.com/ToolJet/ToolJet | No-code/low-code builder internal tool & dashboard (drag-drop, konek DB/API) | JavaScript / React | ⚠️ AGPL-3.0 | 41.051 | OpsAgent + WebBuilder | ⚠️ PELAJARI — bagus buat panel internal klien, tapi AGPL |
| **Windmill** | github.com/windmill-labs/windmill | Developer platform: script → workflow → UI otomatis (Rust, cepat) | Rust / TypeScript | ⚠️ mix **AGPL-3.0 + Apache-2.0** + EE | 18.140 | OpsAgent | ⚠️ PELAJARI lisensi per-file sebelum dipakai |
| **ByteChef** | github.com/bytechefhq/bytechef | Automation + AI agent self-host, bisa di-embed ke SaaS | Java | ✅ **Apache-2.0** (base) + dir `ee/` | 1.016 | OpsAgent | ✅ CADANGAN — Apache-2.0, alternatif n8n yang boleh dijual |

### 🔎 Catatan lisensi automation (PENTING)
- Banyak platform "open source" automation sebenarnya **fair-code / Sustainable Use License** (n8n, LiveContext) → boleh self-host & modifikasi, **tapi dilarang menjual ulang sebagai layanan / hapus branding**.
- Pola umum: **inti berlisensi bebas (MIT/Apache) + folder Enterprise (`ee/`, `.ee.`) proprietary** → cek folder `ee` dulu. Contoh: Activepieces (MIT+ee), ByteChef (Apache+ee), Windmill (AGPL/Apache+ee).

---

## 🗂️ WebBuilder / ContentWriter — CMS buat Klien (editor konten desa & UMKM)

> Riset **2026-10-11** — rotasi topik: **CMS / editor konten** (belum ada di katalog).
> **Kebutuhan nyata:** demo "Desa Pamekaran" itu **Astro statis** → staf desa (non-teknis) tidak bisa nulis berita/pengumuman sendiri. Ini gap paling menghambat kalau mau dijual sebagai produk.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Sveltia CMS** | github.com/sveltia/sveltia-cms | Git-based headless CMS — **penerus resmi Netlify/Decap CMS**: editor konten modern, i18n, jalan sebagai SPA dari CDN (**tanpa backend/server**), kompatibel Astro/Hugo/Eleventy | JavaScript / Svelte / GitHub API | MIT ✅ (file `LICENSE.txt`) | 2.938 | WebBuilder + ContentWriter | ✅ **REKOMENDASI UTAMA** — (1) konten tetap di repo (aman + gratis), (2) **punya Agent Skill resmi + `llms.txt`** → agen kita bisa ngedit konten langsung, (3) sudah dipakai instansi pemerintah AS (argumen jual ke desa/pemda) |
| **Pages CMS** | github.com/hunvreus/pagescms | CMS open-source **buat repo GitHub**: connect repo → editor konten/media commit langsung; tersedia versi **HOSTED gratis** di app.pagescms.org | TypeScript / Next.js / GitHub App | MIT ✅ | 4.078 | WebBuilder + ContentWriter | ✅ **PAKAI** — paling sedikit ribet (staf desa tak perlu install apa pun); ⚠️ ritme rilis santai (commit terakhir 2026-06-08) |
| **EmDash** | github.com/emdash-cms/emdash | CMS full-stack TypeScript **berbasis Astro** — ambil ide WordPress (admin UX, ekosistem plugin) tapi plugin diisolasi di **Cloudflare Worker sandbox**; jalan di Cloudflare (D1+R2+Workers) atau Node+SQLite. Ada template Blog/Marketing/Portfolio | TypeScript / Astro / Workers | MIT ✅ (© **Cloudflare Inc.**) | 13.555 | WebBuilder | ✅ **PELAJARI** — paling \"satu atap\" & stack kita (Astro); ⚠️ repo **muda** (created 2026-04) + 350 open issues → API masih bergerak cepat, jangan jadikan fondasi produksi dulu |
| **TinaCMS** | github.com/tinacms/tinacms | CMS **visual** (edit langsung di halaman, real-time) buat Markdown/MDX — klien \"ngedit sambil lihat hasilnya\" | TypeScript / React | Apache-2.0 ✅ | 13.825 | WebBuilder + ContentWriter | ✅ PAKAI — opsi kalau klien rewel soal \"harus lihat tampilan saat ngedit\" |
| **StudioCMS** | github.com/withstudiocms/studiocms | CMS headless **native Astro** (model SSR) — bukan output statis | TypeScript / Astro | MIT ✅ | 840 | WebBuilder | ⚠️ CADANGAN — mono-repo besar (±800 MB) & tim kecil; cocok kalau butuh CMS dinamis penuh |
| **Decap CMS** | github.com/decaporg/decap-cms | CMS Git-based kanonik (dulu Netlify CMS) buat static site generator | JavaScript / React | MIT ✅ | 19.424 | WebBuilder | ⚠️ CADANGAN — paling banyak dipakai, tapi ritme melambat (commit 2026-09-22, 609 open issues) → **pakai Sveltia sebagai versi modernnya** |
| **Payload** | github.com/payloadcms/payload | CMS/backend full-stack Next.js (admin + REST/GraphQL + auth + upload) — kalau situs butuh database & role | TypeScript / Next.js | MIT ✅ (file `LICENSE.md`) | 45.176 | WebBuilder | ✅ PAKAI (kalau klien butuh lebih dari blog) — lebih berat dari kebutuhan desa biasa |

### 🔎 Cadangan & catatan CMS
| Repo | ⭐ | Catatan |
|---|---|---|
| github.com/strapi/strapi | 73.291 | **MIT Expat untuk Community Edition**, folder `ee/` = Enterprise (lisensi terpisah). Berat (butuh server + DB) → *overkill* buat situs desa statis. |
| github.com/danielcgilibert/blog-template (\"Openblog\") | 1.018 | Template blog Astro bagus **tapi GPL-3.0** → hati-hati kalau dipakai produk tertutup. |
| github.com/StaticJsCMS/static-cms | 589 | MIT **tapi ARCHIVED** (`archived=true`, push terakhir 2024-09) → **jangan dipakai** (pernah jadi penerus Decap, kini ditinggalkan; pendahulu Sveltia). |
| github.com/sitepins/sitepins · pageel/pageel-cms | 185 · 61 | Git-based CMS & CMS native Astro, proyek kecil/belum teruji → cuma referensi. |

**Kesimpulan buat Webuilder:** pakai **Sveltia CMS** (konten di Git, tanpa server) sebagai standar semua situs desa/UMKM — atau **Pages CMS hosted** kalau klien mau nol-setup. Simpan **EmDash** sebagai kandidat "desa digital generasi 2" (Astro + admin + database) begitu stabil.

## 💬 SocialAgent / OpsAgent / SalesAgent — WhatsApp & Messaging

> Riset **2026-10-11** — rotasi topik: **WhatsApp / messaging** (belum ada di katalog; katalog baru isi auto-posting sosmed).
> **Alasan strategis:** di desa & UMKM, **WhatsApp = kanal nomor satu** (pengumuman, layanan, order, keluhan). Website desa tanpa jalur WA = belum selesai.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **WAHA** | github.com/devlikeapro/waha | **WhatsApp HTTP API (REST)** siap pakai — Docker 1 perintah, ada dashboard + Swagger, multi-engine (WEBJS/NOWEB) | TypeScript / Docker | Apache-2.0 ✅ (inti) | 7.576 | OpsAgent | ✅ **REKOMENDASI** — cara tercepat nyalain WA jadi API; ⚠️ fitur lanjut (multi-sesi dsb) ada di image **WAHA Plus BERBAYAR** → cek dulu sebelum janji fitur |
| **Baileys** | github.com/WhiskeySockets/Baileys | Library **inti** WhatsApp Web (socket multi-device) buat bikin bot/API sendiri | TypeScript / JavaScript | MIT ✅ | 11.297 | OpsAgent + SocialAgent | ✅ PAKAI (fondasi; dipakai WAHA/Evolution di bawah) — ⚠️ cara tak resmi → pakai **nomor khusus**, jangan nomor klien, hindari spam |
| **Chatwoot** | github.com/chatwoot/chatwoot | **Meja layanan omni-channel** (live chat web, email, WA, IG) — alternatif Intercom, self-host | Ruby on Rails / Next.js | ✅ MIT (inti) + dir `enterprise/` lisensi terpisah | 37.688 | **SalesAgent** + SocialAgent | ✅ PAKAI — \"helpdesk desa/UMKM\": semua kanal masuk 1 inbox, ada agen/assignee |
| **Evolution API** | github.com/evolution-foundation/evolution-api | WhatsApp integration API open-source (paling populer buat bot & CRM di ID/BR) | TypeScript | ⚠️ **Apache-2.0 + SYARAT TAMBAHAN** | 9.820 | OpsAgent | ⚠️ PELAJARI — bukan Apache murni: (a) **dilarang hapus logo/copyright** di frontend, (b) **WAJIB tampilkan notifikasi** "memakai Evolution API" kalau dipakai di sistem lain (termasuk closed-source) |
| **DeskcommCRM** | github.com/melgarafael/DeskcommCRM | CRM + agen AI self-hosted, WA via WAHA, multi-tenant, RAG, MCP | TypeScript / Next.js / Supabase | MIT ✅ | 4.522 | SalesAgent | ⚠️ PANTAU — repo muda (created 2026-04) & **watchers cuma 23** vs 4.522⭐; rilis mingguan + 100+ kontributor (kelihatan asli) tapi jangan jadi fondasi dulu |

### 🔎 Catatan WhatsApp (PENTING)
- **Jangan pakai bot grup hasil fork-forkan.** Query `whatsapp bot` didominasi repo \"**X-MD**\" (`mruniquehacker/Knightbot-MD` 8.126⭐, `MalvinTechInfo/MALVIN-XD`, `mrfrankofcc/SUBZERO-MD`, `lyfe00011/levanter`/`whatsapp-bot`, `Ainz-devs/OVL-MD-V2`) — bot grup fitur ribuan, kualitas/asal tak jelas, dan sering minta user \"pairing nomor\" sendiri (risiko nomor diblokir). **Cari library/API-nya** (`baileys`/`waha`/`evolution`), bukan bot jadi.
- **Lisensi \"standar + syarat tambahan\" bisa lolos dari `spdx_id`.** Evolution API terbaca `NOASSERTION`, dan file LICENSE-nya memang **Apache-2.0 dengan 2 syarat tambahan** (notifikasi + larangan hapus logo) → baca **15 baris pertama** file LICENSE, bukan cuma baris pertama. Untuk produk yang mau dijual, wajib patuhi syarat itu.
- **Semua jalur WA tak resmi (Baileys/WAHA/Evolution) berbagi risiko sama:** nomor bisa diblokir Meta. Aturan internal: **nomor khusus**, volume wajar, tak ada spam/blast massal; untuk kebutuhan resmi/volume besar → **WhatsApp Cloud API resmi**.
- **Sambungan ke tim:** WAHA/Evolution → OpsAgent (infra + webhook) · Chatwoot/Deskcomm → SalesAgent (prospek & layanan) · pesan otomatis/pengumuman → SocialAgent. Otomatisasi lanjut bisa lewat **Activepieces (MIT)** / **n8n (internal saja)** dari [[06-Tim-Agent/RepoScout - Katalog Repo]] bagian OpsAgent.

---

## 🛠️ OpsAgent / Orchestrator — Observability, Eval & Keamanan Agen

> Riset **2026-10-13** — rotasi topik: **agentic AI, sudut baru: memantau & mengamankan agen** (katalog sudah punya framework/builder/memori/skill/MCP, tapi belum ada cara lihat *jejak, biaya, dan kesalahan* tiap run agen kita, apalagi mengaudit skill pihak ketiga).
> Kenapa penting sekarang: tim kita jalan dari cron per profil + gateway + fallback provider — kalau ada run gagal/diam-diam boros, **tidak ada yang kelihatan**.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **AI-Infra-Guard (A.I.G)** | github.com/Tencent/AI-Infra-Guard | Platform **AI red teaming** (Tencent Zhuque Lab): **`skill-scan`** audit keamanan skill agen (taksonomi T01–T09, verdict `malicious`/`suspicious`/`normal`, output SARIF), **`mcp-scan`**, `agent-scan`, pustaka **2000+ CVE** komponen AI (LangFlow, n8n, vLLM, MLflow…), jailbreak eval (Many-Shot/PAIR/GOAT) | Python (`pip install aig-skill-scan`) | Apache-2.0 ✅ | 6.836 | OpsAgent + RepoScout | ✅ **REKOMENDASI** — wajib dipakai tiap mau pasang **skill-pack pihak ketiga** (selama ini kita ambil skill dari repo viral tanpa audit) |
| **Plano** | github.com/katanemo/plano | **Proxy/data-plane AI-native** (dibangun di atas Envoy oleh kontributor intinya): routing orkestrasi multi-agen, **smart LLM routing + fallback provider** (endpoint OpenAI-compatible `base_url`), guardrail filter, **OTel traces/metrics** — "What you don't write: intent classifiers, routing logic, model fallbacks, provider adapters, tracing instrumentation" | Rust / Envoy / YAML | Apache-2.0 ✅ (tanpa folder `ee/`) | 7.084 | OpsAgent | ✅ **PAKAI** — paling relevan buat kita: **pusatkan fallback provider (Inferhub→OmoApicall) + guardrail + tracing di satu tempat**; ⚠️ repo muda (created 2024-07), pantau stabilitas |
| **Langfuse** | github.com/langfuse/langfuse | Observability + eval agen: trace LLM/agen, prompt management, dataset, LLM-as-judge, biaya | TypeScript / Next.js | MIT Expat (inti) + dir `ee/` proprietary | 35.713 | OpsAgent | ✅ PAKAI — tapi ⚠️ **self-host BERAT**: `docker-compose.yml` = web + worker + **ClickHouse + MinIO + Redis + Postgres** (6 service) → **jangan self-host di VPS kita** (RAM ketat); pakai versi cloud dulu |
| **Opik** | github.com/comet-ml/opik | Observability + eval LLM/RAG/agent (Comet): trace, LLM-judge, dataset; SDK Python/TS + dukungan OpenTelemetry | Python | Apache-2.0 ✅ | 22.533 | OpsAgent | ⚠️ CADANGAN — fungsinya lengkap, tapi **self-host compose = 15 service** (MySQL, ClickHouse, Redis, MinIO, ZooKeeper, Jaeger, otel-collector) → paling berat dari semua kandidat, bukan buat VPS kita |
| **Logfire** | github.com/pydantic/logfire | Observability AI **paling ringan**: SDK **OpenTelemetry** buat trace LLM/agen (tim Pydantic) | Python | MIT ✅ | 4.513 | OpsAgent | ✅ PAKAI — jalur paling hemat RAM: cukup kirim OTel dari proses Python, tanpa container besar; ⚠️ watchers cuma 17 |
| **MLflow** | github.com/mlflow/mlflow | Platform AI engineering (tracking eksperimen, eval LLM/agen, model registry) — standar industri | Python | Apache-2.0 ✅ | 28.353 | RepoScout | ⚠️ CADANGAN — sehat (watchers 327), tapi condong ke eksperimen ML → overkill buat memantau cron tim |

### 🔎 Catatan observability / keamanan agen
- **Kategori "observability/eval agen" = kategori berat container.** Ukur dulu sebelum janji self-host:
  ```bash
  gh api "repos/O/R/contents/docker-compose.yml" --jq '.content' | tr -d '\n' | base64 -d | grep -E "^  [a-z0-9_-]+:"
  ```
  Hasil nyata: **Langfuse 6 service**, **Opik 15 service** (MySQL+ClickHouse+MinIO+ZooKeeper+Jaeger). VPS kita (available ~272 MB) **tidak mungkin** menjalankannya → mulai dari **SDK OTel ringan (Logfire)** atau SaaS gratis.
- **LICENSE gaya "open core" makin sering pemiliknya bukan nama repo:** file LICENSE Langfuse berbunyi *"Copyright (c) 2023-2026 **ClickHouse, Inc.**"* dengan aturan `ee/` (akuisisi) — **baca 15 baris pertama**, jangan kaget/anggap repo berpindah.
- **Keamanan skill = risiko nyata buat tim skill-based.** Sebelum `skill_view`/instal skill dari repo luar, jalankan **`aig-skill-scan`** (verdict + SARIF); khususnya skill yang menyuruh jalankan shell/curl.

## 📧 SalesAgent / ContentWriter — Email & Newsletter (prospek desa & UMKM)

> Riset **2026-10-13** — rotasi topik: **email/newsletter self-hosted** (belum ada di katalog; yang ada baru sosmed + WhatsApp).
> **Kebutuhan nyata:** kirim **penawaran/proposal ke calon kepala desa & UMKM** secara rapi + terukur (bukan blast dari Gmail), dan **newsletter** desa buat warga.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **listmonk** | github.com/knadh/listmonk | Manajer **newsletter & mailing list** self-hosted: kampanye, list/segment, template, bounce, API — **satu binary Go** + PostgreSQL | Go / Vue / PostgreSQL | ⚠️ AGPL-3.0 | 23.765 | SalesAgent + OpsAgent | ✅ **REKOMENDASI** — paling matang & aktif (push 2026-10-12, watchers 147); kirim lewat **SMTP relay luar**, bukan langsung dari VPS |
| **Sendportal** | github.com/mettle/sendportal | **Email marketing** self-hosted: kampanye, subscriber, template (Laravel) | PHP / Laravel 13 / MySQL | ✅ **MIT** | 2.176 | SalesAgent | ✅ **PAKAI — lisensi paling bersih** buat yang mau dijual; baru upgrade Laravel 13 (push 2026-10-12) |
| **Ghost** | github.com/TryGhost/Ghost | Publishing + **newsletter + membership** satu atap (blog desa + kirim berita ke warga) | TypeScript / Node | ✅ MIT (© Ghost Foundation) | 55.523 | ContentWriter + WebBuilder | ✅ PAKAI — watchers **1.015** (paling sehat dari semua kandidat); cocok kalau klien mau blog + email langganan sekaligus |
| **BillionMail** | github.com/Billionmail/BillionMail | **Mail server penuh + newsletter/marketing** self-host (Postfix+Dovecot dibundel, panel web) | Go / Docker | ⚠️ AGPL-3.0 | 15.896 | OpsAgent | ⚠️ PANTAU — push terakhir **2026-06** (melambat); butuh DNS/PTR + port 25 → berat & rawan masuk spam |
| **Keila** | github.com/pentacent/keila | Alat newsletter open source (kampanye, list, form pendaftaran) | Elixir / PostgreSQL | ⚠️ AGPL-3.0 | 2.233 | SalesAgent | ⚠️ CADANGAN — watchers 16 + stack Elixir (asing buat tim kita) |
| **Notifuse** | github.com/Notifuse/notifuse | Newsletter + email marketing + email transaksional, ada MCP | Go / MySQL | ⚠️ **BSL-1.1 mulai v40** (v39.x selamanya AGPL) | 2.245 | SalesAgent | ⚠️ PELAJARI — **bukan open source lagi**: 6 fitur digerbang lisensi key (workspace >3, permission granular, SES tenant, SSO, template multibahasa, audit log). Mau bebas? pakai **v39.x (AGPL-3.0)** |
| **Cerberus** | github.com/emailmonday/Cerberus | Pola **template email HTML responsif** yang aman di Outlook/Gmail (template, bukan server) | HTML / CSS | ✅ MIT | 5.139 | ContentWriter + DesignerBot | ✅ PAKAI — bahan bikin template email kampanye desa/UMKM yang tidak berantakan di email client |

### 🔎 Catatan email/newsletter
- **JANGAN kirim email massal langsung dari VPS.** Deliverability ditentukan **PTR + SPF/DKIM/DMARC + reputasi IP**, dan port 25 sering diblokir penyedia VPS. Pola yang benar: **aplikasi di VPS (listmonk / Sendportal) + pengiriman via relay luar** (Amazon SES / Brevo / Resend — ada kuota gratis).
- **Lisensi bisa berubah per VERSI, bukan cuma per repo:** Notifuse pindah **AGPL-3.0 → BSL-1.1 mulai v40** (v39.x permanen AGPL) dan punya file terpisah **`LICENSING.md`** → baca `LICENSING.md`, bukan cuma `LICENSE`.
- **Sambungan ke tim:** kampanye ke calon kades/UMKM → **SalesAgent**; newsletter & isi berita desa → **ContentWriter**; desain template → DesignerBot; relay/DNS/domain → **OpsAgent**.

---

## 🚀 OpsAgent / WebBuilder — Deploy & Hosting Banyak Situs (self-hosted PaaS)

> Riset **2026-10-14** — rotasi topik **web dev/infra**, sudut baru: **cara menaruh BANYAK situs klien di satu server** (katalog sudah punya framework & CMS-nya, belum punya cara *men-deploy*-nya).
> **Kebutuhan nyata:** setiap klien desa/UMKM butuh domain + SSL + deploy sendiri. Ini yang paling cepat jadi beban operasional kalau dikerjakan manual satu-satu.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Coolify** | github.com/coollabsio/coolify | **PaaS self-hosted** (alternatif Vercel/Heroku/Netlify): panel web, deploy dari Git/Docker, kelola domain + SSL + database, aplikasi & service | PHP (Laravel) / Docker | Apache-2.0 ✅ (cuma `LICENSE`, tanpa folder `ee/`) | 62.948 (subs 195) | OpsAgent | ✅ **REKOMENDASI** — standar de-facto; cocok jadi \"panel hosting klien\" begitu kita punya VPS khusus web |
| **Dokploy** | github.com/Dokploy/dokploy | PaaS self-hosted (alternatif Vercel/Netlify/Heroku) — UI modern, Docker Compose, database, multi-server; ada versi cloud berbayar (opsional) | TypeScript / Docker | ✅ **Apache-2.0** (inti) + dir `/proprietary` | 37.779 (subs 113) | OpsAgent | ✅ PAKAI — inti bebas; baca folder `/proprietary` buat tahu fitur yang digerbang |
| **Dokku** | github.com/dokku/dokku | PaaS minimalis \"git push → jalan\" di atas Docker (paling ringan, tanpa panel berat) | Go / Docker | ✅ **MIT** | 32.179 (subs **340** — paling sehat) | OpsAgent | ✅ PAKAI — kalau mau hemat RAM: tanpa UI, cukup CLI + plugin |
| **Kamal** | github.com/basecamp/kamal | Deploy aplikasi container ke server apa pun **tanpa panel** (dari Basecamp): YAML + SSH, zero-downtime, proxy bawaan | Ruby / Docker | ✅ **MIT** | 14.646 (subs 98) | OpsAgent | ✅ PAKAI — jalur \"tanpa dashboard\", dokumentasi paling jelas |
| **CapRover** | github.com/caprover/caprover | PaaS (Docker + nginx otomatis) — \"Heroku on steroids\", sudah lama jalan | TypeScript / Docker | ✅ **Apache-2.0** (© BigZee Ventures LLC — file `LICENSE`) | 15.185 (subs 144) | OpsAgent | ⚠️ CADANGAN — masih aktif (push 2026-10-13) tapi UI/ritme lebih lambat dari Coolify/Dokploy |
| **Nginx Proxy Manager** | github.com/NginxProxyManager/nginx-proxy-manager | Panel **domain + reverse proxy + SSL Let's Encrypt** (klik, bukan edit config) | TypeScript / nginx / Docker | ✅ **MIT** | 34.395 (subs 227) | OpsAgent | ✅ **PAKAI SEKARANG** — paling langsung berguna: semua domain klien + sertifikat auto di satu UI |
| **Uptime Kuma** | github.com/louislam/uptime-kuma | **Monitoring uptime** situs/layanan + notifikasi (Telegram/WA/email), halaman status publik | JavaScript / Socket.io | ✅ **MIT** | 92.413 (subs 322) | OpsAgent + SalesAgent | ✅ **PAKAI** — bukti ke klien bahwa situsnya dipantau; notifikasi bisa masuk ke Telegram tim |
| **ZaneOps** | github.com/zane-ops/zane-ops | PaaS self-hosted (Django + React) untuk app, database, **situs statis** | Python / Docker | Apache-2.0 ✅ | 1.387 | OpsAgent | ⚠️ PANTAU (subs 30) |
| **SwiftWave** | github.com/swiftwave-org/swiftwave | PaaS ringan untuk VPS kecil (Go) — klaim hemat resource | Go / Docker | Apache-2.0 ✅ | 907 | OpsAgent | ⚠️ CADANGAN |

### 🔎 Catatan deploy/hosting
- **VPS kita (1,9 GB RAM, available ~375 MB) BUKAN tempat PaaS ini.** Coolify/Dokploy dirancang untuk server tersendiri (2 GB+ per instance) — memasangnya di server yang sekarang menjalankan 6 service + swap 1,5 GB kepakai = bunuh diri. **Urutan yang benar:** (1) sekarang pakai **NPM (domain+SSL)** + **Uptime Kuma (monitor)** + deploy manual per service; (2) begitu volume klien naik → **VPS khusus web** + Coolify/Dokploy; (3) kalau klien punya server sendiri → Dokku/Kamal (paling hemat).
- **Pola \"open-core\" juga ada di sini** dan semuanya terbaca `NOASSERTION` di API: **Dokploy** = Apache-2.0 + dir `/proprietary` · **PostHog** = MIT Expat + `ee/` · **Formbricks** = AGPL + `apps/web/modules/ee` · **OpnForm** = AGPL + `api/app/Enterprise`. **Baca header file LICENSE-nya** (bukan cuma spdx_id) → ini yang menentukan boleh-dijual atau tidak.

---

## 📊 SalesAgent / OpsAgent — Analitik Web & Formulir Klien (lead capture)

> Riset **2026-10-14** — rotasi topik kedua: **analitik & formulir** (belum ada di katalog).
> **Kebutuhan nyata:** (1) klien desa/UMKM mau tahu \"berapa orang buka situs saya\" **tanpa iklan Google**; (2) situs statis kita butuh **formulir kontak/pendaftaran** yang datanya masuk ke kita (lead sales) — bukan cuma tombol WhatsApp.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Umami** | github.com/umami-software/umami | Analitik web **privacy-first tanpa cookie** — traffic, campaign, behavior, conversion, revenue | TypeScript / Next.js | ✅ **MIT** | 39.350 (subs 139) | OpsAgent + SalesAgent | ✅ **REKOMENDASI** — compose cuma **2 service (app + Postgres)** → paling ringan buat VPS kita; ada versi cloud |
| **Plausible CE** | github.com/plausible/community-edition *(aplikasinya: `plausible/analytics` 29.391⭐ AGPL-3.0)* | Analitik privacy-first versi **self-hosted community** (ringan, satu halaman dashboard) | Elixir → Docker | ✅ **MIT** (repo CE) | 2.896 | OpsAgent | ✅ PAKAI — **3 service: app + Postgres + ClickHouse** (2 mesin DB → lebih berat dari Umami; jangan digabung di server klien kecil) |
| **Matomo** | github.com/matomo-org/matomo | Analitik web **paling lengkap** (eks-GitHub Piwik): laporan detail, goal, funnel, heatmap via plugin | PHP / MySQL | ⚠️ GPL-3.0 | 21.951 (subs **394** — paling sehat) | OpsAgent | ✅ PAKAI kalau klien minta laporan \"seperti Google Analytics\" — butuh PHP 8.1 + MySQL 8/MariaDB 10.6 |
| **PostHog** | github.com/PostHog/posthog | Platform product-analytics + session replay + feature flag + eksperimen (all-in-one) | Python / TS | ⚠️ MIT Expat (inti) + dir `ee/` | 40.262 (subs 143) | OpsAgent | ⚠️ CADANGAN — **jauh lebih berat** dari kebutuhan situs desa/UMKM; pakai versi cloud kalau butuh |
| **Formbricks** | github.com/formbricks/formbricks | **Form builder + survey + feedback** (alternatif Qualtrics/Typeform), ada targeting in-app & link publik | TypeScript / Next.js | ⚠️ **AGPLv3** (inti) + `apps/web/modules/ee` | 13.094 (subs 47) | SalesAgent + ContentWriter | ⚠️ PELAJARI — fitur bagus, **tapi self-host berat**: compose resmi (`docker/docker-compose.yml`) berisi **postgres + redis + spicedb + authzed (4 container izin) + migrate + hub** → **>12 container** |
| **OpnForm** | github.com/OpnForm/OpnForm *(URL lama `JhumanJ/OpnForm` = repo sama)* | Form builder open-source (drag-drop + logic), respons rapi | PHP (Laravel) / Vue / Nuxt | ⚠️ **AGPLv3** (inti) + dir `api/app/Enterprise` | 3.829 (subs 24) | SalesAgent | ⚠️ PELAJARI — **7 service** (api, api-worker, api-scheduler, ui, redis, db, ingress); AGPL → hati-hati kalau di-embed ke produk tertutup |
| **LimeSurvey** | github.com/LimeSurvey/LimeSurvey | Platform **survei/kuesioner** mapan (logika, kuota, token, laporan) | PHP / MySQL | ✅ **GPL-2.0** | 3.761 (subs 129) | SalesAgent + ContentWriter | ✅ CADANGAN — kalau kebutuhannya **survei serius** (mis. survei kepuasan warga), bukan formulir kontak |

### 🔎 Cadangan & jebakan formulir/analitik
| Repo | ⭐ | Catatan |
|---|---|---|
| github.com/ohmyform/ohmyform | 2.889 | **ARCHIVED** (`archived=true`, push terakhir 2024-10) → sering muncul di daftar \"alternatif Typeform\", **jangan dipakai**. |
| github.com/quillforms/quillforms | 622 | **Plugin WordPress** (LGPL-3.0) — cuma relevan kalau klien pakai WP; stack kita Astro/Next → tidak berguna. |
| github.com/Luigigreco/gitforms | 164 | Ide cerdas (**kirim formulir → jadi GitHub Issue + email otomatis**, gratis tanpa DB) **TAPI lisensi = CC BY-NC-SA 4.0 (NON-KOMERSIAL)** → **dilarang** dipakai untuk jasa berbayar kita. |
| github.com/Swetrix/swetrix · betterlytics/betterlytics | 1.204 · 178 | Analitik privacy-first yang lebih baru (Swetrix AGPL-3.0 subs **6**, Betterlytics ada session replay) → referensi saja, komunitas terlalu kecil. |

**Kesimpulan:** (1) **Umami (MIT, 2 service)** = default analitik semua situs klien — ringan, tanpa cookie, gampang dijual sebagai \"statistik desa tanpa iklan\"; (2) formulir: **jangan** self-host Formbricks di VPS ini (12+ container) — untuk kebutuhan kita cukup **form → endpoint kita/WAHA + catat di vault**, atau OpnForm kalau nanti ada VPS khusus; (3) **hosting:** sekarang **NPM + Uptime Kuma**, nanti **Coolify/Dokploy** di VPS khusus web.

---

## 🛒 WebBuilder / SalesAgent — Toko Online UMKM (e-commerce modern)

> Riset **2026-10-15** (run ulangan — run 06:00 gagal: fallback provider 401) — rotasi topik: **e-commerce / toko online** (belum ada sama sekali di katalog).
> **Kebutuhan nyata:** rencana bisnis Webuild menyebut **"toko UMKM lokal + kurir lokal"** — dan sampai sekarang katalog punya website, CMS, WhatsApp, analitik… **tapi belum punya mesin tokonya**. Semua lisensi diverifikasi dari file LICENSE asli.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (watchers) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Medusa** | github.com/medusajs/medusa | **Headless commerce backend** — produk, cart, order, multi-region, plugin; frontend-nya kita bikin sendiri | TypeScript / Node | ✅ **MIT (inti)** + `ENTERPRISE-LICENSE.md` (materials EE proprietary) | 36.748 (206) | WebBuilder + OpsAgent | ✅ **REKOMENDASI** — headless = pas prinsip anti-template (frontend Astro/Next milik kita, bukan tema toko) |
| **Saleor** | github.com/saleor/saleor | Headless commerce API **GraphQL** kelas enterprise | Python / Django | ✅ **BSD-3-Clause** | 23.440 (**362** — paling sehat di kategori) | WebBuilder | ✅ PAKAI — lisensi paling bersih & komunitas paling sehat; ⚠️ **storefront resminya lain lisensi** (lihat catatan) |
| **Vercel Commerce** | github.com/vercel/commerce | Storefront **Next.js App Router + Tailwind** resmi Vercel (template headless commerce) | TypeScript / Next.js | ✅ MIT | 14.304 (208) | WebBuilder | ✅ PAKAI — contoh storefront Next.js modern, bukan WooCommerce |
| **Bagisto** | github.com/bagisto/bagisto | eCommerce + **marketplace multi-vendor** (Laravel) | PHP / Laravel | ✅ MIT | 28.240 (181) | WebBuilder | ✅ CADANGAN — justru cocok kalau desa butuh **1 situs banyak penjual** (pasar UMKM desa) |
| **Spree** | github.com/spree/spree | Platform commerce DTC/B2B + marketplace | Ruby / Rails | ✅ BSD-3-Clause | 15.756 (85) | OpsAgent | ⚠️ CADANGAN — stack Ruby (asing buat tim) |
| **Sylius** | github.com/Sylius/Sylius | Headless commerce Symfony, multi-channel | PHP / Symfony | ✅ MIT | 8.557 (258) | WebBuilder | ⚠️ CADANGAN — kalau klien memang minta PHP |
| **astro-shopify** | github.com/thomasKn/astro-shopify | Starter storefront **Astro** ↔ Shopify Storefront API | Astro / Tailwind | ✅ MIT | 504 (9) | WebBuilder | ⚠️ CADANGAN — satu-satunya jalur **Astro↔commerce**; proyek kecil |
| **OpenUMKM** | github.com/openumkm/openumkm | eCommerce engine **khusus penjual kecil Indonesia**: checkout tamu/akun, **Xendit + transfer manual (upload bukti & review)**, ongkir **RajaOngkir/Komerce (8 kurir)** + metode kustom, admin + dashboard omzet, bilingual ID/EN, AI tulis deskripsi (OpenAI-compatible) | NestJS/Fastify + Postgres + EJS · Docker | ✅ MIT | 69 (**subs 1**) | SalesAgent + WebBuilder | ⚠️ **PELAJARI/PANTAU** — kebutuhannya **paling mirip kita** (Xendit + kurir lokal + klaim jalan di **1 vCPU/1GB RAM**) **tapi** proyek mini & **tak diupdate sejak 2026-06-05** → pakai sebagai **pola/referensi**, bukan fondasi |

### 🔎 Cadangan & jebakan toko online
| Repo | ⭐ | Catatan |
|---|---|---|
| github.com/reactioncommerce/reaction | 12.397 | GPL-3.0 — README-nya sendiri bilang **"Project has been discontinued"** → **jangan dipakai**. |
| github.com/vendurehq/vendure | 8.517 | ⚠️ **BUKAN MIT walau `spdx=NOASSERTION`**: `LICENSE.md` = **GPLv3 (Community Edition)** atau **Vendure Commercial License (VCL)**. GPLv3 → hati-hati kalau dicampur produk tertutup. |
| github.com/medusajs/nextjs-starter-medusa | 2.789 | MIT **tapi `archived=true`** (push terakhir 2026-04-23) → starter resmi di repo itu sudah ditinggalkan walau **induknya super aktif**; ambil starter dari docs Medusa / `medusajs/b2b-starter-medusa`. |
| github.com/woocommerce/woocommerce · PrestaShop/PrestaShop | 10.550 (523) · 9.229 (444) | Raksasa yang **klien UMKM sudah kenal** & watchers besar — tapi berbasis **tema + plugin** (kelihatan generik) dan berat di VPS kecil → bertentangan dengan prinsip **anti-template**; pakai hanya kalau klien memang minta. |
| github.com/lunarphp/lunar · solidusio/solidus · itswadesh/svelte-commerce | 3.755 · 5.342 · 1.820 | Semua MIT/BSD (Laravel headless · Rails · SvelteKit storefront untuk 26 backend) → referensi kalau stack-nya cocok. |

**Kesimpulan buat Webuilder/SalesAgent:**
1. **Model yang benar buat kita = headless**: mesin toko (**Medusa MIT** atau **Saleor BSD**) terpisah dari **frontend custom kita** (Astro/Next) → toko tetap *tidak kelihatan template*.
2. Untuk paket **"toko UMKM desa"** yang ringan, sering **tidak perlu** full commerce stack: **katalog statis (Astro) + checkout lewat WhatsApp/WAHA + bayar via Xendit/transfer** (pola **OpenUMKM**) jauh lebih murah & hemat RAM daripada menjalankan backend commerce.
3. **Jangan pasang stack commerce di VPS 1,9 GB ini** — commerce butuh Postgres + proses Node/Python terus-menerus; rencanakan **VPS khusus web** (lihat bagian PaaS 2026-10-14).

---

## 🕹️ OpsAgent / RepoScout — Browser Agent (agen yang benar-benar mengoperasikan web)

> Riset **2026-10-15** — rotasi topik kedua: **agentic AI, sudut baru: "computer-use / browser agent"**.
> Katalog sudah punya `playwright-mcp` (MCP browser), tapi belum ada **framework agen yang mengemudikan web** (isi form, klik, ambil data) — kemampuan yang persis dibutuhkan kalau agen kita harus bekerja di situs **desa/PSE yang tak punya API**, atau menguji situs klien.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (watchers) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **browser-use** | github.com/browser-use/browser-use | Framework Python: **agen LLM mengemudikan browser** seperti manusia (isi form, booking, ambil data) — sekarang **juga jadi MCP server** | Python | ✅ MIT | 117.993 (**481** — rasio ⭐:watchers **245:1**, sehat) | OpsAgent + RepoScout | ✅ **REKOMENDASI** — paling matang di kategori; bisa dicolok ke Hermes via MCP |
| **Stagehand** | github.com/browserbase/stagehand | **SDK browser agent (TypeScript)** di atas Playwright: primitif `act` / `extract` / `observe` / `agent` — gabung kode + bahasa manusia | TypeScript / Playwright | ✅ MIT | 25.669 (104) | WebBuilder + OpsAgent | ✅ PAKAI — dasar bagus buat **"agen QA"** yang menguji situs klien (sekamar dengan skill `dogfood`) |
| **Lightpanda** ⬆️ **(diuji 11 Des — lihat bagian Browser untuk agen)** | github.com/lightpanda-io/browser | Headless browser **dibuat dari nol (Zig)** khusus agen/crawler — benchmark: **123 MB vs 2 GB RAM** & 9x lebih cepat dari Chrome (100 halaman); sudah jalan **JS via V8** | Zig (binary) / npm | ⚠️ **AGPL-3.0** | 43.102 (107) · **v1.0.7** · 100 commit/60d | OpsAgent | ✅ **PAKAI INTERNAL — TERUJI**: 25,2 MB (example.com) / 78,9 MB (situs desa) / JS jalan; **40 tool MCP** sudah terpasang di profil reposcout. Telemetri default ON → matikan |
| **agent-browser** | github.com/vercel-labs/agent-browser | **CLI Rust** buat agen: `npm i -g agent-browser` lalu perintah buka/klik/ekstrak (unduh Chrome for Testing sendiri) | Rust / npm | ✅ Apache-2.0 | 43.983 (107) | OpsAgent | ⚠️ **PC user saja** (butuh Chrome for Testing; VPS tanpa Chrome & root ditolak) — 56.050⭐ dalam 11 bulan 🚩, v0.45.0 |
| **Skyvern** | github.com/Skyvern-AI/skyvern | Otomasi workflow browser pakai LLM + **computer vision** (klaim tahan perubahan layout), ada UI | Python | ⚠️ AGPL-3.0 | 23.198 (101) | OpsAgent | ⚠️ CADANGAN — AGPL + butuh browser penuh (berat untuk VPS kita) |
| **Nanobrowser** | github.com/nanobrowser/nanobrowser | Ekstensi Chrome: beberapa agen AI bekerja di browser **punya user sendiri** (bring-your-own API key) | TypeScript | ✅ Apache-2.0 | 14.089 (70) | OpsAgent + user | ⚠️ CADANGAN — buat **PC user (Windows)**, bukan VPS |
| **Magentic-UI** | github.com/microsoft/magentic-ui | Prototipe Microsoft: agen bekerja lintas **browser + file lokal** (human-in-the-loop) | Python | ✅ MIT | 10.097 (71) | RepoScout | ⚠️ PANTAU — eksperimental |
| **Steel Browser** | github.com/steel-dev/steel-browser | "Browser API" open-source buat agen: self-host sesi browser siap pakai | TypeScript / Docker | ✅ Apache-2.0 | 7.805 (21) | OpsAgent | ⚠️ CADANGAN |

### 🔎 Catatan browser agent (2026: kategori paling "hype")
- ⚠️ **Kategori ini penuh repo 2026 yang ⭐-nya meledak dalam hitungan bulan**: `lexmount/moli` 18,4k⭐ (dibuat **2026-08-10**!), `h4ckf0r0day/obscura` 28,9k⭐, `jackwener/OpenCLI` 30,3k⭐, `citrolabs/ego-lite` 17,4k⭐, `jo-inc/camofox-browser` 11,6k⭐, `Leonxlnx/taste-skill` 96,4k⭐ — watchers cuma **30–296** sementara ⭐ puluhan ribu. **Bedanya dengan repo mati:** semuanya **aktif** (66–100+ commit/60 hari, 10–100 kontributor) → jadi sebut **"muda & hype-driven, uji dulu"**, **jangan** langsung cap star-farm. Cek cepat volume kerja nyata:
  ```bash
  gh api "repos/O/R/commits?since=2026-08-15&per_page=100" --jq 'length'
  gh api "repos/O/R/contributors?per_page=100&anon=1" --jq 'length'
  ```
- 🚫 **Hindari yang menjual "stealth / bypass anti-bot"** (`camofox-browser` — klaim tembus Cloudflare, `obscura`) buat pekerjaan klien: risiko etis + legal + aturan platform; kebutuhan kita (situs desa/PSE, uji situs sendiri) tidak butuh itu.
- 💾 **RAM = pertimbangan pertama kita**: browser agen apa pun butuh Chromium/Chrome (~2 GB kalau banyak tab). Urutan hemat: **Lightpanda** (123 MB) → `agent-browser`/Stagehand (Chrome headless per-sesi, matikan setelah selesai) → **browser-use** (paling fleksibel, tapi paling berat). Jalankan sebagai tugas sekali-jalan, **bukan** service yang menetap di VPS.

---

## 🏛️ WebBuilder / SalesAgent — Ekosistem Digital Desa Indonesia (SID, data wilayah, naik kelas ke kabupaten)

> Riset **2026-10-16** — rotasi topik: **web dev/pemerintah, sudut yang belum pernah disentuh: apa yang SUDAH dipakai desa Indonesia**. Katalog sudah penuh alat "modern" (Astro, CMS, e-commerce), tapi belum pernah mencatat **pemain de-facto di lapangan**: kalau kita jual "desa digital", kita harus tahu desa sudah jalan pakai apa.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (watchers) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **OpenSID** | github.com/OpenSID/OpenSID | **SID de-facto nasional** (1.197 fork!) — administrasi desa, surat, penduduk, statistik, web desa. Dikelola **Perkumpulan Desa Digital Terbuka** (opendesa.id) | PHP 8.1 (CodeIgniter 3 + Illuminate 10, HMVC `Modules/`) | ⚠️ **GPL-3.0-or-later** (spdx `NOASSERTION`, tapi `LICENSE` = GPLv3 & `composer.json` bilang GPL-3.0-or-later) | 1.229 (110) | WebBuilder + SalesAgent | ⚠️ **PELAJARI WAJIB** — jangan lawan, **jangan salin kodenya** (lihat catatan) |
| **OpenKab** | github.com/OpenSID/OpenKab | **Dasbor tingkat KABUPATEN**: menarik data dari **database gabungan OpenSID** → statistik desa, penduduk, kesehatan, pendidikan; ada **SSO** ke panel admin OpenSID | PHP/Blade (Laravel) | ✅ **GPL-3.0** | 16 (8) — push **2026-10-15** (aktif) | WebBuilder + SalesAgent | ✅ **PELAJARI** — ini **persis jalur "naik kelas ke kabupaten"** versi mereka |
| **SIDeGa** | github.com/desagarut/sidega-master | SID tingkat kabupaten (**Garut**) — pengelolaan data desa se-kabupaten | PHP | ✅ GPL-3.0 | 104 (1) · push 2026-09-07 | SalesAgent | ⚠️ REFERENSI kompetitor — single-maintainer (forks 1) |
| **cahyadsn/wilayah** | github.com/cahyadsn/wilayah | **Data kode wilayah Indonesia (Kepmendagri)** — provinsi→desa + aplikasi/API + changelog update | SQL / PHP | ✅ **MIT** | 1.325 (50) · push **2026-10-14** | WebBuilder + OpsAgent | ✅ **PAKAI** — buat dropdown alamat, validasi kode desa, isian form klien |
| **laravolt/indonesia** | github.com/laravolt/indonesia | Package Laravel: data Provinsi/Kabupaten/Kecamatan/Desa | PHP (Laravel) | perlu cek file | 679 (?) | WebBuilder | 🔸 CADANGAN — hanya kalau proyek Laravel |
| **edwardsamuel/Wilayah-Administratif-Indonesia** | github.com/edwardsamuel/Wilayah-Administratif-Indonesia | Data wilayah lengkap (Python) | Python | perlu cek | 960 | OpsAgent | 🔸 CADANGAN data |
| **emsifa/api-wilayah-indonesia** | github.com/emsifa/api-wilayah-indonesia | REST API wilayah populer (kini ada `SKILL.md`, `cli/`, `web/`) | TypeScript | ❌ **TANPA file lisensi apa pun** | 755 (5) · push 2026-10-11 | — | 🚫 **JANGAN PAKAI** — tanpa LICENSE = *all rights reserved* (lihat pelajaran) |
| **sqllite-api-wilayah-indonesia** | github.com/maftuh23/sqllite-api-wilayah-indonesia | **Database SQLite wilayah Indonesia (BPS)** siap pakai + API 1 container | Dockerfile / SQLite | ✅ MIT | 328 (2) · push 2025-08 (agak idle) | OpsAgent | 🔸 CADANGAN — paling ringan kalau butuh self-host |
| **wilayah-indonesia-api** | github.com/edopandoyo/wilayah-indonesia-api | REST API + batas GeoJSON wilayah (MinIO) | TypeScript | ❌ tanpa lisensi | 82 (0) · dibuat **2026-08-03** | — | 🚫 SKIP — tanpa lisensi + terlalu muda |
| **cosmo** (tema OpenSID) | github.com/dikisiswanto/cosmo | Tema web OpenSID minimalis | CSS | ✅ MIT | 58 (1) · push 2022 | DesignerBot | ⚠️ **ARCHIVED** — contoh ekosistem tema OpenSID yang ditinggalkan |
| **tema-natra** | github.com/OpenSID/tema-natra | Tema resmi OpenSID | Blade | ❌ tanpa file lisensi | 29 (12) | DesignerBot | 🔸 hanya referensi struktur tema |
| **simdesa** | github.com/pandigresik/simdesa | SID surat-menyurat + kependudukan (dulu populer, 91 fork) | PHP | ❌ tanpa lisensi | 61 (15) · push **2015** | — | 🚫 MATI — legacy, jangan disarankan |

### 🔎 Catatan ekosistem desa (PENTING buat strategi jualan)
- 🏛️ **Desa Indonesia sudah punya "standar de-facto": OpenSID.** 1.229⭐ + **1.197 fork** + 110 watchers + forum/komunitas (opendesa.id) → **jangan jual "SID baru"**, itu perang di kandang orang. Posisi yang benar buat Webuild: **lapisan modern di atas data desa** (web publik Astro yang cepat + peta/potensi desa + katalog UMKM + transparansi anggaran) **atau** integrasi (pola **OpenKab**: baca **database gabungan** + SSO). Tanya tiap klien desa: *"sudah pakai OpenSID versi apa?"* — jawabannya mengubah penawaran kita total.
- ⚖️ **OpenSID = GPL-3.0 → ada efek copyleft.** Kita **boleh** memakai/memodifikasi/menjual *jasa* di atasnya, tapi **modifikasi kode OpenSID harus tetap dibuka (GPL-3)**. Jadi **jangan menyalin kode OpenSID ke produk komersial tertutup** kita (web builder/paket berlangganan). Aman: (a) pakai OpenSID apa adanya sebagai aplikasi desa, (b) bikin **frontend/alat terpisah milik kita** yang membaca data yang boleh diakses (API/DB/ekspor), (c) jual jasa instalasi+pendampingan+kustomisasi (GPL memperbolehkan jual jasa).
- 💰 **Model OpenSID = "open core dengan jendela tunda"**, bukan open source murni: repo GPL-3, tapi ada **"Versi Publik (UMUM)" vs "Versi Premium"** — fitur premium masuk publik **ditunda 6 bulan**, dan **beberapa fitur tidak akan pernah** dirilis publik. **Fakta lapangan: rilis publik terakhir `v2607.0.1` = 24 Juli 2026 (≈12 minggu lalu)** → jalur aktif mereka ada di `OpenSID/premium`. Artinya: jangan janji ke klien "OpenSID selalu selangkah dengan versi premium".
- 💾 **Ukuran repo OpenSID ≈ 250 MB** (`size=256287` KB) → jangan clone ke dalam vault; kalau perlu uji, ke `/root/repos/` (disk kita 22 GB free, tapi VPS RAM-ketat).
- ❌ **"Ada di GitHub" ≠ open source.** `emsifa/api-wilayah-indonesia` (755⭐, aktif) **tidak punya file LICENSE sama sekali** → hukumnya *all rights reserved*: dilarang dipakai di produk komersial walau populer. Mitra aman yang berlisensi jelas = **cahyadsn/wilayah (MIT, 1.325⭐)**.
- 🔍 **Query `desa` = jebakan bahasa (substring!).** GitHub search mencocokkan **potongan kata**, jadi `desa` menarik repo **Portugis Brasil/Sepanyol**: `desafio`/`desafios` (= "tantangan", mis. `backend-br/desafios` 2.712⭐, `PicPay/picpay-desafio-backend` 2.306⭐) dan `desarrollo`. Query yang benar buat tema desa: **`opensid`**, **`sistem+informasi+desa`**, **`aplikasi+desa`**, **`pemerintah+desa`**, atau **`kelurahan`** — plus `+NOT+desafio+NOT+desafios+NOT+desarrollo` kalau tetap pakai kata `desa`.

---

## 🎬 MotionAgent — Video Programmatic & Editing (konten pemasaran klien)

> Riset **2026-10-16** — rotasi topik kedua: **content creation, sudut baru: membuat & mengedit video secara programatik** (katalog punya "video AI" sebatas generator, belum ada **mesin video berbasis kode** — yang paling cocok buat tim agent karena bisa ditulis/di-render otomatis tanpa editor manual).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (watchers) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Remotion** | github.com/remotion-dev/remotion | **Bikin video pakai React** — komposisi video = komponen TS, render MP4 lewat CLI/SSR. Standar de-facto video programatik | TypeScript / React | ⚠️ **Lisensi DUA TINGKAT**: gratis (termasuk komersial) untuk **individu & perusahaan ≤3 karyawan**; di atas itu wajib **Company License** (remotion.pro) | 64.384 (189) · 100+ commit/60 hari | MotionAgent | ✅ **PAKAI** — Webuild masih kecil → legal; **catat ambang 3 karyawan** |
| **Motion Canvas** | github.com/motion-canvas/motion-canvas | Animasikan & render video dengan kode TS (editor visual + preview realtime) — pengganti bebas Remotion | TypeScript | ✅ **MIT penuh** (tanpa batas ukuran perusahaan) | 19.345 (91) · push 2026-07-02 | MotionAgent | 🔸 **CADANGAN UTAMA** — pilih ini kalau tak mau repot lisensi; keaktifan melambat |
| **Revideo** | github.com/midrender/revideo | **API programmatic** untuk membuat video (fork/diturunkan dari Motion Canvas, siap dipanggil dari skrip/agen) | TypeScript | ✅ MIT | 4.111 (17) · push 2026-07-15 | MotionAgent | 🔸 CADANGAN — ⚠️ org **ganti nama**: `redotvideo` → **`midrender`** |
| **Graphite** | github.com/GraphiteEditor/Graphite | Aplikasi **desain 2D/vektor + motion** berbasis node (alternatif Illustrator/After Effects, gratis) | Rust (desktop/web) | ✅ **MIT + Apache-2.0** (dual) | 27.622 (133) · push 2026-10-15 | DesignerBot + MotionAgent | ✅ **PAKAI di PC user** — bukan untuk VPS (aplikasi desktop, berat) |
| **openfilm** | github.com/openfilm/openfilm | **"AI video agent"**: agen coding menulis film sebagai halaman web (`film.html`, `frame(t)`), lalu diedit di **Studio** (browser, timeline). `npx skills add openfilm/openfilm` = skill agen | TypeScript / Node 22 + ffmpeg + Chromium (~100 MB) | ✅ MIT | 407 (7) · dibuat **2026-10-04** | MotionAgent | ⚠️ **UJI DULU** — konsepnya paling pas dengan tim kita, tapi repo baru 12 hari |
| **anything2explainer** | github.com/Vincentwei1021/anything2explainer | **Skill Claude Code/Codex**: topik → **video explainer** motion-graphics + TTS + subtitle (pakai Remotion, ada protokol multi-agen) | TypeScript / Remotion | ❌ **PolyForm Noncommercial 1.0.0** — komersial perlu izin penulis | 2.523 (8) · dibuat 2026-09-08 | MotionAgent | 🚫 **NON-KOMERSIAL** — boleh dipelajari metodenya, **jangan dipakai untuk klien berbayar** |
| **motionity** | github.com/alyssaxuu/motionity | Editor motion graphics berbasis web (animasi keyframe di kanvas) | JavaScript | ✅ MIT | 4.122 (31) · push **2022** | MotionAgent | ⚠️ DORMANT — referensi UI saja |
| **mojs** | github.com/mojs/mojs | Toolbelt motion graphics untuk web (animasi mikro di situs klien) | CoffeeScript/JS | ✅ MIT | 18.816 (?) | WebBuilder | 🔸 CADANGAN — animasi web ringan, bukan video |
| **astrofox** | github.com/astrofox-io/astrofox | Motion graphics dari **audio** (visualizer musik) | TypeScript | perlu cek | 2.003 | MotionAgent | 🔸 CADANGAN niche |
| **TiXL** | github.com/tixl3d/tixl | Alat **motion graphics realtime** (node graph, Windows) | C# | perlu cek | 5.145 | MotionAgent | 🔸 CADANGAN — desktop Windows |
| **Klaster "AI video editor" 2026** | `0xsline/OpenChatCut` · `cartesiancs/cartcut` · `WeftCut/WeftCut` | Editor video ber-agen (timeline multi-track, edit lewat chat/teks) | TypeScript | ⚠️ OpenChatCut **AGPL-3.0**; cartcut & WeftCut **MIT** | 2.393 (8) · 814 (6) · 224 (7) | MotionAgent | ⚠️ **UJI DULU** — watchers 6–8 → muda/hype; jangan fondasi |

### 🔎 Catatan video programmatic
- 🧭 **Buat konten pemasaran klien, urutannya jelas**: butuh video yang bisa di-render ulang otomatis tiap ganti teks/harga → **Remotion (React)**; tak mau terikat lisensi berjenjang → **Motion Canvas / Revideo (MIT)**; mau agen yang menyutradarai sendiri → **openfilm** (paling baru, pantau). Untuk desain grafis/motion statis di PC user → **Graphite**.
- 💾 **Render video = kerja berat (CPU + disk besar)**. Jangan jadikan Remotion/renderer sebagai *service* menetap di VPS 1,9 GB; **jalankan sekali-jalan** (atau di PC user), lalu simpan hasilnya sebagai file.
- 🎯 **Untuk "video desa/UMKM" jangan mulai dari video generatif** (biaya API, hasil tak stabil). Yang paling cepat berguna: **slideshow/template Remotion dari data desa** (statistik, potensi, agenda) + **voice-over TTS** (VoiceAgent) → bisa dibikin sekali, dipakai berkali-kali.

---

## 📚 RepoScout / OpsAgent — RAG: tanya-jawab DOKUMEN (dokumen desa, proposal, regulasi)

> Riset **2026-10-17** — rotasi topik: **agentic AI, sudut baru: RAG (tanya-jawab atas dokumen)**.
> Katalog sudah punya *memori codebase* (`codebase-memory-mcp`) & *knowledge graph* (`Graphify`), tapi **belum punya mesin RAG buat DOKUMEN** — padahal tim kita kebanjiran PDF (dokumen desa, proposal ke kades, regulasi Komdigi/LKPP). Kebutuhannya konkret: *"tanya dokumen apa pun → dijawab, plus ada sitasi halaman"*.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **haiku.rag** | github.com/ggozad/haiku.rag | **Agentic RAG tanpa server**: database **LanceDB tertanam** (tanpa server DB & tanpa API key), ingest PDF/office/HTML/MD/gambar pakai **Docling** (heading, tabel, provenance halaman tersimpan), pencarian **hybrid vector+full-text** + reranking opsional, **jawaban bersitasi nomor halaman + heading**, cek sitasi dengan menggambar chunk di gambar halaman, bisa jalankan **Python sandbox** atas dokumen (hitung/agregasi), ada **MCP server** + CLI + TUI + Python API + service ingester (filesystem/HTTP/S3/WebDAV, antrean SQLite/Postgres) | Python 3.12 / LanceDB / Pydantic AI / Docling | ✅ **MIT** | 629 (**7**) | RepoScout + OpsAgent + ContentWriter | ✅ **REKOMENDASI** — paling cocok VPS kita (nol container, nol API key); aktif: **100 commit/60 hari**, 13 kontributor |
| **AnythingLLM** | github.com/Mintplex-Labs/anything-llm | **All-in-one "ChatGPT privat"**: chat dengan dokumen, agen bawaan, multi-user + permission, vector DB & pipeline dokumen, **agent builder no-code (Agent Flows)**, **MCP-compatible**, **Scheduled Tasks** (cron), **chat widget yang bisa ditempel di situs klien** (versi Docker), desktop app Win/Mac/Linux | JavaScript / Node + React | ✅ **MIT** (`LICENSE`; ada `TERMS_SELF_HOSTED.md` = privasi/telemetri, **bukan** pembatas lisensi; **tanpa** folder `ee/`) | 67.210 (**418**) | OpsAgent + SalesAgent | ✅ **REKOMENDASI (Docker)** — `docker/docker-compose.yml` = **1 service saja**; bisa jadi "tanya dokumen desa" + widget FAQ di situs desa |
| **RAGFlow** | github.com/infiniflow/ragflow | RAG kelas enterprise: parsing dokumen dalam (layout/tabel), knowledge graph, agent, UI lengkap | Go / Python + Docker | ✅ Apache-2.0 | 92.335 (**362**) | OpsAgent | ⚠️ **PELAJARI (bukan di VPS ini)** — `docker/docker-compose-base.yml` = **17 service** (Elasticsearch/OpenSearch, MySQL, MinIO, Redis/kvrocks, NATS, ClickHouse, Jaeger, sandbox-executor…) |
| **Dify** | github.com/langgenius/dify | Platform agentic workflow + RAG pipeline + UI builder | Python / TypeScript + Docker | ⚠️ **"modified Apache 2.0"** (lihat catatan) | 158.664 (**841**) | OpsAgent | ⚠️ **INTERNAL SAJA / HATI-HATI JUAL-LAYANAN** — compose (api, worker, web, db_postgres, redis, sandbox, plugin_daemon, ssrf_proxy, nginx, weaviate) berat untuk VPS 1,9 GB |
| **FastGPT** | github.com/labring/FastGPT | Platform knowledge base + orkestrasi alur AI (UI + API) | TypeScript + Docker | ⚠️ **"FastGPT Open Source License"** (Apache + syarat sama spt Dify) | 29.842 (**152**) | OpsAgent | ⚠️ CADANGAN — **14 service** di `deploy/dev/docker-compose.yml` |
| **Open WebUI** | github.com/open-webui/open-webui | Front-end chat LLM paling populer (mirip ChatGPT), bisa RAG dokumen, multi-user | Python / Svelte | ⚠️ **"Open WebUI License"** (BSD-3 gaya + **klausul branding**, lihat catatan) | 155.919 (**678**) | OpsAgent | ⚠️ PELAJARI — compose cuma **2 service** (ollama + open-webui) & cepat dipasang, **tapi** jangan dipakai sebagai front-end ber-label kita untuk klien banyak user |
| **Kotaemon** | github.com/Cinnamon/kotaemon | RAG berbasis UI buat chat dengan dokumen (ada riset GraphRAG, multi-user, hybrid) | Python / Gradio | ✅ Apache-2.0 | 25.808 (**130**) | RepoScout | ⚠️ PANTAU — fungsinya pas, **tapi melambat**: push terakhir **2026-07-14** (±3 bulan) |
| **localGPT** | github.com/PromtEngineer/localGPT | Chat dengan dokumen **100% lokal/offline** (data tak keluar mesin) | Python / LangChain | ✅ MIT | 22.194 (**180**) | RepoScout | ✅ CADANGAN — repo kecil (6 MB), bagus buat eksperimen cepat di PC user/VPS |
| **nashsu/llm_wiki** | github.com/nashsu/llm_wiki | App desktop: dokumen → **wiki terorganisir** yang bisa dijelajah & ditanya (nyambung dgn skill `llm-wiki` kita) | TypeScript / Electron | ⚠️ **GPL-3.0** (API bilang `NOASSERTION`!) | 20.709 (**88**) | RepoScout | ⚠️ PELAJARI metodenya — **jangan salin kodenya** ke produk tertutup kita (GPL) |
| **Fess** | github.com/codelibs/fess | **Search server** self-hosted (di atas OpenSearch): crawl web & file → pencarian situs/internal | Java / OpenSearch | ✅ Apache-2.0 | 1.141 (**58**) | OpsAgent | 🔸 CADANGAN — jalur "pencarian isi situs desa", tapi Java + OpenSearch = berat |

### 🔎 Catatan RAG (PENTING: hitung service dulu, jangan janji self-host)
- 💾 **Urutan dari paling ringan** (hasil hitung nyata dari file compose): **haiku.rag** = **0 container** (LanceDB tertanam) → **AnythingLLM** = **1 service** → **Open WebUI** = 2 → **Dify** ≈ 10 core → **FastGPT** = 14 → **RAGFlow** = **17** (Elasticsearch + MySQL + MinIO + Redis + NATS + ClickHouse + Jaeger). VPS kita (1,9 GB, available ~200–330 MB) **hanya realistis untuk 2 yang pertama**.
- ⚖️ **Jebakan lisensi ke-9 — "modified Apache 2.0" (fair-code versi platform AI).** **Dify** & **FastGPT** menulis di baris pertama LICENSE: Apache-2.0 **+ syarat**: (a) **dilarang menjalankan sebagai multi-tenant** (1 workspace = 1 tenant) tanpa lisensi komersial tertulis, (b) **dilarang menghapus/mengubah LOGO & copyright di frontend** (`web/`). Jadi kode boleh dipakai, **tapi jangan dijual sebagai layanan ber-label sendiri**.
- ⚖️ **Jebakan lisensi ke-10 — lisensi buatan sendiri dengan AMBANG PENGGUNA.** **Open WebUI** pakai "Open WebUI License": klausul 4 **melarang** menghapus/mengubah branding "Open WebUI" **kecuali** (i) total end-user **≤50 orang dalam 30 hari bergulir**, (ii) ada izin tertulis, atau (iii) punya lisensi enterprise. Untuk klien desa (puluhan user) masih aman, **tapi** jangan jadikan front-end bertanda Webuild untuk ratusan user.
- 📄 **File terms terpisah ≠ pembatas lisensi.** **AnythingLLM** punya `TERMS_SELF_HOSTED.md` — isinya **privasi/telemetri & no-warranty** dan **menegaskan inti = MIT**. Baca dulu, tapi jangan salah klasifikasi seperti `LICENSE_EE.md` / `LICENSING.md` (yang itu memang gerbang komersial).
- 🧩 **GPL masih bisa sembunyi di balik `NOASSERTION`**: `nashsu/llm_wiki` API-nya `NOASSERTION`, file LICENSE = **GPL-3.0**.

**Kesimpulan buat tim:** (1) **pemahaman dokumen desa** → JANGAN mulai dari platform besar; mulai **`haiku.rag`** (MIT, embedded, ada MCP → bisa dicolok ke agen kita) untuk uji cepat "tanya APBDes/proposal"; (2) kalau butuh **UI untuk klien/desa** → **AnythingLLM** (MIT, 1 container, ada widget embed); (3) **jangan** pasang RAGFlow/Dify/FastGPT di VPS ini; (4) nada jualan yang benar: *"FAQ & tanya-jawab dokumen desa, jalan di server sendiri, data tidak ke luar"* — sejalan dengan paket **"situs desa PDP-ready"**.

---

## 🎨 DesignerBot / ContentWriter / SocialAgent — Bahan baku visual BEBAS (ikon, emoji, avatar, font)

> Riset **2026-10-17** — rotasi topik kedua: **design/UI, sudut yang belum ada**. Katalog sudah penuh **ALAT** desain (`designlang`, `Dembrandt`, shadcn, Magic UI), tapi belum pernah mencatat **BAHAN-nya**: aset visual legal buat dipakai di situs klien. Ini pengungkit anti-template paling murah: ganti font + set ikon + ilustrasi, situs langsung tidak terasa "theme beli".
> Semua lisensi diverifikasi dari **file lisensi asli** (bukan `spdx_id`), termasuk file yang mudah terlewat (`LICENSE-GRAPHICS`).

| Nama | URL | Fungsi | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|
| **Lucide** | github.com/lucide-icons/lucide | Toolkit ikon stroke konsisten (dipakai ekosistem shadcn), tree-shakeable, banyak framework | ✅ **ISC** (API bilang `NOASSERTION`!) | 25.082 (60) | DesignerBot + WebBuilder | ✅ **PAKAI** — default ikon UI Webuild |
| **Tabler Icons** | github.com/tabler/tabler-icons | **6.200+ ikon** SVG konsisten (outline & filled) | ✅ MIT | 22.342 (110) | DesignerBot + WebBuilder | ✅ PAKAI — set besar buat ikon fitur/layanan desa |
| **Iconify** | github.com/iconify/iconify | **Satu API/komponen → 243 set ikon** (runtime, SVG on-demand) | ✅ MIT (**framework**) ⚠️ **lisensi per-SET** | 6.366 (24) | WebBuilder + DesignerBot | ✅ PAKAI — **tapi pilih set berlisensi MIT/Apache** (lihat catatan) |
| **Iconoir** | github.com/iconoir-icons/iconoir | Set ikon konsisten (1.500+), React/TS siap pakai | ✅ MIT | 4.584 (28) | DesignerBot | 🔸 CADANGAN |
| **Heroicons** | github.com/tailwindlabs/heroicons | Ikon resmi Tailwind Labs (outline/solid/mini/micro) | ✅ MIT | 23.870 (166) | WebBuilder | ⚠️ CADANGAN — push terakhir 2026-05 (melambat, tapi stabil) |
| **Simple Icons** | github.com/simple-icons/simple-icons | **3.000+ logo merek** (buat tautan sosmed/footer klien) | ✅ **CC0-1.0** (merek tetap milik pemiliknya — jangan seolah endorse) | 26.022 (178) | WebBuilder + SocialAgent | ✅ PAKAI |
| **Material Symbols** | github.com/google/material-design-icons | Set ikon raksasa Google (Material Symbols, variable font) | ✅ Apache-2.0 | 54.120 (**1.800**) | DesignerBot | ✅ CADANGAN — kalau butuh ikon "familiar" & sangat banyak |
| **pqoqubbw/icons** | github.com/pqoqubbw/icons | **Ikon beranimasi** siap tempel (React + motion) — micro-interaction landing | ✅ MIT | 8.214 (**14**) | DesignerBot + MotionAgent | ✅ PAKAI — bikin landing terasa "mahal" tanpa video |
| **Meteocons** | github.com/basmilius/meteocons | Ikon **cuaca** beranimasi tangan (juga buat widget data desa) | ✅ MIT | 1.672 (25) | MotionAgent | 🔸 CADANGAN |
| **react-useanimations / animateicons** | github.com/useAnimations/react-useanimations · github.com/Avijit07x/animateicons | Koleksi ikon beranimasi React (menu, loading, social) | ✅ MIT (keduanya) | 1.248 (10) · 1.261 (5) | WebBuilder | 🔸 CADANGAN |
| **Fontsource** | github.com/fontsource/fontsource | **Self-host font open source lewat npm** (tanpa CDN Google) — variable font, i18n | ✅ MIT (**paketnya**) ⚠️ **font-nya lisensi sendiri** | 6.205 (18) | WebBuilder + DesignerBot | ✅ **PAKAI** — ganti font = cara #1 bikin situs tidak kelihatan template |
| **google-webfonts-helper** | github.com/majodev/google-webfonts-helper | Ambil font Google → **woff/woff2 + CSS siap self-host** (tanpa request ke Google) | ✅ MIT | 13.073 (103) | WebBuilder + OpsAgent | ✅ PAKAI — bonus privasi (sejalan paket "PDP-ready") |
| **Subfont** | github.com/Munter/subfont | **Subsetting font agresif** sesuai teks yang benar-benar dipakai + preload | ✅ MIT | 1.636 (12) | OpsAgent + WebBuilder | ✅ PAKAI — situs desa lebih cepat (font sering jadi beban terberat) |
| **Fluent Emoji** | github.com/microsoft/fluentui-emoji | Set emoji resmi Microsoft (3D/flat) buat konten & ikon | ✅ MIT | 10.166 (65) | SocialAgent + ContentWriter | ✅ PAKAI — emoji legal buat konten sosmed |
| **Noto Emoji** | github.com/googlefonts/noto-emoji | Emoji Noto Google (juga **monokrom**, cocok jadi ikon) | ✅ OFL-1.1 | 5.074 (**119**) | ContentWriter | ✅ CADANGAN |
| **DiceBear** | github.com/dicebear/dicebear | **Generator avatar** (banyak gaya) — buat profil UMKM/warga tanpa upload foto | ✅ MIT (**kode**) ⚠️ **gaya = lisensi masing-masing** | 9.870 (34) | WebBuilder + DesignerBot | ✅ PAKAI — cek `/licenses` per gaya (banyak minta atribusi) |
| **OpenMoji** | github.com/hfg-gmuend/openmoji | Set emoji open source (garis, konsisten) | ⚠️ **CC-BY-SA-4.0** (atribusi **+ share-alike**) | 4.564 (45) | — | 🚫 **HATI-HATI** — buat klien berbayar pakai **Fluent Emoji (MIT)** |
| **Twemoji** | github.com/jdecked/twemoji | Emoji Twitter (dipakai luas) | ⚠️ **kode MIT, GRAFIS CC-BY 4.0** (`LICENSE-GRAPHICS`) | 1.881 (21) | — | ⚠️ atribusi wajib kalau dipakai |

### 🔎 Catatan aset visual (jebakan lisensi ke-8: **lisensi paket ≠ lisensi ISI paket**)
- 🧩 **Repo "katalog aset" harus dicek PER-ITEM.** **Iconify** (framework MIT) mendistribusikan **243 set**: **112 MIT · 52 CC BY 4.0 (wajib atribusi) · 31 Apache-2.0 · 13 OFL · 6 CC BY-SA · 4 GPL · 6 CC0 · 4 ISC** — contoh nyata: set **`solar` = CC BY 4.0**. Cara cek cepat:
  ```bash
  curl -s https://api.iconify.design/collections | python3 -c "import sys,json,collections;d=json.load(sys.stdin);print(len(d));print(collections.Counter((v.get('license') or {}).get('title') for v in d.values()).most_common(8))"
  ```
- 🔤 **Fontsource: paketnya MIT, font-nya tidak.** README-nya sendiri berbunyi: *"Always make sure to read the license for each font you use. Most of the fonts in the collection use the SIL Open Font License, v1.1. Some fonts use the Apache 2 license. The Ubuntu fonts use the Ubuntu Font License v1.0."* → tiap font dicek di `README.md` paketnya. **Ini juga berlaku untuk Google Fonts** (helper-nya MIT, font-nya tetap berlisensi sendiri).
- 🧑🎨 **DiceBear: kode MIT, gaya avatar bergantung pembuatnya** (README: *"The avatar styles are the work of their respective creators and carry their own licenses… many only ask for attribution"*) — banyak gaya populer **CC BY 4.0**.
- 🎨 **Emoji: dua lapis lisensi.** **Twemoji** = kode MIT **+ grafis CC-BY 4.0** (file `LICENSE-GRAPHICS` terpisah!). **OpenMoji** = **CC-BY-SA-4.0** → **share-alike**: turunannya harus berbagi dengan lisensi sama → hindari untuk aset komersial klien; pilih **Fluent Emoji (MIT)** / **Noto Emoji (OFL)**.
- ✅ **ISC & CC0 itu bebas, tapi API-nya bisa bilang `NOASSERTION`** — **Lucide = ISC**, **Simple Icons = CC0-1.0** → jangan simpul "lisensi tak jelas" lalu buang repo-nya.
- 📋 **Praktik aman sekali bikin:** tiap situs klien diberi halaman **`/kredit`** (atau komentar di CSS) yang menyebut aset + lisensinya → atribusi CC BY / OFL / CC0 terpenuhi, urusan legal beres sejak awal. Ini juga argumen jualan ("semua aset legal & bebas royalti").
- 🔍 **Query aset: pakai kata kategori, bukan kata "library".** Yang tajam: `icons+in:name,description+stars:>3000+NOT+awesome`, `animated+icons`, `fonts+self-host`, `emoji+in:name,description`. **`illustration(s)` = zonk** (hasilnya repo *AI illustration skill*, bukan katalog aset) → untuk ilustrasi/pattern, cari **nama proyek langsung** (mis. `openpeeps`, `humaaans`) atau situs katalognya.

---

## 🧪 WebBuilder / OpsAgent — MUTU SITUS KLIEN: performa, aksesibilitas, pencarian, pratinjau sosial

> Riset **2026-10-18** — rotasi topik: **web dev, sudut yang belum ada: MENGUKUR & MENJAMIN MUTU situs** yang kita jual.
> Katalog sudah penuh alat *membuat* situs (template, komponen, token desain, aset, CMS/mutu), tapi **belum punya satu pun alat untuk membuktikan situs kita cepat, aksesibel, dan tak punya tautan mati**. Buat jualan ke desa/pemda, **angka lebih kuat daripada klaim "modern"** — situs desa dibuka dari HP murah & sinyal lemah.
> Semua lisensi dibaca dari **file lisensi asli** (bukan `spdx_id`).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Pagefind** | github.com/Pagefind/pagefind | **Pencarian statis tanpa server**: index dibuat saat build; pengunjung mengunduh hanya potongan index sesuai halaman (hemat kuota), multilingual (termasuk Indonesia), highlight, filter/faceted | Rust (WASM) + JS | ✅ **MIT** (`LICENSE`) | 5.519 (**16**) · 59 commit/60 hari · 88 kontributor | WebBuilder + OpsAgent | ✅ **PAKAI** — situs desa "banyak berita" jadi bisa dicari warga, **tanpa** Elasticsearch/Meilisearch di VPS |
| **astro-pagefind** | github.com/shishkin/astro-pagefind | Integrasi **Pagefind ↔ Astro** (index otomatis saat build + komponen siap pakai) | Astro | ✅ MIT | 567 (3) · push **2026-10-17** | WebBuilder | ✅ PAKAI — jalur "30 menit" masang pencarian di demo Desa Pamekaran |
| **Unlighthouse** | github.com/harlan-zw/unlighthouse | Jalankan **Lighthouse ke SELURUH halaman** situs sekaligus → dashboard + skor per halaman (bukan cuma 1 URL) | Node / Vue / Chromium | ✅ **MIT** | 4.903 (**27**) · 24 commit/60 hari | WebBuilder + OpsAgent | ✅ **PAKAI** (di PC user / sekali-jalan) — ⚠️ butuh Chromium → **jangan** jadi service di VPS 1,9 GB |
| **Lighthouse CI** | github.com/GoogleChrome/lighthouse-ci | Otomatiskan Lighthouse tiap commit/PR + **jaga ambang skor** (build gagal kalau performa turun) | Node (resmi Google) | ✅ Apache-2.0 | 7.113 (**79**) · push 2026-10-17 | OpsAgent + WebBuilder | ✅ PAKAI — pasang di repo situs klien (GitHub) → "skor tak boleh turun" |
| **lychee** | github.com/lycheeverse/lychee | **Pemeriksa tautan mati** super cepat (Rust, async): file lokal, situs live, atau Markdown | Rust (CLI + GitHub Action) | ✅ **MIT ATAU Apache-2.0** (dual: `LICENSE-MIT` + `LICENSE-APACHE`) | 4.017 (**14**) · 45 commit/60 hari · 100 kontributor | OpsAgent + WebBuilder | ✅ **PAKAI** — gerbang wajib sebelum serah-terima situs klien (tautan mati = malu di depan desa); sekalian buat **vault kita** (banyak tautan keluar) |
| **axe-core** | github.com/dequelabs/axe-core | **Mesin uji aksesibilitas** de-facto (dipakai Lighthouse/Playwright/Cypress), 100+ aturan WCAG | JS (npm; browser/Node) | ⚠️ **MPL-2.0** (bukan MIT — copyleft per-FILE) | 7.658 (**173**) · push 2026-10-15 | DesignerBot + WebBuilder | ✅ PAKAI — dipanggil via `axe-playwright` / `cypress-axe` untuk audit situs klien otomatis |
| **pa11y** | github.com/pa11y/pa11y | **CLI audit aksesibilitas** satu perintah (banyak URL, output JSON/HTML) | Node | ⚠️ **LGPL-3.0** | 4.577 (**215**) · push 2026-10-13 | WebBuilder + DesignerBot | ✅ PAKAI sebagai **alat terpisah** (CLI) — LGPL aman selama tak "dikaitkan" jadi library di produk tertutup kita |
| **Takumi** | github.com/kane50613/takumi | **Render gambar OG & PDF dari JSX/HTML/CSS TANPA headless browser** (Rust + binding JS/WASM) → 1200×630 PNG, WebP, animasi | Rust + JS/TS | ✅ **MIT atau Apache-2.0** (dual, README nyebut jelas) | 3.118 (**2**!) · **100 commit/60 hari** · 37 kontributor | WebBuilder + SocialAgent | ⚠️ **UJI DULU** — ⭐ tinggi tapi watchers **2** & muda (created 2025-06); repo ±**333 MB** (jangan full-clone). Unggulan: **tanpa Chromium** → bisa jalan di VPS kecil |
| **Satori** | github.com/vercel/satori | Library Vercel: HTML/CSS → **SVG** (bahan gambar OG), pasangan `resvg`/`sharp` | TypeScript | ⚠️ **MPL-2.0** | 14.098 (**78**) · push 2026-10-16 | WebBuilder | ✅ CADANGAN — paling matang, tapi butuh renderer tambahan & lebih berat; **Next.js sudah punya `next/og` (ImageResponse) bawaan** |
| **Squoosh** | github.com/GoogleChromeLabs/squoosh | Kompres gambar (WebP/AVIF) **di browser** — siapkan foto desa/UMKM sebelum upload | Web app (WASM) | ✅ Apache-2.0 | 26.035 (**251**) | DesignerBot + ContentWriter | ✅ PAKAI (manual, di PC user) — foto 5 MB → ~150 KB = situs ringan di kuota warga |
| **optimizt** | github.com/funbox/optimizt | CLI kompresi gambar (PNG/JPEG/SVG/WebP) | Node | ✅ MIT | 947 (21) · push **2023-10** | — | 🚫 **MATI** — jangan pakai (3 tahun tanpa update); pakai `sharp` (bawaan Astro) atau Squoosh |

### 🔎 Catatan mutu situs (jadikan "kartu mutu" = bahan jualan)
- 🧾 **Bikin "kartu mutu situs" 1 halaman per klien** — bukti, bukan klaim: skor **Lighthouse per halaman (Unlighthouse)** + **0 tautan mati (lychee)** + hasil **pa11y/axe** (aksesibilitas) + ukuran halaman + gambar OG tampil benar. Untuk penawaran ke desa/pemda ini pembeda murah: *"situs Bapak/Ibu kami uji dulu, ini hasilnya."*
- ⚙️ **Bagi beban VPS vs PC user:** semua yang butuh **Chromium** (Unlighthouse, pa11y, axe via browser, Lighthouse CI lokal) itu berat → jalankan **sekali-jalan di PC user / CI GitHub**, bukan service menetap di VPS (RAM ketat). Yang cocok menetap/berulang di VPS: **lychee** (Rust, ringan) & **Pagefind** (index dibuat saat build).
- 🖼️ **Gambar OG otomatis = situs klien ber-"brand" saat dibagikan di WhatsApp/FB** (kanal utama desa). Pilihan hemat RAM: **Takumi** (tanpa browser). Untuk situs Next.js: **`next/og` bawaan** — tak perlu repo tambahan.
- ⚖️ **Lagi-lagi `spdx_id` menyesatkan:** **Satori & axe-core = MPL-2.0** (bukan MIT), **pa11y = LGPL-3.0**, **lychee & Takumi = MIT *ATAU* Apache-2.0 (file lisensinya DUA)**. MPL/LGPL aman dipakai & dijual, **tapi copyleft tingkat file**: kalau **file berlisensi MPL itu kita ubah**, perubahannya wajib dibuka.

---

## 🔗 SocialAgent / SalesAgent — Link-in-bio & Tombol Bagikan (kartu digital UMKM)

> Riset **2026-10-18** — rotasi topik: **social media, sudut yang belum ada: halaman 1-link & tombol bagikan**.
> Katalog sudah punya *penjadwal posting* (Postiz dkk) tapi **belum punya** yang paling sering diminta UMKM: **satu halaman berisi semua tautan** (WA, IG, TikTok, katalog, Maps) — produk mikro yang bisa dijual cepat sekaligus **pintu masuk** ke paket situs.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **LittleLink** | github.com/sethcottle/littlelink | **Template link-in-bio DIY** (HTML/CSS, 100+ tombol merek siap pakai) — "linktree tanpa server", tinggal diedit | HTML / CSS | ✅ **MIT** (`LICENSE.md`) | 3.097 (25) · **0 commit/60 hari** (push 2026-07) | SocialAgent + WebBuilder | ✅ **PAKAI (ambil desain/CSS-nya)** — jalur terbaik: **generate halaman statis Astro sendiri** bergaya LittleLink (nol server, nol AGPL) |
| **LittleLink-Server** | github.com/timothystewart6/littlelink-server | Versi **berjalan**: satu halaman tautan dikonfigurasi dari **environment variable** (tema, avatar, tombol, analytics, health-check) | Next.js / React / TS | ✅ **MIT** (`LICENSE.md`) | 1.154 (12) · 9 commit/60 hari · **compose = 1 container** (`little-link`) | SocialAgent + OpsAgent | ✅ **PAKAI** kalau klien mau ganti tautan sendiri **tanpa** deploy ulang — 1 container ringan |
| **LinkStack** | github.com/LinkStackOrg/LinkStack | **Aplikasi link-in-bio penuh** (mirip Linktree): akun, tema, statistik klik, admin UI | PHP (Laravel) + Docker | ⚠️ **AGPL-3.0** | 3.907 (**31**) · push 2026-10-04 · 441 fork | SocialAgent | ⚠️ **HATI-HATI** — paling lengkap, **tapi AGPL**: kalau kita host & **modifikasi** untuk banyak klien, pengguna jaringan berhak atas kode modifikasinya; butuh PHP + DB di VPS |
| **react-share** | github.com/nygardk/react-share | Tombol bagikan siap pakai untuk React (WA, FB, X, Telegram, email…) + hitungan share | React / TS | ✅ MIT | 2.818 (13) · push 2026-10-12 | WebBuilder + SocialAgent | ✅ PAKAI kalau situsnya Next.js/React |
| **sharer.js** | github.com/ellisonleao/sharer.js | Tombol bagikan **vanilla JS tanpa dependency** (atribut `data-` di HTML) — pas buat Astro | JS (repo 916 KB) | ✅ MIT | 2.096 (48) · push 2026-10-14 | WebBuilder + SocialAgent | ✅ **PAKAI** — paling pas buat situs Astro kita (tanpa framework) |
| **Shareon** | github.com/kytta/shareon | Tombol bagikan **tanpa pelacakan**, bundle <8 KiB, logo resmi | JS / CSS | ✅ MIT | 478 (**2**) | WebBuilder | 🔸 CADANGAN — "ethical & no tracking" nyambung narasi **PDP-ready**, tapi kecil/pemakaian pribadi |
| **BioDrop (dulu LinkFree)** | github.com/EddieHubCommunity/BioDrop | Dulu link-in-bio **paling populer** di GitHub (profil + proyek + event) | Next.js | ✅ MIT | 5.680 (13) | — | 🚫 **JANGAN PAKAI — `archived=true`** (push terakhir **2024-07-01**) walau ⭐ tertinggi di kategori ini |
| **Singlelink** | github.com/singlelink-co/Singlelink | Alternatif Linktree (mono-repo TS) | TypeScript | ⚠️ GPL-3.0 | 585 (11) · push **2023-03** | — | 🚫 SKIP — stale 3 tahun + GPL |

### 🔎 Catatan link-in-bio & bagikan
- 🌟 **Kategori ini bukti lagi: repo ber-⭐ TERTINGGI justru sudah mati.** **BioDrop/LinkFree 5.680⭐ (MIT) = ARCHIVED** → jangan direkomendasi walau namanya paling dikenal; **LittleLink 3.097⭐ = 0 commit/60 hari** → ambil desainnya saja, jangan harap fitur baru. Cek `.archived` + commit 60 hari sebelum rekomendasi.
- 💡 **Cara paling hemat buat klien UMKM: halaman link-in-bio STATIS milik kita** (Astro 1 halaman, data per klien dari JSON) bergaya **LittleLink (MIT)** → nol server, nol AGPL, dan bisa jadi **pintu masuk**: link-in-bio murah → upsell situs + katalog + order WhatsApp. Pakai **LittleLink-Server (MIT, 1 container)** hanya kalau klien wajib bisa ubah tautan sendiri.
- ⚖️ **LinkStack = AGPL-3.0 → pikir dua kali jadi layanan ber-merek kita.** AGPL = copyleft untuk pemakaian **lewat jaringan**: kalau kita modifikasi & host untuk banyak klien, kode modifikasi wajib bisa diakses pengguna. Kalau tetap mau: pakai **apa adanya** (tanpa modifikasi) atau taruh di server klien.
- 📲 **Yang benar-benar dipakai warga/UMKM bukan tombol "bagikan ke X/Twitter", tapi WhatsApp.** Urutan pasang: (1) **WhatsApp** + (2) salin tautan, baru (3) IG/FB. Astro → **sharer.js (MIT)**; Next.js → **react-share (MIT)**.
- 🔍 **Query tajam:** **`linktree alternative in:name,description`** jauh lebih berguna daripada **`link in bio`** (yang terakhir isinya proyek pribadi kecil semua). Buat tombol bagikan: `social share buttons in:name,description` (`social share` saja = plugin WordPress).

---

## 🔀 OpsAgent / RepoScout — LLM Gateway: SATU PINTU ke banyak provider + failover

> Riset **2026-10-19** — rotasi topik: **agentic AI, sudut baru: infrastruktur LLM (gateway/failover)**.
> **Alasan langsung (bukan teoretis):** fallback provider Hermes kita berulang kali rusak — 15 Okt fallback **401** → semua cron gagal; 17 Okt OmoApicall **502**; 18 Okt **401 kunci dicabut**. Katalog sudah punya *proxy AI-native* (`Plano`) & *observability* (`Langfuse/Opik/Logfire`), **tapi belum punya gateway LLM** yang jadi **satu pintu failover + budget + kunci** — yang bisa melayani Hermes **dan** tool/agen lain sekaligus.
> Semua lisensi dibaca dari **file lisensi asli** dan dicek **rekursif** (bukan cuma root).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **LiteLLM** | github.com/BerriAI/litellm | **AI gateway OpenAI-compatible**: satu URL → 100+ provider; **Router retry + fallback antar-deployment**, load balancing, **virtual keys**, **spend tracking per user/proyek**, guardrails, admin UI, callback ke Langfuse/MLflow — dipakai sebagai **SDK Python** atau **server** | Python (SDK + Proxy Server) / Docker | ✅ **MIT** (inti) ⚠️ `enterprise/` = **BerriAI Enterprise License** (komersial; boleh dipakai untuk dev/testing, **produksi butuh langganan**) | 61.504 (**240**) · 100 commit/60d · 100+ kontributor · push 2026-10-18 | OpsAgent | ✅ **REKOMENDASI** — obat langsung masalah fallback kita; ⚠️ `docker-compose.yml` = `litellm` + `db`(Postgres) + `prometheus` (**db & prometheus opsional**); repo **2,5 GB** → jangan full clone |
| **Bifrost** | github.com/maximhq/bifrost | Gateway high-performance: 23+ provider, **automatic failover**, load balancing, semantic caching, **MCP gateway**; satu binary Go / `npx` / Docker | Go | ✅ **Apache-2.0** (`LICENSE`) + `THIRD_PARTY_NOTICES.md` | 8.916 (**35**) · 100 commit/60d · created 2025-03 | OpsAgent | ⚠️ PELAJARI — paling ringan & cepat, tapi rasio ⭐:watchers **255:1** (muda/hype) → uji dulu sebelum jadi satu-satunya pintu |
| **AxonHub** | github.com/looplj/axonhub | Gateway AI all-in-one (Go): "SDK apa pun, model apa pun", **failover bawaan**, log | Go / Docker | ✅ Apache-2.0 (`LICENSE` + `NOTICE`) | 5.367 (**13**) · 100 commit/60d | OpsAgent | ⚠️ CADANGAN — komunitas kecil (subs 13) |
| **Portkey Gateway** | github.com/Portkey-AI/gateway | AI gateway + guardrail, rute ke 1.600+ LLM | TypeScript | ✅ Apache-2.0 | 13.214 · push **2026-05-25** | OpsAgent | ⚠️ CADANGAN — **melambat ±5 bulan** |
| **new-api** | github.com/QuantumNous/new-api | "AI model hub" **multi-tenant**: agregasi & distribusi model + billing | Go | ⚠️ **AGPL-3.0** (`LICENSE` + `NOTICE` + `THIRD-PARTY-LICENSES.md`) | 50.174 (**166**) | OpsAgent | ⚠️ HATI-HATI — AGPL **menyala** kalau kita host untuk banyak klien |
| **Manifest LLM Gateway** | github.com/mnfst/llm-gateway | Gateway + observability untuk agen ("AI agents that don't break") | TypeScript | ✅ MIT (© MNFST, Inc 2026) | 7.589 (**29**) | OpsAgent | 🔸 CADANGAN |
| **RTK** (rust token killer) | github.com/rtk-ai/rtk | Kompresi output bash & trafik API biar agen hemat token (klaim 60–90%) | Rust | ⚠️ **root `LICENSE` = Apache-2.0, TAPI `engine/LICENSE` & `proxy/LICENSE` = BUSL-1.1** | 83.864 (**218**) · push 2026-10-17 · created 2026-01 | OpsAgent | 🚫 **BUKAN fondasi** — jebakan lisensi ke-11: bagian yang berguna (mesin kompresi) **BUSL-1.1**; pakai **Headroom (Apache-2.0)** yang sudah ada di katalog |

### 🔌 Tier "lokal" (fallback offline) — semua ✅ MIT, tapi bukan buat VPS kita
| Repo | ⭐ (subs) | Catatan |
|---|---|---|
| github.com/ollama/ollama | 183.741 (**1.020**) · MIT | Server model lokal paling gampang — **cocok di PC user (Windows)**, bukan VPS |
| github.com/ggml-org/llama.cpp | 131.625 (**868**) · MIT | Mesin inference C/C++ (fondasi banyak alat); bisa CPU-only |
| github.com/mudler/LocalAI | 49.621 (**299**) · MIT | OpenAI-compatible lokal (LLM/vision/voice/image) |
| github.com/mostlygeek/llama-swap | 6.009 (**24**) · MIT | **Tukar model otomatis** di server lokal OpenAI-compatible |

### 🔎 Catatan LLM gateway (kenapa ini penting sekarang)
- 🚑 **Masalah nyata tim kita bukan "kurang model", tapi "satu provider mati = semua cron mati".** Gateway (LiteLLM/Bifrost) memindahkan logika retry/fallback **keluar dari tiap aplikasi** → Hermes, skrip, dan agen lain cukup menunjuk **satu `base_url`**; ganti provider = ubah 1 config, bukan 6 tempat.
- 💾 **Hitung RAM dulu (pelajaran lama masih berlaku).** `LiteLLM` = proses Python (ratusan MB) + Postgres opsional; `Bifrost`/`AxonHub` (Go) jauh lebih ringan. VPS kita saat riset: **RAM 1.930 MB, available cuma 307 MB** → jalankan **tanpa Prometheus & tanpa Postgres** dulu (budget in-memory), atau tunggu **VPS khusus**.
- 🧊 **Jangan tergoda "LLM sendiri di VPS 2 GB"**: semua mesin lokal (ollama/llama.cpp/LocalAI) MIT, tapi model terkecil pun butuh RAM yang **tidak** kita punya (available 307 MB) → taruh di **PC user** kalau mau offline.
- 🧾 **Jebakan lisensi ke-11: SATU repo bisa punya BEBERAPA file lisensi di FOLDER berbeda.** `rtk-ai/rtk` lolos teliti kalau cuma baca root: API bilang **Apache-2.0**, root `LICENSE` = Apache-2.0 penuh — **padahal** `engine/LICENSE` & `proxy/LICENSE` = **BUSL-1.1** (gratis untuk produksi, **tapi dilarang** menawarkan RTK/turunannya ke pihak ketiga sebagai produk/jasa komersial). **Cara deteksi: `git/trees/<branch>?recursive=1 | grep -iE "LICEN|COPYING|TERMS"` — REKURSIF, bukan root saja** (di rtk muncul 3 file: root, `engine/`, `proxy/`).

---

## 📅 WebBuilder / SalesAgent — Booking & Jadwal (layanan desa & UMKM)

> Riset **2026-10-19** — rotasi topik kedua: **web dev, sudut baru: pemesanan/jadwal (booking)**.
> **Kebutuhan nyata:** layanan desa (antre surat/posyandu/konsultasi) & UMKM (salon, bengkel, klinik, rental, kafe) hampir selalu butuh **"pilih tanggal & jam"**. Katalog sudah punya formulir & analitik, **belum punya mesin jadwal**.
> Bonus temuan: **koreksi penting** — repo `calcom/cal.com` sudah **ganti nama & ganti lisensi** (lihat catatan 🚨).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Cal.diy** (Cal.com Community Edition) | github.com/calcom/cal.diy *(dulu `calcom/cal.com`)* | Infrastruktur penjadwalan paling lengkap: tipe event, ketersediaan, kalender, embed, API | Next.js / tRPC / Prisma / TS | ✅ **MIT 100%** — tanpa EE, **tanpa license key** | 49.138 (**222**) · 16 commit/60d · 15.371 fork · repo **1,1 GB** | WebBuilder | ⚠️ PELAJARI — lisensi paling bersih, **tapi** README-nya sendiri: *"strictly recommended for personal, non-production use"* + compose = **5 service** (`database`, `redis`, `calcom`, `calcom-api`, `studio`) → **bukan** untuk VPS 1,9 GB |
| **Easy!Appointments** | github.com/alextselegidis/easyappointments | Penjadwalan janji temu self-hosted: layanan, penyedia, jam kerja, notifikasi email, embed | PHP 8 + MySQL | ⚠️ **GPL-3.0** | 4.444 (**153**) · 1.577 fork · push 2026-10-16 | WebBuilder + SalesAgent | ✅ **REKOMENDASI buat VPS kita** — minimal **3 container** (`php-fpm` + `nginx` + `mysql`; compose dev menambah phpmyadmin/mailpit/baikal/openldap/swagger) → ringan & mapan (sejak 2014). GPL: **jual jasa OK**, jangan tanam kodenya ke produk tertutup |
| **Rallly** | github.com/lukevella/rallly | Penjadwalan **gaya polling** (Doodle): ajukan tanggal → peserta pilih → hasil | Next.js + Postgres | ⚠️ **AGPL-3.0** | 5.310 (**30**) · push 2026-10-18 · compose: `rallly_db` + `rallly_selfhosted` → **2 service** | SocialAgent | ✅ PAKAI (internal/koordinasi) — paling ringan; pas buat **rapat tim & koordinasi desa**; AGPL → jangan jadi layanan ber-brand kita |
| **Thunderbird Appointment** | github.com/thunderbird/appointment | Penjadwalan janji (undang orang memilih slot) — dari tim Mozilla/Thunderbird | Python | ⚠️ MPL-2.0 | 555 (**13**) · push 2026-10-16 | WebBuilder | 🔸 CADANGAN — organisasi besar, MPL = copyleft per-file |
| **Calnode** | github.com/Calnode/calnode | Alternatif Calendly **1 binary Go + SQLite**, API-first | Go | ✅ Apache-2.0 | 119 (**0**) · created 2026-06 · push 2026-10-18 | OpsAgent | ⚠️ UJI DULU — paling ringan & lisensi bersih, tapi komunitas **nol** |
| **Calrs** | github.com/olivierlambert/calrs | Penjadwalan self-host cepat — "seperti Cal.com, tapi Rust" | Rust | ⚠️ AGPL-3.0 | 319 (**4**) · created 2026-03 | OpsAgent | ⚠️ PANTAU — muda |
| **Someday** | github.com/rbbydotdev/someday | Pemilih ketersediaan (Calendly alternative) jalan di **Google Apps Script** → gratis di akun Google | GAS + React/TS | ✅ MIT (`LICENSE.md`; ⚠️ teksnya masih template `[year] [fullname]`) | 1.064 (**1**) · push 2026-07 | WebBuilder | 🔸 CADANGAN — nol server, tapi terikat ekosistem Google |
| **CloudMeet** | github.com/dennisklappe/CloudMeet | Calendly alternative di **Cloudflare free tier** (edge) | TS / Cloudflare | ✅ MIT | 549 (**1**) · push 2026-07 | WebBuilder | 🔸 CADANGAN — subs 1 + 3 bulan tanpa update |
| **django-appointment** | github.com/adamspd/django-appointment | App Django: manajemen jadwal/janji temu | Python / Django | ✅ Apache-2.0 | 281 (**2**) · push 2026-10-13 | WebBuilder | 🔸 CADANGAN — bahan kalau kita bikin modul jadwal sendiri |
| **openresto** | github.com/karanshukla/openresto | Booking meja restoran/kafe self-hosted | — | ✅ MIT | 98 (**1**) | SalesAgent | 🔸 niche (referensi) |

### 🚨 Koreksi katalog (WAJIB dicatat)
- **`calcom/cal.com` → `calcom/cal.diy`, dan lisensinya BERUBAH: AGPL-3.0 → MIT.** Repo lama (di catatan desain kita dulu disebut AGPL + punya `ee/`) sekarang **tidak punya folder `ee/` sama sekali**; file `LICENSE` = MIT; README: *"Cal.diy is the community-driven, fully open-source scheduling platform — a fork of Cal.com with all enterprise/commercial code removed… **100% MIT-licensed with no proprietary Enterprise Edition features**"*. Fitur EE (Teams, Organizations, Insights, Workflows, SSO/SAML) dibuang; yang komersial tetap di Cal.com. **Deteksi:** `gh api repos/calcom/cal.com` membalas `full_name = calcom/cal.diy` (rename, bukan repo baru).
- **`cosscom/coss` (design system Cal.com) juga berubah.** Entri lama kita (10.677⭐, AGPL-3.0) kini **salah URL**: `cosscom/coss` sekarang ⭐**3** (repo kosong/dipakai ulang), yang benar = **`github.com/cosscom/ui`** (10.720⭐, subs 33, **AGPL-3.0**, push 2026-10-18).

### 🔎 Catatan booking/scheduling
- 🔍 **Query `booking`/`scheduling` = BERISIK** (hotel, penerbangan, Gantt chart, Kubernetes scheduler). Yang tajam: **`calendly alternative in:name,description`**, **`appointment+scheduling+in:name,description`**, atau **nama proyek langsung** (`easyappointments`, `rallly`, `cal.com`). `self-hosted+booking+system` hanya menghasilkan proyek <100⭐.
- 💾 **Urutan dari paling ringan buat VPS kita:** **Rallly 2 service** → **Easy!Appointments 3 container (LAMP)** → Calnode 1 binary (komunitas 0) → **Cal.diy 5 service (berat)**. Jangan pasang Cal.diy di VPS 1,9 GB.
- ⚖️ **Lisensi kategori ini "campur":** Cal.diy = **MIT**, Easy!Appointments = **GPL-3.0**, Rallly/Calrs = **AGPL-3.0**, Thunderbird = **MPL-2.0**, Calnode/Someday/CloudMeet/django-appointment = **MIT/Apache**. Aturan tetap: MIT/Apache = bebas; **AGPL menyala saat kita host untuk banyak klien**; GPL = jual jasa boleh, salin kode ke produk tertutup jangan.
- 📄 **Kalimat README "for personal, non-production use" BUKAN batasan lisensi.** Cal.diy tetap **MIT** (boleh dipakai komersial secara hukum) — yang kita catat adalah **risiko kualitas/dukungan**, bukan larangan. Jangan campur "imbauan README" dengan "syarat LICENSE" (beda dengan kasus Dify/Open WebUI yang memang menaruh syarat **di dalam** lisensi).
- 🎯 **Buat Webuild:** kalau klien cuma butuh "pilih jadwal", **paling murah = halaman jadwal statis (Astro) + konfirmasi via WhatsApp/WAHA** — tanpa service tambahan di VPS. Naik ke **Easy!Appointments** kalau butuh multi-penyedia + notifikasi email; **Cal.diy** baru masuk hitungan setelah punya VPS khusus web.

---

## 🎙️ VoiceAgent / RepoScout — Suara Bahasa Indonesia TANPA GPU (pengumuman desa, audio WA, voice-over)

> Riset **2026-10-20** — rotasi topik: **TTS/voice**, sudut yang belum ada: katalog punya mesin suara **butuh GPU + cuma EN/ZH** (voice cloning, studio), **belum punya jalur "suara Indonesia, jalan di CPU, gratis"**.
> **Kebutuhan nyata:** (1) **voice-over Bahasa Indonesia** buat video promosi desa/UMKM tanpa bayar ElevenLabs, (2) **audio pengumuman** yang bisa dibroadcast ke WA grup warga, (3) **"mode baca"** di situs desa (aksesibilitas untuk warga lansia / rendah literasi).
> Semua angka & lisensi diverifikasi hari ini via `gh api` + **file lisensi asli** + `curl` ke HuggingFace. **Suara Indonesia gratis diverifikasi dengan menjalankan `edge-tts --list-voices | grep id-ID`** (bukan asumsi).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **sherpa-onnx** | github.com/k2-fsa/sherpa-onnx | Runtime **CPU-only tanpa GPU**: STT + **TTS** + diarisasi + pemisahan suara; menjalankan model VITS/**piper** (termasuk suara **Indonesia** `csukuangfj/vits-piper-id_ID-news_tts-medium` di HF) | C++ (+ binding Python/JS/Swift/Android) | ✅ **Apache-2.0** (`LICENSE`) | 15.383 (**123**) · **66 commit/60d** · 100 kontributor · push 2026-10-17 | VoiceAgent + OpsAgent | ✅ **REKOMENDASI** — inilah "mesin suara offline" buat kita: **pengganti resmi piper** (repo `rhasspy/piper` **ARCHIVED**, 11.301⭐) & jalan di CPU |
| **Kokoro-FastAPI** | github.com/remsky/Kokoro-FastAPI | Server **OpenAI-compatible `/v1/audio/speech`** untuk TTS: `docker run -p 8880:8880 ghcr.io/remsky/kokoro-fastapi-cpu:latest` (**1 container, CPU**) — bisa dicolok jadi provider TTS custom Hermes | Python / FastAPI / Docker | ✅ **Apache-2.0** (`LICENSE`) | 5.560 (**36**) · **60 commit/60d** · 53 kontributor · push 2026-10-14 | VoiceAgent + OpsAgent | ✅ **PAKAI** — paling praktis buat voice-over konten; ⚠️ **suara Kokoro = en/es/fr/hi/it/ja/pt/zh → TIDAK ada Bahasa Indonesia** (buat desa pakai jalur lain di bawah) |
| **edge-tts** | github.com/rany2/edge-tts | TTS **gratis** lewat layanan Edge Microsoft (tanpa API key) — **2 suara Indonesia terverifikasi**: `id-ID-ArdiNeural` (pria) & `id-ID-GadisNeural` (wanita) + `ms-MY-OsmanNeural`/`Yasmin` | Python (CLI + library) | ⚠️ **LGPL-3.0** | 12.330 (?) · 8 commit/60d · 22 kontributor | VoiceAgent + SocialAgent | ✅ **PAKAI (jalur tercepat hari ini)** — voice-over Indonesia & audio pengumuman WA **sekarang juga**; ⚠️ **butuh internet** (bukan offline) → jangan jadi satu-satunya jalur |
| **ArboTTS** | github.com/ARBO-TEAM/arboTTS | TTS **bilingual Indonesia + Inggris** super ringan: VITS/Kokoro/**Piperlite INT8** (1,55 MB buat ESP32), **inference CPU (klaim RTF 0,025x)**, **API REST kompatibel OpenAI**, demo **WASM jalan di browser (nol server)** | Python / ONNX / WASM | ✅ **MIT** (`LICENSE`, © ARBO-TEAM 2026) | **3** (**0**) · 34 commit/60d · **1 kontributor** · dibuat **2026-10-12** | VoiceAgent | ⚠️ **UJI DULU** — paling pas secara fitur (Indonesia + CPU + browser), **tapi** repo umur 8 hari, ⭐ 3, tim 1 orang, klaim besar → verifikasi kualitas audio dulu sebelum masuk produk klien |
| **kokoro-onnx** | github.com/thewh1teagle/kokoro-onnx | Kokoro-82M via **ONNX Runtime** (CPU) — TTS ringan tanpa PyTorch | Python / ONNX | ✅ **MIT** | 2.792 (18) · **1 commit/60d** · push 2026-09-01 | VoiceAgent | 🔸 CADANGAN — nyaris statis; pakai **Kokoro-FastAPI** kalau mau server |
| **hexgrad/kokoro** (model) | github.com/hexgrad/kokoro | Sumber model **Kokoro-82M** (bobot di HF: **apache-2.0** ✅) — kualitas terbaik di kelasnya (82 juta parameter) | JS/ONNX/model | ✅ Apache-2.0 (kode & bobot) | 9.494 (71) · **0 commit/60d** · push **2025-08-06** | VoiceAgent | ⚠️ **STAGNAN** (14 bulan tanpa commit) & **tanpa suara Indonesia** → pakai bobotnya saja, jangan harap fitur baru |

### 🇮🇩 Suara Indonesia offline (model, bukan kode) — cek lisensinya satu-satu
| Model (HuggingFace) | Catatan | Lisensi |
|---|---|---|
| `rhasspy/piper-voices/id/id_ID/news_tts/medium` | Satu-satunya suara piper Bahasa Indonesia (22,05 kHz, 1 pembicara) — jalan via **sherpa-onnx** | ⚠️ **TIDAK JELAS** — `MODEL_CARD` cuma bilang *"Dataset License: See URL"* (korpus Kaggle Indic TTS) |
| `csukuangfj/vits-piper-id_ID-news_tts-medium` | Salinan siap-pakai untuk sherpa-onnx (dikelola maintainer sherpa-onnx) | ⚠️ sama (turunan voice di atas) |
| `grandhigh/Chatterbox-TTS-Indonesian` | Finetune Chatterbox → Indonesia (±0,5B) — kualitas bagus | ⚠️ perlu **GPU/berat di CPU**; lisensi model harus dibaca di HF |
| `alkhrzmy/qwen3-tts-0.6b-indonesian` · `Wikidepia/indonesian-tts` | Finetune Qwen3-TTS 0,6B & Coqui lama (2022) | ⚠️ bobot besar (CPU lambat) / **Wikidepia = tanpa lisensi** → jangan dipakai komersial |

### 🔎 Catatan voice/TTS Indonesia (kenapa ini penting buat Webuild)
- 🎯 **Urutan paling realistis buat kita (VPS tanpa GPU, RAM ketat):** **edge-tts (id-ID-Ardi/Gadis, gratis, online)** buat mulai hari ini → **sherpa-onnx + voice id_ID** kalau butuh offline & stabil → **Kokoro-FastAPI** buat voice-over bahasa Inggris/pasar luar → **ArboTTS** tinggal diuji (dia satu-satunya yang janji "Indonesia + browser + CPU").
- 🖥️ **"Mode baca" situs desa = fitur murah yang langsung jadi bahan jualan:** tombol 🔊 di tiap artikel/kabar desa. Dua jalur: **(a) Web Speech API bawaan browser** (suara id-ID dari Android/iOS — nol kode baru, nol biaya) atau **(b) audio MP3 yang kita prasetel** pakai edge-tts/sherpa-onnx (kualitas konsisten, bisa diputar berkali-kali, hemat kuota warga). Untuk desa, (b) lebih tahan banting karena **Android murah sering tak punya suara id-ID terpasang**.
- 📻 **Audio pengumuman → WA grup warga** = paket "pengumuman suara" (MP3 dari edge-tts) yang bisa jadi layanan mikro tambahan untuk paket desa; sekalian jalan pintas buat warga yang malas baca teks panjang.
- ⚖️ **Jebakan lisensi ke-12 (baru): "SDK/model RESMI" ≠ berlisensi, dan MODEL SUARA punya lisensi PER-SUARA.** `xendit/xendit-node` (SDK resmi Xendit) **tak punya file LICENSE sama sekali**, sementara `xendit-php/go/python` = **MIT** — jadi satu keluarga SDK pun bisa beda. Untuk suara: lisensi **bukan** di repo piper, tapi di file **`MODEL_CARD` tiap voice** (piper id_ID = *"See URL"* / tidak jelas). **Kokoro = Apache-2.0 termasuk bobotnya** (aman) — tapi tak ada suara Indonesia.
- 🔍 **Query tajam kategori ini:** `text-to-speech in:name,description stars:>1500 pushed:>2025-06-01` (yang muncul: Handy, DeepSpeech, index-tts, sherpa-onnx…) · **`kokoro tts`** · untuk Indonesia **nama bahasa Indonesia jauh lebih berguna daripada kata umum**: `tts indonesian in:name,description` & `indonesian speech` (yang muncul malah dataset deteksi ujaran kebencian → saring manual). Cari **model** di HuggingFace, bukan GitHub (query `https://huggingface.co/api/models?search=indonesian%20tts`).
- 💡 **Keaktifan ≠ ⭐, lagi-lagi:** `hexgrad/kokoro` 9.494⭐ tapi **0 commit/60 hari**, `kokoro-onnx` 1 commit/60d, sementara `Kokoro-FastAPI` (⭐ lebih kecil) **60 commit/60d** → yang dipilih **Kokoro-FastAPI**.

---

## 💳 WebBuilder / SalesAgent — Checkout UMKM Indonesia: QRIS & pembayaran (tanpa biaya gateway)

> Riset **2026-10-20** — rotasi topik kedua: **web dev**, sudut yang belum ada: katalog punya *mesin toko* (Medusa/Saleor/openumkm) & *katalog statis + checkout WhatsApp*, **belum punya bagian yang paling ditanya UMKM: "uangnya masuk bagaimana?"**
> **Kebutuhan nyata:** untuk penjual kecil (warung, katering, olshop rumahan) **jangan** pasang gateway berbunga di VPS kecil — cukup **checkout WhatsApp + QRIS**. Yang dicari: library **QRIS statis → dinamis** (nominal otomatis) + SDK gateway resmi kalau klien naik kelas.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **QRIS Dinamis** | github.com/verssache/qris-dinamis | **Parse / validasi / generate QRIS**: ubah QRIS **statis merchant → dinamis** (nominal + biaya otomatis, NMID tetap) + CLI & API | TypeScript (Vite/React) | ✅ **MIT** (`LICENSE`, © 2020 QRIS Dinamis) | 521 (**1**) · **0 commit/60d** · 1 kontributor · push 2026-04-01 | WebBuilder + SalesAgent | ✅ **PAKAI (referensi utama)** — kode kecil & stabil, persis kebutuhan "warung punya QRIS sendiri"; ⚠️ tak dirawat 6 bulan & subs 1 → **salin logikanya**, jangan berharap fitur baru |
| **qris-static-dynamic-core** | github.com/nurafandito/qris-static-dynamic-core | Inti konversi QRIS statis→dinamis (parser, validator, converter) + 4 fork | TypeScript | ✅ **MIT** (`LICENSE`, © 2026 Nur Afandi) | 44 (**0**) · 1 commit/60d · push 2026-09-15 · repo **21 KB** | WebBuilder | ✅ **PAKAI** — alternatif lebih segar dari `qris-dinamis`, kode ringan (21 KB) buat dipelajari |
| **Midtrans SDK resmi** | github.com/Midtrans/midtrans-nodejs-client | SDK resmi Midtrans untuk **Node/Next.js** (Snap, QRIS, VA, e-wallet) — 422⭐ versi PHP, 142⭐ versi Go juga ada | JS/TS (juga PHP/Go) | ✅ **MIT** (`midtrans-nodejs-client`, `midtrans-php`, `midtrans-go`) | Node **220** (11) · **0 commit/60d** (push 2025-06) · PHP 422⭐ (push 2025-03) | WebBuilder + SalesAgent | ✅ **PAKAI** kalau klien mau gateway sungguhan — API stabil walau SDK melambat 16–19 bulan (⚠️ perhatikan update dependency) |
| **Xendit SDK resmi** | github.com/xendit/xendit-node | SDK resmi Xendit (Invoice, QRIS, VA, disbursement) untuk Node | TypeScript (juga PHP/Go/Python) | ⚠️ **xendit-node = TIDAK ADA file lisensi** (php/go/python = **MIT**) | Node 150 (21) · push 2025-10-01 | WebBuilder | ⚠️ **HATI-HATI** — repo resmi tapi **tanpa lisensi = all rights reserved**; untuk produksi klien pakai **jalur PHP/Go/Python (MIT)** atau **panggil REST API langsung** |
| **pakasir-sdk** | github.com/zeative/pakasir-sdk | Klien API **Pakasir** (gateway lokal ringan, fee kecil, QRIS) | Go | ✅ **MIT** | 24 (3) · push 2026-09-29 | SalesAgent | 🔸 CADANGAN — pihak ketiga tak resmi; cocok buat jualan kecil (digital/UMKM) |
| **ongkir-sdk** | github.com/cakfan/ongkir-sdk | SDK multi-penyedia **ongkos kirim Indonesia** (Biteship, Komship) | TypeScript | ✅ **MIT** | 3 (**0**) · push 2026-08-04 | WebBuilder | 🔸 CADANGAN — kecil/unofficial; kalau butuh: **panggil API RajaOngkir/Biteship langsung** dari Astro API route |
| **go-payment** | github.com/imrenagi/go-payment | Konektor pembayaran Midtrans + Xendit (Go) | Go | ✅ MIT | 406 (7) · push **2023-07** | — | 🚫 **USANG** (3 tahun) — pakai SDK resmi langsung |
| **rajaongkir (kavist)** | github.com/kavist/rajaongkir | Klien API RajaOngkir (PHP) | PHP | ✅ MIT | 131 (3) · push **2022-03** | — | 🚫 **USANG** — referensi saja |
| **gopay/goBiz mutation scrapers** | github.com/ahmadzakiyox/gopay-api-gateaway · github.com/rzkyyds/gobiz-payment-v2 | "Gateway" yang memantau **mutasi GoPay/GoBiz** (auto-konfirmasi pembayaran) | JS/TS | GoPay = tanpa lisensi · gobiz-v2 = MIT | 240 (?) · 34 | — | 🚫 **JANGAN** — menyalahi ToS GoPay/GoBiz & **risiko akun klien diblokir**; ini yang paling ditakutkan merchant |

### 🚨 Yang populer TAPI **tanpa lisensi** (jangan dipakai di produk klien)
| Repo | ⭐ | Masalah |
|---|---|---|
| github.com/idlanyor/qris-api | 78 | `license = NONE` (tidak ada file lisensi) — = *all rights reserved* |
| github.com/Adytm404/qris-dinamis-generator | 65 | tanpa lisensi, push Juli 2025 (web tool) |
| github.com/mmenghancurkan/dynaQRIS | 50 | tanpa lisensi (Python) |
| github.com/Wimboro/qris | 35 | tanpa lisensi |

### 🔎 Catatan checkout UMKM (penting & jujur)
- ✅ **Pola paling hemat buat penjual kecil (nol biaya bulanan):** situs/katalog statis → tombol **"Pesan via WhatsApp"** (pesan otomatis berisi barang+jumlah) → pembeli **scan QRIS** merchant. Kalau merchant sudah punya **QRIS statis**, kita bisa bikin **QRIS dinamis** dengan `qris-dinamis`/`qris-static-dynamic-core` (**MIT**) supaya nominal & pesanan tercatat otomatis — **tanpa MDR tambahan, tanpa daftar merchant baru**.
- ⚖️ **Kejujuran soal legalitas QRIS statis→dinamis:** sampai riset ini **tidak ada aturan Bank Indonesia yang secara eksplisit melarang atau mengizinkan** konversi QRIS statis→dinamis oleh pihak ketiga (yang berubah hanya tag 01/54/63; **NMID merchant tidak diubah** sehingga dana tetap masuk ke rekening merchant yang sama). Karena itu **jangan kita klaim "legal"**: tulis di kontrak/penawaran bahwa **merchant wajib mengonfirmasi ke akuirer/PJSP & bank-nya**; kalau bank melarang → pakai jalur gateway. Yang **jelas dilarang/haram**: meng-*scrape* mutasi GoPay/GoBiz akun klien (blokir akun + ToS).
- 🪜 **Tangga eskalasi pembayaran (dari murah ke mahal):** (1) **transfer/QRIS manual + konfirmasi WA** [nol kode, nol biaya] → (2) **QRIS dinamis otomatis** (`qris-dinamis` MIT) [nol biaya bulanan, ada catatan pesanan] → (3) **Pakasir** (gateway fee kecil, pihak ketiga) → (4) **Midtrans/Xendit SDK resmi** [klien serius: invoice, VA, e-wallet, refund otomatis] → (5) mesin toko penuh (**Medusa MIT**) hanya kalau butuh stok/varian/multi-penjual.
- 🧾 **Ini menjawab utang keputusan `t_2af5e946` (segmen toko UMKM, `ready` sejak 15 Okt):** untuk **mulai jualan sekarang** cukuplah (1)+(2) — **tidak butuh VPS khusus web & tidak butuh keputusan Xendit dulu**; Xendit/Midtrans ditunda sampai ada klien yang benar-benar minta checkout otomatis.
- 🔍 **Query tajam kategori ini:** **`qris in:name,description`** (+ filter `license:mit` atau cek file lisensi!), **`midtrans in:name,description`**, **`xendit in:name,description`**, `payment gateway indonesia` (hasilnya kecil-kecil & sebagian tanpa lisensi). ⚠️ Kata **`qris`** juga menarik **`qrisp`** (pemrograman kuantum), **`qri-io`** (data tooling), dan `rajaongkir` menarik proyek PHP lama → saring manual. **`rajaongkir`/`ongkir` = semua usang (2022–2023)** → untuk ongkir, panggil API langsung.

---

## 🔎 WebBuilder / ContentWriter / SalesAgent — SEO & Keterlihatan (Google + AI search/GEO) buat situs desa & UMKM

> Riset **2026-10-21** — rotasi topik: **web dev**, sudut yang belum ada: katalog punya "mutu situs" (performa, aksesibilitas, pencarian Pagefind, pratinjau sosial) & analitik, **belum punya SEO / keterlihatan** — padahal pertanyaan pertama calon klien desa: *"situsnya bisa muncul di Google nggak? kok warga masih nanya di WA?"*
> Sudut baru kedua: **GEO (Generative Engine Optimization)** — biar desa/UMKM **dikutip AI search** (ChatGPT/Perplexity/Gemini), bukan cuma diindeks Google. Belum ada pesaing lokal yang menawarkan ini.
> Semua ⭐/subs/lisensi diverifikasi via `gh api` + **baca file lisensi asli** (`curl raw.githubusercontent`), keaktifan = **commit 60 hari + kontributor**.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **OpenSEO** | github.com/every-app/open-seo | Alternatif open-source **Semrush/Ahrefs**: riset kata kunci, rank tracking, backlink, audit situs, **AI visibility**; punya **MCP server + agent skills** (README menyebut **Claude Code, OpenClaw, Hermes**) | TypeScript / Docker | ✅ **MIT** (`LICENSE`, © 2026 Ben Senescu) | 24.309 (**74**) · **100 commit/60d** · 20 kontributor · 3.274 fork · push 2026-10-20 · repo 30,7 MB | WebBuilder + ContentWriter + RepoScout | ✅ **PAKAI (internal)** — **1 container** (`compose.yaml` → `ghcr.io/every-app/open-seo:latest`, port `127.0.0.1:3001`); ⚠️ **wajib `DATAFORSEO_API_KEY` (API BERBAYAR pay-as-you-go)** = kode MIT **tapi datanya tidak gratis**; hosted resmi $10/bln → jangan bilang "gratis" ke klien |
| **Claude SEO** | github.com/AgriciDaniel/claude-seo | **Skill SEO paling lengkap**: 26 sub-skill + 19 sub-agen paralel — technical SEO, E-E-A-T, **Schema.org**, GEO/AI search, local SEO, e-commerce, i18n; tiap audit keluar **rencana aksi berprioritas + skor 0–100** | Python (Claude Code skill) | ✅ **MIT** (root **dan** tiap `skills/*/LICENSE.txt` + `extensions/*/LICENSE.txt` = MIT) | 19.469 (**163**) · **100 commit/60d** · 30 kontributor · push 2026-10-04 · repo 7,5 MB | ContentWriter + SalesAgent + RepoScout | ✅ **PELAJARI/ADAPTASI** — persis kebutuhan "kartu mutu situs" kita; ⚠️ format Claude Code (`~/.claude/skills/`, perintah `/seo`) → **perlu porting** ke skill Hermes |
| **geo-seo-claude** | github.com/zubair-trabzada/geo-seo-claude | Skill **GEO-first** (AI search optimization): biar situs **dikutip model AI** (ChatGPT/Perplexity/Gemini) — citability, entitas, kutipan sumber | Python (Claude Code skill) | ✅ **MIT** (`LICENSE`, © 2026 Zubair Trabzada) | 11.128 (**80**) · **60 commit/60d** · 25 kontributor · push 2026-10-20 · repo **353 KB** | ContentWriter + RepoScout | ✅ **PAKAI** (pelengkap) — teringan & paling khusus; tetap perlu porting skill |
| **llms.txt** | github.com/AnswerDotAI/llms-txt | Proposal file **`/llms.txt`** di root situs supaya **LLM paham isi situs** (peta konten versi ringkas buat model AI) — spec + notebook + contoh | Jupyter Notebook / Markdown | ✅ **Apache-2.0** | 2.665 (**42**) · push 2026-09-24 | WebBuilder + ContentWriter | ✅ **PAKAI** — pasang `llms.txt` di situs desa = **5 menit, nol biaya**, langsung jadi nilai jual "situs yang siap AI search" |
| **astro-paper v6.1.0** | github.com/satnaing/astro-paper | Starter **blog markdown** minimal, aksesibel & SEO-friendly (kabar desa, artikel UMKM) | **Astro 7 + Tailwind 4** | ✅ **MIT** | 5.138 (**24**) · push 2026-10-18 · 1.117 fork | WebBuilder | ✅ **PAKAI** — stack **sama** dengan kita; basis "kabar desa" yang ringan (bandingkan tema WordPress 2–4 MB) |
| **next-seo** | github.com/garmeeh/next-seo | Plugin SEO Next.js: meta tag, Open Graph, **JSON-LD** | TypeScript / Next.js | ✅ **MIT** | 8.529 (**29**) · push 2026-07-29 (≈3 bln) | WebBuilder | 🔸 CADANGAN — App Router sekarang punya **Metadata API bawaan**; hanya perlu kalau klien pakai Pages Router |
| **next-sitemap** | github.com/iamvishnusankar/next-sitemap | Generate `sitemap.xml` + `robots.txt` buat Next.js | TypeScript | ✅ **MIT** | 3.747 (**6**) · push 2026-05-13 | WebBuilder | 🔸 CADANGAN — untuk **Astro sudah ada `@astrojs/sitemap`** bawaan |
| **Publii** | github.com/GetPublii/Publii | CMS statis **desktop** (Windows) yang SEO- & privasi-focused: klien ngedit sendiri, output HTML statis, tanpa server | HTML/C++/Electron | ⚠️ **GPL-3.0** | 7.348 (**74**) · push 2026-10-19 | WebBuilder + OpsAgent | 🔸 CADANGAN — cocok buat klien yang tak mau bayar hosting dinamis; **GPL: jual jasa boleh, jangan tanam kodenya ke produk tertutup** |

### 🔎 Catatan SEO/GEO (penting buat jualan & prioritas PDP-ready)
- 🎯 **Urutan paling hemat buat Webuild (nol biaya dulu):** (1) **teknis dasar yang bisa kita tulis sendiri** — `sitemap.xml` + `robots.txt` + canonical + **JSON-LD `LocalBusiness`/`GovernmentOrganization`** + Open Graph + halaman per layanan (ini yang sebenarnya menentukan; semua bisa di Astro/Next); (2) **`llms.txt`** (5 menit) → situs siap AI search; (3) **audit berulang** pakai (adaptasi) **claude-seo / geo-seo-claude** → hasilkan "kartu mutu situs" bertema SEO; (4) **OpenSEO** baru kalau kita butuh **data** pangsa kata kunci/backlink — **ingat: butuh kunci DataForSEO berbayar**.
- 📌 **Halaman per-layanan > halaman profil desa.** Warga mencari *"syarat akta kelahiran desa X"*, *"jam layanan posyandu"* → satu URL per pertanyaan; ini yang bikin situs benar-benar berguna (dan sesudah 16 Jan 2027, halaman layanan juga wajib mencantumkan **dasar hukum + alur pengaduan**).
- 🆕 **GEO = sudut jualan yang belum ada pesaing lokalnya:** uji sendiri — tanya AI *"bagaimana cara mengurus surat pindah di Desa X?"*; kalau jawabannya "hubungi kantor desa", di situ peluangnya. Bukti ke klien: **kutipan AI**, bukan cuma *ranking* Google.
- ⚖️ **Pola "kode MIT + DATA dari API berbayar" (bukan jebakan, tapi wajib jujur):** OpenSEO README: *"Bring your own DataForSEO API key and pay only for what you use"* + hosted $10/bln → jangan pernah bilang "gratis tanpa biaya" ke klien; sebut sebagai **"biaya data per pemakaian"**.
- 🔁 **Skill pack Claude Code ≠ skill Hermes:** claude-seo & geo-seo-claude menyebut `~/.claude/skills/` + perintah `/seo` → **perlu porting** ke format skill Hermes (frontmatter `name`/`description`). **Nilai tertinggi tetap repo yang menyebut "Hermes" di README-nya** — hari ini: **OpenSEO** (MCP + skills, nol porting).
- 🔍 **Query tajam kategori ini:** `seo in:name,description stars:>1500 pushed:>2025-06-01 NOT+awesome` (memunculkan gelombang **skill SEO** baru 2026) · `sitemap generator in:name,description` · **`llms.txt in:name,description`** · atau nama proyek langsung (`open-seo`, `next-seo`, `next-sitemap`, `astro-paper`, `publii`). Kata `seo` saja (tanpa filter) menarik blog-spam & repositori kosong.
- 📈 **⭐ besar di kategori skill SEO = masih wajar** (bukan star-farm): `open-seo` 24,3k⭐ tapi **100 commit/60d + 20 kontributor**, `claude-seo` 19,5k⭐ / 163 subs / 30 kontributor, `geo-seo` 11,1k⭐ / 80 subs → **tulis "muda & hype-driven, uji dulu", bukan "star-farm"**; yang **paling dicurigai** justru repo lama ⭐ besar **tanpa commit** (lihat pelajaran `WOW.js` di seksi motion).

---

## 🎬 DesignerBot / WebBuilder / MotionAgent — Animasi & Motion buat situs ANTI-TEMPLATE (dan 2 jebakan lisensi baru)

> Riset **2026-10-21** — rotasi topik: **design/UI**, sudut yang belum ada: katalog punya *komponen beranimasi siap pakai* (Magic UI, Cult UI, animate-ui, tsParticles) & *video programmatic*, **belum punya lapisan mesin animasi** (yang dipilih saat butuh gerak halus, scroll effect, atau transisi antar halaman).
> **Kebutuhan nyata:** membuat situs klien terasa "mahal & tidak seperti theme beli" — tanpa mengorbankan syarat kita: **ringan (<300 KB), skor Lighthouse tinggi, aksesibel**.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Motion** (dulu *Framer Motion*) | github.com/motiondivision/motion | Mesin animasi standar de-facto untuk React/JS: spring, layout animation, gesture/drag, scroll-linked, exit animation | JS/TS (React, Vue, vanilla) | ✅ **MIT** | 34.393 (**126**) · **100 commit/60d** · 100 kontributor · push 2026-10-20 | WebBuilder + DesignerBot + MotionAgent | ✅ **PAKAI** (paling lengkap) — ⚠️ **repo 1,63 GB** (monorepo) → **jangan di-clone**, pasang lewat npm `motion` |
| **Lenis** | github.com/darkroomengineering/lenis | **Smooth scroll** sangat ringan (<4 KB) — efek "premium" yang paling kelihatan bedanya di situs jasa | JS/TS | ✅ **MIT** | 16.752 (**66**) · 7 commit/60d · push 2026-10-18 | WebBuilder + DesignerBot | ✅ **PAKAI** — ⚠️ **URL lama `studio-freight/lenis` sekarang 404** (pindah org; verifikasi ulang kalau baca catatan lama) |
| **AutoAnimate** | github.com/formkit/auto-animate | Animasi **otomatis satu baris**: list/accordion/DOM insert bergerak sendiri — **paling murah buat UMKM/desa** (tak perlu nulis keyframe) | JS/TS (framework-agnostic, ada wrapper React/Vue) | ✅ **MIT** | 13.935 (**33**) · ⚠️ **0 commit/60d** · push 2026-07-10 | WebBuilder | ✅ PAKAI — kode kecil & stabil; ⚠️ nyaris tanpa perawatan (anggap "selesai", cek kompatibilitas sendiri) |
| ⚠️ **GSAP** | github.com/greensock/GSAP | Toolkit animasi paling tua & paling kuat (timeline, ScrollTrigger, morph SVG) | JS | ⚠️ **BUKAN open source** — **repo TANPA file lisensi**; lisensinya di **halaman web vendor**: *"Standard No Charge GSAP License"* (Webflow) | 29.537 (**424**) · push 2026-04-13 (≈6 bln) | WebBuilder + MotionAgent | ⚠️ **HATI-HATI (jebakan ke-13)** — boleh **komersial & "klien bayar sekali ke kita" itu OK**, **TAPI** (a) dilarang kalau **end-user dikenakan biaya akses/penggunaan**, (b) ada **"Prohibited Uses"**: jangan dipakai di **tool builder animasi no-code** yang bersaing dengan Webflow → butuh lisensi Business Club. **Untuk situs klien: boleh. Untuk produk platform/langganan Webuild: jangan.** |
| 🚫 **WOW.js** | github.com/mattdelacdev/WOW *(dulu `matthieua/WOW`)* | Reveal CSS saat scroll — masih sering direkomendasikan blog "animasi scroll" | JS | 🚫 **TANPA file LICENSE — README menyatakan DUA lisensi: GPLv3 (open source) ATAU lisensi komersial berbayar** (uplabs) untuk kode proprietary | 9.891 (**277**) · **0 commit/60d** (push **2024-06**) | — | 🚫 **JANGAN dipakai** di situs klien (kode kita tertutup = butuh lisensi berbayar / wajib GPL-kan seluruh situs). **Jebakan ke-14** — alternatif MIT: AutoAnimate / Motion / CSS native |
| 🚫 **lax.js** | github.com/alexfoxy/lax.js | Animasi scroll ringan (<4 KB) | JS | ✅ MIT | 10.463 (**2**) · **ARCHIVED** (push 2025-05) | — | 🚫 **MATI** — jangan (arsip + watchers 2) |
| **Nol-JS (bawaan browser)** | MDN: *scroll-driven animations* + *View Transitions API*; Astro punya `<ClientRouter />`/View Transitions bawaan | `animation-timeline: view()` (reveal saat scroll), `@view-transition` (transisi antar halaman) | CSS + HTML | ✅ Gratis (standar web) | — | WebBuilder | ✅ **PAKAI** — nol dependency, nol bundle JS; **wajib pasang `@media (prefers-reduced-motion: reduce)`**. Ini pilihan default kita sebelum tambah library |

### 🔎 Catatan motion (prinsip kerja, bukan cuma daftar repo)
- 🎯 **Animasi = bumbu, bukan menu.** Urutan yang kita pakai: **(1) CSS native** (view transitions / scroll-driven, 0 KB) → **(2) AutoAnimate** (1 baris, untuk list/akordeon) → **(3) Motion** (kalau butuh gesture/spring/layout) → **(4) Lenis** (kalau klien minta "terasa mewah") → **jangan** GSAP/WOW untuk produk tertutup.
- ♿ **`prefers-reduced-motion` wajib** (klien desa/pemerintah = aksesibilitas) + animasi berlebih **menjatuhkan Core Web Vitals** → bertentangan dengan janji jualan kita "situs <300 KB". Sertakan di "kartu mutu situs": bundle JS total + skor Lighthouse.
- 🔍 **Query `scroll animation in:name,description stars:>1000` = JELEK** — hasilnya iOS/Android/Unity (`JazzHands`, `DiscreteScrollView`, `Gemini`, `FancyScrollView`, `ticker`, `hellocharts-android`), bukan web. Pakai **nama proyek langsung** (`motion`, `lenis`, `auto-animate`, `gsap`) atau kata spesifik: `view transitions`, `web animations`, `smooth scroll`.
- 📉 **⭐ besar ≠ hidup ≠ boleh dipakai:** kategori motion hari ini melahirkan **dua jebakan sekaligus** — `WOW.js` 9.891⭐ (GPL/berbayar, 0 commit/60d, & **repo hasil rename** dari `matthieua/WOW`) dan `lax.js` 10.463⭐ (MIT **tapi ARCHIVED**). Sementara yang ⭐ lebih kecil (`AutoAnimate` 13,9k) justru MIT penuh.
- 🧾 **Jebakan lisensi ke-13 (GSAP) — "gratis" versi vendor ≠ open source:** `greensock/GSAP` **tak punya file LICENSE sama sekali** (`spdx_id=null`) & README berteriak *"GSAP is FREE… 100% FREE, even for commercial use"*, padahal lisensinya **hanya ada di halaman web** (`gsap.com/standard-license`). Aturan: kalau repo **tanpa file lisensi** tapi README bilang "free" → **cari halaman lisensi vendor** dan baca **"Prohibited Uses"**-nya; jangan simpul MIT.
- 🧾 **Jebakan lisensi ke-14 (WOW.js) — "GPL ATAU bayar":** README-nya menawarkan **GPLv3** untuk proyek open source **atau beli lisensi komersial** supaya kode tetap proprietary → untuk jasa kita (situs klien tertutup) artinya **wajib beli** atau tinggalkan. Deteksi: repo ⭐ ribuan **tanpa file LICENSE** + README memuat kata *commercial license*.
- 🔀 **Pindah org ≠ selalu redirect:** `studio-freight/lenis` sekarang **404** (repo pindah ke `darkroomengineering/lenis`) — jadi **404 bisa berarti "pindah", bukan "hilang"**; verifikasi lewat pencarian nama baru sebelum membuang catatan lama.

---

## 🧩 DesignerBot / WebBuilder — POLA, TEKSTUR & DEKORASI (latar anti-template, slider, ikon pembayaran)

> Riset **2026-10-22** — rotasi topik: **design/UI**, sudut yang belum ada. Katalog punya **aset** (ikon/font/emoji, 10-17) & **alat token desain** (designlang/Dembrandt, 10-10), **belum punya lapisan POLA/LATAR/DEKORASI** — justru inilah yang bikin situs terasa "dibeli" (gradien ungu default, hero tanpa tekstur). Sekaligus menutup celah yang kita catat sendiri 17 Okt.
> Semua lisensi dibaca dari **file lisensi asli** (bukan `spdx_id`); dua di antaranya **berubah/tidak seperti dugaan** (lihat jebakan ke-15 & ke-16).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **css-doodle** | github.com/css-doodle/css-doodle | **Web component seni visual** (CSS generative): tulis 3 baris → pola/latar unik & tak bisa dibeli sebagai tema | JS / Web Component | ✅ **MIT** (`LICENSE`) | 6.067 (**48**) · **100 commit/60d** · push 2026-10-20 | DesignerBot + WebBuilder | ✅ **PAKAI** — bikin "signature pattern" per klien (mis. pola dari motif/logo desa), nol gambar berat |
| **Embla Carousel** | github.com/davidjerleke/embla-carousel | **Slider/carousel ringan & presisi** — vanilla / React / Vue / **Astro** | TypeScript (framework-agnostic) | ✅ **MIT** (`LICENSE`, © David Jerleke) | 8.455 (24) · 14 commit/60d · push 2026-10-17 | WebBuilder + DesignerBot | ✅ **PAKAI** — testimoni, galeri UMKM, sorotan potensi desa. Katalog sebelumnya **belum punya komponen slider** (⚠️ default branch `master`, bukan `main`) |
| **PatternCraft** | github.com/megh-bari/pattern-craft | **300+ latar pola & gradien** siap copy-paste (Tailwind/CSS) — dipakai lewat website-nya | Tailwind / CSS | ✅ **MIT** (`LICENSE`, © 2025 Megh Bari) | 3.088 (**10**) · 4 commit/60d · push 2026-09-02 · ⚠️ repo **166 MB** | DesignerBot + WebBuilder | ✅ **PAKAI** — **jangan clone**; salin snippet dari patterncraft.store |
| **DoodleCSS** | github.com/chr15m/DoodleCSS | Tema HTML/CSS **"hand-drawn"** (semua elemen terlihat digambar tangan) | CSS | ✅ **MIT** (`LICENSE`) | 1.211 (5) · push 2026-04-27 | DesignerBot | ✅ **PAKAI (niche)** — penangkal "kelihatan template" paling ekstrem; cocok UMKM kuliner/anak/agenda acara, **bukan** untuk situs pemerintah |
| **Open Doodles (React port)** | github.com/lunahq/react-open-doodles | Ilustrasi doodle (160+ elemen manusia/objek) sebagai komponen | React / SVG | ✅ **kode MIT** (`LICENSE`) + **seni = CC0** (opendoodles.com) | 81 (2) · push 2022-12 | DesignerBot + ContentWriter | ✅ **PAKAI** — **jalur ilustrasi paling aman** yang benar-benar ada di GitHub (kode MIT + aset CC0, tanpa share-alike) |
| **Payment icons (Aaron Fagan)** | github.com/aaronfagan/svg-credit-card-payment-icons | **80 ikon kartu/pembayaran, 6 gaya** (SVG) — buat halaman checkout | SVG / CSS | ✅ **Apache-2.0** (`LICENSE`) | 641 (8) · 234 fork · push 2026-04-28 | WebBuilder + SalesAgent | ✅ **PAKAI** — nyambung ke riset checkout QRIS (10-20): halaman bayar UMKM langsung terlihat "resmi". ⚠️ **logo merek = trademark pemiliknya** → jangan dibikin seolah endorse/kerja sama |
| **geopattern** | github.com/btmills/geopattern | **Pola SVG generatif dari sebuah string** (nama desa → pola identitas) | JS | ✅ MIT | 1.843 (35) · push **2021-05** | DesignerBot | 🔸 CADANGAN — kode kecil & selesai, tapi 5 tahun tanpa update |
| **svelte-svg-patterns** | github.com/catchspider2002/svelte-svg-patterns | Pembuat **pola seamless SVG** sebagai latar/header | Svelte / SVG | ✅ MIT | 747 (6) · push 2024-09 | DesignerBot | 🔸 CADANGAN |
| **Trianglify** | github.com/qrohlf/trianglify | Latar **seni segitiga generatif** (dulu populer banget) | JS | ⚠️ **GPL-3.0** | 10.084 (**161**) · push 2025-05 | — | ⚠️ **HATI-HATI** — GPL-3: dipakai di situs klien tertutup berisiko copyleft → pakai **css-doodle/geopattern (MIT)** sebagai gantinya |
| 🚫 **CSS.gg** | github.com/astrit/css.gg | 700+ ikon CSS/SVG (dulu alternatif ikon favorit) | CSS / SVG | 🚫 **BUKAN MIT LAGI sejak v2.1.2** — lisensi kustom: atribusi wajib + **dilarang bikin karya turunan** + **komersial butuh izin tertulis** | 10.058 (**109**) · push 2024-08 | — | 🚫 **JANGAN PAKAI di klien** (jebakan ke-15). Ganti: **Lucide (ISC) / Tabler (MIT)** yang sudah di katalog |
| ⚠️ **Mega Doodles Pack** | github.com/MariaLetta/mega-doodles-pack | 160+ elemen doodle vektor cantik (SVG/PNG) buat sosmed & presentasi | SVG / PNG | ⚠️ **CC BY-SA 4.0** (README) — repo **tanpa file lisensi** | 586 (14) · **push 2019** | — | ⚠️ **HINDARI untuk klien berbayar** — **share-alike**: turunannya wajib berlisensi sama (sekelas masalah OpenMoji). Ambil **Open Doodles (CC0)** |
| **alohe/avatars** | github.com/alohe/avatars | Kumpulan **foto avatar placeholder** siap pakai (CDN jsDelivr) | PNG | ✅ file `LICENCE` = MIT | 500 (2) · 2.018 KB · push 2026-09-21 | DesignerBot | ⚠️ PELAJARI — README **tidak menyebut sumber/kredit** gambar-nya & isinya mengacu ke gaya pihak ketiga (DiceBear dkk.) → untuk kepastian pakai **DiceBear** (sudah di katalog, lisensi per-gaya) |
| 🚫 pattern.css | github.com/bansal/pattern.css | Latar pola CSS-only (3.900⭐, sering direkomendasikan) | CSS | ⚠️ **README menulis "License: MIT" TAPI tanpa file LICENSE** | 3.923 (38) · **0 commit/60d** (push 2022) | — | 🔸 referensi saja — kalau nimbrung ke produk, catat dasar lisensinya dari README (pola jebakan ke-10: izin ada di luar file) |

### 🔎 Catatan pola/tekstur (cara pakai & pelajaran)
- 🎨 **Urutan hemat buat Webuild:** **(1) css-doodle / pola CSS/SVG kita sendiri** (0 KB gambar, bisa dibuat "milik klien") → **(2) PatternCraft** (snippet siap tempel kalau butuh cepat) → **(3) 1 ilustrasi Open Doodles (CC0)** sebagai penyeimbang teks → **(4) Embla** kalau ada galeri/testimoni. Latar **jangan** berupa gambar besar: pola CSS/SVG aman untuk kuota warga & skor Lighthouse.
- 🧾 **Jebakan lisensi ke-15 — lisensi bisa DIPERKETAT di versi baru (dan `spdx_id` tidak tahu).** `astrit/css.gg`: API bilang `NOASSERTION`; file `LICENSE.md` dibuka → *"The previous versions prior to **2.1.2** … are licensed under the MIT License. **This license applies from version 2.1.2**"*, dan isi lisensi baru itu: **Allowed Uses = personal, non-commercial**; *"Any commercial use requires explicit permission"*; larangan membuat karya turunan. **Cara deteksi: kalau file lisensi memuat frasa "previous versions … MIT" → versi baru BUKAN MIT.** (Beda dari Lucide/Simple Icons yang cuma salah baca `spdx_id`.)
- 🔍 **Query `illustrations`/`illustration` = tetap zonk** (dikonfirmasi 2×: hasilnya repo **skill AI pembuat ilustrasi** seperti `ian-xiaohei-illustrations` 12,7k⭐, `awesome-gpt-image-2`, atau proyek tak nyambung). **Kesimpulan jujur: katalog aset ilustrasi legal TIDAK ada di GitHub** — ada di situs masing-masing (opendoodles.com = CC0, unDraw = MIT-style); di GitHub hanya **port**-nya. Query yang berguna justru **nama proyek**: `open-doodles`, `pattern.css`, `css-doodle`, `DoodleCSS`, `embla-carousel`.
- 🖼️ **Halaman kredit tetap wajib** (aturan 17 Okt): setiap aset (pola, ikon, ilustrasi, avatar, logo pembayaran) dicatat di `/kredit` atau komentar CSS → atribusi CC BY / OFL / Apache terpenuhi, dan jadi bahan jualan "semua aset legal & bebas royalti".

---

## 📣 SocialAgent / ContentWriter — Penjadwal & AGEN SOSMED (jawaban untuk "kenapa Postiz belum ada di katalog")

> Riset **2026-10-22** — rotasi topik: **social media**, sudut yang belum ada. Katalog punya penjadwal **kecil** (brightbean/trypost/cogsend/Post4U, 10-08) & link-in-bio (10-18) — **belum punya dua pemain yang sebenarnya dipakai orang**: **Postiz** (terus disebut sebagai pembanding, tapi tak pernah dicatat) & **Mixpost**, plus **agen sosmed** yang menulis/menjadwalkan sendiri.
> Ini juga menutup celah: SocialAgent butuh **mesin**, bukan cuma tombol bagikan.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Postiz** | github.com/gitroomhq/postiz-app | Penjadwal sosmed "**agentic**" paling besar di GitHub: kalender, multi-platform, analitik, tim, approval | Next.js / NestJS / Prisma + Docker | ⚠️ **AGPL-3.0** (`LICENSE`, teks AGPL standar, tanpa syarat tambahan) | 37.537 (**137**) · **100 commit/60d** · **7.318 fork** · push 2026-10-21 | SocialAgent + OpsAgent | ⚠️ **PELAJARI (bukan di VPS ini)** — README-nya menampilkan **logo agen AI yang didukung: ChatGPT · Claude · Claude Code · Codex · Cursor · OpenClaw · + Hermes Agent** (`postiz.com/hermes`) → **integrasi nol-porting** ke tim kita. ⚠️ `docker-compose.yaml` = **9 service** (`postiz`, `postgres`, `redis`, `spotlight`, `temporal` + `elasticsearch` + `postgresql` + `admin-tools` + `ui`) → **berat**; ⚠️ AGPL menyala kalau kita host untuk banyak klien |
| **Mixpost** | github.com/inovector/mixpost | Penjadwal + **analitik engagement** self-host (kalender konten, akun tim, lintas platform) | Laravel / PHP + DB | ✅ **MIT** (`LICENSE.md`, © Inovector) — ⚠️ **tapi ini versi LITE dari "Mixpost Pro" yang komersial** | 3.845 (**34**) · 582 fork · push **2026-03-16** (≈7 bln, melambat) | SocialAgent | ✅ **REKOMENDASI (kalau butuh mesin sendiri)** — lisensi paling bersih di kategori ini & paling ringan; ⚠️ tanpa `docker-compose` (Laravel + DB + queue worker, dipasang manual di server klien) + baca batas Lite vs Pro |
| **Social Media Agent (LangChain)** | github.com/langchain-ai/social-media-agent | **Agen resmi LangChain**: ambil 1 URL → tulis draf post **X/LinkedIn** → **human-in-the-loop** (Slack: setuju/tolak/ubah) → jadwalkan via cron | TypeScript / **LangGraph** | ✅ **MIT** (`LICENSE`, © LangChain) | 2.926 (26) · **74 commit/60d** · push 2026-10-21 | SocialAgent + ContentWriter | ✅ **PELAJARI/PAKAI** — cetak biru "agen yang menulis & menjadwalkan sendiri"; ⚠️ butuh Supabase + Slack + kredensial X/LinkedIn |
| **YouTube Automation Agent** | github.com/darkzOGx/youtube-automation-agent | **Agen otonom channel YouTube ujung-ke-ujung**: riset tren → skrip → narasi → visual → **render MP4** → judul/deskripsi/tag → jadwal → belajar dari analytics + komentar; ada *Shorts Repurposing Studio* (1 video → 3 klip 9:16) | Node.js + FFmpeg (UI dashboard) | ✅ **MIT** (`LICENSE`) | 4.513 (**72**) · 16 commit/60d · push 2026-10-20 · repo 1,3 MB | MotionAgent + SocialAgent + ContentWriter | ✅ **PELAJARI** — paling dekat dengan "pabrik konten" tim kita; **jalan di mesin sendiri + API key sendiri**, ada **mode slideshow lokal (gratis)**; 8 provider teks / 5 penyedia video AI ⚠️ biaya kredit bisa naik → pakai default lokal dulu |
| **AI Marketing Suite (Claude)** | github.com/zubair-trabzada/ai-marketing-claude | 15 **skill marketing** (copywriting, email, SEO, riset kompetitor, analisis) dgn sub-agen paralel | Markdown (Claude Code skill) | ✅ **MIT** | 2.777 (**37**) · **0 commit/60d** (push **2026-03-02**) · repo 132 KB | ContentWriter + SalesAgent | ⚠️ **SNAPSHOT** — isi menarik (satu penulis dgn geo-seo-claude) tapi **tak dirawat sejak Maret** & format Claude Code → perlu porting; jangan jadi fondasi |
| **claude-youtube** | github.com/AgriciDaniel/claude-youtube | Skill Claude Code buat kreator YouTube (audit channel, SEO video, skrip) | Python skill | ✅ MIT | 504 (4) · push 2026-04-10 | ContentWriter | 🔸 CADANGAN (penulis sama dengan claude-seo) |
| **marketing-skills (hyperfx)** | github.com/hyperfx-ai/marketing-skills | Skill marketing buat agen (ads, sosmed, SEO, riset kompetitor) | Python | ✅ MIT | 108 (1) · 9 commit/60d | ContentWriter | 🔸 CADANGAN — kecil |
| **Apify MCP server** | github.com/apify/apify-mcp-server | **MCP** biar agen mengambil data sosmed/web/search (actor Apify) | TypeScript / MCP | perlu cek | 12.454 (?) | OpsAgent | 🔸 CADANGAN — nyaman untuk agen, **tapi platformnya berbayar** (kredit) |
| 🚫 OSINT akun orang | github.com/sherlock-project/sherlock · github.com/qeeqbox/social-analyzer | Melacak akun seseorang di ribuan jaringan | Python / JS | MIT | 94.660 · 24.347 | — | 🚫 **JANGAN** — kategori ini muncul tiap cari "social media"; tidak relevan (OSINT orang) & berisiko etis/legal |

### 🔎 Catatan penjadwal & agen sosmed
- 🧾 **Jebakan lisensi ke-16 (baru) — "repo MIT" ≠ "produknya gratis".** `inovector/mixpost` README: *"This repository contains the **Lite version of Mixpost Pro, a commercial product**… it's essential that **Lite version features remain distinct** from those in Mixpost Pro"* → file `LICENSE.md` benar-benar MIT, tapi ini hanya edisi dasar dari produk berbayar; jangan janji ke klien fitur yang ada di Pro, dan jangan "menambah fitur ala Pro" ke Lite-nya.
- 💾 **Hitung service, lagi-lagi menyelamatkan kita:** Postiz = **9 service** (Temporal + Elasticsearch itu berat) → **tidak mungkin** di VPS 1,9 GB. Pilihan realistis: **(a) Postiz versi hosted/cloud**, **(b) Mixpost Lite di server klien**, **(c) untuk kebutuhan internal cukup cron + API platform** (kita sudah punya skill `xurl` untuk X; WAHA untuk WA). Aturan lama tetap: penjadwal sosmed bukan kandidat self-host di VPS kita.
- 🤖 **Sinyal integrasi terkuat hari ini: README menampilkan LOGO agen AI yang didukung.** Postiz punya folder `.github/agents/` berisi `hermes-agent.svg` + tautan `postiz.com/hermes` (juga ChatGPT/Claude/Codex/Cursor/OpenClaw) → **ini penanda "nol porting"** yang lebih cepat ditemukan daripada membaca seluruh README. **Kebiasaan baru: `gh api repos/O/R/git/trees/HEAD?recursive=1 --jq '.tree[].path' | grep -i "agents/"`** saat menilai repo sosmed/otomasi.
- 📉 **Kategori "analitik sosmed self-host" hampir kosong & banyak yang mati:** `social media analytics in:name,description stars:>800` = **0 hasil**; `instagram analytics` → `jakim/ig-monitoring` **DISCONTINUED**, `ayrshare/social-media-api` (348⭐) = **API berbayar**, sisanya proyek <350⭐. Artinya: **jangan jual "analitik sosmed" ke klien** — cukup laporkan angka dari aplikasi platform + kunjungan web (Umami, sudah di katalog). Untuk YouTube ada `spacesdrive/twiligent` (81⭐) — kecil.
- 🎯 **Rekomendasi buat SocialAgent/ContentWriter:** (1) **mesin posting milik klien** → **Mixpost (MIT)** kalau klien mau punya sendiri, atau **Postiz cloud** kalau tidak mau urus server; (2) **menulis konten** → cetak biru **langchain/social-media-agent** (URL → draf → approval) yang bisa kita tiru pakai agen Hermes sendiri; (3) **skala konten video** → pelajari **youtube-automation-agent** (paling lengkap) & **openfilm** (sudah di katalog); (4) **jangan** masukkan penjadwal sosmed ke VPS produksi.

---

## 🧠 RepoScout + Orchestrator — MEMORI JANGKA PANJANG AGEN (ingatan yang bisa dibaca & diaudit)

> Riset **2026-10-23** (*run ulangan* — run terjadwal 06:00 gagal: `execute_code` timeout → Inferhub HTTP 400 *content-filter*, fallback OmoApicall **401**) — rotasi topik: **agentic AI**, sudut yang belum ada.
> Katalog sudah punya framework agen (10-08) & skills/MCP/kompresi konteks (10-12), **belum punya MEMORI**: cara 9 agen kita ingat pekerjaan kemarin tanpa menaruh semuanya di prompt.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **OpenViking** | github.com/volcengine/OpenViking | **"Context Database" buat agen**: satu *virtual filesystem* `viking://` untuk **pengetahuan + memori + skill** — agen navigasi pakai `ls/tree/read/write/grep/find`, tiap folder punya *summary* (L0–L2) biar agen baca ringkasan dulu; sesi di-*commit* → memori jadi **Markdown yang bisa dibaca & diedit** | Python + Rust (CLI `ov`) + Docker | ⚠️ **AGPL-3.0** (inti, `LICENSE`) — **tapi** `crates/ov_cli` & `examples/` = **Apache-2.0**, dan **plugin Hermes-nya MIT** (`examples/hermes-plugin/LICENSE`) | 40.600 (**113**) · **100 commit/60d** · 100 kontrib · 3.276 fork · rilis v0.5.1.1 (20 Okt) · created 2026-01 | RepoScout + Orchestrator + OpsAgent | ✅ **REKOMENDASI #1 — satu-satunya di katalog yang punya plugin memori Hermes RESMI.** ⭐ **Diverifikasi sendiri 23 Okt:** `hermes plugins search openviking` → *openviking · memory · community · v2.1.1 @ 9f150ece*, `hermes plugins info openviking` lengkap (Tools/Hooks: none) → **nol porting**: `hermes plugins install openviking --enable` + `hermes memory setup openviking`. Angka README mereka: LoCoMo **Hermes 33,38% → 82,86%** (token −34–91%, latensi −58–66%). Deploy = **2 service** (`openviking` + `caddy`) → paling ringan di kategori memori. ⚠️ **3 catatan jujur:** (a) **Quick Local** memasang server OpenViking 0.4.x dari PyPI + **llama-cpp-python + model embedding lokal** → **berat buat VPS 1,9 GB kita (zram penuh)** & servernya **tetap hidup** setelah Hermes keluar/plugin dilepas (`hermes openviking local stop`); (b) **privasi** — disklosur resmi: *conversation turns, tool results, dan edit `MEMORY.md`/`USER.md` dikirim ke server* → pikir dulu sebelum dipasang di profil yang pegang kredensial klien; (c) AGPL: self-host apa adanya aman, **jangan** jual versi modifikasi sebagai layanan tanpa membuka kode. Saran: uji di **PC user** atau tab VPS terpisah |
| **Hindsight** | github.com/vectorize-io/hindsight | Memori agen yang **BELAJAR**, bukan cuma mengingat riwayat: operasi `retain` / `recall` / `reflect`, *observations*, *mental models* & knowledge pages | Python + SDK Python/JS, **MCP server**, integrasi coding agent, bisa **embedded tanpa server** | ✅ **MIT** (`LICENSE`, © Vectorize AI; sub-lisensi integrasi juga MIT; ada Hindsight Cloud berbayar) | 52.740 (**107**) · 100 commit/60d · 100 kontrib · 6.212 fork · rilis v1.1.0 (21 Okt) · **created 2025-10-30** | RepoScout + Orchestrator | ⚠️ **PELAJARI (hype — uji dulu)** — klaim SOTA **LongMemEval** + paper arXiv; mode embedded menarik buat uji cepat. ⚠️ rasio **⭐:watchers = 493** (ambang kita ~300) & repo **825 MB** → jangan jadi fondasi tanpa uji; **belum ada integrasi Hermes** (0 sebutan) |
| **cognee** | github.com/topoteretes/cognee | Platform memori AI: **graph + vector** untuk memori jangka panjang persisten; ada `cognee-mcp` | Python (Docker) | ✅ **Apache-2.0** (`LICENSE`) | 32.677 (**103**) · 100 commit/60d · 3.406 fork · rilis v1.6.5 (16 Okt) · **created 2023-08 (paling matang)** | RepoScout + OpsAgent | ✅ **PELAJARI** — paling "dewasa" + ada MCP; ⚠️ `docker-compose` = `cognee` + `cognee-mcp` + `frontend` + **Neo4j + Postgres + Redis** (+ redisinsight) → **berat** → VPS khusus/PC, bukan VPS produksi kita |
| **ruflo** *(dulu Claude-Flow)* | github.com/ruvnet/ruflo | **Harness orkestrasi swarm multi-agent**: koordinasi banyak agen paralel, plugin tim AI | TypeScript / Node | ✅ **MIT** (`LICENSE`, © ruvnet) — ⚠️ sub-folder `ruflo/src/ruvocal/LICENSE` = Apache-2.0 (© Hugging Face) | 78.483 (**471**) · 100 commit/60d · 78 kontrib · rilis **v3.59.17** (22 Okt) · created 2025-06 | Orchestrator + OpsAgent | ⚠️ **PELAJARI (ambil polanya saja)** — watchers sehat (rasio 167) & 19 sebutan MCP, **tapi** ritme rilis ekstrem (v3.59) = permukaan API bergerak cepat → jangan jadi fondasi |
| **Agent-Skills-for-Context-Engineering** | github.com/muratcankoylan/Agent-Skills-for-Context-Engineering | Kumpulan **skill agen** soal rekayasa konteks: arsitektur multi-agent, sistem memori, pemadatan konteks | Markdown / Python (agent skills) | ✅ **MIT** | 18.190 (**104**) · push 2026-10-12 · created 2025-12 | RepoScout + semua agent | ✅ **PELAJARI/ADAPTASI** — bahan kurikulum skill tim; formatnya skill agen → gampang diadaptasi ke pola skill Hermes |
| **supermemory** | github.com/supermemoryai/supermemory | **Mesin memori & konteks agen**: ingest dokumen/URL, semantic search, API + SDK; ekosistem SDK + MCP luas | TypeScript (repo 215 MB) | ✅ **MIT root** (`LICENSE`) · `packages/agent-framework-python/LICENSE` = MIT · `skills/supermemory/LICENSE` = Apache-2.0 → lisensi PER-FOLDER, sudah dibaca | 31.697 (**106**) · push 2026-11-23 · created — | RepoScout + Orchestrator | ✅ **REKOMENDASI** — punya **integrasi Hermes RESMI**: `apps/docs/integrations/hermes.mdx` + logo `hermes.svg` di tree, dan **terverifikasi di katalog plugin**: `hermes plugins info supermemory` → *community, v1.0.1 @ 91405dd0, env SUPERMEMORY_API_KEY* → `hermes plugins install supermemory`. ⚠️ layanan cloud (API key) → ingat pola privasi OpenViking sebelum dipasang di profil yang pegang kredensial klien |
| **nanobot** | github.com/HKUDS/nanobot | Framework **agen personal ultra-ringan** self-host: jalan di browser/terminal/chat app, ingat preferensi, jadwalkan tugas | Python ≥3.11 / Docker (`nanobot-gateway` + `api` + `cli`) | ✅ **MIT** | 49.283 (**211**) · 100 commit/60d · 8.669 fork · rilis v0.3.5 (15 Sep) · created 2026-02 | OpsAgent + Orchestrator | ⚠️ **CADANGAN/referensi** — **repo cuma 79 MB** & docs ada **Bahasa Indonesia** (`nanobot.wiki/id`) → bagus buat **membandingkan arsitektur harness ringan** vs Hermes; ⚠️ dia **pesaing** Hermes → pelajari, jangan ditumpuk di VPS yang sama |

### 🔎 Catatan memori agen
- ⭐ **Temuan terbesar hari ini: memori Hermes sudah tersedia sebagai plugin di katalog resmi Hermes.** `hermes plugins search openviking` (dijalankan sendiri 23 Okt) → entri **`openviking`** (kategori *memory*, tier *community*, v2.1.1 pinned `9f150ece`), `hermes plugins info openviking` lengkap. *Cara menemukan kelas repo ini:* **grep `hermes` di SELURUH TREE, bukan cuma README** — OpenViking punya `docs/en/agent-integrations/05-hermes.md`, `examples/hermes-plugin/` (`plugin.yaml` + 20 file tes), `benchmark/locomo/hermes/`, dan logo `hermes-agent.png`.
- 🧾 **Jebakan lisensi ke-17 (baru) — lisensi karangan VENDOR dengan nama baru: "MSCL-1.0-GPL".** `directus/directus` (38.621⭐, subs 346, 92 commit/60d) `spdx=NOASSERTION`, dan file lisensinya bernama **`license`** (huruf kecil, **tanpa ekstensi**): *"Monospace Sustainable Core License, Version 1.0 — MSCL-1.0-GPL"* © **Monospace Inc. 2026** → keluarga **fair-code/BSL**: boleh apa pun **kecuali "Competing Use"**, **dilarang menembus/mematikan fungsi license key**, komersial terbatas (internal / pendidikan-riset non-komersial / jasa ke pemegang lisensi) → 🚫 **jangan dipakai buat jasa/produk Webuild.** Regex grep lisensi harus mencakup **huruf kecil & tanpa ekstensi** (`^(LICEN|COPYING|licen|copying)`).
- 💾 **Keluarga "External Deployment" = copyleft tersulut-hosting, sekelas AGPL.** `trailbaseio/trailbase` pakai **OSL-3.0**; §5 *External Deployment*: menyediakan karya **supaya bisa dipakai orang lain lewat jaringan** = **distribusi** → wajib buka kode. Untuk alat yang mau kita **host-kan ke klien**, cek kata **"External Deployment"/"network"** di file lisensi (AGPL, OSL-3.0, SSPL), bukan cuma nama lisensinya.
- 📊 **Kategori "memori agen" = sabuk ⭐ muda; patokan tetap rasio watchers.** Semua kandidat ⭐ 18k–78k tapi umur <1 tahun (kecuali cognee 2023) → ukur **rasio ⭐:subs** (Hindsight **493** ⚠️ · cognee 317 · nanobot 234 · ruflo **167** ✅) + **commit/60d** + **jumlah kontributor** + **ada/tidaknya rilis**. ⭐ tinggi + watchers puluhan + 0 rilis = uji dulu.
- 🤝 **`mem0` (66.774⭐, Apache-2.0) sudah ada di katalog sejak 8 Okt** (bagian "Proyek 2 & 3") → tidak diduplikasi. Yang baru hari ini: OpenViking (khusus Hermes), Hindsight, cognee, ruflo, nanobot.

---

## 🧰 WebBuilder / OpsAgent — BACKEND & DATA RINGAN buat SITUS KLIEN (BaaS "1 file", tanpa VPS berat)

> Riset **2026-10-23** — rotasi topik: **web dev**, sudut yang belum ada. Katalog punya CMS (10-12), analitik & formulir (10-14), hosting (10-14) — **belum punya "database + auth + API"**, padahal itu yang diminta klien begitu minta *"form-nya masuk ke admin"* / *"katalog UMKM"* / *"panel data desa"*, dan yang biasa dipakai (Supabase/Firebase) semuanya berat.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **PocketBase** | github.com/pocketbase/pocketbase | **Backend dalam 1 FILE** (Go): SQLite tertanam + **realtime subscriptions**, manajemen **file & user**, **dashboard admin**, API REST-ish; bisa dipakai sebagai **kerangka Go** buat logika sendiri | Go 1.27+ (1 binary, **tanpa docker-compose**) + SDK resmi JS & Dart | ✅ **MIT** (`LICENSE.md`, © Gani Georgiev) | 61.548 (**329**) · 57 commit/60d · 45 kontrib · rilis v0.40.5 (8 Okt) · repo 147 MB (binary ±30 MB) | WebBuilder + OpsAgent | ✅ **REKOMENDASI UTAMA** — **nol service tambahan** di VPS (1 proses + 1 file DB): pas untuk **formulir klien, katalog UMKM, panel data desa, & demo produk** — pengganti hemat dari Formbricks/Supabase (10–12 container). ⚠️ **pre-1.0 (v0.40)** — README sendiri: *"full backward compatibility is not guaranteed before v1.0.0"* → pakai untuk proyek yang kita kendalikan, jangan janji API stabil ke klien; taruh di belakang NPM (SSL) + backup rutin file DB; ⚠️ bukan pengganti Supabase jika butuh multi-tenant/role granular |
| **TrailBase** | github.com/trailbaseio/trailbase | Alternatif Firebase **1 executable** (Rust): API type-safe (REST + realtime), auth, admin UI, **sub-milidetik** | Rust (1 binary) + client Dart/Go/Swift/JS | ⚠️ **OSL-3.0** (`LICENSE`) — **ada klausul External Deployment (§5)** | 5.720 (**20**) · 100 commit/60d · 34 kontrib · rilis v0.35.2 (21 Okt) · created 2024-10 | WebBuilder + OpsAgent | ⚠️ **CADANGAN** — kekuatan: 1 executable & cepat (cocok VPS kecil); **tapi lisensinya paling "menyala"** kalau kita host untuk klien (wajib buka kode kalau dimodifikasi lalu di-*deploy* ke orang lain) → pakai **apa adanya** |
| **bknd** | github.com/bknd-io/bknd | Firebase/Supabase alternatif **ringan** yang bisa jalan **di dalam** Next.js/React Router (tanpa server terpisah) | TypeScript | ✅ **Apache-2.0** (`LICENSE.md`) | 3.776 (**16**) · **0 commit/60d** (push 2026-09-24; rilis terakhir Jan 2026) | WebBuilder | ⚠️ **SNAPSHOT/pantau** — idenya pas (BaaS nempel di app kita), tapi **berhenti bergerak 60 hari** → jangan jadi fondasi dulu |
| **Butterbase** | github.com/butterbase-ai/butterbase | BaaS open source: **Postgres + auth + storage + functions + AI gateway + MCP** | TypeScript | ✅ **Apache-2.0** (`LICENSE`, © NetGPT Inc.) | 3.030 (**113**) · 75 commit/60d · **6 kontrib** · belum ada rilis · created 2026-05 | WebBuilder + RepoScout | ⚠️ **UJI DULU** — rasio watchers bagus & 12 sebutan MCP, tapi **tim inti cuma 6 orang** & belum pernah rilis → menarik, belum terbukti |
| **nhost** | github.com/nhost/nhost | Alternatif Firebase lengkap: Postgres + **GraphQL (Hasura)** + storage + functions + dashboard | TypeScript / Docker | ✅ **MIT** (`LICENSE`) | 9.364 (**48**) · 100 commit/60d · rilis 20 Okt · **repo 940 MB** | OpsAgent | 🔸 **CADANGAN** — lengkap, tapi **berat** (banyak service + Postgres) → bukan buat VPS 1,9 GB; baru masuk kalau klien punya server sendiri |
| **SuperTokens** | github.com/supertokens/supertokens-core | **Autentikasi** mandiri (alternatif Auth0 / Firebase Auth): sesi, social login, MFA, self-host | Java (core) + SDK banyak bahasa | ⚠️ **Apache-2.0 inti + folder `ee/`** (lisensi terpisah: `ee/LICENSE.md`) | 15.333 (**88**) · 100 commit/60d | WebBuilder + OpsAgent | 🔸 **CADANGAN** — open-core: pakai inti Apache-2.0, **cek `ee/`** sebelum pakai fitur enterprise; alternatif termurah = login bawaan PocketBase |
| **Directus** | github.com/directus/directus | Headless CMS/data platform di atas DB apa pun | TypeScript / Vue | 🚫 **"MSCL-1.0-GPL" (Monospace Sustainable Core License) — fair-code, BUKAN open source** | 38.621 (**346**) | — | 🚫 **JANGAN** buat jasa/produk kita — lihat **jebakan lisensi ke-17** di catatan bawah |
| **sqlite-sync** | github.com/sqliteai/sqlite-sync | **Sinkronisasi offline-first (CRDT) untuk SQLite** — aplikasi desa/lapangan yang sering putus internet | C | ✅ **Apache-2.0** | 587 (**5**) · push 2026-10-22 | WebBuilder + OpsAgent | 🔸 **CADANGAN** — kecil tapi nyambung ke kebutuhan desa 3T (sinyal lemah; lihat berita Berau 20–23 Okt); uji dulu |

### 🔎 Catatan backend & data ringan
- 🎯 **Cara pakai urutannya:** **halaman statis (Astro) + WA/Sheets** → **PocketBase (1 binary)** → baru **Supabase/Postgres** kalau memang perlu skala. Ini menutup celah katalog: CMS (Decap/EmDash/Publii) untuk *konten*, analitik (Umami) untuk *angka*, tapi **database+auth+API** belum ada — PocketBase mengisi itu dengan biaya RAM nyaris nol.
- 💾 **Pelajaran "hitung service" bentuk baru: yang terbaik justru TIDAK punya `docker-compose`.** PocketBase = `./pocketbase serve` (1 proses + 1 file DB); TrailBase = 1 binary; sebaliknya nhost/Supabase = banyak container. **Penyaring pertama paling murah: `git/trees | grep -iE "docker-compose|Dockerfile"`** — repo tanpa compose belum tentu ribet, bisa jadi justru paling ringan.
- 🔍 **Query tajam kategori ini: `firebase alternative in:name,description`** (dapat PocketBase lewat endpoint langsung + trailbase/bknd/butterbase/nhost); **`backend as a service` (cuma 2 hasil) & `sqlite backend` (hasilnya library Key-Value/CLI Discord) = jelek.**
- 🧾 **Nama file lisensi bisa huruf kecil & tanpa ekstensi** (Directus: `license`) → grep `^(LICEN|COPYING|licen|copying)`. Dan **MIT tanpa judul tetap MIT** (`zhayujie/CowAgent`: file `LICENSE` cuma *"Copyright (c) 2022 zhayujie"* + teks MIT apa adanya, tanpa baris "MIT License") → jangan simpul "lisensi aneh" dari ketiadaan judul. Bonus **rename**: `zhayujie/chatgpt-on-wechat` (nama populer lama) sekarang = **`zhayujie/CowAgent`** (47.507⭐, subs 314) → verifikasi ulang URL lama sebelum dikutip.

---

## 🗺️ WebBuilder / SalesAgent — PETA & BASEMAP buat Situs Desa (peta potensi, batas wilayah, titik UMKM) — tanpa API key Google

> Riset **2026-10-24** — rotasi topik: **web dev**, sudut yang belum ada. Katalog sudah punya hampir semua lapisan situs klien (template, komponen, CMS, analitik, form, booking, pencarian, SEO/GEO, backend), **belum punya PETA** — padahal (a) situs desa hampir selalu diminta menampilkan **peta potensi / batas wilayah / sebaran UMKM**; (b) **Google Maps = API key + tagihan per pemuatan** → bertentangan dengan paket "situs desa murah"; (c) NewsWatch 23 Okt mencatat **pemkab diminta memetakan titik lemah sinyal (Berau)** → peta naik kelas jadi barang jualan ke pemda.
> Semua lisensi dibaca dari **file lisensi asli**; dua di antaranya **tidak seperti dugaan** (jebakan lisensi ke-19 + lisensi DATA peta/ODbL, lihat catatan).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Leaflet** | github.com/Leaflet/Leaflet | Peta interaktif **paling ringan & paling tua yang masih hidup** (~42 KB gzip): marker, popup, layer, plugin segudang — jalan tanpa framework (pas buat Astro) | JS (vanilla) | ✅ **BSD-2-Clause** | 45.771 (**888** — subs paling sehat di kategori ini) · 81 commit/60d · 100 kontributor · push 2026-10-23 | WebBuilder | ✅ **REKOMENDASI #1 buat desa** — peta potensi/UMKM/lokasi kantor desa dengan biaya nyaris nol; ⚠️ rilis terakhir bertag `dev` (2025-09) tapi commit tetap deras |
| **OpenFreeMap** | github.com/hyperknot/openfreemap | **Hosting tile vektor GRATIS** buat peta gaya sendiri: instance publik **tanpa batas jumlah view/request, tanpa registrasi, tanpa API key, tanpa cookie** (dibiayai donasi); semua open-source, **tanpa model open-core** | Python (deploy script) + Ubuntu 24.04, Docker-free | ✅ **MIT** (`LICENSE.md`) — ⚠️ **data peta = OpenStreetMap → ODbL** | 6.262 (**39**) · 36 commit/60d · 9 kontributor · push 2026-10-23 | WebBuilder + OpsAgent | ✅ **PAKAI** — inilah jalan keluar "peta cantik tanpa tagihan Google"; pasangkan dengan **MapLibre**. ⚠️ jujur: **bukan SLA/komersial** (donasi) & self-host-nya butuh server + disk besar → bukan buat VPS 1,9 GB |
| **MapLibre GL JS** | github.com/maplibre/maplibre-gl-js | Mesin **peta vektor** open source (fork `mapbox-gl-js` v1.13): gaya kustom, rotasi/pitch, 3D — tanpa API key Mapbox | TypeScript | ✅ **BSD-3-Clause** (`LICENSE.txt`; API bilang **NOASSERTION**; di dalamnya ada kode pihak ketiga: mapbox-gl-js BSD-3, glfx.js MIT, d3-color BSD-3) | 11.927 (**104**) · 100 commit/60d · 100 kontributor · rilis **v6.15.0 (18 Okt)** | WebBuilder + DesignerBot | ✅ **PAKAI** — peta vektor "kelas mahal" buat situs desa wisata; ⚠️ repo **1,06 GB** → **jangan di-clone**, pakai npm |
| **Martin** | github.com/maplibre/martin | **Tile server 1 binary (Rust)**: PostGIS / MBTiles / **PMTiles** → endpoint tile siap pakai | Rust | ✅ **Apache-2.0** | 4.018 (**34**) · 100 commit/60d · rilis 22 Okt | OpsAgent | ✅ **PAKAI (kalau self-host)** — jalur paling hemat untuk menyajikan peta dari data sendiri (1 proses, bukan 5 container) |
| **PMTiles** | github.com/protomaps/PMTiles | **Format 1 file** untuk kumpulan tile peta → bisa ditaruh di **hosting statis/object storage**, tanpa tile server | TypeScript/JS/C++/Go/Python | ✅ **BSD-3-Clause** untuk implementasi referensi + **spec = public domain/CC0** ⚠️ **tileset sampel lisensinya sendiri-sendiri** (ada `REUSE.toml`) | 3.096 (**24**) · 5 commit/60d (pola "stabil/selesai") · 53 kontributor | OpsAgent + WebBuilder | ✅ **PAKAI** — cara paling murah self-host peta: satu file `.pmtiles` di CDN/R2, nol server |
| **Protomaps Basemaps** | github.com/protomaps/basemaps | **Gaya basemap siap pakai** untuk MapLibre + PMTiles (di-generate dari OSM) | Java/TS | ✅ kode **BSD-3** (`LICENSE.md`) **+** data `LICENSE_DATA.md`: **OSM/ODbL (share-alike + atribusi)**, Natural Earth | 766 (**15**) · push 2026-09-11 | DesignerBot + OpsAgent | ✅ **PAKAI** — pasangan wajib PMTiles; **baca `LICENSE_DATA.md`, bukan cuma `LICENSE.md`** |
| **Terra Draw** | github.com/JamesLMilner/terra-draw | Library **menggambar & mengedit geometri di peta** (dukung MapLibre, Leaflet, OpenLayers, Google) | TypeScript | ✅ **MIT** (`LICENSE`) | 1.120 (**9**) · 37 commit/60d · 46 kontributor · `terra-draw@1.38.0` (18 Okt) | WebBuilder | 🔸 CADANGAN — buat modul "tandai lokasi potensi/UMKM" di panel admin klien |
| **react-map-gl** | github.com/visgl/react-map-gl | API React resmi komunitas **vis.gl** untuk Mapbox **atau MapLibre** (`react-map-gl/maplibre`) | TypeScript / React | ✅ **MIT** (`LICENSE`; API bilang NOASSERTION) | 8.514 (**1.909**!) · 1.347 fork · push 2026-09-03 | WebBuilder | ✅ **PAKAI kalau stack React/Next** — pengganti aman `react-leaflet` (lihat catatan 🚨); subs 1.909 = paling dipercaya |
| ⚠️ **mapcn** | github.com/AnmolSaini16/mapcn | **Komponen peta gaya shadcn/ui** (MapLibre + Tailwind): tema terang/gelap, satu perintah setup | TypeScript / React | ✅ **MIT** (`LICENSE`) | 12.309 (**45** — rasio 274:1) · 718 fork · dibuat **2025-12-28** · 24 commit/60d · **3 kontributor** · masih v0.1.0 | WebBuilder + DesignerBot | ⚠️ **UJI DULU** — paling cepat menyatu dengan stack kita (shadcn), **tapi** muda + tim 3 orang; ⚠️ **basemap default = CARTO** (kuota komersial 1 juta tile/bulan, atribusi wajib, bisa butuh API key) → arahkan ke **OpenFreeMap/PMTiles** |
| **TileServer GL** | github.com/maptiler/tileserver-gl | Server tile **raster & vektor** + style GL, ada render sisi server | Node / Docker | ✅ **BSD-2-Clause** (`LICENSE.md`) | 2.911 (**62**) · 33 commit/60d · rilis **v5.7.0 (23 Okt)** | OpsAgent | 🔸 CADANGAN — alternatif Martin kalau mau ekosistem Node |
| **Headway** | github.com/headwaymaps/headway | **Stack peta self-host lengkap** (geocoding + routing + tile) dari OpenStreetMap | Rust / Docker | ✅ **Apache-2.0** | 3.009 (**15**) | OpsAgent | 🔸 CADANGAN — lengkap tapi **banyak service** (server sendiri, bukan VPS kita) |
| 🚫 **react-leaflet** | github.com/PaulLeCam/react-leaflet | Wrapper **React** untuk Leaflet (paling populer, 5.6k⭐) — **tapi lisensinya bukan open source** | TypeScript / React | 🚫 **Hippocratic License 2.1** (ethical source, **bukan OSI**; README sendiri: *"Hippocratic License"*) | 5.605 (**55**) · ⚠️ **0 commit/60d** · rilis terakhir **v5.0.0 (Des 2024)** | — | 🚫 **JANGAN dipakai buat klien** — lihat **jebakan lisensi ke-19**; ganti: **react-map-gl (MIT)** / **mapcn (MIT)** / Leaflet langsung |
| ⚠️ **uMap** | github.com/umap-project/umap | Bikin peta OSM + **embed** ke situs dalam beberapa menit (peta partisipatif warga) | JS / Django | ⚠️ **AGPL-3.0** (`LICENSE`) | 1.622 (**49**) · push 2026-10-22 | SocialAgent | ⚠️ **HATI-HATI** — AGPL menyala kalau kita **host & modifikasi untuk banyak klien**; pakai versi publiknya (umap.openstreetmap.fr) atau taruh di server klien |

### 🔎 Cadangan (lisensi BELUM kami verifikasi — jangan dipakai sebelum dicek)
| Repo | ⭐ | Catatan |
|---|---|---|
| github.com/leaflet-extras/leaflet-providers | 2.391 | Konfigurasi puluhan penyedia tile gratis untuk Leaflet (berguna banget buat pemilihan basemap) → cek dulu syarat tiap penyedia |
| github.com/geoman-io/leaflet-geoman | 2.434 | Plugin menggambar/mengedit di Leaflet |
| github.com/maplibre/maputnik | 2.660 | Editor gaya visual untuk spesifikasi MapLibre (bikin gaya peta "milik klien") |
| github.com/hyperknot/openfreemap-styles | — | Repo **gaya** (styles) OpenFreeMap — dikembangkan terus, sumber gaya siap pakai |

### 🔎 Catatan peta & basemap (buat Webuilder & SalesAgent)
- 🎯 **Urutan paling hemat buat Webuild (nol API key, nol tagihan):** **(1) Leaflet (BSD-2) + tile publik** untuk peta ringan → **(2) MapLibre + OpenFreeMap (MIT, gratis tanpa batas)** kalau mau peta vektor yang terasa "mahal" → **(3) PMTiles di hosting statis / Martin (1 binary)** kalau mau data peta sendiri & lepas dari layanan pihak ketiga → **(4) mapcn/react-map-gl** kalau situsnya React/Next. **Jangan pakai Google Maps API** di paket desa: API key + tagihan per pemuatan = bertentangan dengan harga jual kita.
- 🧾 **Jebakan lisensi ke-19 (BARU) — `spdx=NOASSERTION` bisa berarti lisensi "ETHICAL SOURCE", bukan open core.** **`PaulLeCam/react-leaflet`** (5.605⭐, subs 55, wrapper React Leaflet paling populer) punya `LICENSE.md` yang **bukan MIT**: barisnya berbunyi *"Hippocratic License Version Number: 2.1"* (ethicalsource.dev), berisi bagian **"Compliance with Human Rights Principles and Human Rights Laws"**, **arbitrase Hague Rules**, dan **klausul indemnity**; README punya bagian *"License — Hippocratic License"*. **Bukan larangan komersial**, tetapi: (a) **bukan lisensi OSI** → banyak **pengadaan pemerintah/pemda mensyaratkan lisensi open source terdaftar OSI** (nyambung ke paket kita ke desa/pemda!); (b) lisensor bisa **mengakhiri lisensi sepihak** kalau menilai ada pelanggaran HAM; (c) wajib meneruskan lisensi + menandai perubahan. **Deteksi: grep kata `Hippocratic` / `ethicalsource` di file lisensi & README.** Riwayat file lisensi menunjukkan perubahan terakhir pada commit **`Release v3` (31 Okt 2020)** → **sejak v3 bukan MIT lagi** (v4.2.1 & v5.0.0 sama-sama Hippocratic). Gantinya: **react-map-gl (MIT)** / **mapcn (MIT)** / Leaflet vanilla (BSD-2).
- 🗺️ **Lisensi DATA peta ≠ lisensi KODE peta — ODbL.** Kode peta boleh BSD/MIT, **tapi data OpenStreetMap = ODbL**: (a) **atribusi "© OpenStreetMap" wajib terlihat** di peta yang kita kirim ke klien; (b) ODbL **share-alike untuk DATABASE TURUNAN** → kalau kita meng-*extract*/membangun database tile dari data OSM, database itu wajib berlisensi ODbL (gambar peta sebagai *Produced Work* cukup atribusi). Cara menemukannya: repo peta bisa punya **DUA file lisensi** — `LICENSE.md` (kode) + **`LICENSE_DATA.md`** (data) seperti **`protomaps/basemaps`**; dan `protomaps/PMTiles` bahkan menulis **spec = CC0, kode = BSD-3, tileset sampel = lisensi sendiri**. → **aturan lama "grep lisensi REKURSIF" berlaku juga untuk data.**
- 🔁 **Motif berulang ke-3: "kode MIT + layanan pihak ketiga berkuota/berbayar".** **mapcn** kode MIT dan **"zero config"**, tapi basemap default-nya **CARTO Basemaps** — README sendiri: komersial gratis **hanya sampai 1 juta tile request/bulan**, **atribusi CARTO + OSM wajib**, dan **API key** diperlukan untuk raster (bisa diperluas ke vektor). Sama polanya dengan `open-seo`→DataForSEO (21 Okt) & `Open-Generative-AI`→MuAPI (9 Okt). **Aturan: komponen peta "langsung jalan" → baca bagian basemap/provider/API key sebelum bilang "gratis" ke klien.**
- 🧾 **File lisensi bisa cuma PENUNJUK (bukan teks lisensi).** `containers/bubblewrap` (lihat seksi sandbox) punya file `LICENSE` **dan** `COPYING.LIB` yang isinya **7 byte: kata `COPYING`** — lisensi sebenarnya ada di file `COPYING` (**LGPL-2.1**). **Kalau file lisensi sangat pendek / isinya hanya nama file lain → ikuti rujukannya**, jangan simpul "tanpa lisensi" atau "lisensi tidak jelas".
- 📣 **Bahan jualan konkret (nyambung NewsWatch 23 Okt):** *"peta potensi desa + peta titik lemah sinyal (blank spot) — dibuat tanpa biaya langganan Google Maps, datanya dari OpenStreetMap, atribusi resmi kami cantumkan."* Ini melengkapi **template pitch kabupaten** yang sudah dicatat NewsWatch; sekaligus pembeda anti-template (gaya peta bisa dibuat "milik klien" via Maputnik/gaya OpenFreeMap).
- 🔍 **Query tajam kategori peta:** **`maplibre`**, **`leaflet in:name,description`**, **`protomaps`**, **`pmtiles`**, **`openfreemap`**, **`tile server`**, **`vector tiles`**. ⚠️ **`google+maps+alternative in:name,description` = ZONK** (hasilnya extension privasi, picker Android, repo 79⭐) — pelajaran `desa`/`booking` berlaku lagi: **pakai istilah teknis/nama proyek, bukan frasa "alternatif X"**.

---

## 🧱 OpsAgent / RepoScout — SANDBOX EKSEKUSI KODE buat AGEN (jalankan kode pihak ketiga tanpa membahayakan server)

> Riset **2026-10-24** — rotasi topik: **agentic AI**, sudut yang belum ada. Katalog sudah punya kerangka agen, memori, MCP/skill, gateway LLM, observability, browser agent, RAG — **belum punya RUNTIME ISOLASI**: tempat menjalankan kode yang tidak kita percaya (skill pihak ketiga, kode hasil generate agen, scraper, otomasi klien).
> **Alasan nyata:** (a) tim kita berbasis **skill + execute_code** — dan **`execute_code` Hermes BUKAN sandbox** (kernel Python yang persisten di profil); (b) 13 Okt kita sudah mencatat risiko skill pihak ketiga (`aig-skill-scan`) tapi belum punya tempat "menahan" kodenya; (c) klien minta otomasi yang menjalankan skrip mereka.
> **Diverifikasi langsung di VPS ini:** `ls -l /dev/kvm` → **tidak ada**, `grep -cE 'vmx|svm' /proc/cpuinfo` → **0** → **microVM/Firecracker (kelas terkuat) TIDAK BISA jalan di VPS kita.** Ini yang menentukan urutan rekomendasi di bawah.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **gVisor** | github.com/google/gvisor | **Kernel aplikasi untuk container** (sandbox proses Google, dipakai Cloud Run): isolasi **tanpa perlu KVM** (platform `ptrace`; KVM opsional buat performa) | Go | ✅ **Apache-2.0** | 19.763 (**322** — sehat) · push 2026-10-23 · sejak 2018 | OpsAgent | ✅ **REKOMENDASI buat VPS kita** — satu-satunya jalur isolasi "keras" yang realistis di server tanpa `/dev/kvm`; jalankan wadah sekali-jalan, buang sesudahnya |
| **microsandbox** | github.com/superradcompany/microsandbox | **microVM lokal** untuk *untrusted workloads* (agen, kode user, plugin, scraper, CI): CLI `msb` + SDK | Rust (CLI + SDK), microVM | ✅ **Apache-2.0** | 8.784 (**26** — rasio 338 ⚠️) · 100 commit/60d · 72 kontributor · rilis **v0.7.9 (22 Okt)** · repo **987 MB** | OpsAgent | ⚠️ **PC/Linux bare-metal SAJA** — README *Requirements*: **Linux = KVM enabled** → **mustahil di VPS kita**; sangat pas di **PC user (Windows/macOS)** |
| **OpenSandbox** | github.com/opensandbox-group/OpenSandbox | **Runtime sandbox buat agen** (kode, command, file, browser, desktop) lewat API terpadu: Docker lokal → Kubernetes; **Firecracker 64 ms P50**; **kebijakan egress per-sandbox**; **Credential Vault** (agen pakai kredensial tanpa melihatnya); SDK Python/TS/Java/C#/Go + CLI `osb` + **MCP** | Python + K8s/Firecracker | ✅ **Apache-2.0** | 16.111 (**62**) · 100 commit/60d · 100 kontributor · `release-1.2.0-rc.2` (21 Okt) · dibuat 2025-12 · repo 113 MB | OpsAgent + RepoScout | ✅ **PELAJARI** — paling lengkap & aktif (badge OpenSSF Best Practices); ⚠️ mode cepatnya (Firecracker/K8s) **butuh KVM** → uji mode Docker dulu atau tunggu VPS khusus |
| **CubeSandbox** | github.com/TencentCloud/CubeSandbox | Sandbox agen **kilat & padat** (Tencent): isolasi **hardware-level**, startup puluhan ms, **API kompatibel E2B**, CNCF Landscape | Go (+ PyPI `cubesandbox`) | ✅ **Apache-2.0** (kecuali komponen pihak ketiga; API bilang **NOASSERTION**) | 13.024 (**61**) · 100 commit/60d · rilis v0.7.3 (12 Okt) · **dibuat 2026-04-10** | OpsAgent | ⚠️ **UJI DULU** — paling "siap produksi" secara klaim, tapi **muda** + hardware-level isolation = **butuh KVM** |
| **perplexityai/SPACE** | github.com/perplexityai/SPACE | "Sandboxed Platform for Agentic Code Execution" — sandbox **pluggable-runtime** (Perplexity) | Rust | ✅ **Apache-2.0** | 1.909 (**6**) · 100 commit/60d · **dibuat 2026-10-01 (3 minggu!)** | RepoScout | ⚠️ **PANTAU** — kualitas organisasi + ritme tinggi, tapi terlalu baru untuk jadi fondasi |
| **nsjail** | github.com/google/nsjail | **Isolasi proses ringan** (namespaces, seccomp, cgroup) — alat klasik buat menjalankan perintah tak dipercaya | C++ / Linux | ✅ **Apache-2.0** | 4.170 (**82**) · push 2026-10-02 | OpsAgent | ✅ **PAKAI (level praktis)** — tanpa KVM, tanpa container engine; pembungkus perintah agen |
| **bubblewrap** | github.com/containers/bubblewrap | **Sandbox unprivileged tingkat rendah** (dipakai Flatpak): batasi filesystem/namespace tanpa root | C | ⚠️ **LGPL-2.1** — teks aslinya di file **`COPYING`**; `LICENSE` & `COPYING.LIB` cuma **penunjuk 7 byte** | 9.177 (**62**) · push 2026-10-14 | OpsAgent | 🔸 CADANGAN — aman sebagai **alat terpisah** (LGPL), hati-hati kalau di-link jadi library ke produk tertutup |
| **Wasmer** | github.com/wasmerio/wasmer | **Runtime WebAssembly** (sandbox by design, ringan) — jalur paling hemat RAM untuk kode yang tak dipercaya | Rust | ✅ **MIT** | 21.188 (**194**) · push 2026-10-23 | OpsAgent | 🔸 CADANGAN — buat fungsi kecil/plugin (bukan lingkungan penuh); paling cocok VPS RAM-ketat |
| ⚠️ **agent-infra/sandbox** | github.com/agent-infra/sandbox | Sandbox **all-in-one**: browser + shell + file + MCP + VSCode dalam satu wadah | Python | ✅ **Apache-2.0** | 6.220 (**34**) · **5 commit/60d** (mandek sejak **14 Sep**) · rilis v1.11.0 (23 Jun) | OpsAgent | ⚠️ **SNAPSHOT** — konsepnya pas, tapi tidak bergerak 6 minggu → pantau |
| ⚠️ **SWE-ReX** | github.com/SWE-agent/SWE-ReX | Eksekusi kode tersandbox **lokal atau di cloud** (mesin di belakang SWE-agent), paralel masif | Python | ✅ **MIT** | 623 (**5**) · **0 commit/60d** · rilis terakhir v1.4.0 (Agt 2025) | RepoScout | ⚠️ **SNAPSHOT** — bagus buat membaca polanya, jangan fondasi |
| **abshkbh/arrakis** | github.com/abshkbh/arrakis | Sandbox code-execution agen **self-host yang bisa dikustom** (VM) | Go | ⚠️ **AGPL-3.0** | 890 (**9**) · push terakhir **2025-06-02** | — | 🚫 SKIP — AGPL + **setahun tanpa update** |

### 🔎 Catatan sandbox agen (penting: saring lewat HARDWARE, bukan ⭐)
- 🖥️ **Penyaring pertama kelas "sandbox/agent runtime" = apakah butuh KVM.** Buktikan dulu, jangan percaya label "lightweight":
  ```bash
  ls -l /dev/kvm ; grep -cE 'vmx|svm' /proc/cpuinfo   # VPS kita: tidak ada file, hasil 0
  ```
  Hasil hari ini: **0 vmx/svm, tanpa `/dev/kvm`** → semua **microVM/Firecracker** (`microsandbox`, `CubeSandbox`, mode cepat `OpenSandbox`) **mustahil** di VPS ini. **Yang masih bisa:** **gVisor (ptrace)**, **nsjail/bubblewrap** (namespaces), **WASM (Wasmer)**, atau **container sekali-jalan** (Docker/rootless). Ini generalisasi aturan lama "hitung service dulu" → sekarang: **"cek dulu kebutuhan hypervisor/KVM"**, sama seperti kita menolak RAG 17-container.
- 📉 **Kategori ini penuh repo muda ber-⭐ puluhan ribu — ukur kerja nyata, bukan ⭐.** `OpenSandbox` 16,1k⭐ tapi **dibuat Des 2025**, `CubeSandbox` 13k⭐ **dibuat Apr 2026**, `microsandbox` (Okt 2024) subs cuma 26 (rasio **338**), `SPACE` dibuat **1 Okt 2026**. Yang ⭐-nya jauh lebih kecil tapi **matang & sehat**: **`google/gvisor`** (subs 322, sejak 2018). Bukti kerja: **commit/60d + kontributor + rilis** (ketiganya kuat untuk OpenSandbox/CubeSandbox/microsandbox → tulis *"muda, uji dulu"*, bukan star-farm).
- 🚨 **Jujur soal alat kita sendiri: `execute_code` Hermes BUKAN sandbox.** Kernel Python-nya **persisten per profil** (variabel & import bertahan antar panggilan) dan berjalan **dengan hak akses agen** → jangan pakai untuk **kode pihak ketiga / hasil generate LLM yang belum dibaca**. Untuk itu: bungkus dengan **nsjail/bubblewrap** atau jalankan di **container buang**; kalau butuh isolasi keras **tanpa KVM**, **gVisor**.
- 🔐 **Dua fitur yang paling relevan buat klien (bukan buat kita sendiri):** (a) **egress policy per-sandbox** (batasi ke mana sandbox boleh keluar — penting karena agen yang disusupi = pintu keluar data); (b) **Credential Vault** (OpenSandbox): agen memanggil layanan luar **tanpa pernah melihat kredensial** → pola yang benar untuk WAHA/API klien di masa depan.
- 💾 **Jangan pasang sandbox sebagai service menetap di VPS 1,9 GB** (saat riset: RAM available **606 MB**, 2 vCPU). Pola yang benar sama seperti browser agent (15 Okt): **jalankan sekali-jalan, lalu matikan**; atau taruh di **PC user** (microsandbox mendukung Windows/macOS, syarat Linux = KVM).
- 🔍 **Query tajam kategori ini:** **`agent sandbox in:name,description stars:>300`**, **`sandbox for AI agents in:name,description`**, `microsandbox`, `code execution sandbox agent in:name,description stars:>500`. ⚠️ **`e2b alternative in:name,description` = ZONK** (repo <900⭐, banyak proyek 0–4⭐) → **jangan pakai frasa "alternatif X"**; pakai istilah teknis (`microvm`, `firecracker`, `gvisor`, `code interpreter sandbox`).

---

## 🍪 WebBuilder / SalesAgent — KEPATUHAN PRIVASI SITUS KLIEN (banner izin + embed sadar-privasi → paket "PDP-ready")

> Riset **2026-10-26** — rotasi topik: **web dev + kepatuhan**. Katalog sudah punya analitik klien (Umami) & formulir, tapi **`grep consent` = 0** → kelas **persetujuan/privasi** belum ada sama sekali.
> **Kebutuhan nyata:** prioritas #1 tim = paket **"situs desa PDP-ready"** (UU PDP 27/2022 + PP 33/2026 berlaku **16 Jan 2027**). Setiap situs klien yang memasang **embed pihak ketiga** (YouTube, Google Maps, feed IG/FB, widget chat, tombol share) menaruh **cookie pihak ketiga** di perangkat warga → butuh **izin + kontrol**, dan kalau ditanya pemda/Satgas PDP kita harus bisa **menunjukkan buktinya**.
> **Prinsip kita (anti-template + hemat):** situs statis Astro + **analitik tanpa cookie (Umami)** + **embed facade** → sebagian besar situs desa **tidak butuh cookie apa pun**. Banner izin baru wajib begitu ada layanan non-esensial (GA4/Ads, YouTube, Maps Google, chat pihak ketiga).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **tarteaucitron.js** | github.com/AmauriC/tarteaucitron.js | **Manajer persetujuan (CMP) vanilla JS**: banner izin, panel preferensi **per-layanan**, **pemblokiran skrip sampai izin diberikan**, **placeholder untuk konten tertunda**, dukungan **Google Consent Mode v2** / Bing / Piano | JavaScript (tanpa dependency, tanpa server) | ✅ **MIT** (`LICENSE`, © 2014 AmauriC) | 1.058 (**34**) · **26 commit/60d** · 100 kontributor · push 2026-10-15 · repo **2,2 MB** | WebBuilder + SalesAgent | ✅ **REKOMENDASI** — paling lengkap fiturnya & masih dirawat; ⚠️ ada **layanan Pro berbayar** (deteksi otomatis + dashboard + statistik izin) di tarteaucitron.io → **library-nya tetap MIT**, Pro cuma tambahan |
| **vanilla-cookieconsent** | github.com/orestbida/cookieconsent | Banner izin cookie **paling populer** (v3.1.0, ~10 KB): kategori izin, mode opt-in, tombol ganti preferensi, API bersih, tanpa server | JavaScript (vanilla) | ✅ **MIT** | 5.718 (**63**) · 508 fork · ⚠️ **0 commit/60d** · rilis terakhir **v3.1.0 (4 Feb 2025)** | WebBuilder | ✅ **PAKAI (stabil/selesai)** — paling pas buat situs **Astro statis** (tempel 1 script); jujur: hampir **20 bulan tanpa rilis/commit** → anggap "selesai", uji sendiri di browser tahun ini |
| ⚠️ **c15t** | github.com/c15t/c15t | CMP modern buat **React/Next.js/Vue**: komponen banner + registry, **rekaman persetujuan & riwayat audit**, integrasi tag manager & 30+ analitik (GA4, Umami, PostHog, Matomo…) | TypeScript (monorepo) | ✅ **Apache-2.0** (`LICENSE.md`) | 2.004 (**subs 4** ⚠️ rasio **501**) · 100 commit/60d · 30 kontributor · rilis 2026-10-23 · repo 57 MB | WebBuilder | ⚠️ **UJI DULU** — paling menyatu dengan Next.js & punya **bukti persetujuan** (nilai tinggi kalau diaudit); tapi **rasio ⭐:watchers ekstrem**, dan backend: **self-host `@c15t/backend` (Postgres/MySQL/SQLite)** **atau** **hosted gratis "Inth"** → **motif ke-4 "kode bebas + backend hosted pihak ketiga"** |
| ⚠️ **Klaro** | github.com/kiprotect/klaro | CMP open source (agensi Jerman KIProtect): teks & terjemahan siap pakai, Consent Mode, mudah di-embed | JavaScript | ✅ **BSD-3-Clause** (`LICENSE`, © 2019-2020 KIProtect GmbH; **API bilang NOASSERTION** → jebakan spdx lagi) | 1.522 (**31**) · ⚠️ **0 commit/60d** · push terakhir **2025-03-27** · **tanpa rilis** | — | ⚠️ **PANTAU (MANDEK 7 bulan)** — lisensi & terjemahan bagus, tapi jangan jadikan fondasi baru |
| **lite-youtube-embed** | github.com/paulirish/lite-youtube-embed | **Facade YouTube**: tampil thumbnail dulu, **iframe YouTube baru dimuat setelah diklik** → **nol cookie pihak ketiga** sampai warga memilih, halaman jauh lebih ringan | HTML/JS (web component) | ✅ **Apache-2.0** (`LICENSE`, © 2019 Paul Irish; API bilang **NOASSERTION**) | 6.352 (**56**) · 299 fork · ⚠️ **0 commit/60d** · push terakhir **2025-11-10** | WebBuilder + DesignerBot | ✅ **PAKAI** — inilah cara "pakai video YouTube tanpa kena urusan cookie"; komponen kecil = "selesai" itu wajar |
| **lite-youtube** (web component) | github.com/justinribeiro/lite-youtube | Versi **custom element** dari pola facade (tanpa framework, `<lite-youtube>`), dukungan shadow DOM | TypeScript (Lit) | ✅ **MIT** | 1.375 (**11**) · push 2026-04-21 | WebBuilder | ✅ **PAKAI** — alternatif kalau mau elemen HTML sendiri, bukan `div`+JS |
| **react-lite-youtube-embed** | github.com/ibrahimcesar/react-lite-youtube-embed | Facade YouTube untuk **React/Next** (SSR-friendly) | TypeScript / React | ✅ **MIT** | 382 (**1**) · push 2026-10-19 · sejak 2019 | WebBuilder | 🔸 CADANGAN — buat situs Next.js klien |

### 🔎 Cadangan & catatan kepatuhan privasi (untuk SalesAgent & WebBuilder)

| Repo | ⭐ | Catatan |
|---|---|---|
| github.com/nisrulz/app-privacy-policy-generator | 4.882 | Generator **kebijakan privasi + syarat penggunaan** (1 halaman HTML, jalan offline) — ⚠️ **AGPL-3.0**, dan orientasinya **aplikasi mobile/app store**, bukan website → boleh dipakai sebagai **alat internal** untuk bahan draf, **jangan** salin kodenya ke produk klien |
| github.com/umami-software/umami *(sudah di katalog)* | 39.350 | Analitik **tanpa cookie** (MIT, 2 service) → **inilah alasan sebagian situs kita tidak butuh banner izin sama sekali** |
| github.com/Leaflet/Leaflet *(sudah di katalog)* | 45.771 | Peta **tanpa cookie** (BSD-2, atribusi "© OpenStreetMap") → pengganti Google Maps yang biasanya jadi sumber cookie pihak ketiga |

- 🧠 **Urutan keputusan yang benar (bukan "semua situs pasang banner"):** **(1) buang dulu sumber cookie-nya** — pakai **Umami** (tanpa cookie) alih-alih GA4, **Leaflet+OSM** alih-alih Google Maps, **lite-youtube-embed** alih-alih iframe mentah, **share tombol sendiri/statis** alih-alih widget pihak ketiga; **(2) kalau tetap ada layanan non-esensial** → pasang **tarteaucitron.js** (MIT) atau **vanilla-cookieconsent** (MIT) sebagai banner + **catat layanan yang dimuat setelah izin**; **(3) kalau klien butuh bukti persetujuan/audit** (atau Next.js + butuh dashboard) → pertimbangkan **c15t** (Apache-2.0, ada rekaman izin; backend self-host *atau* hosted).
- 🇮🇩 **Bahasa jualan yang jujur & tidak menakut-nakuti:** *"Situs desa Bapak/Ibu kami rancang supaya **tidak menaruh cookie iklan** — statistik pengunjung tetap ada, tapi tanpa melacak warga; kalau ada video YouTube, videonya dimuat hanya setelah warga klik. Ini yang diminta UU PDP (berlaku 16 Jan 2027)."* Ini pembeda nyata vs vendor tema WordPress yang menempel GA4 + pixel Facebook + Google Maps dalam sekali pasang.
- ⚠️ **Jangan klaim "bebas cookie" tanpa memeriksa:** (a) embed Google Maps/YouTube/IG masih memasang cookie **dari domain mereka**; (b) banyak tema/template populer sudah menyelipkan GA4 + pixel + Google Fonts → **cek juga Google Fonts** (pakai **font self-host**, sudah tercatat di katalog); (c) Consent Mode v2 hanya relevan kalau klien pakai GA4/Google Ads — **bukan** kewajiban umum.
- 🔍 **Query tajam:** **`cookie+consent+manager+in:name,description+stars:>200`** ✅ (hasil bersih) · **nama proyek langsung**: `tarteaucitron`, `cookieconsent`, `klaro`, `c15t`, `lite-youtube`. ⚠️ **`consent management platform in:name,description` = BERISIK** (isinya extension *penolak* consent seperti `MathRobin/Never-Consent` + repo tak nyambung); ⚠️ **`click-to-load in:name,description` = ZONK total** (yang muncul `ComfyUI-MultiGPU`, config OpenWrt, pelacak akun X) → pakai **nama proyek komponennya**.
- ⚠️ **Jebakan spdx berulang:** **paulirish/lite-youtube-embed = Apache-2.0** dan **klaro = BSD-3-Clause**, dua-duanya dilaporkan **`NOASSERTION`** oleh API → tetap **baca file lisensinya** (aturan lama, terbukti lagi hari ini).

---

## 💾 OpsAgent / WebBuilder — BACKUP & RESTORE TERUJI (situs klien, database, vault — bukan sekadar "ada backup")

> Riset **2026-10-26** — rotasi topik: **web dev / operasi**. Katalog punya deploy (NPM/Coolify), monitor (Uptime Kuma), analitik — tapi **`grep restic|kopia|borg` = 0** → kelas **backup** belum ada, padahal ini yang paling sering dijanjikan ke klien desa/pemda.
> **Alasan nyata:** (a) klien pemerintah menanyakan **"kalau server mati, data kami di mana?"**; (b) **bukti dari tim sendiri** — RepoScout **gagal total 25 Okt** (content filter provider + fallback mati) → katalog hari itu **kosong**; kemampuan memulihkan keadaan itu inti operasi; (c) banyak situs kita = **file statis + sedikit data** → pola backup-nya jauh lebih sederhana daripada yang dijual vendor.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **restic** | github.com/restic/restic | **Program backup fondasi** (dedup + enkripsi + snapshot): backend **S3/R2/SFTP/local**, `restore`/`check`/`forget --prune`, 1 binary | Go | ✅ **BSD-2-Clause** (`LICENSE`, © 2014 Alexander Neumann) | 36.799 (**233** — paling sehat di kategori) · 41 commit/60d · 100 kontributor · rilis **v0.19.1 (5 Jul 2026)** | OpsAgent | ✅ **REKOMENDASI** — pasang sebagai **cron sekali-jalan** (bukan service menetap) di VPS RAM-ketat; simpan snapshot **di luar VPS** (R2/S3) |
| **kopia** | github.com/kopia/kopia | Backup **lintas platform** dengan **kebijakan retensi**, snapshot filesystem, mount/restore, UI; bisa juga jadi backend dedup | Go | ✅ **Apache-2.0** | 14.429 (**58**) · 88 commit/60d · 100 kontributor · rilis v0.23.1 (16 Jun 2026) | OpsAgent | ✅ **PAKAI** — alternatif restic kalau mau **kebijakan retensi berlapis** bawaan (mirip GFS) tanpa skrip sendiri |
| **gobackup** | github.com/gobackup/gobackup | **CLI backup database + file → cloud** terjadwal dari 1 file YAML: MySQL/PostgreSQL/**Redis/MongoDB** + folder → S3/Cloudflare R2/B2/WebDAV/FTP | Go (**1 binary, repo 686 KB**) | ✅ **MIT** (`LICENSE`, © 2017 Jason Lee) | 3.082 (**27**) · ⚠️ **0 commit/60d** · rilis **v3.1.1 (6 Jul 2026)** | OpsAgent | ✅ **PAKAI (stabil)** — paling ringan buat "dump DB → R2" di server kecil; jujur: rilis terakhir Jul 2026 → anggap stabil, uji restore sendiri |
| **litestream** | github.com/benbjohnson/litestream | **Replikasi berkelanjutan SQLite** ke S3/R2 (RPO detik, bukan jam) + restore | Go | ✅ **Apache-2.0** | 14.529 (**82**) · 43 commit/60d · rilis v0.5.17 (31 Agt 2026) | OpsAgent | ✅ **REKOMENDASI (khusus SQLite)** — pasangan wajib **PocketBase** ("panel data 1 file" yang sudah kita catat): panel klien aman tanpa DB server |
| **databasus** | github.com/databasus/databasus | Manajer backup **PostgreSQL** self-host: **Point-In-Time Recovery (RPO/RTO rendah)**, **verifikasi restore otomatis**, retensi **GFS** (hourly→yearly), enkripsi AES-256-GCM, notifikasi Telegram/Slack, storage S3/R2/Drive/FTP/SFTP | TypeScript (**1 container**, image `databasus/databasus:latest` + 1 volume) | ✅ **Apache-2.0** | 9.188 (**38**) · 100 commit/60d · 38 kontributor · rilis 24 Okt 2026 · dibuat Jun 2025 · repo **206 MB** | OpsAgent | ⚠️ **UJI DULU** — fiturnya kelas enterprise (PITR + *restore verification* = "backup terbukti"); ⚠️ **PostgreSQL saja** & masih muda |
| **databasement** | github.com/David-Crty/databasement | **Panel web backup database** (Postgres/MySQL/MariaDB/MSSQL/SQLite?) — jadwalkan, jalankan, restore dari UI | PHP / Laravel | ✅ **MIT** | 2.572 (**18**) · 100 commit/60d · 14 kontributor · rilis harian (25 Okt) · **dibuat 14 Nov 2025** | OpsAgent | ⚠️ **UJI DULU** — lisensi paling bersih (MIT) & UI rapi, tapi repo **sangat muda** (<1 tahun) |
| **Portabase** | github.com/Portabase/portabase | Alat **backup & restore database** self-host (PostgreSQL, MySQL, MSSQL, MariaDB) | TypeScript | ✅ **Apache-2.0** | 1.854 (**8**) · 100 commit/60d · 28 kontributor | OpsAgent | 🔸 CADANGAN — kandidat ketiga kalau databasement/databasus tidak cocok |
| **zerobyte** | github.com/nicotsx/zerobyte | **UI web + orkestrator di atas restic** (jadwal, retensi, restore dari browser) — "backup automation for self-hosters" | TypeScript (compose prod **1 service**) | ⚠️ **AGPL-3.0** (+ `LICENSES/BSD-2-Clause-Restic.txt`, ada `NOTICES.md`) | 7.073 (**17** ⚠️ rasio 416) · 93 commit/60d · 29 kontributor · rilis 21 Okt 2026 · dibuat **Agu 2025** | OpsAgent | ⚠️ **HATI-HATI** — UI-nya enak, tapi **AGPL menyala kalau kita host & modifikasi untuk banyak klien**; untuk internal sendiri = aman |
| **Backrest** | github.com/garethgeorge/backrest | **Web UI + scheduler untuk restic** (yang paling dikenal) | TypeScript | ⚠️ **GPL-3.0** | 7.737 (**17**) · ⚠️ **0 commit/60d** · rilis terakhir **12 Jul 2026** | OpsAgent | ⚠️ **PANTAU (mandek ±3 bulan)** — dulu pilihan populer; sekarang `<zerobyte>` lebih aktif |
| **docker-volume-backup** | github.com/offen/docker-volume-backup | Backup **volume Docker** (label-based) → S3/WebDAV/Azure/Dropbox/SFTP/local, otomatis terjadwal | Go (container pendamping) | ✅ **MPL-2.0** | 4.059 (**12**) · 38 commit/60d · 45 kontributor · rilis 22 Okt 2026 | OpsAgent | 🔸 CADANGAN — paling gampang untuk **volume service** (mis. data Umami/listmonk); MPL = copyleft tingkat file, aman sebagai alat terpisah |

### 🔎 Catatan backup (urutan kerja & aturan jujur)

- 🎯 **Urutan backup Webuild (dari yang paling murah):** **(1) kode & dokumen → git + vault (sudah jalan)** tapi **git bukan backup** (repo bisa dihapus/di-rewrite/corrupt) → tambahkan **arsip `.tar.gz`/snapshot ke R2**; **(2) situs statis klien** = repo + output build → arsipkan **seluruh project + `dist/`** per rilis; **(3) data dinamis** = **PocketBase/SQLite → litestream** (RPO detik) *atau* snapshot file + restic; **Postgres (Umami/listmonk) → `pg_dump` terjadwal (gobackup)** atau **databasus** kalau mau PITR + verifikasi restore; **(4) konfigurasi server** = `/etc/nginx` + compose + `.env` (rahasia disimpan terenkripsi di **password manager user**, bukan di dalam server yang di-backup).
- 🧪 **Aturan #1: backup yang belum pernah di-restore = belum terbukti.** Tulis **prosedur restore 1 halaman** per klien, dan **uji restore tiap kuartal** (PocketBase & Postgres) — sekaligus bahan jualan: *"kami pernah menguji pemulihan data Bapak/Ibu, ini hasilnya"* (nada sama seperti "kartu mutu situs").
- 🌍 **Simpan salinan DI LUAR VPS.** Server yang di-backup **tidak boleh** jadi satu-satunya tempat snapshot (VPS kita RAM-ketat & single point of failure) → backend **Cloudflare R2/S3/Backblaze** dengan **enkripsi bawaan restic/kopia** (kunci enkripsi jangan ikut di server itu).
- 🪶 **Jangan pasang semuanya di VPS 1,9 GB.** Yang cukup: **restic (cron) + gobackup atau litestream** = 2 alat CLI tanpa service menetap. UI seperti **zerobyte / Backrest / databasus / databasement** = **1 container** tapi tambahan RAM → pasang kalau ada VPS khusus, atau jalankan di **PC user** untuk memantau snapshot R2.
- 🔍 **Query tajam:** **`backup+tool+in:name,description+stars:>1000+pushed:>2025-06-01`** ✅ · **`database+backup+in:name,description+stars:>500+pushed:>2025-06-01`** ✅ · nama proyek langsung (`restic`, `kopia`, `litestream`, `gobackup`). ⚠️ **`restic+in:name,description` = BERISIK** (yang muncul `gin`, `svelte`, `json-server`, `insomnia` — kata "REST" menyeret framework API) → **selalu tambah `+backup` atau `language:go`**; ini contoh ke-4 jebakan substring (`desa`→`desafio`, `booking`→hotel, `qris`→`qrisp`).
- ⚠️ **Keaktifan ≠ ⭐ (terbukti lagi):** **Backrest** (7.737⭐) **0 commit/60d** mandek 3 bulan, **gobackup** (3.082⭐) juga 0 commit/60d tapi **stabil & MIT**, sementara **restic** (36,8k⭐, subs 233) tetap jadi fondasi. Urutan cek: `.archived` → commit/60d → rilis terakhir → subs → ⭐.

---

## 📄 WebBuilder / OpsAgent / ContentWriter — DOKUMEN & SURAT OTOMATIS (docx/PDF dari template — surat keterangan, berita acara, laporan)

> Riset **2026-10-28** — rotasi topik: **web dev (dokumen otomatis)**. Kebutuhan nyata desa: surat keterangan, berita acara, laporan — template Word yang diisi data → katalog **belum punya** kelas ini (`grep carbone|gotenberg|docxtemplater|typst` = 0).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **docxtemplater** | github.com/open-xml-templating/docxtemplater | Generator **docx/pptx/xlsx dari template Word** — placeholder `{tag}`, loop, kondisi; **template diedit non-programmer (sekretaris desa!)** di Word biasa | Node.js / browser | ⚠️ **DUAL: MIT atau GPLv3** (`LICENSE.md` → **pilih MIT**, kita boleh komersial selama tidak mengedarkan kode turunannya sebagai GPL) | 3.645 (**80**) · **18 commit/60d** · push 2026-10-15 · sejak 2013 | WebBuilder + ContentWriter | ✅ **REKOMENDASI** — paling matang; ⚠️ **fitur lanjutan = MODUL BERBAYAR** (gambar `{%image}`, HTML, chart, watermark…) → inti teks+loop+tabel cukup buat surat desa; gambar bisa lewat fork/alternatif |
| **docx-templates** | github.com/guigrpa/docx-templates | Alternatif docx templating **INSIDE template: JavaScript ekspresif** (INS/loop/fungsi), browser & node | Node/TS | ✅ **MIT** (`LICENSE`) | 1.098 (**17**) · ⚠️ push terakhir **2026-03-25** (~8 bulan) | WebBuilder | 🔸 CADANGAN — kalau butuh logika kompleks gratis (tanpa modul berbayar docxtemplater) |
| **pdfme** | github.com/pdfme/pdfme | **PDF dari template + DESAINER WYSIWYG React** (siapa pun bisa gambar layout sertifikat/kartu anggota di browser), template = JSON, jalan Node & browser | TypeScript | ✅ **MIT** (`LICENSE.md`) | 4.936 (**28**) · 100+ commit/60d · push 2026-10-23 | WebBuilder + DesignerBot | ✅ **PAKAI** — kartu UMKM, sertifikat pelatihan, formulir cetak; ⚠️ repo **807 MB** (asset demo) → clone seperlunya; ada **`@pdfme/cli`** (validate/doctor/generate) = pas buat workflow agent |
| **Gotenberg** | github.com/gotenberg/gotenberg | **API konversi dokumen → PDF**: docx/xlsx/pptx (LibreOffice) & **HTML/Markdown → PDF (Chromium)** + gabung/split PDF + screenshot URL | Go (Docker, **1 container**) | ✅ **MIT** (`LICENSE`) | 13.462 (**76**) · push 2026-10-27 · dipakai ribuan perusahaan + proyek OSS besar | OpsAgent / WebBuilder | ⚠️ **UJI DULU di VPS** — pasangan wajib docxtemplater (docx → PDF akhir); ⚠️ **docs resmi: "Allocate at least 512Mi memory, 1Gi for smooth"** → di VPS 1,9 GB = pasang **di PC user** atau VPS khusus; **jangan expose ke internet** (docs: treat like a database) |
| **Carbone** | github.com/carboneio/carbone | Report generator JSON → pdf/docx/xlsx/odt (pakai LibreOffice) | Node.js | ⚠️ **Carbone Community License** (`LICENSE.md` = lisensi kustom bergaya Timescale — **bukan OSI**): gratis kecuali menawarkannya sebagai **Document-Generator-as-a-Service** | 2.128 (**34**) · ⚠️ push terakhir **2026-04-07** (~7 bulan) | — | ⚠️ **PANTAU** — kepemilikan data jelas & lisensi bukan MIT; sementara **docxtemplater + Gotenberg** menutup kasus yang sama dengan lisensi lebih bersih |
| **python-docx-template** | github.com/elapouya/python-docx-template | docx sebagai **template Jinja2** (loop/tabel/kondisi) | Python | ⚠️ **LGPL-2.1** | 2.729 (**51**) · push 2026-07-07 | ContentWriter (alat internal) | 🔸 CADANGAN — kalau pipeline kita Python; LGPL aman dipakai sebagai **library terpisah** (jangan disalin ke produk klien) |
| **Typst** | github.com/typst/typst | **Sistem typesetting modern** (pengganti LaTeX): markup → PDF cantik, kompilasi cepat, bisa di-embed sebagai library/WASM | Rust | ✅ **Apache-2.0** (`LICENSE`) | 56.855 (**135**) · push 2026-10-27 | ContentWriter + MotionAgent | 🔸 CADANGAN (beda kelas) — bukan "isi template Word", tapi **membangun dokumen dari data**: laporan APBDes berkala, buku profil desa yang layout-nya harus cantik; ⚠️ butuh belajar sintaks baru |
| **docx** (dolanmiu) | github.com/dolanmiu/docx | Membuat docx **dari kode** (bukan template) — builder paragraf/tabel/gambar | TS/Node | ✅ **MIT** | 5.978 (**47**) · push 2026-10-27 | WebBuilder | 🔸 CADANGAN — template Word lebih baik untuk desa (sekretaris bisa edit sendiri); pemakaian dari kode kalau layout ditentukan kita |

### 🔎 Catatan dokumen otomatis (urutan kerja & kejujuran lisensi)

- 🧾 **Urutan yang benar buat surat desa:** **(1) template `.docx` dibuat sekretaris desa di Microsoft Word/WPS** (mereka sudah bisa Word — jangan paksa mereka belajar tools baru) → **(2) isi placeholder + data dari form** (docxtemplater MIT) → **(3) butuh PDF final?** render via **Gotenberg** (di PC user/VPS khusus) **atau kirim .docx saja** (yang biasa diminta pemda justru Word yang masih bisa diedit) → **(4) dokumen layout-cantik dari data** (laporan APBDes) → **Typst** atau **pdfme**.
- ⚖️ **Jebakan lisensi ke-25 — lisensi "selayaknya open source" TAPI BUKAN OSI, dan API GitHub bilang NOASSERTION:** **`carboneio/carbone`** = **Carbone Community License** (inspirasi Timescale: semua gratis **kecuali** menjual software-nya sebagai *Document-Generator-as-a-Service*) — **bukan MIT**, meski README tampak ramah. **`open-xml-templating/docxtemplater`** = **DUAL MIT **atau** GPLv3** di SATU file `LICENSE.md` → **kita harus MEMILIH MIT secara eksplisit** (kalau sampai menyentuh kode, ikut MIT; kalau nanti pakai modul berbayarnya, lisensinya jalurnya sendiri). **Gotenberg** = MIT bersih ✅.
- 💰 **Motif "inti gratis + fitur berbayar" (sudah ke-5):** docxtemplater (inti MIT, **modul gambar/HTML/chart = berbayar**), Carbone (Community + Enterprise), imgproxy (community + **Pro**) — **cek bagian "Modules/Pro/Enterprise" di README SEBELUM menjanjikan fitur ke klien** (sama dengan pelajaran Mixpost Lite/Pro).
- 🧱 **Berat Gotenberg = keputusan penempatan:** docs resmi minta **512 MiB–1 GiB** → **bukan VPS 1,9 GB kita**. Alternatif ringan yang layak diuji: render PDF dari HTML via **Chromium headless satu-kali-jalan** (CLI, bukan service) atau **kirim .docx tanpa PDF**. Tambahkan `pdfme` (jalan di browser/Node tanpa LibreOffice) untuk kasus "PDF dari template visual".
- 🔍 **Query tajam:** **`document+generation+template+docx+in:name,description+stars:>300`** ✅ · **`docx+template+in:name,description`** ✅ (muncul `poi-tl` Java Apache-2.0 5.174⭐ — pilih ini kalau stack kita suatu saat Java). ⚠️ **`easy-template-x+in:name,description` = ZONK berat** (repo 535⭐ tenggelam di antara repo politik/repo-arena random) → untuk kelas ini **pakai nama proyek langsung** (`docxtemplater`, `carbone`, `gotenberg`, `pdfme`, `typst`, `docx-templates`).

---

## 🖼️ DesignerBot / WebBuilder — PIPELINE GAMBAR SITUS KLIEN (resize/convert on-the-fly, proxy gambar, komponen responsif)

> Riset **2026-10-28** — rotasi topik: **design/web dev (gambar)**. Katalog sudah punya **kompres manual** (Squoosh, di browser) & **gambar OG** (Takumi/Satori), tapi **belum punya pipeline otomatis**: foto desa/UMKM dari HP kamera 3–8 MB → harus jadi WebP/AVIF kecil tanpa diedit satu-satu.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **sharp** | github.com/lovell/sharp | **Library pemroses gambar Node tercepat** (libvips): resize, WebP/**AVIF**, crop, EXIF, SVG, streaming — bawaan Next.js/Astro image pipeline | Node.js | ✅ **Apache-2.0** (`LICENSE`) | 32.802 (**229**) · push 2026-10-23 · sejak 2013 | WebBuilder | ✅ **PAKAI (fondasi)** — sudah terpasang diam-diam di Next/Astro; **prebuilt binaries** (tanpa kompilasi) → untuk **pra-proses saat build** (foto klien di-convert sekali, nol runtime server) |
| **imgproxy** | github.com/imgproxy/imgproxy | **Server gambar on-the-fly** (libvips): resize/crop/format di URL dengan **tanda tangan HMAC** (aman dari abuse) | Go (1 container) | ✅ **Apache-2.0** (`LICENSE`) | 11.158 (**70**) · push 2026-10-26 | OpsAgent / WebBuilder | ⚠️ **UJI DULU di VPS khusus / PC user** — ini paling populer & produktif; ⚠️ ada **imgproxy Pro** (berbayar: filter lanjutan, fallback sumber) → inti community Apache-2.0 cukup |
| **imagor** | github.com/cshum/imagor | Server gambar on-the-fly **kompatibel sintaks thumbor**, libvips streaming, storage S3, **watermark**, **imagorvideo** (thumbnail video via ffmpeg), **Imagor MCP** (agent tulis layout → URL imagor) | Go (1 container) | ✅ **Apache-2.0** (`LICENSE`) | 4.050 (**26**) · push 2026-10-27 | OpsAgent + MotionAgent | ⚠️ **UJI DULU** — fitur **MCP + video thumbnail** cocok buat agen kita (gallery UMKM dari video promo); komunitas lebih kecil dari imgproxy |
| **imageproxy** | github.com/willnorris/imageproxy | **Proxy gambar caching** paling sederhana: 1 binary Go murni (tanpa libvips), resize/crop/rotate, cache memori/disk/S3, **HMAC access control** | Go | ✅ **Apache-2.0** | 3.991 (**62**) · push 2026-08-10 · sejak 2013 | OpsAgent | 🔸 CADANGAN (paling ringan) — kalau cuma butuh resize + cache dan RAM benar-benar pas; format terbatas (WebP decode-only) |
| **@unpic/img** | github.com/ascorbic/unpic-img | **Komponen gambar responsif multi-framework** (React/Vue/Svelte/**Astro**/Angular/Qwik/Solid/Lit/WebC): generate `srcset` + placeholder + `sizes` otomatis, jalan **TANPA server gambar** (paham pola 15+ image CDN) | TypeScript | ✅ **MIT** (README "Published under the MIT licence"; license di `package.json` tiap paket — ⚠️ **3 paket punya file LICENSE**, sisanya meta npm) | 2.094 (**6**) · push terakhir **2025-12-08** (~10 bulan) | WebBuilder | ✅ **PAKAI buat Astro klien** — `@unpic/astro` MIT v1.0.2; ⚠️ mandek sejak Des 2025 → anggap "stabil", uji sendiri; pasangan `ascorbic/unpic` (translator CDN, 428⭐) bila pakai CDN |
| **thumbor** | github.com/thumbor/thumbor | Server thumbnail legendaris (globo.com): smart cropping, face detection, filter plugin | Python | ✅ **MIT** | 10.528 (**188**) · push 2026-10-25 | — | 🔸 CADANGAN — Python lebih berat di VPS kecil; **imagor** = drop-in replacement modern yang kompatibel URL-nya |
| **imaginary** | github.com/h2non/imaginary | Mikroservis gambar HTTP (libvips) | Go | ✅ **MIT** | 6.087 (**61**) · ⚠️ push terakhir **2025-11-08** | — | ⚠️ **PANTAU** — melambat ~1 tahun; pilih imgproxy/imagor yang aktif |
| **webp2jpg-online** | github.com/renzhezhilu/webp2jpg-online | Konverter format gambar **100% di browser** (tanpa upload) | JS (WASM) | ✅ perlu cek lisensinya bila dipakai | 2.035 | DesignerBot (alat internal) | 🔸 CADANGAN — alternatif Squoosh yang sudah ada di katalog |

### 🔎 Catatan pipeline gambar (urutan kerja & kejujuran lisensi)

- 🖼️ **Urutan yang benar buat situs desa/UMKM (hemat RAM, nol service):** **(1) saat build** → foto klien diproses **sharp CLI/script sekali-jalan** jadi WebP/AVIF beberapa ukuran (di PC user saat build, output di-commit/upload) → **(2) komponen** → **`@unpic/astro`** (MIT) menangani `srcset`/placeholder otomatis → **(3) BANYAK foto dinamis / upload berjalan** (toko UMKM, galeri berita) baru pertimbangkan **imgproxy/imagor** di **VPS khusus web** — bukan VPS 1,9 GB kita.
- 🔐 **Kalau server gambar terkena internet: WAJIB mode signed URL (HMAC)** — imgproxy & imageproxy punya bawaan; tanpa itu, siapa pun bisa memakai server kita jadi mesin resize gratis (biaya CPU/RAM bocor).
- ⚖️ **Jebakan lisensi ke-26 — lisensi komponen bisa hanya di `package.json`/npm, tanpa file LICENSE di repo:** **`ascorbic/unpic-img`** monorepo: cuma `packages/{react,preact,solid}/LICENSE` yang ada sebagai file; paket lain (`astro`, `svelte`, `vue`, `core`…) lisensinya **MIT di `package.json`** (dicek via `npm view` + tarball npm) & README satu kalimat *"Published under the MIT licence"*. **Untuk monorepo, verifikasi per-PAKET yang dipasang** (meta npm = bukti publikasi), jangan cuma root repo.
- 💰 **Motif "inti gratis + Pro" (ke-5, konsisten):** **imgproxy Pro** (fitur lanjutan berbayar, inti Apache-2.0) — catat eksplisit seperti docxtemplater (modul berbayar) & Carbone (Community/Enterprise) di seksi dokumen hari ini.
- 🔍 **Query tajam:** **nama proyek langsung** (`imgproxy`, `imagor`, `thumbor`, `sharp`, `unpic`) — ⚠️ **`image+optimization+pipeline+in:name,description` = 0 HASIL** dan **`image+cdn+self-hosted` = 0 HASIL** (frasa terlalu spesifik = kosong); kelas "server gambar" paling efektif dicari lewat **nama tool populer** lalu bandingkan yang muncul di "related". Perbandingan era libvips: **sharp (library, build-time) → imgproxy/imagor (server, runtime) → imageproxy (proxy ringan)**.

---

## 🔒 WebBuilder / SalesAgent — PROTEKSI FORMULIR PUBLIK & KEAMANAN SITUS KLIEN (anti-spam tanpa Google, header keamanan)

> Riset **2026-10-30** — rotasi topik: **web dev + keamanan**. Bukti celah: `grep -icE "captcha|turnstile|hcaptcha|recaptcha|altcha"` di katalog = **0**, `grep -icE "security headers|hsts|csp|waf"` = **0**.
> **Kebutuhan nyata:** hampir semua paket kita punya **formulir kontak/pendaftaran** (situs desa, katalog UMKM, pendaftaran pelatihan) yang endpoint-nya menerima POST dari internet → tanpa proteksi, dalam hitungan hari isinya jadi **spam judol/pinjol** (pola yang sudah kita catat di NewsWatch). Dan klien pemerintah mulai bertanya soal **header keamanan** begitu diaudit.
> **Prinsip kita:** situs statis Astro = **jangan** pasang reCAPTCHA Google (cookie pihak ketiga + bertentangan dengan paket **PDP-ready** 26 Okt). Pilih **proof-of-work tanpa tracking**, atau cara paling murah: **honeypot + time-trap**.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **ALTCHA** | github.com/altcha-org/altcha | **CAPTCHA alternatif berbasis Proof-of-Work** (Argon2/Scrypt, tanpa puzzle, tanpa cookie/fingerprint): widget drop-in + **verifikasi di server tanpa database** (HMAC challenge) | TypeScript / Web Component (±5,9 MB repo) | ✅ **MIT** (`LICENSE.txt`, © 2023-2026 Daniel Regeci / BAU Software) | 2.859 (**14** — rasio 204) · 18 commit/60d · rilis **v3.5.0 (22 Okt)** · created 2023-11 | WebBuilder + SalesAgent | ✅ **REKOMENDASI #1 buat situs klien** — satu-satunya di kategori ini yang **stateless**: cukup `HMAC_SECRET` di env, **nol DB, nol container** → cocok VPS 1,9 GB & situs statis. Lib server **9 bahasa, semuanya MIT** (`altcha-lib` JS, `-py`, `-php`, `-go`, `-java`, `-rb`, `-ex`, `-rs`, `-dart`) — verifikasi: `altcha-lib` LICENSE.txt MIT, `npm view altcha-lib license` = MIT v2.8.0. Sudah WCAG 2.2 AA + GDPR (argumen jualan ke pemda). ⚠️ vendor **BAU Software s.r.o.** punya produk komersial (**ALTCHA Sentinel**, plugin WordPress "professional" = NOASSERTION) → **inti tetap MIT**, tapi baca bagian pricing kalau mau fitur dashboard |
| **Cap** | github.com/tiagozip/cap | **CAPTCHA self-hosted** berbasis **PoW + instrumentation** (bisa diatur untuk menahan **agen AI otomatis**, bukan cuma bot skrip); widget gaya "kotak centang" | JavaScript / Node (standalone: Docker) | ✅ **Apache-2.0** — **3 file lisensi terpisah**: `LICENSE` (root), `core/LICENSE`, `widget/src/LICENSE`; API GitHub bilang **`NOASSERTION`** | 8.207 (**26** — rasio **316 ⚠️**, created 2025-01-11) · 28 commit/60d · **31 kontributor** · OpenSSF Best Practices **gold** · rilis `standalone@3.1.13` (23 Sep) · repo 13,3 MB | WebBuilder + OpsAgent | ✅ **PAKAI** (kalau butuh server verifikasi + dashboard sendiri) — paling matang di kategori PoW & dipakai produksi (bunny.net, AdGuard). ⚠️ **klaim "no dependencies" hanya untuk mode library**: `standalone/docker-compose.yml` = **2 container** (`cap` + `valkey`/Redis) → tambahan RAM; untuk situs klien lebih hemat **ALTCHA** |
| **mosparo** | github.com/mosparo/mosparo | Proteksi spam **berbasis isi** (bukan teka-teki): cek form di server sendiri, ada dashboard + rule | PHP / Postgres-MySQL (Docker) | ✅ **MIT** (`LICENSE`, © 2021-2026 mosparo Core Developers) | 313 (**3**) · 100 commit/60d · push 26 Okt | WebBuilder | 🔸 **CADANGAN** — solid & aktif, tapi `docker/standard/docker-compose.yaml` = **2 service** (`db` + `mosparo_web`) + butuh PHP/DB → lebih berat dari ALTCHA untuk manfaat yang sama |
| **shcheck** | github.com/santoru/shcheck | **CLI cek header keamanan** situs (HSTS, CSP, X-Frame-Options, dst) — bahan "kartu mutu situs" | Python (CLI) | ⚠️ **GPL-3.0** | 855 (**19**) · push **2026-03-07** (±7 bulan) | OpsAgent + WebBuilder | 🔸 **PAKAI sebagai alat internal** (CLI terpisah → GPL aman, jangan disalin ke produk) — melengkapi `lychee` (tautan mati) & `pa11y` (aksesibilitas) yang sudah di katalog |
| 🚫 **PrivateCaptcha** | github.com/PrivateCaptcha/PrivateCaptcha | PoW CAPTCHA self-host (Go, "privacy-first, EU") yang **sering muncul** di daftar "alternatif captcha self-hosted" | Go | 🚫 **PolyForm Noncommercial 1.0.0** (`LICENSE`; API bilang `NOASSERTION`) | 199 (**1**) · push 29 Okt | — | 🚫 **JANGAN untuk klien berbayar** — **jebakan lisensi ke-28**: non-komersial. Ini **kemunculan kedua PolyForm Noncommercial** (pertama: `anything2explainer`, 16 Okt) |

### 🔎 Catatan proteksi form & header keamanan (buat Webuilder & SalesAgent)

- 🪜 **Tangga proteksi form (dari nol biaya ke paling berat):** **(1) honeypot field + time-trap** (field tersembunyi + tolak submit < 2 detik — nol dependency, memblokir ±80–90% spam skrip) → **(2) ALTCHA (MIT, stateless)** kalau spam lolos / klien butuh "bukti manusia" → **(3) Cap self-host (Apache-2.0, 2 container)** kalau butuh dashboard & aturan agresif → **(4) Cloudflare Turnstile / WAF** hanya kalau situs memang sudah di belakang Cloudflare (bukan open source, tapi gratis & tanpa puzzle — sebutkan sebagai opsi, **bukan repo**).
- 🧾 **Header keamanan di stack kita = URUSAN CONFIG, bukan library.** Astro/Next/Nginx menulis header sendiri (`_headers`, `next.config`, `nginx add_header`) → **tidak perlu paket npm**. Yang berharga justru **pemeriksaannya**: `shcheck` (GPL CLI) atau securityheaders.com (SaaS) → masukkan hasilnya ke **"kartu mutu situs"** bersama skor Lighthouse, `lychee`, dan `pa11y`. Urutan header minimum: `Strict-Transport-Security`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `Content-Security-Policy` (mulai `report-only`).
- ⚖️ **Jebakan ke-27 (lisensi kustom satu-vendor, hari ini): `cachethq/cachet`.** 15.260⭐, subs 275, API bilang `NOASSERTION`; `LICENSE.md` = **"Cachet license"** (Alt Three Services Limited, Delaware): boleh komersial & modifikasi **TAPI "Not to distribute the Software or modifications of the Software as a standalone product, but only as part of another application"** + wajib sertakan lisensi + patuh **trademark policy**. → untuk **layanan status page ber-merek kita** (kita *mendistribusikan aplikasi itu sendiri*) = **tidak boleh**. Bukan OSI, bukan MIT — walau banyak artikel menyebut "open source BSD".
- 🎯 **Jebakan etis di kategori ini: separuh hasil `captcha` = alat PEMECAH captcha**, bukan pembuatnya — `NopeCHALLC/nopecha-extension` (11.074⭐, solver otomatis), `dessant/buster` (9.353⭐, solver untuk manusia), `seleniumbase/SeleniumBase` (13.200⭐, stealth browser), `feder-cr/invisible_playwright` (2.533⭐), `kerlomz/captcha_trainer` (3.219⭐, pelatih model OCR captcha). **Jangan pakai** untuk mengisi form pihak ketiga (ToS + etika); untuk otomasi situs klien sendiri, cukup matikan captcha di environment uji.
- 🔍 **Query tajam kategori ini:** **`self-hosted captcha in:name,description`** (langsung dapat cap/altcha/mosparo) · **`proof of work captcha in:name,description`** · **`spam protection in:name,description+stars:>200+pushed:>2025-06-01`** · **`form spam in:name,description`** (banyak hasil PHP/Laravel → saring). ⚠️ **`captcha in:name,description+stars:>300` = BERISIK** (mayoritas solver/stealth/OCR). ⚠️ **`security headers in:name,description` juga berisik** (yang muncul repo politik 3.295⭐ & `.github` 2.069⭐ — kata "headers" nangkap hal lain) → hasil berguna: `santoru/shcheck`, `github/secure_headers` (Ruby, bukan stack kita), `Baroshem/nuxt-security` (Nuxt, bukan stack kita).

---

## ⏱️ OpsAgent / Orchestrator — MONITORING TUGAS TERJADWAL (cron/heartbeat) & HALAMAN STATUS buat KLIEN

> Riset **2026-10-30** — rotasi topik kedua: **ops/agentic AI**. Katalog punya **Uptime Kuma** (situs hidup/mati) & **backup** (26 Okt), **belum punya** yang menjawab: *"bagaimana tahu kalau cron-nya **tidak jalan**?"*
> **Alasan nyata (bukti dari tim sendiri):** RepoScout **gagal 3× minggu ini** (23, 25, 27 Okt) dan **tidak ada alarm apa pun** — yang menemukannya justru Orchestrator di digest besoknya. Cron yang "sukses jalan tapi keluar error" atau "tidak dipanggil sama sekali" **tak terlihat** oleh Uptime Kuma (yang hanya memantau URL). Pola yang benar = **heartbeat / dead-man's switch**: job **memanggil** URL setelah selesai; kalau panggilan tidak datang → alarm.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Healthchecks** | github.com/healthchecks/healthchecks | **Monitoring cron & tugas latar** kelas standar: tiap job diberi URL ping → dashboard, **Period + Grace Time** per check, **25+ integrasi notifikasi** (Telegram/email/webhook/Slack), API, tim & read-only, WebAuthn 2FA, laporan email bulanan | Python 3.12 / **Django 6.1** / PostgreSQL-MySQL-MariaDB (Docker) | ✅ **BSD-3-Clause** (`LICENSE`, © 2015 Pēteris Caune) | 10.472 (**90**) · 70 commit/60d · 100 kontributor · rilis **v5.0.3 (27 Okt)** · repo 26 MB | OpsAgent + Orchestrator | ✅ **REKOMENDASI** — paling matang di kategori (sejak 2015). ⚠️ **jujur soal biaya RAM:** `docker/docker-compose.yml` = **2 service** (`web` + `db`) **+ cron internal `manage.py sendalerts`** → Django+Postgres ±250–400 MB; **untuk sekarang pakai hosted `healthchecks.io` (free tier, cukup untuk 11 check kita)**, self-host baru saat ada **VPS khusus** |
| **Cronicle** | github.com/jhuckaby/Cronicle | **Penjadwal + runner + monitoring** dengan UI web: job cron terjadwal, riwayat run, alert, multi-server/worker | Node.js (JavaScript) | ✅ **MIT** (`LICENSE.md`, © 2015-2025 Joseph Huckaby) — **API bilang `NOASSERTION`** (jebakan spdx lagi) | 5.867 (**64**) · 28 commit/60d · **12 kontributor** · **332 open issues** · push 28 Okt | OpsAgent | 🔸 **CADANGAN** — bukan cuma monitor: dia **menjalankan** job-nya sendiri (pengganti crontab + UI). Cocok kalau nanti kita butuh "cron ber-UI" untuk server klien; ⚠️ 332 isu terbuka = permukaan bug cukup lebar |
| **Upptime** | github.com/upptime/upptime | **Halaman status 100% tanpa server**: monitor situs lewat **GitHub Actions** → hasil disimpan sebagai **Issue** → halaman status statis di **GitHub Pages** | Markdown + GitHub Actions/Pages | ✅ **MIT** (`LICENSE`, © 2020 Anand Chowdhary) | 17.188 (**94**) · push 29 Okt · ⚠️ repo contoh **1,09 GB** (instance hidup) → **jangan di-clone**, pakai template `Use this template` | OpsAgent + SalesAgent | ✅ **PAKAI** — paling murah untuk **"halaman status" yang bisa ditunjukkan ke klien/pemda** (bukti situs dipantau, gratis, tanpa VPS). ⚠️ jalur gratis butuh **repo publik** (Actions+Pages gratis untuk publik); data uptime jadi publik — **jangan pernah taruh URL/endpoint internal** |
| **maintenant** | github.com/kOlapsis/maintenant | Monitoring self-host **1 binary Go**: Docker/Kubernetes/uptime, tanpa agent, alert | Go | ✅ **Apache-2.0** | 532 (**2**) · 68 commit/60d · created **2026-02-28** | OpsAgent | 🔸 **CADANGAN (muda)** — menarik karena 1 binary (hemat RAM), tapi komunitas nyaris nol → uji dulu |
| **updo** | github.com/Owloops/updo | **CLI** uptime monitoring + alerting (Go, terminal UI) — buat cek cepat dari cron | Go | ✅ **MIT** | 1.145 (**11**) · push **2026-05-26** (melambat ±5 bln) | OpsAgent | 🔸 CADANGAN — bukan service, alat sekali-jalan |
| ⚠️ **CheckCle** | github.com/operacle/checkcle | Platform monitoring self-host "full-stack" (uptime, server, insiden) — pesaing Uptime Kuma yang naik cepat | Go | ✅ **MIT** | 3.309 (**22**) · ⚠️ **0 commit/60d** (push 17 Jul 2026) | OpsAgent | ⚠️ **PANTAU/MANDEK** — populer tapi berhenti bergerak 3+ bulan |
| 🚫 **minicron** | github.com/jamesrwhite/minicron | Monitor cron (Ruby) — muncul di **setiap** pencarian kategori ini | Ruby | ⚠️ **GPL-3.0** | 2.317 (**1**) · 🚫 **ARCHIVED** (push 2021-05) | — | 🚫 **JANGAN** — arsip 5 tahun; contoh klasik "⭐ ribuan tapi mati" |
| ⚠️ **dagu** | github.com/dagucloud/dagu | Workflow orchestrator **1 binary Go** (YAML, DAG, UI) — menjalankan alur bertahap, bukan cuma cron | Go | ⚠️ **GPL-3.0-or-later** + `LICENSING.md`: **embedding ke aplikasi non-GPL butuh lisensi komersial** | 4.493 (**19**) · 100 commit/60d · **173 isu** · repo **185 MB** | OpsAgent | ⚠️ **PELAJARI** — jual jasa/CLI boleh (GPL), tapi **jangan di-embed** ke produk tertutup; repo besar & isu banyak |
| 🚫 **Cachet** | github.com/cachethq/cachet | Sistem **halaman status** self-hosted paling terkenal | PHP (Laravel) | 🚫 **"Cachet license"** (kustom, Alt Three Services Ltd) — **dilarang distribusikan sebagai standalone product** | 15.260 (**275**) · push 28 Okt | — | 🚫 **JANGAN** untuk layanan ber-merek kita — **jebakan lisensi ke-27** (lihat catatan seksi form/keamanan) |
| 🚫 **cf-workers-status-page** | github.com/eidam/cf-workers-status-page | Halaman status di **Cloudflare Workers** + notifikasi Telegram/Slack | JavaScript | ✅ MIT | 2.812 (**15**) · ⚠️ push **2024-08** | — | 🚫 **STALE** (±2 tahun) → pakai **Upptime** |

### 🔎 Catatan monitoring cron (pola kerja buat tim)

- 🎯 **Gap nyata & cara menutupnya minggu ini (nol biaya):** setiap job Hermes/cron kita **memanggil URL ping di akhir** (`curl -fsS -m 10 https://hc-ping.com/<uuid>`); kalau tidak datang dalam **Period + Grace**, healthchecks mengirim **Telegram**. Ini menutup mode gagal yang paling sering menimpa kita: **"job jalan tapi exit error"**, **"job tidak dipanggil"**, dan **"job hang"** — ketiganya **tak terlihat** oleh uptime-monitor biasa (Uptime Kuma hanya tahu URL mati, bukan job yang diam).
- 🧱 **Urutan yang benar:** **(1) healthchecks.io free** (SaaS, 1 menit pasang, cukup untuk 11 check) → **(2) self-host Healthchecks (BSD-3, 2 service + `sendalerts` cron)** saat ada VPS khusus → **(3)** Cronicle/dagu hanya kalau kita mulai butuh **menjalankan** job terpusat dengan UI, bukan sekadar memantau.
- 🌐 **Dua produk berbeda, jangan dicampur:** **Uptime Kuma** (sudah di katalog) = *situs/layanan hidup?* · **Healthchecks** = *job terjadwal datang tepat waktu?* · **Upptime** = *halaman status publik untuk klien*. Paket "situs desa" idealnya punya ketiganya-dengan-versi-murahnya: Uptime Kuma (internal) + Healthchecks (cron) + Upptime (status publik).
- 🧾 **Jebakan lisensi ke-27 & ke-28 hari ini** (lihat seksi 🔒 di atas): **Cachet = lisensi kustom yang melarang distribusi standalone** walau ⭐ 15 ribu, dan **PrivateCaptcha = PolyForm Noncommercial** — dua-duanya lolos dari `spdx_id` (`NOASSERTION`).
- 🔍 **Query tajam kategori ini:** **`cron monitoring in:name,description`** ✅ (langsung ketemu Healthchecks) · **`cron job monitoring in:name,description+stars:>300`** ✅ · nama proyek (`healthchecks`, `cronicle`, `upptime`, `dagu`). ⚠️ **`dead man switch in:name,description` = SALAH ARAH** — hasilnya aplikasi **warisan digital/pesan terenkripsi untuk keluarga** (`giovantenne/lastsignal` 759⭐, `bkupidura/dead-man-hand` 383⭐, `alpyxn/aeterna` 306⭐), bukan monitoring job · ⚠️ **`heartbeat monitoring` = BERISIK** (config OpenWrt 365⭐, library JS `heartbeat.js`) · ⚠️ **`cron in:name,description+stars:>1000`** isinya **library penjadwal** (`node-cron`, `node-schedule`, `gocron`, `whenever`, `pg_cron`) — berguna kalau kita butuh **menjadwalkan di dalam app**, bukan memantau.

---

## 🧩 DesignerBot / WebBuilder — BLOK MARKETING "ANTI-TEMPLATE" + EDITOR VISUAL (bikin halaman modern tanpa desainer)

> Riset **2026-10-31** — rotasi topik: **design/UI**. Katalog sudah punya *fondasi* (shadcn/ui, Magic UI, Cult UI, Launch UI, Starwind, Fulldev, Bearnie), *alat token* (designlang, Dembrandt, Design DNA) dan *jembatan Figma* (figma-mcp-bridge). Yang masih **`grep` = 0**: `tailark`, `motion-primitives`, `diceui`, `kokonutui`, `magic-mcp`, `onlook`, `penpot` → dua lubang nyata: **(A) blok halaman siap-pasang lewat registry** (bukan theme), **(B) editor visual untuk orang non-developer** (user kita belajar Figma, bukan programmer).
> **Prinsip tetap:** yang masuk repo kita = **source yang di-copy** (shadcn registry), bukan dependency yang mengunci tampilan. Blok dipakai sebagai **bahan**, lalu token/warna/typografi diganti pakai hasil `designlang`/`Dembrandt` → tidak kelihatan "beli template".

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Tailark Blocks** | github.com/tailark/blocks | **Blok section marketing** (hero, fitur, harga, FAQ, testimoni) lewat **shadcn registry** — 2 varian: **Base UI** (default) & **Radix UI**; pasang via namespace `@tailark-oss` (`oss-tailark.com/r/{name}`) | TypeScript / Next.js / Tailwind / shadcn CLI | ✅ **MIT** (`LICENCE.md` — ejaan Inggris, © 2025 Irung) | 2.337 (**12**) · ⚠️ **0 commit/60d** (push 29 Jul 2026) · repo **35,4 MB** | WebBuilder + DesignerBot | ✅ **PAKAI** sebagai kerangka halaman jualan (section-nya paling "rapi korporat") — ⚠️ mandek 3 bulan = anggap **selesai/stabil**, bukan berkembang; **Tailark Pro berbayar** ada di luar repo (jangan dikira dapat semua blok) |
| **Motion Primitives** | github.com/ibelick/motion-primitives | **Primitif animasi UI** (transition panel, text effect, tooltip, dialog, carousel) — copy-paste, bisa dikustom; pasangan natural Motion/Framer | TypeScript / React / Motion | ✅ **MIT** (`LICENCE.md`, © 2024 ibelick) | 6.865 (**20**) · 5 commit/60d (push 28 Sep) · repo cuma **1,57 MB** ✅ | MotionAgent + WebBuilder | ✅ **PAKAI** — **paling ringan** dari semua kandidat hari ini (1,5 MB, nol aset berat) → aman di-clone/di-copy; ritme commit rendah wajar untuk library kecil |
| **Dice UI** | github.com/sadmann7/diceui | Komponen **aksesibel** copy-paste (data table/filter/faceted, combobox, kanban, color picker) — bagian yang paling sering bikin repot di situs desa (daftar UMKM, arsip surat) | TypeScript / React / Tailwind / Radix | ✅ **MIT** (`LICENSE`, © 2024 Sadman Sakib) | 2.098 (**5**) · **46 commit/60d** (push 29 Okt) · 75 MB | WebBuilder | ✅ **PAKAI** — aktif & fokus **tabel/filter** (bagian yang justru mahal kalau ditulis sendiri); subs kecil → uji dulu sebelum jadi standar |
| **Kokonut UI** | github.com/kokonut-labs/kokonutui | Koleksi komponen **"stunning"** (bento, gradient card, dock, avatar stack) via shadcn CLI — bahan efek visual modern | TypeScript / React / Tailwind / Motion | ✅ **MIT** (`LICENSE`, © 2025 kokonutUI) | 2.252 (**3**) · 100+ commit/60d (push 30 Okt) · 115 MB | WebBuilder + MotionAgent | 🔸 **CAMPURAN** — komponen gratis MIT, **tapi README menjual "Kokonut UI Pro"** (kokonutui.pro: komponen/blok premium + template Next.js) → jangan janji ke klien fitur yang ternyata versi Pro |
| **21st Magic MCP** | github.com/21st-dev/magic-mcp | **MCP server** biar agen coding bisa **mencari 10.000+ komponen/tema/template** React+Tailwind dan menarik kodenya langsung ke project (`generate`, `get_inspiration`, `search_logo`, library tim) | TypeScript / MCP / ISC | ✅ **ISC** (`LICENSE`, © 2026 21st.dev) | 6.322 (**27**) · 3 commit/60d · 1,5 MB | RepoScout + WebBuilder | 🔸 **COBA** — butuh `API_KEY_21ST` (**kunci gratis** di 21st.dev/mcp) tapi README menyebut **"paid code retrieval"** + error **`ai_subscription_required`** → **motif ke-5 "kode bebas + layanan hosted berbayar"**; pakai untuk *inspirasi/katalog*, jangan jadi jalur produksi yang bergantung langganan |
| **Onlook** | github.com/onlook-dev/onlook | **Editor visual "Cursor for designers"**: klik elemen di preview → edit → **kode React/Next-nya ikut berubah**; ada AI chat yang paham kode | Next.js / Tailwind / tRPC / Supabase / Bun / Docker | ✅ **Apache-2.0** (`LICENSE.md`) | 27.051 (**123**) · ⚠️ **0 commit/60d** (commit terakhir di `main` = **22 Jul 2026**) · rilis terakhir **v0.2.32 (17 Jul 2025)** · 83 MB | DesignerBot + WebBuilder | 🔸 **REFERENSI/KONSEP saja (jangan diandalkan)** — ide "desain visual → kode" persis kebutuhan user, **tapi**: (1) **mandek** ±3 bln & rilis 1 tahun; (2) self-host butuh **Supabase + CodeSandbox SDK + Freestyle (hosting berbayar) + OpenRouter + Morph/Relace** = 5 layanan pihak ketiga → **bukan self-host murah**; (3) jalur nyata kita tetap **Figma/penpot (desain) → shadcn + designlang (kode)** |
| **Penpot** | github.com/penpot/penpot | **Alternatif Figma open source** (design & prototyping, design token, code inspect) — jalur "belajar Figma" tanpa biaya seat | Clojure/ClojureScript / Postgres / Valkey / Docker | ✅ **MPL-2.0** | 61.884 (**281**) · 100+ commit/60d (push 30 Okt) · 436 MB | DesignerBot | 🔸 **PAKAI VERSI HOSTED (penpot.app)** — jangan self-host: `docker/images/docker-compose.yaml` = **9 service** (`penpot-frontend`, `-backend`, `-admin-console`, `-mcp`, `-exporter`, `-postgres`, `-valkey`, `-mailpit` + app) → mustahil di VPS 1,9 GB. Berguna kalau nanti mau **design token → CSS** tanpa Figma berbayar |
| ⚠️ **animate-ui** *(koreksi entri lama)* | github.com/imskyleen/animate-ui | Komponen animasi React + Vue + Astro, ada juga **skill agen** di `skills/animate-ui/` (aturan motion, reduced-motion, easing) | TypeScript / React / Vue | ⚠️ **"MIT + Commons Clause License Condition"** — **BUKAN MIT murni** (`LICENSE.md` root **dan** `packages/{react,vue,cli}/LICENSE.md`, © 2025 Elliot Sutton) | 4.756 (**16**) · push 27 Okt | WebBuilder + MotionAgent | ⚠️ **PAKAI TERBATAS** — **jebakan lisensi ke-32**: klausulnya *"You may use this Software, including for any commercial purpose, so long as you do not **sell or redistribute the components themselves in their original form—whether alone or in a bundle**"* → **situs klien berbayar ✅ boleh**, **menjual ulang komponennya (mis. produk "Webuild UI Kit") 🚫 tidak boleh**. Entri lama katalog menulis "Other/NOASSERTION" — sekarang **sudah diverifikasi** |

### 🔎 Catatan blok & editor visual (buat DesignerBot & Webuilder)

- 🧱 **Registry > theme.** Semua yang ✅ di atas mengirim **source** ke repo kita (`npx shadcn add <item>`), jadi warna/typografi bisa diganti token sendiri → ini satu-satunya cara "anti-template" yang bisa dipertahankan saat jumlah situs klien bertambah. Theme jadi (cruip, dsb.) sudah dihindari sejak 7 Okt.
- 🎛️ **Urutan kerja desain yang jujur buat user (bukan developer):** **(1)** Figma/Penpot (hosted) untuk **komposisi & hierarki**, bukan pixel-perfect → **(2)** `designlang`/`Dembrandt` untuk mengambil **token** dari referensi → **(3)** Tailark/Magic UI/Cult UI/Dice UI untuk **struktur section & komponen** → **(4)** Motion Primitives/Magic UI untuk **gerak halus** → **(5)** cek `axe`/`pa11y` + Lighthouse. Editor visual (Onlook) **tidak** masuk jalur produksi (mandek + butuh 5 layanan).
- 🧮 **Jangan clone repo besar:** cult-ui **222 MB**, kokonutui **115 MB**, penpot **436 MB**, Tailark 35 MB. Untuk komponen, cukup `npx shadcn add` / ambil file registry — **jangan** `git clone` penuh ke VPS (RAM/disk 52%).
- 🚨 **"Gratis" di kategori ini hampir selalu = gratis untuk komponen, berbayar untuk blok premium** — **sudah kami buka halamannya (31 Okt):** Kokonut UI Pro → `kokonutui.pro` **200** (harga muncul) · Tailark Pro → `pro.tailark.com` **200** (paket berbayar, sedangkan `tailark.com/pro` **404**) · Magic UI Pro → `pro.magicui.design` **200** · Cult UI Pro → bukti di repo: folder aset `cult-pro-component-images/` · 21st.dev → "paid code retrieval" di README. Sebelum menjanjikan fitur ke klien, **buka halaman pricing**, bukan README komponen.
- 🔍 **Query tajam kategori ini:** **`shadcn+registry+in:name,description`** ✅ · **`marketing+blocks+in:name,description`** · nama proyek (`tailark`, `motion-primitives`, `diceui`, `kokonutui`, `onlook`, `penpot`). ⚠️ **`tailwind ui components stars:>2000` = BERISIK** — hasilnya `headlessui` (28,8k), `flowbite` (9,4k), `preline` (6,5k), `gluestack`, `konsta` = library **framework-agnostik/CSS**, bukan registry yang cocok stack kita; tambah **`+shadcn`** baru tajam.

---

## 📄 WebBuilder / OpsAgent / ContentWriter — DIGITALISASI ARSIP DESA & OCR (scan → teks yang bisa dicari)

> Riset **2026-10-31** — rotasi topik kedua: **web dev + ops**. `grep ocr|tesseract|ocrmypdf` di katalog = **0 seksi** (cuma numpang di `haiku.rag`). Padahal ini kebutuhan paling konkret di kantor desa: **lemari penuh surat/KK/KTP/nota yang sudah difoto**, tidak bisa dicari, dan tiap tahun ditanya lagi.
> **Nilai produknya bukan "AI OCR"**, tapi: **arsip PDF bisa dicari + rekap data warga otomatis**, dan semua bisa jalan **tanpa GPU** (VPS kita tanpa GPU, RAM 1,9 GB).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **OCRmyPDF** | github.com/ocrmypdf/OCRmyPDF | **Menambahkan lapisan teks ke PDF hasil scan** (di dalam file PDF-nya, bukan file baru) → arsip jadi **bisa dicari & di-copy**, halaman asli tetap utuh (penting untuk dokumen legal) | Python / Tesseract / Ghostscript + qpdf (CLI) | ✅ **MPL-2.0** (`LICENSE`); folder `LICENSES/` berisi lisensi komponen pihak ketiga | 35.200 (**188**) · **91 commit/60d** (push 25 Okt) · repo 72 MB | OpsAgent + WebBuilder | ✅ **REKOMENDASI #1** — jalur termurah: **`ocrmypdf -l ind+eng scan.pdf arsip.pdf`** (sekali-jalan, tanpa server menetap). Butuh `ghostscript` (**sudah ada di VPS kita**, `gs` ✅) + `qpdf`. MPL-2.0 = copyleft **per-file** → aman dipanggil sebagai CLI, jangan ubah file OCRmyPDF lalu ditutup |
| **Tesseract** | github.com/tesseract-ocr/tesseract | **Mesin OCR** kanonik (sejak 1985→Google→komunitas); 100+ bahasa lewat file `traineddata` | C++ (CLI/lib) | ✅ **Apache-2.0** | 77.256 (**1.711** — subs paling sehat di seksi ini) · 52 commit/60d · push 28 Okt | OpsAgent | ✅ **PAKAI** — **v5.5.0 sudah terpasang di VPS kita** (leptonica 1.86.0). Bahasa Indonesia = **`ind.traineddata`** (8,2 MB) tersedia resmi di `tesseract-ocr/tessdata` & `tessdata_best` ✅ (sudah diunduh & diuji — lihat tabel uji di bawah) |
| **Umi-OCR** | github.com/hiroi-sora/Umi-OCR | **Aplikasi OCR offline untuk Windows**: batch import gambar/PDF, screenshot OCR, abaikan watermark/header-footer, buang halaman kosong | Python / Qt / Windows (exe) | ✅ **MIT** (`LICENSE`, © 2023 hiroi-sora) | 48.298 (**229**) · ⚠️ **0 commit/60d** (push 20 Nov 2025) · 281 MB | OpsAgent + DesignerBot | ✅ **PAKAI di PC user (Windows)** — jawaban paling praktis untuk **"scan 500 surat"**: nol server, nol RAM VPS, operator desa bisa jalankan sendiri (README berbahasa Mandarin; UI-nya ada opsi bahasa Inggris — **belum kami verifikasi ada UI Indonesia**). ⚠️ mandek ±1 tahun (stabil, tapi jangan harap update) |
| **tesseract.js** | github.com/naptha/tesseract.js | OCR **di browser** (WASM) — 100+ bahasa, worker paralel; file **tidak dikirim ke server** | JavaScript / WASM | ✅ **Apache-2.0** | 38.799 (**479**) · ⚠️ **0 commit/60d** (push 17 Mei 2026) · 109 MB | WebBuilder | ✅ **PAKAI untuk form upload warga** — OCR dokumen **di perangkat pengguna** = hemat RAM VPS + argumen privasi (PDP) yang bisa dijual; ⚠️ lambat di HP lama & model bahasa ±2–10 MB harus diunduh |
| **Docling** | github.com/docling-project/docling | **Dokumen → struktur** (markdown/JSON): layout, tabel, urutan baca, gambar, OCR bila perlu — bahan RAG | Python / (model layout) | ✅ **MIT** (`LICENSE`) | 69.884 (**225**) · 100+ commit/60d (push 30 Okt) · 476 MB | RepoScout + OpsAgent | ✅ **PAKAI (sudah dipakai `haiku.rag`)** — ini yang mengubah **arsip desa → basis pengetahuan** untuk chatbot layanan desa; jalankan **sekali-jalan/batch**, bukan service menetap |
| **LiteParse** | github.com/run-llama/liteparse | **Parser dokumen cepat (Rust)**: PDF/Office → teks/markdown terstruktur, footprint kecil | Rust | ✅ **Apache-2.0** | 12.952 (**36**) · 100+ commit/60d (push 27 Okt) · **15,6 MB** | OpsAgent | 🔸 **COBA** — paling ringan (Rust, 15 MB) & paling baru (Feb 2026) → kandidat pengganti Docling kalau RAM ketat; subs kecil = uji dulu |
| **PaddleOCR** | github.com/PaddlePaddle/PaddleOCR | OCR + **deteksi layout/tabel** paling akurat kelasnya (dipakai industri), 80+ bahasa | Python / PaddlePaddle | ✅ **Apache-2.0** | 92.005 (**566**) · push 16 Sep 2026 · ⚠️ repo **1,97 GB** | OpsAgent | 🔸 **CADANGAN (berat)** — jangan di VPS 1,9 GB: butuh PaddlePaddle + unduh model; README-nya menonjolkan PDF/gambar kompleks (tabel, scan miring). Pakai kalau Tesseract gagal pada dokumen tertentu |
| ⚠️ **Surya** | github.com/datalab-to/surya | OCR + analisis layout + urutan baca + tabel, 90+ bahasa — kualitas tinggi | Python / PyTorch | ⚠️ **kode Apache-2.0, BOBOT MODEL = "modified AI Pubs Open RAIL-M"** — gratis untuk riset/pribadi & **startup <$5 jt pendanaan/pendapatan**; komersial lebih besar = **bayar** | 21.561 (**126**) · 14 commit/60d (push 29 Okt) · 82 MB | OpsAgent | ⚠️ **HATI-HATI** — **jebakan lisensi ke-33**: kode vs bobot beda lisensi (README barisnya sendiri: *"Model License: OpenRAIL-M"* + bagian **Commercial usage**). Untuk kita (studio kecil) masih di bawah ambang, **tapi jangan dipasang ke produk yang dijual sebagai layanan OCR** |
| 🔸 **EasyOCR** | github.com/JaidedAI/EasyOCR | OCR siap pakai 80+ bahasa (PyTorch), API Python sederhana | Python / PyTorch | ✅ **Apache-2.0** | 30.125 (**330**) · push **5 Des 2025** (±11 bln) | OpsAgent | 🔸 **CADANGAN** — paling gampang dipakai, tapi lambat di CPU & tidak di-update ±1 tahun |
| 🔸 **Unlimited-OCR** | github.com/baidu/Unlimited-OCR | Parsing dokumen "one-shot long-horizon" (Baidu), MIT, sangat baru | Python | ✅ **MIT** (`LICENSE`, © 2026 Baidu) | 29.961 (**165**) · created **18 Jun 2026** · push 29 Okt | — | 🔸 **PANTAU** — ⚠️ **kualitas Bahasa Indonesia belum kami uji** (README berbahasa Mandarin) → jangan dijanjikan sebelum diuji sendiri |

### 🧪 Uji nyata di VPS kita (31 Okt 2026) — bukan klaim artikel

Metode: render **surat desa sintetis** (kop "PEMERINTAH KABUPATEN PAMEKASAN… SURAT KETERANGAN DOMISILI", termasuk **NIK 16 digit**), lalu di-OCR dengan **Tesseract 5.5.0** + `ind.traineddata` (tessdata_best) vs `eng`, dan dibandingkan ke teks aslinya (rasio kemiripan karakter):

| Kondisi uji | `-l ind` | `-l eng` | NIK 16 digit |
|---|---|---|---|
| Bersih, 1700 px | **100,0%** | 100,0% | utuh ✅ |
| "Scan sedang" (blur 1,1 · rotasi 1,6° · noise) | **99,8%** | 99,9% | utuh ✅ |
| "Foto HP jelek", lebar **800 px** (blur 2,2 · rotasi 4° · JPEG q28) | **9,5%** ❌ | 8,0% ❌ | **hilang** |
| "Foto HP" lebar **2400 px** (≈300 dpi, degradasi sama) | **99,8%** | 99,6% | utuh ✅ |

**Baca hasilnya dengan jujur:** (1) **resolusi/ketajaman = faktor penentu**, bukan pilihan model — degradasi yang sama: **9,5% di 800 px** vs **99,8% di 2400 px**; (2) **`-l ind` bukan sihir** — Bahasa Indonesia pakai abjad Latin, `eng` nyaris sama (beda cuma di tanda baca); `ind` tetap dipakai karena menangani kata & diakritik lokal; (3) uji ini **sintetis** (font bersih, bukan arsip tahun 90-an/huruf mesin tik/stempel) → angka di atas **batas atas**, jangan dijanjikan ke klien sebagai akurasi arsip nyata.

### 🔎 Catatan OCR & arsip (urutan kerja + aturan jujur)

- 🪜 **Tangga digitalisasi arsip desa (dari nol biaya):**
  1. **Scan 300 dpi, lurus, tanpa blur** (atau foto HP 12 MP dengan kamera sejajar) — **ini 80% keberhasilan**, bukan pilihan software.
  2. **OCRmyPDF `-l ind+eng`** → PDF jadi bisa dicari; **simpan PDF asli** (jangan ganti) karena dokumen legal butuh tampilan asli.
  3. Batch besar **tanpa server** → **Umi-OCR** di PC user (Windows), operator desa bisa jalankan sendiri.
  4. Form upload warga (KTP/KK/nota) → **tesseract.js di browser** (privasi + hemat RAM VPS).
  5. Arsip → teks → **Docling** → markdown → masuk **haiku.rag/RAG** → chatbot "tanya arsip desa".
  6. Baru **PaddleOCR/Surya** kalau ada dokumen sulit (tabel, miring, cap) & **di luar VPS ini**.
- ⚖️ **Aturan yang wajib ditulis di SOP:** hasil OCR **bukan bukti hukum**. NIK/nomor surat **divalidasi panjang & format** lalu **diperiksa manusia** sebelum dipakai; OCR dipakai untuk **menemukan**, bukan **memutuskan**. (Uji kami: NIK utuh saat resolusi cukup, **hilang total** saat 800 px — persis mode gagal yang berbahaya kalau dipercaya.)
- 🧾 **Lisensi per-lapisan, bukan per-repo:** OCRmyPDF **MPL-2.0** (file-level copyleft) · Tesseract/tesseract.js/PaddleOCR/EasyOCR/LiteParse **Apache-2.0** · Umi-OCR/Docling/Unlimited-OCR **MIT** · ⚠️ **Surya: kode Apache-2.0 tapi bobot OpenRAIL-M** (ambang $5 jt) — satu repo bisa **dua rezim lisensi** (kode vs bobot), jadi cek **badge/README bagian "Model License"**, bukan cuma file `LICENSE`.
- 🔍 **Query tajam kategori ini:** **`ocr in:name,description+stars:>2000+pushed:>2025-06-01`** ✅ (langsung dapat PaddleOCR/Tesseract/Umi-OCR/OCRmyPDF/Surya) · **`pdf+ocr+in:name,description`** · nama proyek (`ocrmypdf`, `tesseract.js`, `docling`, `liteparse`). ⚠️ **`document parsing` = BERISIK** (muncul `HanLP` 36k = NLP, `swift-markdown` = parser markdown) · ⚠️ **`pdf extract text` = library per-bahasa** (`pdfplumber`, `apache/tika`, `PdfPig`, `pdf-to-text`) → bukan pipeline arsip; tambah **`+ocr`** baru tajam.

---

## 🖼️ DesignerBot / SocialAgent / WebBuilder — FOTO PRODUK UMKM (hapus latar → latar bersih, upscale, banner)

> Riset **2026-11-01** — rotasi topik: **content creation + design**. Katalog sudah punya **pipeline teknis gambar** (sharp/imgproxy/imagor: resize & format) dan **kompres manual** (Squoosh) — yang **belum** ada: bagian **kreatif**-nya, yaitu *"foto jualan UMKM dari HP, latar berantakan (meja dapur, lantai, kabel) → jadi foto katalog latar putih"*. `grep rembg` = **0**. Ini pekerjaan berulang yang paling sering diminta klien toko online & feed sosmed.
> **Nilai produknya:** paket **"Foto Produk Rapi"** (10–20 foto/UMKM) bisa dikerjakan tanpa fotografer & tanpa GPU — dan hasilnya langsung dipakai di toko online, feed IG, dan katalog desa.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **rembg** | github.com/danielgatis/rembg | **Hapus latar gambar** kelas standar: CLI (`i` 1 file · `p` **satu FOLDER = batch** · `s` server HTTP), 15 model ONNX, library Python | Python / ONNX Runtime (CPU atau CUDA/ROCm) | ✅ **MIT** — file-nya **`LICENSE.txt`** (bukan `LICENSE`; © 2020 Daniel Gatis). Model ikut lisensi masing-masing (lihat catatan) | 25.268 (**169**) · **13 commit/60d** · push 21 Okt · rilis **v2.0.86 (21 Okt 2026)** · repo 89 MB | DesignerBot + OpsAgent | ✅ **REKOMENDASI #1** — **jalankan di PC user (Windows)**: `rembg p foto-mentah/ hasil/ -m birefnet-general`. ⚠️ **jangan** dijadikan service di VPS (RAM 1,9 GB, available 538 MB) — model + onnxruntime berat; untuk 1 batch sekali-jalan masih wajar |
| **BiRefNet** | github.com/ZhengPeng7/BiRefNet | Model **segmentasi/alpha matte** kualitas tertinggi untuk tepi sulit (rambut, daun, kain, kabel) — dipakai rembg sebagai `-m birefnet-general` / `-m birefnet-portrait` | Python / PyTorch (bobot ONNX juga tersedia) | ✅ **MIT** — kode **dan** bobot (HF `ZhengPeng7/BiRefNet` → `license: mit`) | 4.346 (**33**) · 4 commit/60d · push 25 Okt · 5,6 MB · HF **837 ribu unduhan** | DesignerBot + OpsAgent | ✅ **PAKAI lewat rembg** (tidak perlu pasang PyTorch terpisah) — ini yang dipilih untuk produk UMKM; `birefnet-general-lite` kalau CPU lambat |
| **transparent-background** | github.com/plemeri/transparent-background | Alat hapus latar Python berbasis **InSPyReNet** (alternatif rembg, satu perintah) | Python | ✅ MIT | 1.298 (**17**) · ⚠️ **0 commit/60d** (push 8 Jul 2026) · 187 MB | — | 🔸 **CADANGAN (mandek)** — rembg lebih hidup & modelnya lebih baru |
| 🚫 **imgly/background-removal-js** | github.com/imgly/background-removal-js | Hapus latar **di browser (WASM)**, nol server — sering muncul sebagai "solusi gratis tanpa biaya" | TypeScript / WASM | 🚫 **AGPL-3.0** + opsi **lisensi komersial** (README baris `## License` → hubungi support@img.ly) | 7.360 (**22**) · push 18 Jul 2025 | — | 🚫 **JANGAN untuk situs klien** — AGPL untuk kode JS yang dikirim ke browser = **seluruh aplikasi kita ikut AGPL**. Pakai **rembg di server/PC** (MIT) atau beli lisensi |
| ⚠️ **addyosmani/bg-remove** | github.com/addyosmani/bg-remove | Aplikasi React hapus latar **100% di browser** (Transformers.js) — contoh bagus & sederhana | TypeScript / Transformers.js | ⚠️ **kode MIT, TAPI model default = RMBG-1.4** (lisensi **bria**, non-komersial tanpa perjanjian); ada opsi RMBG-2.0 (**CC BY-NC 4.0**) | 1.028 (**6**) · push 5 Jan 2025 | — | ⚠️ **BACA LISENSI MODEL** — kode MIT ≠ model bebas (jebakan ke-34); cocok buat eksperimen pribadi, **bukan** produksi klien |
| 🚫 **RMBG-2.0** (bobot) | huggingface.co/briaai/RMBG-2.0 | Bobot hapus latar paling populer (393 ribu unduhan) — **default di banyak tool "gratis"** | PyTorch / Transformers | 🚫 **CC BY-NC 4.0** (`cardData.license_link` → creativecommons by-nc) | 393.756 unduhan HF | — | 🚫 **JANGAN** untuk pekerjaan berbayar — ini model yang paling sering bikin kita kena tanpa sadar |
| ⚠️ **Upscayl** | github.com/upscayl/upscayl | **GUI upscale gambar/video** (NCNN/Vulkan) paling populer — "AI upscaler gratis" | TypeScript (Electron) + Vulkan | ⚠️ **AGPL-3.0** | 51.507 (**224**) · 🚫 **0 commit/60d** (push 5 Okt) · repo **568 MB** · butuh **GPU Vulkan** | — | ⚠️ **alat internal di PC saja** (AGPL aman dipakai sebagai alat, jangan dibundel ke produk) — ⭐ 51 ribu tapi **mandek** & butuh GPU |
| ⚠️ **Real-ESRGAN** | github.com/xinntao/Real-ESRGAN | Upscale super-resolution klasik (kualitas bagus untuk foto lama/pecah) | Python / PyTorch | ✅ BSD-3-Clause | 37.297 (**256**) · 🚫 **0 commit/60d** · push **6 Agu 2024** (±2 tahun) | — | ⚠️ **PANTAU/MANDEK** — masih jalan tapi tak dirawat; **jangan** janji "perbaiki foto blur" ke klien dari ini |
| **Fabric.js** | github.com/fabricjs/fabric.js | **Kanvas 2D interaktif** (objek, teks, gambar, filter, ekspor PNG/JSON) — fondasi "mini-Canva" buat UMKM bikin banner sendiri | TypeScript / Canvas API | ✅ **MIT** | 31.532 (**460**) · **71 commit/60d** · push 31 Okt · repo 262 MB | WebBuilder + DesignerBot | ✅ **PAKAI** kalau mau fitur "bikin banner sendiri" (template + ganti foto/teks); mature sejak 2010 |
| **Konva** | github.com/konvajs/konva | Kanvas 2D ber-hierarki (layer/grup/shape) + **react-konva** — lebih enak untuk editor ber-state | TypeScript | ✅ **MIT** (API bilang `NOASSERTION` — jebakan spdx) | 14.912 (**167**) · **100+ commit/60d** · push 31 Okt | WebBuilder | ✅ **ALTERNATIF** — pilih Konva kalau butuh drag/select/transform yang kompleks; Fabric kalau butuh filter & ekspor JSON |
| 🚫 **tui.image-editor** | github.com/nhn/tui.image-editor | Editor foto kanvas lengkap (filter, crop, teks, stiker) — **paling sering direkomendasikan tutorial lama** | JavaScript | ✅ MIT | 7.668 (**96**) · 🚫 **ARCHIVED** (push Nov 2023) | — | 🚫 **JANGAN repo-nya** — arsip 3 tahun; pelajari polanya, bangun sendiri di atas Fabric/Konva |
| 🔸 **miniPaint** | github.com/viliusle/miniPaint | Editor gambar online lengkap (layer, seleksi, filter) — referensi implementasi | JavaScript | ✅ MIT — file **`MIT-LICENSE.txt`** (API `NOASSERTION`) | 3.487 (**84**) · push 20 Apr 2026 · 22 MB | — | 🔸 **REFERENSI** — enak dibaca untuk pola tool/selection, tapi UI-nya "Photoshop mini", bukan editor template UMKM |

### 🔎 Catatan foto produk & banner (buat DesignerBot, SocialAgent, SalesAgent)

- 🪜 **Tangga "Foto Produk Rapi" (dari gratis ke mahal) — urutannya penting:**
  1. **Foto ulang** di latar polos (kertas putih/kain) + cahaya jendela siang → **ini 70% hasil akhir**, nol biaya.
  2. **`rembg p input/ output/ -m birefnet-general`** di PC user (batch, CPU cukup) → PNG transparan. Untuk tepi lebih tegas di produk kotak: `-m isnet-general-use`; untuk orang/penjual: `-m birefnet-portrait`.
  3. **Komposit latar** (putih `#fff`, krem `#faf7f2`, atau gradien brand) + resize 3 ukuran pakai **sharp** (sudah di katalog): **1080×1080** (feed/katalog), **1200×628** (OG/WA), **800×800** (thumbnail).
  4. **Baru** pikirkan upscale (Upscayl/Real-ESRGAN, di PC) untuk foto lama/resolusi kecil — **bukan** langkah default: foto HP 12 MP sudah lebih dari cukup untuk web.
  5. Banner/jadwal promo → **template HTML+CSS kita sendiri** (Takumi/Satori sudah di katalog) atau Fabric.js kalau klien mau geser-geser sendiri.
- ⚖️ **Jebakan ke-34 (hari ini): "kode MIT + model non-komersial" adalah pola paling sering di kategori ini.** `addyosmani/bg-remove` = MIT, tapi model defaultnya **RMBG-1.4** (lisensi bria, non-komersial tanpa perjanjian) dan **RMBG-2.0 = CC BY-NC 4.0**. Sebaliknya jalur aman: **U-2-Net & DIS (Apache-2.0)** dan **BiRefNet (MIT, kode + bobot)** — semuanya tersedia di rembg. **Aturan:** sebelum menjual hasilnya, tulis **nama model** yang dipakai, lalu cek lisensi model di HF (`cardData.license_name` / `license_link`), bukan cuma `LICENSE` repo.
- 🧾 **Lisensi per lapisan (rembg):** aplikasi **MIT** (`LICENSE.txt`) · model `u2net*`/`silueta` = **U-2-Net Apache-2.0** · `isnet-*` = **DIS Apache-2.0** · `birefnet-*` = **BiRefNet MIT** · `sam` = Apache-2.0 (Meta) → **semua aman komersial**; yang 🚫 hanya jalur **RMBG (bria)** dan **imgly (AGPL)**.
- 💰 **Motif "gratis + layanan berbayar" muncul lagi di README rembg:** ada tautan afiliasi ke **withoutBG Pro** (50 kredit gratis) & **Atlas Cloud** sebagai backend cloud. Itu **opsi**, bukan syarat — model lokal tetap gratis; **jangan** ikut-ikutan memakai cloud API untuk foto klien (data keluar + biaya per gambar).
- 🔍 **Query tajam kategori ini:** **`background+removal+in:name,description`** (dapat imgly 7,4k · bg-remove · cut-it-out · bg0 · rmbg · imgcompress) ⚠️ **tapi rembg (25k⭐) TIDAK muncul di 12 teratas** (deskripsinya "remove images **background**" — urutan kata beda) → untuk repo yang sudah kita tahu namanya, **panggil langsung `gh api repos/O/R`**. **`image+upscaling+in:name,description`** = isinya **anime (waifu2x), video 4K, VR/FSR game** → pakai **nama proyek** (`upscayl`, `real-esrgan`, `chaiNNer`). **`image+editor+in:name,description`** = separuh hasilnya **penampil/editor firmware & RAW** (`UEFITool`, `jpexs-decompiler`) → tambah **`+canvas`** atau nama proyek (`fabric`, `konva`).

---

## 💬 WebBuilder / RepoScout — WIDGET CHAT AI DI SITUS KLIEN ("tanya layanan desa" tanpa buka WhatsApp)

> Riset **2026-11-01** — rotasi topik kedua: **agentic AI (sisi tampilan)**. Katalog sudah punya **otak**-nya (`haiku.rag` + Docling: dokumen desa → tanya-jawab) tapi **belum punya wajah**: komponen chat yang bisa ditempel ke situs Next/Astro. `grep assistant-ui` = 0. Tanpa ini, RAG kita cuma hidup di terminal — bukan produk yang bisa ditunjukkan ke calon klien.
> **Kenapa laku:** pertanyaan warga berulang ("syarat SKTM?", "jam layanan?", "berapa biaya?") bisa dijawab 24 jam, dan hasilnya **tidak menghabiskan kuota WA**. Tetap **wajib** ada tombol "lanjut ke WhatsApp/operator" — chatbot bukan pengganti orang.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **assistant-ui** | github.com/assistant-ui/assistant-ui | Komponen chat React gaya **shadcn** (bisa di-copy, Tailwind, streaming, tool-call, attachment) — pasangan resmi Vercel AI SDK | TypeScript / React 18–19 / Tailwind | ✅ **MIT** (`LICENSE`, © 2026 AgentbaseAI Inc.; npm `@assistant-ui/react` 0.15.32 = MIT) | 12.872 (**81**) · **100+ commit/60d** · push 31 Okt · repo 193 MB | WebBuilder + DesignerBot | ✅ **REKOMENDASI (Next.js)** — paling pas dengan stack kita (Tailwind + copy source). ⚠️ README menjual **Assistant Cloud** (thread history/telemetry/file storage **berbayar**) dan paket `assistant-cloud` **ikut jadi dependency** — verifikasi dulu tidak ada telemetry saat cloud tidak didaftarkan |
| **Deep Chat** | github.com/OvidijusParsiunas/deep-chat | **Web component** `<deep-chat>` siap tempel: streaming, file/gambar, mikrofon (speech-to-text), tema, tanpa framework | TypeScript / Web Component (npm `deep-chat` 2.5.1) | ✅ **MIT** (`LICENSE`, © 2024 Ovidijus Parsiunas) — dependency cuma 3 (`remarkable`, `speech-to-element`, `@microsoft/fetch-event-source`) | 3.742 (**39**) · 28 commit/60d · push 24 Okt | WebBuilder | ✅ **REKOMENDASI (Astro / multi-framework)** — **paling ringan & paling gampang dipasang** di situs statis Astro (cukup 1 tag + 1 skrip). Pilihan pertama kalau klien tidak butuh UI kustom |
| **CopilotKit** | github.com/CopilotKit/CopilotKit | **Frontend stack untuk agen** (generative UI, action dalam app, chat sidebar, React/Angular/mobile) — kelas "agen di dalam produk" | TypeScript / React / Next.js | ✅ **MIT** untuk source repo; **"CopilotKit Intelligence"** = lapisan cloud (Developer plan gratis, Slack/Teams **GA hanya di cloud**) | 38.434 (**182**) · 100+ commit/60d · push 31 Okt · repo **901 MB** | RepoScout + WebBuilder | 🔸 **PELAJARI, jangan langsung pakai** — fiturnya jauh di atas kebutuhan "tanya layanan desa", dan **jangan clone** (901 MB). Motif **open-core + cloud** (ke-5) → kalau nanti pakai, pastikan semua yang kita janjikan ada di versi MIT |
| 🔸 **chatscope UI Kit** | github.com/chatscope/chat-ui-kit-react | Komponen chat React minimalis (message list, input, typing) | JavaScript / React | ✅ **MIT** | 1.787 (**15**) · push **15 Mei 2025** (±18 bulan) · repo **112 KB** ✅ | WebBuilder | 🔸 **CADANGAN** — paling kecil & paling ringan, tapi **melambat** dan tanpa fitur agen (tool call/streaming) → hanya kalau butuh tampilan chat biasa |

### 🔎 Catatan widget chat (buat WebBuilder, SalesAgent & Orchestrator)

- 🧩 **Arsitektur yang benar (jangan bikin chatbot tanpa sumber):** **widget** (deep-chat/assistant-ui) → **API route** situs klien (Next/Astro) → **haiku.rag** (sudah di katalog) yang menjawab **hanya dari dokumen desa** + **sitasi** (nama & nomor surat) → kalau tidak ketemu: **"hubungi operator"** (tombol WA). Ini yang membedakan produk kita dari "ChatGPT ditempel".
- 🪜 **Urutan pemasangan hemat:** (1) **deep-chat** di Astro (1 tag, tanpa build tambahan) → (2) kalau butuh UI sangat kustom/shadcn → **assistant-ui** di Next.js → (3) CopilotKit hanya kalau klien minta agen yang bisa *melakukan* hal di halaman (isi form, buka arsip).
- ⚠️ **Batas jujur yang wajib ditulis di proposal:** chatbot **bisa salah** → selalu tampilkan sitasi + tombol operator; **jangan** janjikan "jaminan jawaban benar"; **jangan** kirim data pribadi (NIK/KK) ke model pihak ketiga — jawab dari dokumen, bukan dari data warga; sediakan **log pertanyaan** (berguna: jadi daftar FAQ desa).
- 💰 **Biaya:** komponennya **gratis (MIT)**, yang berbayar = **token LLM** & (opsional) layanan cloud vendor. Catat ini terpisah supaya tidak jadi kejutan seperti `open-seo`→DataForSEO / `mapcn`→CARTO.
- 🔍 **Query tajam kategori ini:** **`chat+widget+in:name,description`** = nyaris kosong (cuma intergram & rasa-webchat) · **`ai+chat+in:name,description+stars:%3E3000`** = **aplikasi chat lengkap** (NextChat 88k, LibreChat 46k, chatbox 42k) **bukan komponen** → pakai **nama proyek** (`assistant-ui`, `deep-chat`, `copilotkit`) — sama seperti pola `motion`/`lenis` di kategori animasi.
- 🔁 **Repo PINDAH ORG (pelajaran 11 terulang):** `nlux/nlux` → **404**, hidup sebagai **`nlkitai/nlux`** (1.388⭐). Kalau catatan lama 404, cari namanya dulu.

---

## 💰 WebBuilder / SalesAgent — INVOICE & KUITANSI UMKM (kertas resmi di belakang QRIS) + ✍️ TANDA TANGAN ELEKTRONIK

> Riset **2026-11-02** — rotasi topik: **web dev**, dua celah yang masih kosong: katalog sudah punya **cara uang masuk** (QRIS dinamis, Midtrans/Xendit) tapi **belum punya kertasnya** (invoice/kuitansi yang bisa dicetak/dikirim WA), dan **belum punya tanda tangan** (surat pernyataan, SPK, nota — desa & UMKM minta ini hampir setiap saat). `grep invoice|esign` di katalog = 0.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Invoify** | github.com/al1abb/invoify | **Generator invoice** siap jual: form → invoice cantik (multi-mata uang, PPN), ekspor **PDF/download/kirim email**, i18n | Next.js / TypeScript / shadcn | ✅ **MIT** (`LICENSE`, © 2023 Ali Abbasov) | 6.383 (**16**) · ⚠️ **0 commit/60d** (push 2026-01) · 14 MB | WebBuilder + SalesAgent | ✅ **REKOMENDASI (kopi-polos)** — deploy sekali, isi form → PDF kuitansi; ⚠️ tak dirawat 9 bulan → **pindahkan ke repo sendiri** kalau mau kustom logo desa/UMKM. Buat klien yang butuh AUTOMATIS (order → invoice) nanti ganti ke Invoice Ninja API |
| ⚠️ **Invoice Ninja** | github.com/invoiceninja/invoiceninja | Invoice/quote/project/time-tracking paling lengkap + **API** (order → invoice otomatis) | PHP / Laravel | 🚫 **Elastic License 2.0** (README bilang "source-available" — API `NOASSERTION`; file `LICENSE` dibaca langsung) | 10.443 (**207**) · **100+ commit/60d** · rilis v5 aktif | SalesAgent | ⚠️ **HATI-HATI** — boleh dipakai internal/klien, **dilarang menawarkannya sebagai layanan hosted ke pihak ketiga** (jangan pernah jual "Invoice Ninja untuk desa lain"); ⚠️ repo **4,1 GB** (425 MB unpacked besar) → jangan clone sembarangan |
| 🚫 **Akaunting** | github.com/akaunting/akaunting | Akuntansi + invoicing self-hosted — sering muncul #1 di artikel "free accounting" | PHP / Laravel | 🚫 **BUSL-1.1** (`LICENSE.txt` dibaca: terbitan **MariaDB-style**, lisensianya **Akaunting Inc.**) + **Additional Use Grant:** maks **2 user / 1 perusahaan / 1.000 invoice**, dilarang white-label | 10.264 (**217**) · **100 commit/60d** · rilis **v3.3.0 (27 Okt 2026)** | — | 🚫 **JANGAN** buat jasa kelola invoice multi-klien — grant-nya mentok 1 perusahaan & 1.000 invoice; jualan buat desa/UMKM = melewati grant |
| 🔸 **InvoiceShelf** | github.com/InvoiceShelf/InvoiceShelf | Fork Crater (invoicing klasik) yang **hidup lagi** — sederhana, cocok UMKM | PHP / Laravel + Vue | ⚠️ **AGPL-3.0** (branch `3.x`, 100 commit/60d, aktif) | 1.878 (**17**) | SalesAgent | 🔸 **CADANGAN** — AGPL: aman untuk internal, kena copyleft kalau dimodifikasi jadi layanan jaringan; lebih simpel pakai Invoify |
| ✍️ **OpenSign** | github.com/OpenSignLabs/OpenSign | **Tanda tangan elektronik** open source (alt. DocuSign): upload PDF → undang penandatangan via email → sertifikat + audit trail | Node/React (Docker) | ⚠️ **AGPL-3.0** + `LICENSE` menunjuk lisensi terpisah di `apps/OpenSignServer/cloud/customRoute` (API `NOASSERTION`) | 7.207 (**37**) · **7 commit/60d** · rilis **v3.1.0 (30 Okt 2026)** | SalesAgent + WebBuilder | ✅ **REKOMENDASI (uji dulu)** — satu-satunya esign self-host yang aktif & populer; ⚠️ jangan sadur folder `cloud/customRoute` (lisensinya sendiri); AGPL → jangan sambungkan ke situs klien sebagai service jaringan tanpa sadar |
| 🔸 **DocuSeal** | github.com/docusealco/docuseal | E-signature terpopuler (UI bagus, form PDF) | Ruby (Docker) | ⚠️ **AGPL-3.0 + Additional Terms §7(b): atribusi DocuSeal WAJIB tetap tampil di UI** | 18.972 (**64**) · **100 commit/60d** | — | 🔸 **CADANGAN** — masih AGPL; catat: kalau dipakai untuk layanan klien, **atribusi DocuSeal jangan dihapus** (pelajaran logo Evolution API terulang) |
| 🔸 **Documenso** | github.com/documenso/documenso | E-signature modern (open-source DocuSign alternatif, hype besar) | TypeScript / Next.js | ⚠️ **AGPL-3.0** (README menonjolkan "open source") | 15.626 (**54**) · **75 commit/60d** | — | 🔸 **CADANGAN** — AGPL + repos **287 MB**; kalau suatu saat pakai, pertimbangkan **lisensi komersial resmi Documenso** |
| ✍️ **signature_pad** | github.com/szimek/signature_pad | **Komponen tanda tangan di browser** (canvas, pointer/pen, JSON/SVG/PNG export) — klien tanda di layar, embed ke surat/PDF kita | TypeScript, nol dependency | ✅ **MIT** (`LICENSE`, © 2013 Szymon Nowak) | 12.076 (**209**) · push 2026-10-29 · repo **7 MB** ✅ | WebBuilder + DesignerBot | ✅ **PAKAI SEKARANG** — solusi tercepat & paling bersih: di form admin situs desa, yang tanda tangan **geser tanda tangan di HP**, kita compose ke PDF surat (via docxtemplater + Gotenberg) — **tanpa server AGPL apa pun**, semua MIT |

### 🔎 Catatan invoice & tanda tangan (buat SalesAgent, WebBuilder, Orchestrator)

- 🪜 **Tangga invoice (murah → serius):** (1) **Invoify** di-deploy sekali → sekretaris/kasir isi form → PDF kuitansi (nol biaya, MIT) → (2) otomatis (QRIS terbayar → invoice terbit): **Invoice Ninja API** — tapi ingat **Elastic License v2**: kita **boleh** mengoperasikannya untuk klien kita, **boleh dilarang** menawarkannya sebagai hosted service ke pihak ketiga; **tuliskan di proposal** bahwa kita mengoperasikan instance atas nama klien, bukan menjual SaaS-nya. (3) skip **Akaunting** untuk kasus kita (BUSL grant mentok 1 perusahaan).
- ✍️ **Tanda tangan: pilih berdasar SIAPA YANG TANDA.** (a) **klien/pemdes menandatangani di layar HP** → `signature_pad` (MIT, komponen) + compose ke PDF — paling ringan, nol risiko lisensi; (b) **beberapa pihak jauh satu sama lain** (SPK, MoU desa-dinas, kontrak) → **OpenSign** (self-host, undang via email, ada audit trail) — sifatnya "instalasi internal", bukan "service publik" (AGPL). **DocuSeal** cantik tapi wajib bawa atributnya.
- ⚖️ **Jebakan lisensi ke-35 (hari ini): "source-available" = BUKAN open source, dan "Additional Use Grant" bisa mentok angka.** **Akaunting** = **BUSL-1.1** dengan grant eksplisit **maks 2 user / 1 perusahaan / 1.000 invoice** — sering direkomendasikan artikel "free accounting" padahal layanan multi-klien **haram** di bawah grant itu. **Invoice Ninja** = **Elastic License 2.0** (dilarang jadi hosted service ke pihak ketiga). Deteksi: `grep -iE "BUSL|Business Source|Elastic" LICENSE*` + **baca paragraf "Additional Use Grant"** — angka di situ adalah batas bisnis kita.
- 🏷️ **AGPL + atribusi UI (DocuSeal) = klausul tambahan §7(b) AGPL, bukan lisensi terpisah** — sama polanya dengan Evolution API (WA: "wajib tampilkan notifikasi") dan Cachet (dilarang distribusi standalone). **AGPL untuk layanan internal = aman; AGPL untuk situs publik klien = ikut AGPL.**
- 🔍 **Query tajam kategori ini:** **`invoice+in:name,description+stars:>800+pushed:>2025-06-01`** ✅ (muncul midday 15,1k⭐ — suite keuangan penuh, overkill; Kimai 5,1k⭐ = time-tracking, bukan invoice) · ⚠️ **`e-signature in:name,description` = ZONK TOTAL** (isinya repo politik 3,3k⭐, repo .github "gege-circle", anti-firmware Android — kata "signature" tertarik repo keamanan & kriptografi) → **`esignature`** juga bocor ke crypto; kelas esign cari lewat **nama proyek** (`docuseal`, `documenso`, `opensign`, `signature_pad`) — pola "nama proyek, bukan frasa" ke-7 kali terbukti.

---

## 📲 WebBuilder / SocialAgent — SITUS DESA JADI "APLIKASI" (PWA) + NOTIFIKASI PUSH KE WARGA

> Riset **2026-11-03** — rotasi topik: **web dev + social media**. Celah yang masih kosong (`grep -i pwa|push` = **0**): katalog sudah punya kanal pesan (**WAHA/WhatsApp**, newsletter email) tapi **belum punya jalur "pengumuman sampai ke HP warga tanpa biaya per pesan"** — dan belum ada yang membuat situs klien **bisa dipasang (install) & dibuka saat sinyal jelek**.
> **Kebutuhan nyata di desa:** (a) sinyal sering blank spot → halaman penting harus **ter-cache**; (b) pengumuman (posyandu, banjir, jadwal vaksin) harus **mendorong** ke HP, bukan menunggu warga buka situs; (c) warga tak akan install aplikasi dari Play Store — **PWA = "Add to Home Screen"** cukup.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **vite-plugin-pwa** | github.com/vite-pwa/vite-plugin-pwa | **PWA zero-config untuk Vite**: manifest + service worker (generateSW/injectManifest), precache halaman, update prompt | TypeScript (plugin Vite) | ✅ **MIT** (`LICENSE`, © Anthony Fu) | 4.309 (**19**) · 8 commit/60d · rilis **v2.0.0 (3 Okt 2026)** · 74 kontributor · repo 3,3 MB | WebBuilder + OpsAgent | ✅ **REKOMENDASI** — README menyebut **Astro** eksplisit di daftar integrasi → pasangan langsung stack kita |
| **@vite-pwa/astro** | github.com/vite-pwa/astro | Integrasi resmi PWA ↔ Astro (manifest & SW dibuat otomatis saat `astro build`) | Astro plugin | ✅ **MIT** | 321 · push **2026-11-02** · npm `@vite-pwa/astro` **2.0.0** · 744 KB | WebBuilder | ✅ **PAKAI** — jalur "30 menit" buat demo Desa Pamekaran: `npm i -D @vite-pwa/astro`, isi `manifest`, build → sudah installable |
| **Serwist** | github.com/serwist/serwist | Toolkit service worker (fork **Workbox** + `next-pwa`): precaching, runtime caching, offline fallback | TypeScript | ✅ **MIT** (root + `packages/{nuxt,vite}/LICENSE`) | 1.500 (**3**) · 5 commit/60d · rilis **serwist@9.5.12 (22 Jul 2026)** · 97 kontributor · 33 MB | WebBuilder | 🔸 **khusus Next.js** — untuk Astro pakai `vite-plugin-pwa` (lebih langsung, tanpa lapisan tambahan) |
| ⚠️ **Workbox** | github.com/GoogleChrome/workbox | Pustaka service worker "resmi Google" (precache/routing/strategies) | JavaScript | ✅ MIT | 13.040 (**202**) · ⚠️ **0 commit/60d** · rilis terakhir **v7.4.1 (5 Mei 2026)** | — | ⚠️ **stagnan** — README Serwist sendiri menulis fork ini lahir karena *"development being stagnated"*; jangan dipilih cuma karena nama Google |
| **ntfy** | github.com/binwiederhier/ntfy | **Push notifikasi lewat HTTP pub-sub**: `curl -d "Posyandu tutup besok" https://ntfy.domain/topik-desa` → warga yang subscribe dapat notifikasi (app Android/iOS/web) | Go (1 container) | ✅ **DUAL: Apache-2.0 ATAU GPLv2** (README: *"dual licensed"*) → **pilih Apache-2.0** | 35.243 (**99**) · 100 commit/60d · rilis **v2.37.1 (2 Nov 2026)** · **441 kontributor** · 44 MB | SocialAgent + OpsAgent | ✅ **REKOMENDASI jalur non-koding** — self-host 1 container, admin desa cukup `curl`/UI web untuk kirim pengumuman; "instant delivery" pakai WebSocket/FCM; ada paket bayar ntfy.sh kalau tak mau self-host |
| **Gotify** | github.com/gotify/server | Server notifikasi + **app Android sendiri** (tanpa FCM/Google) | Go | ✅ **MIT** (`LICENSE` © jmattheis) — API bilang `NOASSERTION`, **baca filenya** | 16.168 (**115**) · 54 commit/60d · rilis **v3.1.1 (15 Sep 2026)** | OpsAgent | 🔸 **cadangan internal** — andal & tanpa Google, tapi ekosistem app lebih kecil dari ntfy (warga butuh install app khusus) |
| **Apprise** | github.com/caronc/apprise | Satu perintah → **100+ kanal** notifikasi (WA, Telegram, email, webhook, ntfy) | Python | ✅ **BSD-2-Clause** | 17.695 (**75**) · 100 commit/60d · rilis **v2.1.0 (24 Okt 2026)** | OpsAgent | 🔸 pakai untuk **alarm internal** (backup gagal, cron mati, sertifikat habis) — bukan ke warga |
| 🔸 **web-push** (Node) | github.com/web-push-libs/web-push | Kirim **Web Push (VAPID)** dari API route Node/Next/Astro ke service worker pengunjung | JavaScript | ⚠️ **MPL-2.0** (bukan MIT — copyleft **per-file**: perubahan pada file MPL wajib dibuka) | 3.569 (**64**) · 5 commit/60d · rilis terakhir **v3.6.5 (2023)** | WebBuilder | 🔸 dipakai **apa adanya** (jangan fork lalu ditutup); paket stabil walau jarang rilis |
| 🚫 **PWABuilder** | github.com/pwa-builder/PWABuilder | Bikin paket **APK/iOS** dari PWA (Microsoft) | TypeScript | 🚫 **file `LICENSE.txt` diawali "All rights reserved"** lalu menempel badan MIT → **bertentangan**, API `NOASSERTION` | 3.819 (**64**) · aktif (push 1 Nov 2026) | — | 🚫 **JANGAN** dipakai untuk pekerjaan klien tanpa kejelasan tertulis; kalau butuh APK → **bubblewrap** (Apache-2.0) |
| 🔸 **bubblewrap** | github.com/GoogleChromeLabs/bubblewrap | Bungkus PWA jadi **TWA/APK** untuk Play Store | TypeScript | ✅ **Apache-2.0** | 3.155 (**50**) · push 12 Okt 2026 | OpsAgent | 🔸 hanya kalau desa **minta "ada di Play Store"** — butuh akun developer Play (biaya sekali $25) |
| 🚫 **Novu** | github.com/novuhq/novu | Infrastruktur notifikasi multi-kanal (in-app, email, push, SMS) | TypeScript | ⚠️ `NOASSERTION`: **`LICENSE-MIT` + `LICENSE-ENTERPRISE`** (dua file, tanpa LICENSE root) | 40.250 (**177**) · 100 commit/60d · repo 520 MB | — | 🚫 **overkill** — compose community = **6 service** (redis, mongodb, api, worker, ws, dashboard); pelajaran "hitung service dulu" |

### 🔎 Catatan PWA & push notification (buat WebBuilder, SocialAgent, OpsAgent)

- 🪜 **Tangga pemasangan (mulai dari yang paling murah):** (1) **`@vite-pwa/astro`** → situs desa installable + halaman ter-cache (offline) — **0 server tambahan**; (2) **notifikasi tanpa koding**: **ntfy** (1 container) + topik per desa (`ntfy.domain/pamekaran`) → admin kirim pengumuman dari HP; (3) **notifikasi native dari situs sendiri**: VAPID key + `web-push` di API route, simpan `subscription` di **PocketBase** (1 tabel, sudah di katalog) → tombol "🔔 Aktifkan pengumuman desa"; (4) **APK di Play Store** (bubblewrap) hanya kalau diminta eksplisit.
- ⚠️ **Batas jujur yang wajib ditulis di proposal:** **iOS** hanya menerima Web Push kalau situs **ditambahkan ke Home Screen** (Safari 16.4+) — bukan otomatis; **Android Chrome** jalan normal. Izin notifikasi **jangan** diminta saat halaman pertama dibuka (Chrome bisa menolak permanen / menurunkan prompt) → minta setelah warga klik tombol. Subscription bisa mati → **hapus endpoint yang balas 410**.
- 💰 **Biaya:** Web Push **nol** (VAPID gratis, tanpa FCM/OneSignal), beda dengan WA API yang **berbayar per pesan** → ini alasan jualan: *"pengumuman darurat gratis, WA untuk balas-balan"*.
- 🔁 **PWA ≠ pengganti WhatsApp:** pakai **berlapis** — push untuk pengumuman satu arah, WA untuk percakapan/tindak lanjut, email (Listmonk) untuk surat resmi.
- 🔍 **Query tajam:** ⚠️ **`pwa in:name,description` BERISIK** (muncul daftar buku 25k⭐, blog Jekyll, *AI gateway* 83k⭐) · ⚠️ **`web push notification in:name,description`** nyeret **SDK chat** (Tencent TIM 2,7k⭐) & server push multi-protokol lama (uniqush, pushd) → **pakai nama proyek** (`vite-plugin-pwa`, `serwist`, `ntfy`, `gotify`, `apprise`, `bubblewrap`) — pola "nama proyek, bukan frasa" ke-8× terbukti.

---

## 📊 WebBuilder / SalesAgent — GRAFIK & PANEL DATA (halaman transparansi APBDes + dashboard operator desa)

> Riset **2026-11-03** — rotasi topik kedua: **design/UI + web dev**. Katalog sudah punya backend data (**PocketBase**, **Directus**), CMS, dan analitik — **belum punya lapisan grafik** (`grep recharts|tremor|chart` ≈ 0) padahal **halaman andalan produk kita adalah "Transparansi APBDes"**: angka pendapatan/belanja yang harus **terbaca dalam 5 detik oleh warga**, bukan tabel Excel 40 baris.
> **Dua kebutuhan berbeda:** (1) **grafik publik** di situs statis (ringan, cepat, ramah HP) dan (2) **panel operator** untuk petugas desa memasukkan/mengoreksi angka.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Recharts** | github.com/recharts/recharts | Grafik React berbasis SVG — **ini dasar `shadcn/ui` charts** (`apps/v4` shadcn memakai `recharts 3.8.0`) | TypeScript / React | ✅ **MIT** (`LICENSE`) | 27.681 (**177**) · 100 commit/60d · npm **3.10.1** stabil (rilis GitHub hanya `3.11.0-canary.x`) · 494 kontributor · repo **4,1 GB** ⚠️ jangan clone | WebBuilder + DesignerBot | ✅ **PAKAI (default kita)** — konsisten dengan shadcn/ui yang sudah dipakai, komponen `Chart` siap-tempel |
| **Chart.js** | github.com/chartjs/Chart.js | Grafik canvas ringan, **tanpa React** — batang/garis/donat | JavaScript | ✅ **MIT** (`LICENSE.md`) | 67.773 (**1.338** — subs paling sehat di kategori ini) · 15 commit/60d · rilis **v4.6.1 (22 Okt 2026)** · 529 kontributor · npm 6,2 MB | WebBuilder | ✅ **PAKAI untuk situs Astro murni** / landing sederhana — 1 `<canvas>`, nol framework |
| **Apache ECharts** | github.com/apache/echarts | Grafik paling kaya (peta, heatmap, timeline, data besar) | TypeScript | ✅ **Apache-2.0** (`LICENSE` + `NOTICE`, © ASF) | 67.667 (**1.954**) · 12 commit/60d · rilis **6.1.0 (19 Mei 2026)** · 337 kontributor · **npm 60 MB** ⚠️ | WebBuilder | 🔸 hanya kalau butuh **peta/sebaran** (mis. sebaran UMKM) — jangan pakai untuk grafik batang APBDes biasa |
| **react-admin** | github.com/marmelab/react-admin | **Framework panel admin** (CRUD, filter, auth, i18n, audit) di atas REST/GraphQL | TypeScript / React | ✅ **MIT** (`LICENSE.md`) | 26.982 (**258**) · 100 commit/60d · rilis **v5.15.5 (19 Okt 2026)** · **761 kontributor** | WebBuilder + OpsAgent | ✅ **REKOMENDASI** kalau butuh panel operator (data UMKM, arsip surat, APBDes) — pasangkan **PocketBase** (REST) sebagai backend, tanpa Supabase |
| ⚠️ **Refine** | github.com/refinedev/refine | Framework internal tool/admin React (router-agnostic) | TypeScript / React | ✅ MIT | 35.982 (**147**) · ⚠️ **4 commit/60d** (16 commit/6 bulan) · npm `@refinedev/core` **5.0.12 (Apr 2026)** · repo **8,2 GB** | — | ⚠️ **jangan jadikan fondasi baru** — ⭐ tertinggi di kategori tapi **melambat**; `react-admin` jauh lebih hidup |
| 🚫 **Tremor** | github.com/tremorlabs/tremor | Komponen dashboard & grafik (Tailwind), sering muncul di artikel "dashboard modern" | TypeScript / React | ✅ Apache-2.0 | 3.687 (**11**) · 🚫 **0 commit/60d** · commit terakhir **10 Okt 2025** · **tanpa rilis** | — | 🚫 **MATI** — pola "⭐ ribuan tapi mandek" (Upscayl/Backrest); jangan dipakai proyek klien |
| ⚠️ **Nivo** | github.com/plouc/nivo | Grafik React berbasis D3 (paling cantik secara visual) | TypeScript / React | ✅ MIT | 14.131 (**68**) · **0 commit/60d** · rilis terakhir **v0.99.0 (23 Mei 2025)** | DesignerBot | ⚠️ **stagnan** — referensi visual/skripsi saja, jangan produksi |
| 🔸 **Unovis** | github.com/f5/unovis | Grafik modular multi-framework (React/Angular/Svelte/Vue) | TypeScript | ✅ Apache-2.0 | 2.861 (**13**) · push 29 Okt 2026 | DesignerBot | 🔸 cadangan kalau butuh banyak framework sekaligus |

### 🔎 Catatan grafik & panel data (buat WebBuilder, SalesAgent, DesignerBot)

- 🪜 **Urutan yang benar (jangan bikin dashboard dulu):** (1) **halaman APBDes statis** — angka disimpan sebagai **JSON** di repo, grafik **Recharts** (kalau Next) / **Chart.js** (kalau Astro) → **nol server, nol risiko, build <2 dtk**; (2) kalau desa mau **update sendiri**: **PocketBase** (1 file, sudah di katalog) + panel **react-admin**; (3) baru pertimbangkan BI (Metabase dsb) kalau klien minta eksplorasi data bebas — **tidak perlu** untuk desa.
- 📐 **Aturan visual grafik APBDes (murah, kelihatan mahal):** batang **horizontal** untuk "belanja per bidang" (label panjang terbaca), **jangan pie >4 irisan**, selalu tampilkan **angka + satuan (Rp) + tahun anggaran**, dan sediakan **tabel alternatif + tombol unduh CSV** (aksesibilitas + kepercayaan). Sertakan **sumber data** ("APBDes 2026, Perdes No. X") di bawah grafik — ini yang membedakan situs kita dari template.
- ⚖️ **Jebakan lisensi ke-36 — "All rights reserved" + badan MIT dalam SATU file = ambigu, jangan simpul MIT.** `pwa-builder/PWABuilder` (3.819⭐, API `NOASSERTION`): `LICENSE.txt` baris 3 = *"All rights reserved"*, lalu menempel teks MIT. Deteksi: `head -6` file lisensi, cari frasa **"All rights reserved"** yang muncul **bersamaan** dengan *"Permission is hereby granted"*. Untuk kebutuhan yang sama pakai **`bubblewrap` (Apache-2.0)**.
- 🧟 **Jebakan lisensi ke-37 — "paling populer" ≠ hidup; fork-nya justru lebih hidup.** **Workbox** (13.040⭐) **0 commit/60d** & rilis terakhir Mei 2026 → **Serwist** lahir karena itu; **Tremor** (3.687⭐) **0 commit/60d** sejak Okt 2025; **Nivo** (14.131⭐) 0 commit & rilis terakhir Mei 2025; **Refine** (35.982⭐) tinggal 4 commit/60d + npm Apr 2026. → urutan gerbang tetap **commit 60d → lisensi → berat**, ⭐ hanya untuk menemukan kandidat.
- 📦 **Ukuran repo = jebakan clone:** Recharts **4,1 GB**, Refine **8,2 GB**, Novu **520 MB** → jangan `git clone`; cukup `npm i` / baca via `gh api`.
- 🔍 **Query tajam:** ✅ **`admin panel in:name,description+stars:>3000`** = hasil bagus (Payload 45k, Appsmith 41k, Directus 38k, refine 36k, react-admin 27k) · ⚠️ **`dashboard in:name,description`** nyeret **startpage** (glance/homepage) & **template Bootstrap** (AdminLTE 45k, Tabler 41k — bertentangan dengan prinsip anti-template kita) · ⚠️ **`charts`** nyeret library mobile (MPAndroidChart, Charts iOS) & BI (Metabase, Plotly).

---

## 🧵 OpsAgent / Orchestrator — PEKERJAAN PANJANG YANG TAK BOLEH HILANG (antrean job & *durable execution*)

> Riset **2026-11-04** — rotasi topik: **agentic AI**. Celah nyata: `grep queue|bullmq|celery|durable` di katalog = **0**. Katalog sudah punya **pemantau** cron (Healthchecks, 31 Okt) tapi **belum punya cara menjalankan** pekerjaan yang (a) makan menit/jam (render video, OCR 300 halaman, kirim WA massal, build 40 situs), (b) **tidak boleh hilang** kalau gateway restart / VPS kehabisan RAM, (c) perlu **retry bertahap** dan **bisa dilanjut** dari langkah terakhir.
> **Konteks pahit minggu ini:** rutinitas RepoScout gagal **3× dalam 6 hari** tanpa alarm, gateway NRestarts beku 6 hari, RAM tinggal ~230 MB + swap 1,9 GB. Artinya: **jangan tambah service berat** — urutan pilihan di bawah disusun dari yang paling ringan.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **pg-boss** | github.com/timgit/pg-boss | Antrean job **di dalam PostgreSQL** (tanpa Redis): retry + backoff, job terjadwal (cron), job panjang, *singleton*, dashboard web | TypeScript / Node (Postgres) | ✅ **MIT** (`LICENSE`; `packages/{dashboard,proxy}/LICENSE` ikut ada) | 4.123 (**23**) · 100 commit/60d · rilis `dashboard-1.13.0` (27 Okt 2026) · 119 MB | OpsAgent | ✅ **REKOMENDASI #1** kalau sudah ada Postgres — **0 service baru**, cukup 1 tabel; ini "Celery-nya Postgres" yang paling murah buat VPS 2 vCPU |
| **graphile-worker** | github.com/graphile/worker | Worker job Postgres (LISTEN/NOTIFY), job berulang, retry, konkurensi; sangat hemat memori | TypeScript / Node (Postgres) | ✅ **MIT** (`LICENSE.md`) | 2.435 (**13**) · 46 commit/60d · v0.18.0 (8 Sep 2026) · 12 MB ✅ | OpsAgent | ✅ **REKOMENDASI #1b** — paling kecil & paling "diam" (tanpa UI); pilih kalau tidak butuh dashboard |
| **Hatchet** (Lite) | github.com/hatchet-dev/hatchet | **Mesin durable workflow** (langkah bisa resume, retry, timeout, DAG) + SDK TS/Python/Go; ada **satu image `hatchet-lite`** | Go + PostgreSQL (full: +pgbouncer, RabbitMQ, NATS) | ✅ **MIT** (`LICENSE`, © Hatchet Technologies) | 8.220 (**23**) · 100 commit/60d · push 3 Nov 2026 · 224 MB | OpsAgent + Orchestrator | 🔸 **UJI** — image lite resmi menyebut *"designed for development and low-volume use-cases"* → cocok untuk skala kita, **jangan** dipakai kalau nanti butuh HA |
| **Vercel Workflow SDK** | github.com/vercel/workflow | Bikin fungsi TypeScript **durable**: progres disimpan, step di-retry, **workflow bisa "tidur" tanpa memakai CPU** saat menunggu (approval manusia, jadwal) — native Next.js | TypeScript (Next/Astro/Nuxt/SvelteKit) | ✅ **Apache-2.0** (`LICENSE.md`, per-paket sama) | 2.490 (**11**) · 100 commit/60d · `workflow@5.3.0` (2 Nov 2026) · repo baru 1 tahun | WebBuilder + OpsAgent | 🔸 **NAIK KELAS** — bisa **self-host**: `packages/world-local` (dev), **`world-postgres`**, `world-vercel` (cloud). Pilih kalau butuh "tunggu 3 hari lalu lanjut" — bukan untuk antrean biasa |
| **BullMQ** | github.com/taskforcesh/bullmq | Antrean job paling populer di Node (Redis): delay, repeat, rate-limit, UI (Bull Board) | TypeScript / Node (**Redis**) | ✅ **MIT** (`LICENSE`) — ⚠️ ada **BullMQ Pro** berbayar (fitur lanjutan) | 9.569 (**36**) · 100 commit/60d · v6.5.4 (2 Nov 2026) · 382 MB ⚠️ | OpsAgent | 🔸 cadangan **kalau sudah ada Redis** — kalau belum, ini = **+1 service** (Redis) yang tak dipakai hal lain |
| 🚫 **Trigger.dev** | github.com/triggerdotdev/trigger.dev | Platform durable background job + observability + dashboard (paling matang di kelasnya) | TypeScript | ✅ **Apache-2.0** root, **MIT** di `packages/*` (dua-duanya permisif) | 16.705 (**54**) · 100 commit/60d · v4.8.3 (30 Okt 2026) | — | 🚫 **JANGAN self-host di VPS kita** — `docker/docker-compose.yml` = **2× Postgres + replica + Redis + MinIO + ClickHouse + Electric + valkey + s2** (± 8 service). Kalau tertarik, pakai **cloud-nya** (app kita tetap Next.js) |
| 🚫 **Conductor** (Netflix→OSS) | github.com/conductor-oss/conductor | Mesin workflow event-driven kelas enterprise | Java (JVM) | ✅ Apache-2.0 | 32.407 (**48**) · 91 commit/60d · v3.33.0 (26 Okt 2026) | — | 🚫 overkill — JVM + DB + Cassandra/Elasticsearch (compose tersedia per kombinasi) |

### 🔎 Catatan antrean job & durable execution (buat OpsAgent, Orchestrator, WebBuilder)

- 🪜 **Tangga yang benar (jangan langsung pasang platform):** (1) **cron + heartbeat** (Healthchecks) untuk job < 5 menit — sudah ada di katalog; (2) **pg-boss / graphile-worker** kalau butuh **retry + antrean** (nol service baru bila Postgres sudah jalan); (3) **Hatchet Lite** kalau job punya **banyak langkah** dan harus **lanjut dari langkah terakhir**; (4) **Vercel Workflow SDK** kalau alurnya menunggu manusia berhari-hari (approval desain, tanda tangan klien) — "tidur tanpa CPU" itu pembeda nyatanya.
- ⚖️ **Aturan baru (generalisasi "hitung service dulu"):** untuk kelas **orkestrasi/antrean**, biaya sebenarnya bukan RAM worker tapi **infrastruktur pendukungnya** — Trigger.dev menarik ClickHouse+MinIO+Electric, Conductor menarik Cassandra/ES, BullMQ menarik Redis. **Sebelum menjanjikan "self-host", buka `docker/docker-compose.yml` dan hitung service, bukan bintang.**
- 🧠 **Kenapa ini menyambung ke temuan lain hari ini:** render video (bagian berikut) = job **10–30 menit** di 2 vCPU. Tanpa antrean, satu render menutup jalan job lain dan **hilang total** kalau gateway restart. **Antrean = syarat teknis sebelum menjual "video shorts" sebagai layanan.**
- 🔍 **Query tajam:** ✅ **`durable+execution+in:name,description`** = hasil paling bersih di kelas ini (Conductor, rivet, pg_durable, resonate) · ✅ **`agent+workflow+durable`** memunculkan Trigger.dev, Hatchet, Vercel Workflow · ⚠️ **`workflow+orchestration+in:name,description`** = nyeret platform data/AI (Kestra, Prefect, Dapr, Haystack) **bukan** antrean job · ⚠️ nama proyek tetap lebih tajam: `pg-boss`, `graphile-worker`, `bullmq`.

---

## 🎬 ContentWriter / MotionAgent / SocialAgent — POTONG VIDEO PANJANG JADI SHORTS 9:16 BERSUBTITLE (tanpa GPU, tanpa langganan)

> Riset **2026-11-04** — rotasi topik kedua: **content creation**. Celah: katalog punya pembuat video **dari nol** (Remotion, short-video-factory, VANTA) tapi **belum punya pengolah video yang SUDAH ADA** (`grep clip|shorts|subtitle` ≈ 0). Padahal aset paling murah yang kita punya justru itu: **rekaman rapat desa, sosialisasi, testimoni UMKM, video HP 10 menit** → bisa jadi 5–10 shorts + teks pengumuman.
> **Diuji hari ini di VPS ini (2 vCPU, tanpa GPU):** transkripsi `faster-whisper` model **base int8** = **203 detik audio dalam 31 detik** (≈ **6,5× realtime**; 1 jam video ≈ 9–10 menit) dan render **9:16 1080×1920 + subtitle terbakar** via **ffmpeg 9.0.1 (`libass`)** berhasil. **Bukan teori.**

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **AI YouTube Shorts Generator** (dulu `SamurAIGPT/...`) | github.com/Anil-matcha/AI-Youtube-Shorts-Generator | URL YouTube/berkas → **N short 9:16** + skor viral + hook + alasan; **`--mode local`** = yt-dlp + faster-whisper + ffmpeg/OpenCV (offline) | Python | ✅ **MIT** (`LICENSE`, © 2026 Anil C. N. Matcha) | 5.748 (**58**) · 10 commit/60d · push 3 Nov 2026 · 1,35 MB ✅ | ContentWriter + MotionAgent | ✅ **REKOMENDASI (mode lokal)** — paling pas: kecil, jelas, dan **ada `.claude/skills/youtube-shorts-generator/SKILL.md`** → bisa dijadikan skill Hermes. ⚠️ **default `--mode api` = MuAPI berbayar**; mode lokal masih butuh **LLM API** (OpenAI/Gemini) untuk memilih momen, dan `requirements-local.txt` **cuma berisi `-r requirements`** (dep lokal tak dideklarasikan → pasang `faster-whisper yt-dlp opencv-python openai` manual) |
| **AutoClip** | github.com/zhouxiaoka/autoclip | Aplikasi desktop (Tauri) + **CLI + MCP**: tautan → potong, *speaker framing*, subtitle, cover, judul/deskripsi/hashtag per platform (TikTok/Reels/Shorts/Douyin) | Rust/Tauri + Python | ✅ **MIT** (`LICENSE`, © AutoClip Team) | 9.955 (**36**) · 100 commit/60d · v1.5.8 (2 Nov 2026) · 107 MB | MotionAgent + SocialAgent | ✅ **REKOMENDASI (kalau mau UI)** — pemotongan/framing/render **lokal**; **model analisis & ASR cloud = berbayar per pakai** (README: *"app is free; cloud models charge by usage"*), ada opsi **Whisper/SenseVoice lokal**; **ada MCP server** (`io.github.zhouxiaoka/autoclip-mcp`) → calon tool Hermes |
| **auto-editor** | github.com/WyattBlue/auto-editor | **Buang sepi/diam otomatis**: vidio 20 menit → 9 menit tanpa "emm…"; CLI, bisa batch | Nim (1 binary) | ✅ **Unlicense** (public domain — paling bebas yang ada) | 5.751 (**42**) · 100 commit/60d · v31.8.0 (30 Okt 2026) · 121 MB | MotionAgent | ✅ **PAKAI** — langkah **paling murah & paling terasa** sebelum apa pun: rekaman rapat 45 menit jadi 18 menit yang enak ditonton |
| **faster-whisper** | github.com/SYSTRAN/faster-whisper | **ASR CTranslate2**: transkripsi cepat di **CPU**, timestamp per segmen (bahan subtitle), bahasa auto-deteksi | Python / CTranslate2 | ✅ **MIT** (`LICENSE`) — **bobot juga MIT** (HF: `openai/whisper-large-v3-turbo` = `mit`, `Systran/faster-whisper-small` = `mit`) | 26.454 (**162**) · 12 commit/60d · v1.2.1 · 40 MB | VoiceAgent + MotionAgent | ✅ **PAI — fondasi** — ini mesin "dengar" yang dipakai semua tool di atas; **jalur Indonesia paling aman** (bukan model Mandarin) |
| **FunClip** | github.com/modelscope/FunClip | Alat potong video + subtitle berbasis **FunASR** (Paraformer, CAM++ speaker), UI Gradio + LLM clipping | Python / PyTorch | ✅ **MIT** kode (© Alibaba) — ⚠️ **bobot ASR = Paraformer (Mandarin/Inggris)**, bukan Indonesia | 6.489 (**44**) · 11 commit/60d · v2.2.1 (1 Sep 2026) · 45 MB | — | 🔸 **REFERENSI UI saja** — untuk video **Indonesia**, ASR-nya salah kamar (dan PyTorch berat di VPS 2 GB). Ambil ide UX-nya, bukan modelnya |

### 🔎 Catatan potong-video (buat MotionAgent, ContentWriter, SocialAgent, OpsAgent)

- 🪜 **Jalur termurah yang sudah terbukti di VPS kita (tanpa GPU, tanpa akun berbayar):** (1) **auto-editor** buang diam → (2) **faster-whisper `base`/`small` int8** → SRT + timestamp → (3) **ffmpeg** `crop=… ,scale=1080:1920,subtitles=file.srt` → (4) pilih momen **manual/LLM** (boleh LLM kita sendiri, bukan API vendor) → (5) jadwalkan lewat **Postiz/ntfy**. Semua langkah = **MIT/Unlicense/ffmpeg**, nol biaya per menit.
- ⚠️ **Jebakan pemasangan (ditemukan hari ini):** `pip install faster-whisper` di Python 3.14 menarik **PyAV 19** yang **merusak** faster-whisper 1.2.1 → `TypeError: open() got an unexpected keyword argument 'metadata_errors'`. **Obat: `pip install "av<16"`** (dengan av 15.1.0 langsung jalan). Catat di Dockerfile/image kita.
- 🎙️ **TTS gratis sedang MATI (bukti 4 Nov 2026):** `edge-tts` 7.2.7 **dan** 7.3.1 → `--list-voices` tetap keluar 2 suara `id-ID`, tapi **sintesis gagal** (`403 WSServerHandshakeError` / `NoAudioReceived`, berkas 0 byte). → untuk voice-over sementara pakai **Kokoro-FastAPI / sherpa-onnx** (sudah di katalog), dan **jangan** menjanjikan "TTS gratis Microsoft" ke klien sebelum tes bikin berkas > 0 byte.
- 📐 **Aturan produksi shorts desa/UMKM:** 1 video panjang → **maks 3–5 klip** (bukan 10; kualitas > jumlah), tiap klip **< 60 detik**, subtitle **wajib** (ditonton tanpa suara), sisipkan **nama desa/UMKM + kontak** di 2 detik terakhir, dan **jangan** pakai musik berhak cipta (pakai lagu bebas/voice-over sendiri).
- 🧾 **Hak & privasi (jangan dilewat):** rekaman rapat/warga = **data pribadi** (UU PDP) → minta izin tertulis sebelum dipotong & dipublikasikan; **suara wajah anak** jangan dipakai tanpa izin orang tua; klip tentang **APBDes/anggaran** wajib menyebut sumber (Perdes) seperti grafik APBDes.
- 🔍 **Query tajam:** ✅ **`auto+clip+video+in:name,description`** = hasil paling relevan (AI-Youtube-Shorts-Generator, autoshorts, clipify) · ✅ **`shorts+in:name,description+stars:>500`** memunculkan **AutoClip** (9,9k) · ⚠️ **`vertical+video`** = nyeret **pemutar video** (BMPlayer, betterplayer) · ⚠️ **`clip`** sendirian = "clipboard"/"clipper" — nyaris tak berguna.

---

## 🎙️ VoiceAgent / MotionAgent / SocialAgent — SUARA INDONESIA YANG BENAR-BENAR BERBUNYI (TTS lokal, CPU, tanpa API key)

> Riset **2026-11-05** — rotasi topik: **TTS/voice**. Celahnya lahir dari kegagalan kemarin: **`edge-tts` MATI** (403 / `NoAudioReceived`, berkas 0 byte) padahal `--list-voices` masih menampilkan 2 suara `id-ID`. Katalog punya daftar mesin suara, **tapi belum pernah ada satu pun yang diuji sampai keluar audio berbahasa Indonesia** — dan catatan 4 Nov menyebut "pakai Kokoro/sherpa-onnx" tanpa dicek bahwa **Kokoro tidak punya suara Indonesia** (lihat catatan).
> **Diuji hari ini di VPS ini (2 vCPU, tanpa GPU, RAM 1,9 GB):** `sherpa-onnx` **v1.13.8** + model **`vits-piper-id_ID-news_tts-medium-int8`** → menghasilkan **WAV 23,36 detik dari teks pengumuman desa dalam 9,87 detik (RTF 0,423)**, lalu **ditranskrip balik dengan `faster-whisper` base → teksnya SAMA PERSIS, `language=id` probabilitas 1,00**. Bukan klaim artikel: rantai TTS→ASR round-trip.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **sherpa-onnx** (kode) | github.com/k2-fsa/sherpa-onnx | Toolkit **offline/on-device**: TTS (VITS/piper/kokoro/MMS), STT, VAD, diarisasi — **tanpa internet & tanpa GPU**, binary Linux siap pakai | C++ / ONNX Runtime | ✅ **Apache-2.0** (`LICENSE`) | 15.224 · 100 commit/60d | VoiceAgent + OpsAgent | ✅ **PAKAI — jalur yang TERBUKTI hari ini** (lihat catatan; **WAJIB pin v1.13.8**, v2.0.1 merusak model piper) |
| **vits-piper-id_ID-news_tts-medium** (model) | huggingface.co/rhasspy/piper-voices (`id/id_ID/news_tts/medium`) · tarball siap pakai di rilis `k2-fsa/sherpa-onnx` tag `tts-models` | Suara **Bahasa Indonesia** (1 pembicara, 22.050 Hz) — satu-satunya suara `id_ID` resmi di ekosistem piper | ONNX 63 MB (int8 21 MB) | ⚠️ **TIDAK JELAS**: kartu model menulis *"License: See URL"* (bukan lisensi) | — | VoiceAgent | ⚠️ **PAKAI UNTUK INTERNAL/DEMO** — hasil ujinya bagus, **tapi lisensi & asal dataset tidak jelas** (kartunya bahkan menyebut korpus Malayalam) → jangan dijual sebagai "suara komersial" ke klien sebelum ada kejelasan tertulis |
| **VoiceStudio** | github.com/debpalash/VoiceStudio | Alternatif ElevenLabs **fully-local**: clone suara, dubbing, dikte, transkripsi, narasi — **646 bahasa**, jalan di **CPU** (lebih lambat) atau GPU/Vulkan | Python (+GGUF/ONNX) + Docker | ⚠️ **AGPL-3.0** (aplikasi; *"including commercial use under its terms"*) · **bobot model = lisensi masing-masing** | 100.926 (**347**) · 100 commit/60d · v0.5.7 (26 Okt 2026) · repo 192 MB | VoiceAgent | 🔸 **PELAJARI (internal)** — paling lengkap & aktif; sudah punya **Local API + MCP** (`hermes mcp add` bisa colok). 🚩 Tapi inventaris lisensinya sendiri jujur: *"No record currently makes that claim"* untuk **semua** model ⇒ **belum ada model yang clear komersial** |
| **VoxCPM2** | github.com/OpenBMB/VoxCPM | TTS **30 bahasa (termasuk Indonesia)**, 48 kHz, *voice design* dari deskripsi, controllable cloning | Python / PyTorch (2B param) | ✅ **Apache-2.0 — kode DAN bobot**, README: *"free for commercial use"* | 41.031 (**163**) · **4 commit/60d** · rilis 2.0.3 (11 Mei 2026) | VoiceAgent | ⚠️ **BUKAN UNTUK VPS** — VRAM **~8 GB** (kita 0 GPU). Kualitas Indonesia terbaik yang berlisensi rapi (WER 1,084 vs ElevenLabs 1,059) → simpan untuk **PC/GPU sewa** kalau nanti butuh suara premium |
| **Kokoro-82M / kokoro-onnx** | huggingface.co/hexgrad/Kokoro-82M · github.com/thewh1teagle/kokoro-onnx | TTS kecil & cepat (82M), 54 suara | ONNX / Python | ✅ **Apache-2.0** (Kokoro) · **MIT** (kokoro-onnx) | 2.852 (**18**) · **0 commit/60d** | — | 🚫 **BUKAN JAWABAN UNTUK INDONESIA** — `VOICES.md`: **8 bahasa** (en-US, en-GB, ja, zh, es, fr, hi, it, pt-BR) → **nol suara `id`**. Ini **koreksi** catatan 4 Nov |
| **MOSS-TTS-Nano** | github.com/OpenMOSS/MOSS-TTS-Nano | TTS 0,1B **real-time di CPU** (ONNX, 48 kHz, voice cloning) — ringan sekali | Python / ONNX | ✅ **Apache-2.0** (`LICENSE` root **dan** HF `OpenMOSS-Team/MOSS-TTS-Nano-100M` — dicek ulang 14 Des) | 4.785 (**27**, ~85k unduhan HF) · **1 commit/60d** | — | 🚫 **20 bahasa, TANPA Indonesia** → tidak dipakai; referensi arsitektur "TTS kecil di CPU". (Re-check 14 Des: status tidak berubah) |
| **LEMAS-TTS** | github.com/LEMAS-Project/LEMAS-TTS · HF: `LEMAS-Project/LEMAS-TTS` | TTS **zero-shot 10 bahasa, TERMASUK `id`** (en, zh, fr, de, es, it, pt, ru, vi, id) | Python / ONNX | ✅ **CC-BY-4.0** repo (README §5; API `spdx=null` — pola jebakan #23) — ⚠️ lisensi BOBOT di HF belum diverifikasi | 105 (**3** = 35:1 🚩) · push **31 Mar 2026** · **0 commit/60d** | VoiceAgent | 🔸 **PANTAU (uji dulu)** — kandidat CPU TTS Indonesia paling murah (ONNX, zero-shot, paper arXiv 2601.04233), tapi beku 8+ bulan + subs 3 → jalankan round-trip TTS→ASR dulu (pelajaran #50) sebelum menaruh ✅ |
| **supertonic** | github.com/supertone-oss-archive/supertonic | TTS on-device multilingual via ONNX (Swift dulu) | Swift / ONNX | ✅ MIT | 13.756 (**94**) | — | 🚫 **ARCHIVED** (org-nya literally `...-archive`, push 9 Sep 2026) — jangan dipakai, jangan disarankan |
| **KittenTTS** | github.com/KittenML/KittenTTS | TTS super-ringan untuk **CPU/smartphone**: Pico **4 MB** (8 bahasa, RAM 40–50 MB), Nano 8,8 MB, Mini 48 MB (16 bahasa), Ternary 1,7B ~450 MB (20 bahasa + zero-shot cloning, CPU ±6 GB RAM / GPU 8 GB) | Python / ONNX | ✅ **Apache-2.0 kode** (`LICENSE`), dan **kitten-tts-2-nano di HF juga apache-2.0** ("the models, voice packs and the bundled G2P files") | 17.067 (**130**) · push 2026-11-19 · rilis 0.8.1 (Feb 2026) | VoiceAgent | 🔸 **PANTAU** — model Apache-2.0 termasuk bobot = pola yang kita cari, TAPI **20 bahasanya TIDAK ada Indonesia** (en, ar, zh, fr, de, hi, it, pt, ru, es, ja, ko, tr, nl, sv, da, fi, sw, el, he) → tidak untuk desa; referensi arsitektur "TTS 4 MB di CPU" |
| **OmniVoice** | github.com/k2-fsa/OmniVoice | TTS zero-shot **massively multilingual 600+ bahasa** (diffusion-LM, voice cloning & design) — dari maintainer sherpa-onnx; **Bahasa Indonesia di daftar resmi** (jam data 6.327 jam, plus Melayu Ambon/Jambi/Papuan/Malay) | Python / PyTorch | ⚠️ **KODE Apache-2.0 tapi BOBOT = CC-BY-NC** (HF README baris 783: *"The pre-trained model is licensed under the CC-BY-NC due to constraints from its training data (e.g., Emilia)"* — dicek 5 Des) | 17.747 (**70**) · push 2026-11-20 · rilis 0.2.1 (Jul 2026) · created 2026-03 | VoiceAgent | 🚫 **BUKAN untuk deliverable klien** — bobot non-komersial; kode Apache-2.0 cuma berlaku untuk **eksperimen internal/pribadi**. Kandidat suara Indonesia komersial tetap: piper `id_ID` (dataset "See URL" ⚠️) / suara manusia |
| **Chatterbox-TTS-Indonesian** (HF) | huggingface.co/grandhigh/Chatterbox-TTS-Indonesian | Fine-tune **Chatterbox** (Resemble AI) untuk Bahasa Indonesia | Python / PyTorch | ⚠️ ikut lisensi dasar Chatterbox (MIT) **+ cek kartu model fine-tune-nya** | 361 unduhan · varian GGUF ada | VoiceAgent | 🔸 **PANTAU** — jalur "suara Indonesia kualitas bahasa natural"; realistis butuh **GPU** |

### 🔎 Catatan TTS Indonesia (buat VoiceAgent, MotionAgent, SocialAgent)

- 🧪 **Cara uji yang benar (round-trip), bukan "ada daftar suara":** (1) sintesis teks Indonesia → `wav`; (2) **ukur** durasi & RTF; (3) **transkrip balik** WAV itu dengan `faster-whisper` (`language='id'`) → bandingkan teks. Hari ini hasilnya **identik kata-per-kata**, probabilitas bahasa **1,00**. Tanpa langkah (3), "suara keluar" belum membuktikan bahasanya Indonesia.
- ⚙️ **Jebakan versi: sherpa-onnx v2.0.1 MEMBUANG frontend espeak-ng.** `--vits-data-dir` jadi *"deprecated and ignored"* → model piper gagal: *"phoneme_codepoints is empty, no lexicon, and no frontend available"* → **0 byte**, exit 1. **Obat: pin `sherpa-onnx-v1.13.8-linux-x64-shared`** (27 MB) — langsung jalan. (Alternatif: `piper_phonemize` via Python API.)
- 📊 **Angka nyata VPS ini (bukan perkiraan):** teks 25 kata → **8,74 dtk audio / 3,17 dtk proses** (RTF 0,362, 1 thread); teks 50 kata → **23,36 dtk audio / 9,87 dtk** (RTF 0,423, 2 thread). RAM proses **±210–245 MB**. Artinya **narasi 1 menit ≈ 25 detik CPU** → voice-over shorts/pengumuman desa **layak tanpa GPU**.
- 🪪 **Kartu model bisa SALAH — dua kali.** Tarball sherpa `vits-piper-id_ID-...` punya `MODEL_CARD` berbunyi **"arjun (medium) · ml_IN (Malayalam, India)"**; kartu di `rhasspy/piper-voices` untuk voice yang sama menulis `id_ID` **tapi** URL dataset-nya = **korpus Malayalam** (Kaggle) dan lisensinya *"See URL"*. ⇒ **jangan percaya kartu model sebagai bukti bahasa maupun lisensi**; buktinya = **dijalankan** + lisensi tertulis.
- 🚨 **Koreksi catatan lama (penting):** catatan 4 Nov menyarankan "pakai **Kokoro**-FastAPI / sherpa-onnx" sebagai pengganti edge-tts. **Kokoro tidak punya suara Indonesia** (8 bahasa, `VOICES.md` diverifikasi) → untuk Bahasa Indonesia **hanya** jalur **sherpa-onnx/piper `id_ID`** (atau fine-tune HF yang butuh GPU). Rekomendasi cadangan yang tidak diuji = salah kamar.
- 💰 **Aturan jualan:** (1) **demo/internal** → piper `id_ID` gratis, aman dipakai sekarang; (2) **deliverable klien berbayar** → sampai lisensi voice jelas, pakai **suara manusia** (rekam sendiri/operator desa) atau **VoxCPM2 (Apache-2.0, bobot juga)** di GPU; (3) **jangan pernah** menjual "suara AI" hanya karena aplikasinya open source — lisensi **bobot** terpisah (pola yang sama dengan `bg-remove`/RMBG).
- 🔍 **Query tajam:** ⚠️ **`text+to+speech+indonesian+in:name,description,readme` = ZONK TOTAL** (hasil: `public-apis`, awesome-list Vue/Flutter, LibreChat) — `in:readme` terlalu longgar, kata "indonesian" muncul di README repo apa pun. ✅ Yang bekerja: **`indonesian+tts+in:name,description`** (kecil tapi tepat: LEMAS-TTS, Wikidepia/indonesian-tts) · **`tts+multilingual+in:name,description+stars:>2000+pushed:>2025-06-01`** (VoxCPM, supertonic, MOSS-TTS-Nano) · ✅ **untuk MODEL, GitHub adalah tempat yang salah** — pakai **HF API**: `https://huggingface.co/api/models?search=indonesian%20tts` (jawaban nyata: `grandhigh/Chatterbox-TTS-Indonesian`, `alkhrzmy/qwen3-tts-0.6b-indonesian`) dan `.../api/models/rhasspy/piper-voices/tree/main/id/id_ID` untuk suara piper.

---

## 🔍 RepoScout / NewsWatch / SalesAgent — "MATA AGEN": CARI & BACA WEB SENDIRI (metasearch, crawler, dokumen → markdown)

> Riset **2026-11-05** — rotasi topik kedua: **agentic AI**. `grep -iE "searx|crawl4ai|firecrawl|metasearch"` di katalog = **0**. Semua agent kita (RepoScout, NewsWatch, SalesAgent) bergantung pada **satu jalur** `web_search`/`web_extract` yang **sudah beberapa kali gagal** (ddgs *"No results found"*, `web_extract` yang cuma bisa search) dan itu **jalur berbayar/pihak ketiga**. Ini kelas yang belum kita punya: **mata & telinga sendiri** — cari (metasearch), ambil isi halaman, dan **ubah dokumen kantor** (docx/xlsx/pptx) jadi teks yang bisa dibaca model.
> **Diuji hari ini:** `npx @firecrawl/anydoc surat-test.docx` (surat keterangan domisili sintetis, berisi NIK + tabel) → **markdown bersih, tabel utuh, NIK utuh**. Jalan di Node 26 tanpa dependensi sistem.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **SearXNG** | github.com/searxng/searxng | **Metasearch** self-host: gabung hasil Google/Bing/DDG/Startpage + puluhan mesin, **API JSON**, tanpa iklan & tanpa pelacakan | Python / Docker (**2 service**) | ⚠️ **AGPL-3.0** (`LICENSE`) — internal bebas; **kalau kita jadikan layanan publik berbayar**, kewajiban AGPL ikut | 39.211 (**180**) · 100 commit/60d · push 2 Nov 2026 | OpsAgent + RepoScout | ✅ **PAKAI (internal)** — compose resmi **`container/docker-compose.yml` = `core` + `valkey`** (2 container, ±200 MB RAM). Ini "mesin pencari pribadi" buat semua agent: nol biaya per kueri, nol rate-limit pihak ketiga |
| **mcp-searxng** | github.com/ihor-sokoliuk/mcp-searxng | **MCP server** di atas SearXNG: tool `searxng_web_search`, baca HTML/PDF berbatas, paginasi, filter, failover beberapa instance | TypeScript / Node 22+ | ✅ **MIT** (`LICENSE`, © 2024 IS) | 1.345 (**4**) · 100 commit/60d · v2.10.0 (3 Nov 2026) | OpsAgent + RepoScout | ✅ **PAKAI** — jalur **paling mulus ke Hermes** (`hermes mcp add`); syarat: instance SearXNG dengan **format JSON diaktifkan** (`search.formats: [html, json]`). ⚠️ subs 4 vs 1.345⭐ = **rasio 336** → muda/hype, **uji dulu** |
| **anydoc** | github.com/firecrawl/anydoc | **Dokumen kantor → Markdown** (Word, PowerPoint, Excel, ODT, RTF, EPUB, CSV, PDF) dalam milidetik, satu format keluaran; ada **agent skill** + CLI + binding Node/Python/WASM | Rust (binary 822 KB) | ✅ **MIT** (`LICENSE`, © 2026 Sideguide Technologies) | 23.348 (**57**) · **4 commit/60d** · dibuat 3 Agu 2026 | ContentWriter + OpsAgent + WebBuilder | ✅ **PAKAI (untuk dokumen digital, bukan scan)** — **sudah diuji**: docx surat desa → markdown + tabel utuh. Ini yang dipakai kantor desa sehari-hari (`.docx`/`.xlsx`), jadi melengkapi seksi OCR 31 Okt. ⚠️ **OCR hanya lewat `--ocr hosted`** (Firecrawl Parse **berbayar**) → untuk halaman scan tetap **Tesseract/ocrmypdf lokal** |
| **Crawl4AI** | github.com/unclecode/crawl4ai | Crawler → **markdown siap LLM** tanpa LLM (filter, ekstraksi CSS/XPath, sesi login, paralel) | Python (+**Chromium**) | ✅ **Apache-2.0** (`LICENSE`) | 86.900 (**421**) · 100 commit/60d · v0.9.5 (14 Okt 2026) | OpsAgent + RepoScout | 🔸 **SEKALI-JALAN di PC, bukan service VPS** — `crawl4ai-setup` memasang browser (**ratusan MB + RAM besar**); VPS kita 1,9 GB. Sekarang repo ini juga "mesin di balik **Crawl4AI Cloud**" (hosted, kredit gratis 1.000/bln) |
| 🚫 **Firecrawl** | github.com/firecrawl/firecrawl | Crawler/ekstraksi kelas industri (yang paling populer di dunia) | TypeScript | ⚠️ **AGPL-3.0** | 198.626 (**494**) · 100 commit/60d | — | 🚫 **JANGAN self-host** — `docker-compose.yaml` = `api`, `playwright-service`, `redis`, `rabbitmq`, `nuq-postgres`, **`foundationdb`** + init + `backend` (**±8 service**) → mustahil di VPS 2 vCPU/2 GB. Kalau butuh, pakai **API cloud-nya** |
| 🔸 **RustXNG** | github.com/sahenjp/RustXNG | Mesin *grounding* untuk agen di atas SearXNG (Rust, API JSON, cepat) | Rust | ⚠️ **belum dibaca** — cek dulu sebelum dipakai | 816 | RepoScout | 🔸 CADANGAN — hanya kalau SearXNG Python terasa berat; **lisensi belum diverifikasi** |

### 🔎 Catatan "mata agen" (buat RepoScout, NewsWatch, OpsAgent, SalesAgent)

- 🪜 **Tangga yang benar:** (1) **SearXNG** (2 container) = pencarian sendiri, nol biaya per kueri; (2) **mcp-searxng** = colok ke Hermes lewat `hermes mcp add` (bukan fork kode); (3) **anydoc** = baca dokumen kantor yang dikirim klien; (4) **crawl4ai** hanya untuk situs yang butuh JS, dan **jalankan di PC** — bukan di VPS.
- 💡 **Kenapa ini penting buat bisnis, bukan cuma teknis:** (a) **SalesAgent** bisa menyusun daftar desa/UMKM + kontak dari direktori publik tanpa biaya per kueri; (b) **NewsWatch** punya jalur cadangan saat `web_search` kosong (`ddgs "No results found"` sudah berulang); (c) **ContentWriter** bisa membaca `.docx/.xlsx` kiriman desa (daftar hadir, RAB, data posyandu) — hari ini kebanyakan masih ditanya "tolong kirim PDF".
- ⚖️ **Etika & PDP saat "cari sendiri":** SearXNG **tidak** memintas robots.txt atau login; **jangan** pakai crawler untuk menembus captcha/ToS (lihat catatan captcha 30 Okt). Data warga (NIK, KK) yang masuk lewat anydoc = **data pribadi UU PDP** → proses lokal, jangan diunggah ke API cloud (`--ocr hosted` = mengirim ke pihak ketiga).
- 🧟 **Jebakan "cara install paling populer bisa ARCHIVED":** `searxng/searxng-docker` (3.263⭐, repo yang **hampir semua tutorial** suruh clone) **diarsipkan** (push terakhir 28 Mar 2026, README 404). Compose yang benar sekarang ada **di dalam repo utama**: `searxng/searxng/container/docker-compose.yml`. ⇒ untuk repo "installer/kompos", **selalu cek `.archived` + cari `container/`/`docker/` di repo induk** sebelum mengikuti tutorial.
- 🔍 **Query tajam:** ✅ `searxng in:name,description` (SearXNG + mcp-searxng + RustXNG, semua relevan) · ✅ `crawl4ai OR firecrawl in:name,description` (memunculkan ekosistem Firecrawl: `anydoc`, `pdf-inspector`, `open-lovable`) · ⚠️ `web+search+api+for+llm` = zonk (ChatGPT GUI) · ⚠️ jangan cari "**alternative to <produk>**" (pelajaran 17) — `firecrawl alternative` isinya repo kecil.

---

## 🃏 SocialAgent / DesignerBot — KARTU SOSMED 4:5 & POSTING TANPA API (carousel desa/UMKM tanpa langganan)

> Riset **2026-11-06** — rotasi topik: **social media**. Celah: katalog punya **penjadwal** (Postiz, mixpost, cogsend) dan **pembuat video**, tapi **belum punya** dua hal yang paling sering dibutuhkan saat posting: (a) **kartu/carousel 4:5 yang rapi** (pengumuman desa, tips UMKM, angka APBDes) — bukan foto mentah + caption; (b) **cara mempublikasikan tanpa API resmi & tanpa langganan** (Meta app review itu berbulan-bulan).
> **Diuji hari ini di VPS ini:** kartu HTML 2 KB → **PNG 1080×1350 (104 KB)** lewat browser Hermes sendiri (CDP `Emulation.setDeviceMetricsOverride` + `Page.captureScreenshot`) — **tanpa memasang Chromium tambahan**, dan teksnya dibuktikan lewat OCR (`tesseract`): *"Posyandu / Balita & Lansia / 12 Nov / 08.00 / 1.240 / Gratis"* terbaca semua. Pipeline kartu = **bisa sekarang**.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **guizang-social-card-skill** | github.com/op7418/guizang-social-card-skill | **Agent skill pembuat kartu sosial dari artikel/teks**: 28 kerangka layout (Editorial 16 + Swiss 12), 10 preset tema, **3 kanvas** (3:4 `1080×1440`, 21:9 `2100×900`, 1:1 `1080×1080`), skrip validasi (`validate-social-deck.mjs` cek overflow/tabrakan footer), **satu file HTML + `scripts/render.mjs` (Playwright) → PNG** | HTML/CSS + Node + Playwright (tanpa build chain) | ⚠️ **AGPL-3.0** (`LICENSE` dibaca: AGPLv3 penuh) **+ `COMMERCIAL_LICENSING.md`** (lisensi komersial berbayar untuk produk/agen platform) | 7.988 (**9**) · 6 commit/60d · push 30 Okt · dibuat 27 Mei 2026 · 1,9 MB · **tanpa rilis** | DesignerBot + SocialAgent | 🔸 **AMBIL POLANYA, JANGAN SALIN KODENYA** — AGPL + rasio ⭐:subs **887:1** (hype muda). Yang kita pakai: **daftar 28 layout + aturan validasi** (font maksimum, kepadatan, tabrakan footer) → tulis ulang template sendiri. ⚠️ spesifikasi platformnya **Xiaohongshu/WeChat** (`1080×1440` = 3:4), **bukan** IG (4:5 = `1080×1350`) |
| **MultiPost-Extension** | github.com/leaperone/MultiPost-Extension | **Ekstensi browser: satu klik → banyak platform** (teks/gambar/video/artikel/podcast), **tanpa login API & tanpa API key** — memakai sesi browser yang sudah login; ada `scheduledPublishTime`, Extension API + RESTful API | TypeScript (Plasmo, Chrome/Edge) | ✅ **Apache-2.0** — ⚠️ README: repo ini **"open-source snapshot"**; paket di Chrome/Edge Store **memuat modul Agent proprietary** dan repo **tidak menjalankan release workflow** | 3.872 (**14**) · 7 commit/60d · push 24 Okt · 13,7 MB · `extension-v1.5.0` (28 Sep 2026) | SocialAgent | 🔸 **UJI DI PC, jangan dijadikan layanan** — **82 modul platform**, 14 relevan Indonesia: `instagram` `facebook` `threads` `tiktok` `youtube` `x` `linkedin` `pinterest` `reddit` `bluesky` `medium` `substack` `wordpress` `webhook`. Bukti kode: `src/sync/dynamic/instagram.ts` mengklik `svg[aria-label="New post"]` → **otomasi UI, rapuh + hampir pasti melanggar ToS Meta** ⇒ pakai untuk **posting manual yang disetujui** (bukan layanan klien) |
| **Easel** (ZJU-REAL) | github.com/ZJU-REAL/Easel | **Workbench agen sosmed lengkap**: profil akun (nada/audiens) → radar topik → kalender → produksi (teks, kartu, TTS, potong video) → **publish** → atribusi & memori; **113 skill** | Python 3.10+ + web frontend, "OpenClaw-powered" | ✅ **Apache-2.0** (`LICENSE` dibaca) | 4.440 (**20**) · 100 commit/60d · push 2 Nov · dibuat 28 Agu 2026 · **334 MB** · v0.3.0 (12 Okt 2026) | SocialAgent + Orchestrator | 🔸 **PELAJARI STRUKTUR SKILL-NYA** — 113 skill nyata = contoh pemetaan skill→skrip (pola pelajaran 14/15). 🚫 untuk dipakai langsung: platformnya **10 platform China + X**, bahasa China, dan README-nya sendiri memperingatkan **risiko deteksi automation** |
| 🔸 **Postiz** (sudah ada di katalog) | github.com/gitroomhq/postiz-app | Jalur **API resmi** (IG/FB/TikTok/X/LinkedIn) + penjadwal | Next.js | ⚠️ AGPL-3.0 | — | SocialAgent | tetap jalur utama **kalau klien butuh jadwal otomatis**; MultiPost cuma pelengkap "hari ini harus posting" |

### 🔎 Catatan kartu sosmed & posting (buat SocialAgent, DesignerBot, ContentWriter)

- 🪜 **Tangga produksi kartu (yang terbukti hari ini):** (1) tulis **1 pesan per kartu** + 1 angka besar; (2) HTML+CSS satu file (2 KB) dengan kanvas **1080×1350**; (3) render via **browser Hermes** (`Emulation.setDeviceMetricsOverride` 1080×1350 → `Page.captureScreenshot`) — **tidak perlu Chromium/Playwright tambahan** di VPS; (4) **periksa hasilnya** dengan OCR (`tesseract <png> stdout -l eng`) → memastikan teks benar-benar tergambar (bukan kotak tofu); (5) baru unggah manual/lewat penjadwal.
- 📐 **Kanvas per platform (patokan, tulis di template):** IG feed **1080×1350 (4:5)** · IG Story/Reels/TikTok/WA Status **1080×1920 (9:16)** · FB/OG **1200×628** · X **1600×900**. ⚠️ Template siap pakai dari skill Cina memakai **1080×1440 (3:4)** → **jangan dipakai mentah** untuk IG.
- 🔤 **Aturan isi (dari uji + kebiasaan yang aman):** judul 96–110 px pada lebar 1080, maksimum **±12 kata** teks pendukung, footer berisi **nama desa/UMKM + kontak**, satu warna aksen saja, jangan pakai stok foto tanpa lisensi (lihat seksi aset visual).
- ⚠️ **Jebakan ke-38 — "Apache-2.0" bisa berarti CUMA SNAPSHOT.** `MultiPost-Extension` menulis di README: *"contains the Apache-2.0 open-source components… official packages also include the proprietary Agent module… does not run release workflows"* → **repo ≠ produk toko**; kalau kita fork, fitur AI-nya tidak ikut. Baca paragraf pertama README sebelum menjanjikan fitur.
- 🚫 **Aturan ToS yang jangan dilanggar (bisnis kita yang jadi taruhannya):** posting lewat **sesi browser yang login** = otomasi UI. Meta/TikTok memblokir ini; akun klien bisa di-*restrict*/ditutup. → (a) hanya untuk akun **kita sendiri**, (b) **preview + konfirmasi manusia** sebelum kirim, (c) **jangan** jadikan fitur berbayar ke klien; untuk klien, tetap **API resmi (Postiz)** atau **manual oleh staf desa**.
- 💰 **Kenapa ini penting buat jualan:** paket **"10 kartu pengumuman + jadwal sebulan"** bisa dikerjakan **tanpa Canva Pro & tanpa langganan**, seluruhnya di VPS ini; yang berbayar hanya kalau butuh penjadwalan API (Postiz) atau model AI.
- 🔍 **Query tajam:** ✅ **`social+media+content+in:name,description+stars:>800+pushed:>2025-06-01`** (Easel, mixpost, MultiPost, postiz-cheap) · ✅ **`carousel+in:name,description+stars:>200`** = **80% library slider website** (slick, embla, glide) → yang dicari justru **skill/pipeline** (`social card skill`, `og image`, `satori`) · ⚠️ `instagram api` / `auto post` = repo bot spam & alat tumbuh pengikut → **jangan dipakai**.

---

## 🖼️ DesignerBot / WebBuilder — BUKTI VISUAL: screenshot & bedah perbedaan (QA tampilan sebelum kirim ke klien)

> Riset **2026-11-06** — rotasi topik kedua: **design/UI**, sudut yang belum ada. Katalog sudah punya alat **mengukur** (Lighthouse, axe-core, Pagefind) tapi **belum punya alat membuktikan "tampilan berubah/rusak"** — padahal pekerjaan kita justru **redesign** situs desa (before/after) dan setiap update konten bisa merusak layout di HP.
> **Diuji hari ini:** dua PNG 1080×1350 (kartu di seksi atas) dibandingkan dengan **pixelmatch**: identik = **0 px beda (35 ms)**; versi yang diubah 1 angka + 1 tanggal = **1.414 px (0,097%)**, **bbox 624×920 px** (persis area judul+KPI) — **66,6 ms**. Jadi bukti visual itu murah, bukan teori.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **pixelmatch** | github.com/mapbox/pixelmatch | **Mesin diff gambar** paling kecil & paling cepat (dipakai di mana-mana): hitung piksel beda, gambar diff, tahan anti-alias | JS (nol dependency) | ✅ **ISC** (`LICENSE` dibaca) | 7.010 (**161**) · **9 commit/60d** · v8.0.0 (6 Okt 2026) · 3,2 MB | OpsAgent + WebBuilder + DesignerBot | ✅ **PAKAI** — 1080×1350 dalam **67 ms**; cukup `npm i pixelmatch pngjs` (2 paket) untuk skrip "sebelum vs sesudah" |
| **Playwright** (`toHaveScreenshot`) | github.com/microsoft/playwright | Browser automation resmi Microsoft: **assertion screenshot bawaan** (`toHaveScreenshot`), multi-viewport, + `@axe-core/playwright` untuk a11y | TypeScript / Node | ✅ **Apache-2.0** | 99.391 (**615**) · **100 commit/60d** · **v1.65.0 (5 Nov 2026)** · repo **247 MB** ⚠️ (jangan clone) | OpsAgent + WebBuilder | ✅ **PAKAI (di PC, bukan VPS)** — kalau butuh uji banyak halaman × banyak ukuran layar, **pakai ini**, jangan pasang tool visual-regression lain (lihat catatan) |
| 🔸 **jest-image-snapshot** | github.com/americanexpress/jest-image-snapshot | Matcher Jest untuk membandingkan gambar (dipakai tim besar) | JavaScript | ✅ **Apache-2.0** | 3.917 (**33**) · **1 commit/60d** | — | 🔸 **stabil tapi melambat** — hanya kalau sudah punya Jest |
| 🔸 **BackstopJS** | github.com/garris/BackstopJS | Framework visual regression lengkap (skenario, engine Chromium, laporan HTML) | JavaScript | ✅ **MIT** | 7.198 (**109**) · **1 commit/60d** · repo **62 MB** | — | 🔸 **CADANGAN** — paling ramah buat non-developer (file `backstop.json`), tapi tak dirawat aktif |
| 🚫 **reg-suit** | github.com/reg-viz/reg-suit | Visual regression + sinkronisasi snapshot ke cloud | TypeScript | ✅ MIT | 1.306 (**14**) · 🚫 **0 commit/60d** | — | 🚫 **JANGAN dipasang baru** — mandek |
| 🚫 **loki** | github.com/oblador/loki | Visual regression khusus **Storybook** | JavaScript | ✅ MIT | 1.917 (**11**) · 🚫 **0 commit/60d** | — | 🚫 hanya relevan kalau kita memakai Storybook (kita tidak) |
| 🚫 **pageres** | github.com/sindresorhus/pageres | Screenshot satu URL dalam **banyak ukuran sekaligus** | TypeScript | ✅ MIT | 9.731 (**169**) · 🚫 **0 commit/60d** · push **Sep 2025** | — | 🚫 **JANGAN** — tak dirawat; screenshot multi-ukuran sekarang urusan Playwright / `browser_exec` |

### 🔎 Catatan QA visual (buat WebBuilder, DesignerBot, OpsAgent)

- 🧟 **Jebakan ke-39 — seluruh kategori "visual regression" sudah dimakan fitur bawaan.** Bukti hari ini: `reg-suit` **0**, `loki` **0**, `pageres` **0**, `jest-image-snapshot` **1**, `BackstopJS` **1** commit/60 hari — sementara **Playwright 100 commit/60d, rilis 5 Nov 2026**. ⇒ **jangan tambah infrastruktur**; yang dibutuhkan cuma **dua hal**: (a) `toHaveScreenshot` kalau sudah memakai Playwright, (b) **pixelmatch** untuk diff ad-hoc "sebelum vs sesudah" yang mau dikirim ke klien.
- 🧾 **Alur "bukti redesign" yang bisa langsung dipakai:** screenshot versi lama → screenshot versi baru (viewport sama!) → `pixelmatch` → **persen beda + bbox** → kalau bbox-nya cuma di area konten yang memang diubah = aman; kalau bbox melebar ke header/footer = **layout bergeser**, jangan kirim dulu. Angka ini juga bahan jualan ("header & menu tidak berubah, hanya konten").
- 🧠 **Ambang yang dipakai hari ini (dari uji):** identik **0%** · perubahan kecil (1 angka) **0,097%** · perubahan nyata di atas **~2%** = ada yang bergeser. Diagram/animasi bisa berubah 0,1–0,5% karena anti-alias → **jangan** pakai ambang 0.
- 🔎 **Bukti teks, bukan cuma gambar:** setelah render, jalankan `tesseract kartu.png stdout -l eng` → teks harus terbaca. ⚠️ **Cek dulu `tesseract --list-langs`**: di VPS ini hanya **`eng` + `osd`** (paket `ind` **tidak terpasang**) — jangan menulis "diuji dengan `-l ind`" tanpa memeriksa.
- 🔍 **Query tajam:** ✅ **`visual+regression+in:name,description+stars:>500+pushed:>2025-06-01`** = daftar lengkap kelas ini (dan langsung terlihat semuanya mandek) · ✅ nama proyek: `pixelmatch`, `playwright` · ⚠️ `screenshot` sendirian = **alat screenshot desktop** (flameshot) & pemutar video; tambah `+website` atau nama proyek.

---

## 📊 WebBuilder / SalesAgent / ContentWriter — DECK PROPOSAL & SPREADSHEET (kertas kerja desa: RAB `.xlsx`, proposal `.pptx`)

> Riset **2026-11-07** — rotasi topik pertama: **design/konten**. Grep katalog: `presentation` **0**, `spreadsheet` **0**, `xlsx` **2** — padahal SalesAgent butuh **deck 4 slide** untuk calon kades dan desa butuh **RAB** yang bisa dibuka di Excel/WPS. **Diuji hari ini (bukan teori):** `XlsxWriter` → **RAB Posyandu 6,4 KB** (7 item, formula `SUM(F7:F13)`, admin 3% `ROUND`, total **Rp 16.593.300** — cocok dengan hitung manual) · `python-pptx` → **deck 4 slide 32 KB** (judul → masalah → solusi → harga), teks dibaca ulang & **semua 4 slide utuh**. Tanpa LibreOffice, tanpa Canva, tanpa langganan.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Presenton** | github.com/presenton/presenton | Generator **deck AI → PPTX yang bisa diedit** (prompt / dokumen / template PPT sendiri), drag-edit, template bawaan | Next.js + FastAPI, **1 container** (`docker run -p 5001:80`) | ✅ **Apache-2.0** | 11.763 (**55**) · 100 commit/60d · v0.9.12-beta (26 Okt) · repo **1,26 GB** | SalesAgent + ContentWriter | 🔸 **COBA** — satu-satunya kandidat yang **1 container** & **BYO key**: `LLM=custom` + `CUSTOM_LLM_URL` (OpenAI-compatible) → **bisa diarahkan ke Inferhub kita**. ⚠️ RAM VPS 1,9 GB = **uji dulu**, bukan produksi |
| **python-pptx** | github.com/scanny/python-pptx | Library **bikin/edit PPTX** dari kode (shape, teks, tabel, chart) | Python | ✅ **MIT** (`LICENSE`) | 3.582 (**77**) · 🚩 **0 commit/60d** · push **Agu 2024** · tanpa rilis GitHub (PyPI 1.0.2) | WebBuilder + ContentWriter | ✅ **SUDAH DIPAKAI** (skill `powerpoint` di profil ini) — hari ini terbukti 4 slide 32 KB; **beku tapi stabil** (format Office tak berubah) → aman untuk template, jangan harap fitur baru |
| **XlsxWriter** | github.com/jmcnamara/XlsxWriter | Tulis `.xlsx` lengkap: format sel, **formula**, chart, conditional, cetak | Python | ✅ **BSD-2** (`LICENSE.txt` — **bukan** `LICENSE`) | 3.991 (**111**) · **21 commit/60d** · push 28 Okt · repo 275 MB (dokumentasi) | WebBuilder + OpsAgent | 🔸 **CADANGAN** — terbukti (RAB 6,4 KB). Tapi skill `xlsx` kita sudah pakai **openpyxl** → pakai XlsxWriter hanya kalau butuh file besar/streaming atau fitur cetak |
| **Slidev** | github.com/slidevjs/slidev | Deck **markdown untuk developer** (Vue, export PDF/PNG, presenter mode) | TypeScript / Vite | ✅ **MIT** | 49.385 (**163**) · **60 commit/60d** · v53.1.0 (**5 Nov 2026**) · 82 MB | SalesAgent + Orchestrator | ✅ **PAKAI (internal)** — deck rapat tim & laporan bulanan; bukan untuk klien yang minta file `.pptx` |
| 🟡 **PPT Master** (skill) | github.com/hugohe3/ppt-master | **Skill agen** yang mengubah dokumen/topik → **PPTX native** (slide master, shape asli, chart) + `svg_to_pptx.py`; berjalan di agen mana pun dengan **model sendiri** | Python (stdlib + PyYAML) + `skills/ppt-master/SKILL.md` | ✅ **MIT** (root + `skills/ppt-master/LICENSE`) | **74.259** (**136**) · 100 commit/60d · v6.8.0 (30 Okt) · dibuat **Des 2025** · 140 MB | ContentWriter + SalesAgent | 🟡 **UJI DULU** — paling menjanjikan (punya `SKILL.md` → bisa ditaruh di Hermes), tapi **rasio ⭐:subs 546** = hype muda; ada `attribution_guard.py` (gerbang integritas) → **jalankan dulu**, jangan salin buta |
| 🔸 **GenOffice** | github.com/genspark-ai/genoffice | Suite office AI open source: Docs, **Sheets**, **Slides**, PDF/MD/HTML | TypeScript | ✅ **Apache-2.0** | 11.850 (**60**) · 100 commit/60d · v0.12.852 (4 Nov) · dibuat **31 Jul 2026** | — | 🔸 **PANTAU** — 4 bulan umur, rasio 197; menarik tapi belum ada alasan pindah dari python-pptx/openpyxl |
| ⚠️ **PPTist** | github.com/pipipi-pikachu/PPTist | Editor presentasi **online** (mirip PowerPoint di browser) | Vue | ⚠️ **AGPL-3.0** | 9.467 (**106**) · 13 commit/60d · tanpa rilis · **276 MB** | DesignerBot | ⚠️ **INTERNAL SAJA** — AGPL: kalau kita hosting-kan untuk klien, kode kita ikut AGPL |
| 🔸 **excelize** | github.com/qax-os/excelize | Library `.xlsx` untuk **Go** (baca/tulis, chart, pivot) | Go | ✅ **BSD-3** (`LICENSE`) | 21.095 (**248**) · **35 commit/60d** · v2.11.1 (2 Nov) · 8 MB | — | 🔸 hanya kalau ada layanan Go; stack kita Python/JS |
| 🚫 **marp-cli** | github.com/marp-team/marp-cli | Markdown → PDF/PPTX/HTML | TypeScript | ✅ MIT | 3.907 · **3 commit/60d** · v4.5.1 (6 Sep) | — | 🚫 **JANGAN** dipilih baru — melambat; `slidev` jauh lebih hidup untuk kebutuhan yang sama |

### 🔎 Catatan deck & spreadsheet (buat SalesAgent, WebBuilder, ContentWriter)

- 🧾 **Kemampuan intinya sudah kita punya — yang kurang cuma templatnya.** Skill `xlsx` (openpyxl) & `powerpoint` (python-pptx) ada di profil ini; hari ini saya buktikan keduanya jalan di VPS ini. ⇒ **jangan pasang tool baru**; tugas berikutnya = **2 templat**: (a) `RAB-<kegiatan>.xlsx` (uraian, vol, sat, harga satuan, jumlah, admin 3%, total — semua **formula**, bukan angka mati), (b) `Proposal-<desa>.pptx` 4 slide (judul → masalah → solusi → harga).
- ⚠️ **Jebakan teknis yang saya temui:** XlsxWriter **tidak menyimpan nilai hasil formula** (hanya rumusnya) → file tetap benar karena Excel/WPS menghitung saat dibuka, **tapi** kalau mau dikirim sebagai **PDF** harus lewat LibreOffice/Gotenberg dulu. Dan di VPS ini **`soffice` tidak terpasang** (`which soffice` kosong), jadi jangan menjanjikan "xlsx → PDF" sebelum Gotenberg dipasang (lihat seksi dokumen otomatis).
- 💰 **Nilai jualnya konkret:** deck + RAB ini yang **memutuskan** kades memilih kita. Biaya produksi **Rp 0** (library lokal), waktu ±10 menit per desa setelah templat jadi — dan RAB-nya bisa diaudit (formula terlihat), bukan sekadar tabel cantik.
- 🧭 **Urutan yang saya sarankan:** (1) templat pptx/xlsx dari python-pptx/openpyxl (pasti jalan, hari ini terbukti) → (2) kalau mau "dokumen desa → deck otomatis", **uji `ppt-master`** (MIT, punya SKILL.md) → (3) `Presenton` hanya kalau butuh UI drag-edit untuk non-teknis (1 container, BYO key ke Inferhub).
- 🔍 **Query tajam:** ✅ `pptx+in:name,description+stars:>800+pushed:>2025-06-01` (memunculkan seluruh kelas) · ✅ `xlsx+in:name,description+…` · ✅ **nama proyek**: `slidev`, `marp`, `python-pptx`, `xlsxwriter`, `presenton`, `pptist` · ⚠️ `presentation`/`spreadsheet` sendirian = zonk (template Bootstrap, repo sekolah).

---

## 📋 WebBuilder / OpsAgent / SalesAgent — PENDATAAN LAPANGAN OFFLINE (form desa: posyandu, bansos, sensus — diisi tanpa sinyal)

> Riset **2026-11-07** — rotasi topik kedua: **agentic/web dev**, sudut "desa digital" yang belum ada. Katalog punya form **online/self-host** (heyform, OpnForm, Formbricks) tapi **belum punya jalur pendataan di lapangan**: petugas posyandu mencatat di HP **tanpa sinyal**, lalu datanya masuk ke rekap desa. Ini juga jawaban untuk RAB di atas (data → xlsx otomatis).
> **Diuji hari ini:** `pyxform` 4.5.0 mengubah **XLSForm** (xlsx: sheet `survey`/`choices`/`settings`) → **XForm 3.448 byte**, **11 node** (`start`, `end`, `today`, `deviceid`, `nama_kk`, `jumlah_balita`, `jumlah_lansia`, `ada_stunting`, `lokasi_rumah`, `foto_kms`, `catatan`), `select1` ✅ `geopoint` ✅ `binary` ✅.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **ODK Collect** | github.com/getodk/collect | Aplikasi **Android pengisi form offline** (GPS, foto, validasi, kirim saat ada sinyal) — standar de-facto pendataan lapangan | Kotlin / Android | ✅ **Apache-2.0** (`LICENSE.md`) | 801 (**57**) · 100 commit/60d · v2026.4.0-beta.3 (4 Nov) · 112 MB | OpsAgent + WebBuilder | ✅ **PAKAI** — pasang di HP petugas; form dibuat sebagai **XLSForm** (bisa diedit di Excel) |
| **pyxform** | github.com/XLSForm/pyxform | **Kompiler XLSForm → XForm**: validasi & hasilkan form yang dibaca ODK Collect/Kobo | Python (PyPI `pyxform`) | ✅ **BSD-2** | 102 · push 21 Okt 2026 · PyPI **4.5.0** · 39 MB | OpsAgent + WebBuilder | ✅ **PAKAI (diuji)** — ⚠️ repo **pindah**: `getodk/pyxform` **404** → sekarang **`XLSForm/pyxform`**. Validator bawaan **butuh Java** (VPS tanpa Java) → `python3 -m pyxform.xls2xform --skip_validate in.xlsx out.xml` |
| **SurveyJS Form Library** | github.com/surveyjs/survey-library | Render form dari **JSON** di situs kita (Astro/Next), banyak tipe pertanyaan, validasi | TypeScript | ✅ **MIT** (`LICENSE`) — **hanya Form Library** | 4.925 (**66**) · 100 commit/60d · v3.2.4 (3 Nov) · 382 MB | WebBuilder | ✅ **PAKAI** — buat form pendek (≤10 pertanyaan) langsung di situs desa; ⚠️ **Survey Creator = produk berbayar** (lihat catatan lisensi) |
| ⚠️ **ODK Central** | github.com/getodk/central | Server penerima kiriman form: user, project, verifikasi, ekspor CSV | Node + Postgres + Enketo | ✅ Apache-2.0 | 232 (**10**) · 17 commit/60d · v2026.3.1 (28 Sep) | — | ⚠️ **JANGAN SELF-HOST di VPS** — compose = **9 service** (`postgres14`, `postgres`, `mail`, `service`, `nginx`, `pyxform`, `enketo`, `redis_main`, `redis_cache`) → 2 vCPU/2 GB mustahil |
| 👀 **ODK Web Forms** | github.com/getodk/web-forms | Pengganti **Enketo** di browser (web component untuk XForm) | TypeScript | ✅ Apache-2.0 | 38 (**7**) · push **25 Sep 2026** · 34 MB | — | 👀 **PANTAU** — kalau matang, ini jalur "XForm langsung di situs desa" **tanpa** server ODK |
| 🚫 **Enketo Express** | github.com/enketo/enketo-express | Render XForm di browser (yang dipakai ODK Central) | Node | ✅ Apache-2.0 | 118 · 🚫 **ARCHIVED** (push Nov 2023) | — | 🚫 **JANGAN** — mati; tunggu `web-forms` |
| ⚠️ **KoboToolbox (kpi)** | github.com/kobotoolbox/kpi | Platform pendataan lengkap (form builder, deploy, analitik) | Python/Django | ⚠️ **AGPL-3.0** | 189 (**33**) · 100 commit/60d · `kobocat` **ARCHIVED** | — | ⚠️ **pakai versi hosted / uji dulu** — self-host = Postgres + Mongo + Redis + Enketo (berat), AGPL untuk layanan publik |

### 🔎 Catatan pendataan lapangan (buat WebBuilder, OpsAgent, SalesAgent)

- 🧟 **Query-nya menipu:** `kobo OR odk in:name,description` = **pembaca e-book Kobo** (koreader 30,9k⭐, NickelMenu, send2ereader) — nol repo pendataan. Yang bekerja: **`xlsform`**, **`pyxform`**, **`odk collect`**, **`kobotoolbox`** (nama proyek, pelajaran 17/55).
- 🪜 **Tangga yang realistis buat desa (dari uji hari ini):**
  1. **Form pendek (3–10 pertanyaan) & online** → form di situs desa (**SurveyJS MIT** / HTML biasa) → kirim ke API kita → masuk Postgres/SQLite. **Nol layanan baru.**
  2. **Pendataan lapangan tanpa sinyal, butuh GPS + foto + dedupe** → **XLSForm** (Excel) → `pyxform` → **ODK Collect** di HP petugas → kirim ke server **saat ada sinyal**.
  3. **Server**: **jangan** ODK Central di VPS ini (9 container). Pilihan jujur: (a) hosted/cloud, (b) taruh Central di PC/VPS khusus, (c) ekspor manual dari HP (CSV) untuk volume kecil per bulan.
- 🔁 **Kenapa ini nyambung ke bisnis:** data posyandu/bansos yang terkumpul = **rekap `.xlsx`** (seksi di atas) + **grafik APBDes** → satu paket "desa digital" yang tidak bisa ditiru template WordPress. Dan PDP: form wajib punya **tujuan + dasar pemrosesan** (jangan kirim NIK lewat grup WA).
- ⚠️ **Jebakan operasional:** validator `pyxform` butuh **Java 8+**; VPS ini **tidak punya Java** → pakai `--skip_validate` **tapi** uji form di HP sebelum dipakai petugas (validasi struktur saja tidak menjamin tampilan benar). ⚠️ `image` tanpa `max-pixels` bikin kiriman lambat (pyxform sudah memperingatkan) → set `max-pixels=1024`.
- 🔍 **Query tajam:** ✅ nama proyek (`pyxform`, `odk`, `xlsform`, `kobotoolbox`, `surveyjs`) · ⚠️ `offline+first+in:name,description` = aplikasi pengetahuan/pemutar musik/Notion-klon, **bukan** form · ⚠️ `form+builder` = React form library & builder web (bukan lapangan).

---

## 📍 SalesAgent / WebBuilder — PROSPEK & PETA USAHA DARI OpenStreetMap (daftar UMKM per kecamatan)

> Riset **2026-11-08** — rotasi: **automation/web dev**, sudut yang belum ada: **mencari prospek**. Katalog punya alat desain, konten, analitik — tapi SalesAgent tidak punya cara **mengumpulkan daftar calon klien**. Diuji hari ini (bukan teori): query **Overpass API** radius 4 km dari titik desa Pamekaran (**-6,8405 / 107,8526**) → **47 POI / CSV 44 baris bernama** (`/root/repos/osm-leads/umkm-pamekaran-4km.csv`, query tersimpan `q2.overpass`). Hasil jujurnya **mengejutkan**: semua POI ada di **3,05–3,93 km** dari titik itu dan **0 POI dalam radius 3 km**; Bandung 2 km = **729 POI**.
>
> ⚠️ **Kesimpulan penting: yang membatasi bukan alatnya, tapi CAKUPAN data.** OSM rapat di kota, **kosong di desa** → OSM dipakai untuk **target pasar kecamatan/kota**, **bukan** untuk "daftar UMKM desa".

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Overpass API** | github.com/drolbr/Overpass-API | Mesin query OSM: ambil **POI, jalan, batas admin** per wilayah/radius → JSON/CSV | C++ / HTTP API | ⚠️ **AGPL-3.0** (server) — **data = ODbL** | 941 (**33**) · push 19 Feb 2026 · 14 MB | SalesAgent + WebBuilder | ✅ **PAKAI (hosted, gratis)** — cukup `curl --data-binary @q.overpass https://overpass-api.de/api/interpreter`. **Jangan self-host**: butuh extract OSM (puluhan GB) + AGPL |
| **overpass-turbo** | github.com/tyrasd/overpass-turbo | **UI web** untuk menyusun/menjalankan query Overpass + lihat di peta, ekspor GeoJSON/CSV | TypeScript | ✅ **MIT** (`LICENSE`, © 2012 Martin Raifer — API bilang `Other`) | 1.265 (**30**) · push 25 Okt 2026 · repo **129 MB** | SalesAgent | ✅ **PAKAI (manual)** — cara tercepat bikin daftar per kecamatan tanpa nulis kode; jangan clone |
| **python-overpy** | github.com/DinoTools/python-overpy | Wrapper Python tipis untuk Overpass (query → dict) | Python | ✅ **MIT** | 266 (**9**) · **push 2 Nov 2026** · 280 KB | OpsAgent | 🔸 **CADANGAN** — kalau perlu otomatisasi; untuk 1–2 query, `curl` + `json` stdlib sudah cukup |
| ⚠️ **OSMnx** | github.com/gboeing/osmnx | Ambil & analisis jaringan jalan/POI OSM → GeoDataFrame + visualisasi | Python (geopandas) | ✅ **MIT** | 5.891 (**107**) · 🚩 **0 commit/60d** (push 31 Jul 2026) · 8,3 MB | — | ⚠️ **JANGAN jadi fondasi** — paling populer di kelasnya tapi **mandek** + dep berat (geopandas/shapely) yang tak terpasang & `pip` tidak ada di venv ini. Pakai Overpass langsung |

### 🔎 Catatan prospek (buat SalesAgent, WebBuilder)

- 📊 **Angka nyata hari ini (radius 4 km, titik desa Pamekaran):** 47 POI = `shop` 36 · `amenity` 7 · `office` 4; **44 bernama**; **0 punya nomor telepon**, **1 punya website** (Indomaret), **1 punya jam buka**, **0 punya `addr:*`**. ⇒ **OSM bukan sumber kontak.** Kalau butuh WhatsApp/telepon, harus diperkaya manual (survei, papan nama, IG) — jangan janji "database UMKM siap telepon".
- 🗺️ **Uji pembanding:** Bandung (-6,9147/107,6098) radius 2 km = **729 POI** (557 node + 172 way). Jadi metode ini **tajam untuk kota/kecamatan**, dan **hampa di desa** — di desa, data yang benar ada di **profil desa/daftar UMKM dinas** atau **survei lapangan** (bisa digabung form XLSForm → ODK, lihat seksi pendataan lapangan).
- ⚖️ **Lisensi data = ODbL (bukan cuma kode).** Wajib tulis **"© OpenStreetMap contributors"**; kalau daftar turunan **dibagikan** ke pihak lain, hasilnya ikut **ODbL (share-alike)**. ⇒ pakai untuk **prospek internal**, jangan dijual/diserahkan sebagai "dataset UMKM" tanpa lisensi ODbL.
- 🚫 **Jangan scraping Google Maps** untuk leads (melanggar ToS + rapuh). OSM/Overpass = jalur legal; Google Places = API berbayar kalau klien mau data lebih lengkap.
- 🧰 **Query yang terbukti** (simpan sebagai `q2.overpass`): `[out:json][timeout:60]; ( nwr["shop"](around:4000,LAT,LON); nwr["amenity"~"^(restaurant|cafe|marketplace|pharmacy|bank|fuel|clinic|school)$"](around:4000,LAT,LON); nwr["craft"](around:4000,LAT,LON); nwr["office"](around:4000,LAT,LON); ); out center tags 500;` — ⚠️ query **`area["name"=...]`** balas **502 / 0 elemen** (berat & nama kecamatan sering beda) → pakai **`around:`** atau bbox, dan **mirror** `overpass.kumi.systems` (hasil identik).
- 🎯 **Nilai jualnya:** "peta potensi + daftar usaha se-kecamatan" bisa jadi **materi pitch** ke kades/kabid (bukan produk dataset): tunjukkan desa kita punya X warung/klinik/bengkel yang belum terpetakan → argumen "desa butuh direktori UMKM sendiri".

---

## 🔤 DesignerBot / WebBuilder — TIPOGRAFI MEREK: font self-host, subset, dan 2 kelas lisensi font

> Riset **2026-11-08** — rotasi: **design/UI**, sudut "anti-template": situs kita tidak boleh terlihat seperti template shadcn/Inter bawaan, dan **tipografi** adalah pembeda termurah. Diuji hari ini: **Plus Jakarta Sans** (karya **Tokotype**, Indonesia; **OFL-1.1**) `latin-wght-normal.woff2` = **27.348 byte** → subset teks satu halaman = **10.768 byte (39,4%)**; dan render di browser Hermes membuktikan font benar-benar terpakai: `document.fonts.check` = **true**, status `loaded`, lebar teks **519 px** vs fallback sans-serif **605 px**.
>
> 🚩 **Jebakan besar hari ini:** **"100% free for personal and commercial use" ≠ boleh disubset.** Fontshare (Satoshi, General Sans…) berlabel **"Closed Source"** dengan **ITF Free Font License v2.0 (17 Agu 2026)** yang **melarang subsetting & konversi format**. Lihat catatan di bawah.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Fontsource** | github.com/fontsource/fontsource | Font open source dikemas jadi **paket NPM per famili** (variable + subset latin/latin-ext/cyrillic), version-locked, tanpa CDN Google | TypeScript / NPM | ✅ **MIT** (repo) — **lisensi FONT-nya per paket** (mayoritas OFL-1.1, sebagian Apache-2.0, Ubuntu Font License) | 6.269 (**18**) · push 3 Nov 2026 · repo **191 MB** | DesignerBot + WebBuilder | ✅ **PAKAI** — `npm i @fontsource-variable/plus-jakarta-sans` (5.3.0, **208 KB** terpasang) → ambil `files/*-latin-wght-normal.woff2` |
| **Astro Fonts API** (bawaan) | github.com/withastro/astro | Config **`fonts:`** di `astro.config` → ambil font, **subset/preload/fallback metrics** otomatis, hasil di `astro:assets` | Astro 7.x | ✅ **MIT** (`LICENSE`, meski API bilang `NOASSERTION`) | 63.804 (**216**) · push **7 Nov 2026** · `fonts` sudah **config inti** (bukan `experimental`) | WebBuilder | ✅ **PAKAI (jalur utama)** — 8 provider bawaan: **adobe, bunny, fontshare, fontsource, google, googleicons, local, npm** ⇒ **jangan** pasang fontsource manual di proyek Astro |
| **Plus Jakarta Sans** | github.com/tokotype/PlusJakartaSans · `google/fonts/ofl/plusjakartasans` | Typeface **karya desainer Indonesia (Tokotype)** — sans humanis, variable 200–800, huruf `a/g` khas, netral tapi tidak "Inter" | Variable font (WOFF2) | ✅ **OFL-1.1** (`OFL.txt` + `METADATA.pb`: `license: "OFL"`, `designer: "Tokotype"`) | 1.126 (**14**) · push Jan 2024 (repo desain) — tapi paket fontsource & google/fonts aktif | DesignerBot | ✅ **PAKAI** — pilihan default merek Webuild/desa: **gratis, boleh disubset, boleh dikomersialkan**, ada rasa lokal |
| **subfont** | github.com/Munter/subfont | **Subset agresif** webfont sesuai teks yang benar-benar dipakai situs + preload otomatis | Node / JS | ✅ **MIT** | 1.637 (**12**) · **8 commit/60d** · push 20 Sep 2026 · 5,5 MB | WebBuilder + OpsAgent | 🔸 **CADANGAN** — hanya untuk font **OFL**; berbahaya untuk font FFL (subset = derivative work) |
| **google-webfonts-helper** | github.com/majodev/google-webfonts-helper | Self-host font Google tanpa NPM: pilih famili + subset → unduh woff2 + CSS | TypeScript | ✅ **MIT** | 13.078 (**101**) · 🚩 **1 commit/60d** · push 1 Okt 2026 | DesignerBot | ⚠️ **MELAMBAT** — untuk proyek Astro/Next pakai Fontsource/Fonts API; ini untuk situs HTML statis lama |
| 🚫 **Fontshare (Satoshi, General Sans)** | fontshare.com | Typeface modern populer (Satoshi dsb.) — **bukan open source** | WOFF2/TTF | 🚫 **ITF Free Font License v2.0** untuk "Closed Source": gratis komersial, **tapi dilarang subset/konversi format/ganti nama**, dilarang serahkan file ke desainer/agen eksternal, dilarang jadi font pilihan di SaaS/template editor | — | DesignerBot | 🚫 **JANGAN untuk deliverable klien** — hanya aset merek internal, **tanpa subset**, file resmi apa adanya (lihat catatan) |
| ⚠️ **iA-Fonts** | github.com/iaolo/iA-Fonts | Font tulis iA Writer (Mono/Duo/Quattro) | Variable font | ⚠️ API `NULL` — lisensi **per folder** (`iA Writer Quattro/LICENSE.md`) = **OFL + Reserved Font Name "iA Writer"** | 4.192 (**69**) · push 2 Okt 2026 | DesignerBot | ⚠️ **contoh jebakan**: root tanpa LICENSE; **RFN** = versi modifikasi **wajib ganti nama** |

### 🔎 Catatan tipografi (buat DesignerBot, WebBuilder, ContentWriter)

- 🧾 **Kelas lisensi font yang harus dibedakan (jangan campur):** **(1) OFL-1.1** (Plus Jakarta Sans, Inter, Mona Sans) → boleh dipakai komersial, **boleh disubset & dimodifikasi**, wajib sertakan teks OFL; **RFN** membatasi **nama** saja. **(2) Apache-2.0 / Ubuntu Font License** → sebagian font di Fontsource. **(3) "Free"/closed-source EULA** (Fontshare FFL, banyak font "free for personal use") → boleh tampil di situs, tapi **file-nya milik foundry**.
- 🚩 **Kutipan FFL v2.0 yang menentukan (dibaca langsung dari fontshare.com/licenses/itf-ffl, 8 Nov 2026):** *(a)* **"You may not modify… This includes modifying or replacing glyphs, subsetting, format conversion, or altering font names…"**; *(b)* **"You may not provide the Font Software directly to external designers, agencies, contractors…"** (pihak ketiga harus unduh sendiri); *(c)* **"You may not host, serve, embed… for use by third parties through any website, application, online service, SaaS platform, design tool, template editor"**; *(d)* **pengecualian:** *"nothing in this Section 02 restricts the self-hosting, embedding… for the Licensee's own websites"*. ⇒ **situs klien = abu-abu** (situs itu "milik klien", bukan milik kita) → **jangan** pakai font FFL untuk pekerjaan klien.
- 🧮 **Angka nyata hari ini:** `plus-jakarta-sans-latin-wght-normal.woff2` **27.348 B** · `latin-ext` 21.728 B · `vietnamese` 8.352 B · `cyrillic-ext` 1.716 B (total 4 file normal = **59.144 B**; + italic = **122.848 B**). Subset satu halaman teks Indonesia = **10.768 B (39,4%)**. ⇒ **jangan** muat semua subset: situs desa cukup **latin** (+ `latin-ext` hanya kalau ada aksara daerah/± é).
- 🖥️ **Bukti render (bukan asumsi):** HTML 1 file + `@font-face` **data-URL** WOFF2 → `document.fonts.check('800 64px PJS')` = **true**, `document.fonts.status` = `loaded`, `faces` = 1, lebar "Desa Pamekaran" **519 px** (PJS) vs **605 px** (fallback) ⇒ font self-host jalan **tanpa Google CDN** (privacy + tak ada DNS tambahan).
- ⚠️ **Subset = teks statis.** Kalau subset ke teks satu halaman, **halaman dinamis (berita/pengumuman) akan kehilangan glyph** → untuk situs klien pakai **subset per-bahasa dari Fontsource** (latin) atau `astro:assets` Fonts API, bukan subset teks.
- 🎨 **Rekomendasi merek:** **Plus Jakarta Sans** (OFL, Indonesia) untuk judul/body desa & UMKM; pasangkan dengan **satu** font aksen berkarakter (mis. serif display OFL) — bukan tiga font. Simpan pilihan font + ukuran + letter-spacing sebagai **token** di `design-md`/CSS vars supaya DesignerBot & WebBuilder tidak beda rasa.

---

## 🧠 RepoScout / OpsAgent — LLM LOKAL DI VPS KECIL (cadangan provider + chatbot desa tanpa API key)

> Riset **2026-11-09** — rotasi: **agentic AI**, sudut yang belum ada: katalog sudah punya framework agen, LLM gateway, memori, sandbox, RAG — **tapi belum punya model yang jalan di server sendiri**. Dua kebutuhan nyata: (1) Inferhub kadang balas **HTTP 400 content-filter** & OmoApicall flaky → butuh **cadangan yang tak bisa diblokir pihak lain**; (2) chatbot desa yang **nol biaya per pesan**. **Semua angka di bawah diukur hari ini di VPS ini** (2 vCPU, RAM 1,9 GB, tanpa GPU, tanpa `/dev/kvm`).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **llama.cpp** | github.com/ggml-org/llama.cpp | **Mesin inferensi LLM di CPU** (C/C++, tanpa Python) — `llama-cli`, `llama-bench`, dan **`llama-server` dengan API OpenAI-compatible** (`/v1/chat/completions`, `/v1/models`, tools, `response_format`) | C++ (binary rilis siap pakai) | ✅ **MIT** (`LICENSE` baris 1 "MIT License", © ggml authors) | 133.757 (**874**) · **100 commit/60d** · rilis **b12211 (8 Nov 2026)** · repo 480 MB (tapi **binary cuma 23 MB tar / 78 MB ekstrak**) | OpsAgent + RepoScout | ✅ **PAKAI (cadangan)** — jalankan `llama-server` lokal sebagai **provider OpenAI-compatible**; **jangan** pakai untuk jawaban warga (lihat catatan) |
| **Ollama** | github.com/ollama/ollama | Runtime LLM lokal paling mudah: `ollama run qwen3:0.6b`, auto-download model, **API-nya juga OpenAI-compatible** | Go | ✅ **MIT** | 186.373 (**1.022**) · **100 commit/60d** · rilis **v0.40.15 (3 Nov 2026)** · repo 97 MB | OpsAgent | 🔸 **CADANGAN (lebih mudah, lebih berat)** — 1 service menetap + model store; untuk VPS ini **llama.cpp lebih hemat** karena sekali-jalan & bisa dimatikan |
| **llamafile** | github.com/Mozilla-Ocho/llamafile | **Satu file executable** berisi model + runtime llama.cpp (tanpa install, jalan di Linux/Win/Mac) — bisa dikirim ke PC user | C++ | ✅ **Apache-2.0** (file `LICENSE`; API bilang `NOASSERTION`) | 26.588 (**219**) · **17 commit/60d** · rilis 0.10.6 (15 Sep 2026) · repo 28 MB | OpsAgent | 🔸 **COBA** — jalur "kasih LLM ke PC user tanpa install"; belum diuji di sini |
| **llama-cpp-python** | github.com/abetlen/llama-cpp-python | Binding **Python** ke llama.cpp (buat skrip/agent Python) | Python + C++ | ✅ **MIT** (`LICENSE.md`) | 10.672 (**83**) · ⚠️ **5 commit/60d** · rilis v0.3.36 | OpsAgent | ⚠️ **PANTAU** — melambat; kalau butuh dari Python, panggil **HTTP `llama-server`** (tanpa build wheel) |
| ⚠️ **Open WebUI** | github.com/open-webui/open-webui | **UI chat** chatgpt-style untuk Ollama/OpenAI API (multi-user, RAG, dokumen) — kandidat "wajah" chatbot desa | Svelte + Python | ⚠️ **"Open WebUI License"**: teks **BSD-3 + klausul 4** — **dilarang menghapus/mengganti branding "Open WebUI"** kecuali **≤50 end-user / 30 hari** atau beli lisensi enterprise | 158.130 (**682**) · 100 commit/60d · rilis v0.13.2 (8 Nov) · repo **551 MB** | — (WebBuilder kalau perlu) | 🚫 **JANGAN di VPS ini** — repo 551 MB + Python + DB, dan **branding tak boleh diganti** untuk >50 user (lihat catatan) |
| **Qwen3-0.6B** (model) | huggingface.co/unsloth/Qwen3-0.6B-GGUF | Model 0,6B paling kecil yang masih "instruct" — **bobot di HuggingFace, bukan GitHub** | GGUF (Q4_K_M **379 MB**) | ✅ **Apache-2.0** (`cardData.license`) | — | RepoScout | ⚠️ **HANYA UNTUK UJI** — di VPS ini **jalan tapi tidak layak** untuk jawaban warga |

### 🔎 Catatan LLM lokal (buat OpsAgent, Orchestrator, WebBuilder)

- 📊 **Angka nyata hari ini (llama.cpp b12211 + Qwen3-0.6B Q4_K_M, 2 thread, 2 vCPU):** `llama-bench` → **pp128 = 81,19 t/s** · **tg64 = 19,35 t/s** · **peak RSS 645.616 KB (≈630 MB)** untuk bobot 373 MB (`≈1,7×` bobot). Lewat `llama-server`: **siap dalam 2 detik**, jawaban 74 token = **5,3 detik** (`prompt 42 tok @61 t/s`, `generate @15,9 t/s`).
- 🚫 **Kualitas 0,6B = tidak bisa dipakai untuk layanan warga.** Ditanya *"sebutkan 3 syarat Surat Keterangan Domisili"*, jawabannya **mengulang kalimat yang sama 3×** ("menyampaikan surat keterangan domisili sesuai dengan peraturan pemerintah"). Mode **`response_format: json_object`** juga gagal: yang keluar justru **skema-nya** (`{"kategori":"surat|bansos|pengaduan|lainnya"}`), bukan kategori — jadi **JSON mode ≠ model mampu**. ⇒ **local LLM hanya untuk klasifikasi kasar/offline demo**, bukan penjawab.
- 🧮 **Batas RAM = keputusan, bukan selera.** RSS ≈ **1,7× ukuran file model**. Di VPS dengan `available` **410–540 MB**: 0,6B Q4 (**373 MB**) **masih lewat** (dengan swap), **1,5B Q4 (±1 GB → RSS ±1,7 GB) dan 3B Q4 (±1,9 GB → RSS ±3,3 GB) = mustahil** (perkiraan dari rasio terukur, bukan diuji — sengaja tidak diuji supaya gateway tidak OOM). ⇒ jangan pernah menjanjikan "chatbot AI lokal di VPS 2 GB".
- ⚙️ **Yang tetap berguna dari llama.cpp:** `llama-server` = **OpenAI-compatible** → bisa didaftarkan sebagai **provider cadangan Hermes** (`base_url http://127.0.0.1:18080/v1`) untuk tugas **pendek & tahan-banting** (ringkas teks, klasifikasi label, ekstraksi field), **bukan** untuk percakapan. Jalankan **sekali-jalan / on-demand**, matikan setelah selesai (RAM VPS ini sudah dipakai gateway ±350 MB).
- ⚖️ **Jebakan lisensi baru (#42): "Open WebUI License" = BSD-3 + klausul branding.** File `LICENSE` dibuka dengan **"All rights reserved"** lalu badan BSD-3, **tapi klausul 4**: *"licensees are strictly prohibited from altering, removing, obscuring, or replacing any 'Open WebUI' branding… except (i) ≤50 end users in any rolling 30-day period; (ii) izin tertulis; (iii) lisensi enterprise"*. API GitHub bilang **NOASSERTION** dan artikel menyebutnya "open source BSD-3" → **untuk layanan klien ber-merek Webuild, branding wajib tetap "Open WebUI"**. Pola sama dengan PWABuilder (#36) & Cachet (#27): **badan lisensi standar + klausul tambahan**.
- 🎯 **Rekomendasi jujur:** untuk chatbot desa, **tetap pakai API** (Inferhub/DeepSeek) + **RAG `haiku.rag`**; LLM lokal di VPS ini hanya **cadangan saat provider mati**, dan itu pun untuk tugas receh. Kalau nanti butuh wajah chat, **jangan** Open WebUI di VPS ini.

---

## 🌐 OpsAgent / SalesAgent — DNS SEBAGAI KODE & PEMERIKSAAN DNS (paket "DNS terkelola/sekunder" yang kita janjikan)

> Riset **2026-11-09** — rotasi: **web dev/ops**, sudut yang belum ada: katalog punya deploy, backup, monitoring, keamanan — **belum punya cara mengelola DNS puluhan domain klien secara berulang & bisa diaudit**. Ini justru amunisi yang dipakai Orchestrator: *"75,9% instansi tanpa secondary NS berbiaya resmi"* (survei Komdigi, 6 Nov). Semua diuji hari ini.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **DNSControl** | github.com/DNSControl/dnscontrol | **DNS sebagai kode**: satu file JS berisi semua domain + record, lalu `preview` (lihat diff) / `push` (terapkan) ke 50+ provider (Cloudflare, BIND, Route53…); ada `check`, `get-zones`, dan bisa jalan di CI | Go (**1 binary 129 MB**, tanpa runtime) | ✅ **MIT** (`LICENSE`; API `MIT`) | 3.998 (**56**) · **100 commit/60d** · rilis **v5.7.2 (1 Nov 2026)** · repo 34 MB | OpsAgent | ✅ **PAKAI (terbukti)** — `check` → **"No errors."**; `preview` dengan provider **BIND lokal jalan tanpa kredensial** (lihat catatan) |
| **dnscontrol-action** | github.com/koenrh/dnscontrol-action | GitHub Action: jalankan DNSControl di CI → **DNS berubah lewat PR yang bisa di-review** | YAML / GitHub Actions | ✅ **MIT** | 95 (**4**) · kecil tapi cukup | OpsAgent | 🔸 **CADANGAN** — pakai kalau DNS mulai dikelola dari repo GitHub |
| **octoDNS** | github.com/octodns/octodns | Alternatif DNS-as-code (Python, config YAML, provider banyak, dipakai GitHub/Cloudflare) | Python | ✅ **MIT** | 3.775 (**60**) · 37 commit/60d · push 6 Nov 2026 | OpsAgent | ⚠️ **BELUM DIUJI** — butuh `pip`, dan **`pip` tidak ada di venv ini**; secara fitur setara, tapi DNSControl sudah terbukti jalan |
| **dnsglobe** | github.com/514-labs/dnsglobe | **TUI pemeriksa propagasi DNS** global (34 resolver publik) — bukti "record sudah tersebar" ke klien | Rust | ✅ **MIT** | 1.384 (**7**) · created Jul 2026 · 🚩 **1 commit/60d** | SalesAgent + OpsAgent | ⚠️ **UJI DULU** — muda & rasio ⭐:subs ekstrem; untuk bukti ke klien, `dig @1.1.1.1` + `dig @8.8.8.8` sudah cukup |

### 🔎 Catatan DNS (buat OpsAgent, SalesAgent, Orchestrator)

- ✅ **Bukti DNSControl jalan tanpa kredensial** (yang penting untuk CI): `dnscontrol check --config dnsconfig.js` → **"No errors."**; `dnscontrol preview` dengan provider **BIND** → *"1 correction … Zone 'desa-contoh.desa.id' does not yet exist at provider 'bind'. It will be created when you run `dnscontrol push`"*. Artinya **perubahan DNS bisa di-review sebagai diff di git sebelum menyentuh produksi** — inilah "SOP insiden DNS" yang bisa dijual.
- 🧩 **Jebakan pemakaian:** `DnsProvider("bind")` mentah → *"DNS Provider named bind expected for …, but never registered"*; harus dideklarasikan dulu `var BIND = NewDnsProvider("bind", "BIND")` lalu `DnsProvider(BIND)`.
- 🔍 **Kondisi NYATA domain desa (di-query hari ini, `dig`):** `pamekaran.desa.id` → **Cloudflare** (`kim.ns`/`yadiel.ns`), SOA serial 2415393475 · `sumbersari.desa.id` → **`ns1/ns2.komdigi.desa.id`**, serial **2026093002** · `karangtengahprandon.desa.id` → **`ns1/ns2.ngawikab.go.id`**, serial **2021022502** = **zona tak disentuh sejak 25 Feb 2021 (±5,7 tahun)**, `retry 7200`, `expire 1.209.600`.
- 🚨 **Temuan operasional: `pamekaran.com` = NXDOMAIN** di resolver lokal, **1.1.1.1, dan 8.8.8.8**, dan **tidak ada record RDAP** → domain **belum terdaftar/terdelegasi**. Padahal itu domain yang disebut di strategi pitch. ⇒ **verifikasi domain demo SEBELUM dicetak di proposal**; sementara pakai IP Tailscale (`100.115.213.21:8080` & `:8085` = **200 OK** hari ini).
- 🎯 **Nilai jual konkret:** paket **"DNS terkelola"** = (1) semua zona di satu file git (**DNSControl**), (2) **secondary NS di provider berbeda** (Cloudflare + registrar), (3) `preview` sebelum `push` + review PR, (4) halaman bukti propagasi (`dig` multi-resolver), (5) **SOP insiden + kontak**. Ini yang membedakan kita dari "jasa bikin website" — dan survei Komdigi (75,9% tanpa secondary NS, 49,6% tanpa SOP) adalah buktinya.
- ⚠️ **Binary 129 MB** (Go) → jangan di-commit ke repo klien; ambil dari rilis. `octoDNS` setara tapi butuh Python/pip yang tak ada di venv ini.

---

## 🧩 RepoScout / Orchestrator — EKOSISTEM PLUGIN HERMES: "tim agent" tanpa nulis kode + GERBANG VERSI yang menahan kita

> Riset **2026-11-10** — rotasi: **agentic AI**. Katalog punya *framework* agen, gateway LLM, memori, sandbox, RAG — **tapi belum punya SATU pun plugin Hermes** (`grep -i hermes` = 36 baris, hampir semua cuma nyebut sambil lalu: Postiz, OpenSEO, Superpowers, Ekko Studio). Padahal rencana user = **Hermes sebagai orkestrator banyak agent spesialis**. Hari ini semua diuji di VPS ini: `hermes plugins search / info / install / uninstall` + `hermes update --check`.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **hermes-official-plugins** | github.com/NousResearch/hermes-official-plugins | **16 plugin RESMI Nous** dalam 1 repo: `hermes-security` (review keamanan repo, output SARIF), `advanced-delegation` (**subagent dijalankan SEBAGAI profil lain** — model+kredensial+skill+SOUL sendiri), `memory-wiki` (dashboard memori & audit MEMORY.md), `mcp-serve` (Hermes jadi **MCP server** buat Claude/Codex/Cursor), `bubblewrap` & `singularity` (**terminal backend dalam sandbox**), `agent-importers` (impor setup Claude Code/Codex/Cursor/OpenClaw), `langfuse` (observability/cost), `camofox` (browser anti-deteksi), `xchat` (DM X terenkripsi), `elevenlabs-*`, `spotify`, `homeassistant` | Python + plugin.yaml (tiap sub-plugin punya `LICENSE` sendiri) | ✅ **MIT** (`LICENSE` di root: *"MIT License / Copyright (c) 2026 Nous Research"* + `license: MIT` di tiap `plugin.yaml`) | 646 (**4**) · **100 commit/60d** · push **9 Nov 2026** · repo 23 MB · **dibuat 10 Okt 2026** (baru 1 bulan) | Orchestrator + semua agent | ✅ **PAKAI 3 yang lolos gerbang versi**: `hermes-security` (≥0.21.5), `memory-wiki` (≥0.21), `camofox` (tanpa gate) · 🚫 **6 diblokir versi** (lihat catatan) |
| **open-second-brain** | github.com/itechmeat/open-second-brain | **Memori agen yang hidup DI DALAM vault Obsidian**: folder `Brain/` berisi Markdown (bisa di-`grep`/di-git), skill/preferensi/aturan dipelajari lewat *dream pass* deterministik (tanpa model), dibaca tiap awal sesi lewat `Brain/active.md`; diakses agen via **MCP server + lifecycle hooks + CLI `o2b`** — ada jalur khusus **Hermes** (`docs/brainstorm/hermes-memory-provider`, `osb-hermes-core-surface-align`) | TypeScript + **Bun ≥1.1** + MCP | ✅ **MIT** (`LICENSE`: *"Copyright (c) 2026 Open Second Brain contributors"*) | 540 (**2**) · **72 commit/60d** · rilis **v1.98.0 (3 Nov 2026)** · 27 MB | RepoScout + Orchestrator | 🔸 **COBA** — paling cocok dgn pola kerja kita (vault Obsidian!), **tapi butuh Bun** dan **Bun TIDAK ADA** di VPS ini → `curl -fsSL https://bun.sh/install \| bash` dulu; belum diuji karena itu |
| **42-evey/hermes-plugins** | github.com/42-evey/hermes-plugins | **32 plugin komunitas** + 6 skill: `evey-session-guard` (checkpoint konteks **sebelum compression** — persis penyakit kita), `evey-verification` (cek URL/DNS/repo **sebelum** agent bertindak), `evey-research` (SearXNG + Crawl4AI), `evey-cost-guard`/`evey-telemetry` (biaya & log tool), `evey-validate`/`evey-reflect` (anti-halusinasi), `evey-goals`, `evey-scheduler`, dll | Python plugin + skills | ✅ **MIT** (`LICENSE`: *"Copyright (c) 2026 Evey"*) | 544 (**2**) · **21 commit/60d** · 417 KB (kecil) | Orchestrator + semua agent | ✅ **PAKAI sebagian (terbukti install di 0.21.5)** — mulai dari `evey-session-guard` & `evey-verification`; ⚠️ README bilang "checked on v0.22.5" tapi **tak ada gerbang versi** |
| **hermes-lcm** | github.com/stephenschoettler/hermes-lcm | **Lossless Context Management**: context engine berbasis DAG supaya isi sesi **tidak hilang saat kompresi** | Python plugin | ✅ **MIT** (`LICENSE`, © Stephen Schoettler) | 1.319 (**9**) · ⚠️ **3 commit/60d** · rilis **v1.0.0-rc.1 (4 Sep 2026)** | Orchestrator | ⚠️ **PANTAU** — masalahnya nyata (konteks kita terpotong), tapi repo melambat & masih RC |
| ⚠️ **hermes-skill-factory** | github.com/Romanescu11/hermes-skill-factory | Meta-skill: **menonton workflow lalu otomatis jadi skill** yang bisa dipakai lagi | Python plugin + skill | 🚫 **TANPA FILE LISENSI** (tree `master`: README, docs, examples, install.sh, plugins, skills, templates — **0 file licen/copying**) = *all rights reserved* | 560 (**1**) · **0 commit/60d** (push terakhir 18 Mar 2026) · **15 KB** | — | 🚫 **JANGAN PAKAI** — lisensi tidak ada + mandek 8 bulan; **idenya** yang kita tiru (skill `reposcout` sudah melakukan ini manual) |
| ⚠️ **Hermes-Bot-Mode** | github.com/NousResearch/Hermes-Bot-Mode | Roster bot: tiap profil agent punya chat, avatar, SOUL, jadwal sendiri + **group chat antar-bot** + bot-to-bot messaging | JS (plugin Hermes **Desktop**) | ✅ MIT | 670 (**8**) · **0 commit/60d** · **📦 ARCHIVED** | — | 🚫 **JANGAN INSTALL** — README: *"Bot Mode now ships built into Hermes Desktop"* (PR hermes-agent #87886) → **fitur bawaan**, bukan repo |
| **awesome-hermes-agent** | github.com/0xNyk/awesome-hermes-agent | Direktori independen skill/plugin/memory-provider/surface untuk Hermes | Markdown (awesome-list) | ✅ **CC BY 4.0** (`LICENSE` baris 1: *"Creative Commons Attribution 4.0 International"*) — **lisensi DOKUMEN, bukan kode** | 5.990 (**32**) · 2 commit/60d | RepoScout | 🔸 **REFERENSI** — bagus buat cari nama, **bukan** bukti kualitas; tiap entri tetap harus diverifikasi |
| **unifapi-agent/agents** | github.com/unifapi-agent/agents | Plugin "marketing agents" (SEO audit dll) untuk Claude/ChatGPT/Codex/**Hermes** | Python plugin | ✅ MIT | 613 (**64** — subs tertinggi di kelasnya) · ⚠️ **0 commit/60d** (push 5 Sep) | — | ⚠️ **PANTAU** — ide menarik buat SalesAgent, tapi mandek 2 bulan |

### 🔎 Catatan ekosistem plugin (buat Orchestrator, OpsAgent, WebBuilder)

- 🚨 **TEMUAN #1 — kita 16.091 commit di belakang, dan itu MEMBLOKIR plugin resmi.** `hermes update --check` → *"Update available: **16091 commits behind** origin/main"*. Versi kita **v0.21.5+7527 (2026.9.24)**; `plugin.yaml` resmi minta lebih tinggi:
  | plugin | `requires_hermes` | di 0.21.5 |
  |---|---|---|
  | `bubblewrap` | **≥0.22.6** | 🚫 ditolak |
  | `advanced-delegation` | **≥0.22.5** | 🚫 (di <0.22.0 "instal tapi tidak melakukan apa-apa" = **lebih berbahaya**: senyap) |
  | `mcp-serve` | **≥0.22.0** | 🚫 |
  | `langfuse` | **≥0.21.7** | 🚫 |
  | `agent-importers`, `singularity` | **≥0.21.6** | 🚫 |
  | `hermes-security`, `xchat` | **≥0.21.5** | ✅ lolos |
  | `memory-wiki` | ≥0.21 | ✅ lolos |
  | `camofox` | *tidak ada field* | ✅ (tapi butuh server Camoufox) |
- ✅ **Bukti install (bukan teori):** `hermes plugins install NousResearch/hermes-official-plugins/bubblewrap --no-enable` → *"Error: Plugin 'bubblewrap' requires hermes >=0.22.6, running 0.21.5. Run hermes update"* (**ditolak bersih, tanpa sisa**). Lalu `hermes plugins install hermes-security --no-enable --yes-deps` → **Installed** (0.1.2, profil `reposcout`) · `hermes plugins install 42-evey/hermes-plugins/evey-session-guard --no-enable` → **Installed** (1.0.1). Keduanya saya **uninstall** lagi setelah uji → `hermes plugins list` bersih (0 sisa). Jadi: **jalur install jalan, yang menahan cuma versi**.
- 🧠 **Keputusan buat Orchestrator:** mau pakai 6 plugin resmi itu? **harus `hermes update` dulu** (lompat 16k commit = risiko; wajib `hermes backup --quick` dulu + uji di jam sepi, karena gateway kita hidup di luar systemd sejak 28 Okt).
- 🔒 **`hermes plugins info <nama>` = verifikasi TERBAIK, bukan README:** ia menampilkan **Pinned SHA** (supply-chain: kode yang di-review ≠ kode hari ini), versi, `Requires: hermes >=x`, dan *disclosure* efek sampingnya (mis. `mcp-serve` membuka riwayat percakapan profil; `hermes-security` mengunduh osv-scanner 55 MB & mengirim nama paket ke `api.osv.dev`). **Ini yang dipakai sebelum menyarankan plugin ke user — bukan bintang ⭐.**
- ⚠️ **"Checked on v0.22.5" ≠ gerbang versi.** Repo 42-evey menguji di 0.22.5, tapi plugin komunitasnya **tidak punya `requires_hermes`** → terpasang mulus di 0.21.5. Artinya: **bisa terpasang ≠ dijamin jalan** → uji **`--no-enable` dulu**, enable satu per satu, lihat log.
- 🧩 **Yang sebenarnya "tim agent" kita butuhkan sudah ada di Hermes inti:** satu **profil = satu agent** (`~/.hermes/profiles/<nama>/` dengan config, memori, skill, SOUL sendiri), bot-to-bot = `hermes -p <bot> chat --in ~ -q "..."`. Bot Mode (UI-nya) **sudah bundled di Desktop**. ⇒ jangan beli/instal "framework multi-agent" untuk ini.
- 🎯 **Rekomendasi jujur buat tim:** (1) `evey-session-guard` + `evey-verification` (**MIT, kecil, terpasang di versi kita**); (2) `open-second-brain` **kalau** mau memori tim tinggal di vault Obsidian (butuh Bun); (3) `hermes-security` untuk review repo klien; (4) **jangan** kejar `bubblewrap`/`advanced-delegation` sebelum update — dan **jangan** pakai `hermes-skill-factory` (tanpa lisensi).

---

## 🏷️ WebBuilder / DesignerBot / SalesAgent — QR CODE: JEMBATAN KERTAS → WEB (surat desa ber-QR, menu UMKM, WiFi balai desa)

> Riset **2026-11-11** — rotasi **design/UI + web dev**. `grep -iE "qrcode|segno"` katalog = **0** → kelas ini belum ada, padahal QR yang menyambung **kertas ke web** (surat resmi yang bisa diverifikasi, menu warung, kartu nama, WiFi balai desa, poster APBDes) — dan **tanpa layanan pihak ketiga, tanpa API key, jalan offline**.
> **Semua angka di bawah diukur di VPS ini** (node 26.7.0, `qrcode` 1.5.4, `jsQR` 1.4.0, `pngjs`) — skrip: `/root/repos/qr-lab/{test3.js,final.js}`.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **node-qrcode** | github.com/soldair/node-qrcode | Generator QR Node/browser: PNG, **SVG**, UTF-8, mode byte/alnum, EC L–H — **yang saya pakai mengukur semua angka di bawah** | JavaScript (npm) | ✅ **MIT** (`spdx=MIT`) | 8.191 (**86**) · 🚩 **0 commit/60d** (commit terakhir **Agu 2024**) · tanpa rilis | WebBuilder | ✅ **PAKAI** (terbukti: 71-byte URL → 41 modul EC Q; **8,6 KB gz** di browser) — ⚠️ beku, tapi QR = **spesifikasi mati**, bukan API yang berubah |
| **QR-Code-generator (Nayuki)** | github.com/nayuki/QR-Code-generator | Library QR **paling sehat & portabel** (Java/TS/JS/Python/Rust/C++/C): low-level (kita menggambar modul sendiri) → kontrol penuh untuk SVG cetak | multi-bahasa | ✅ **MIT** (`Readme`: *"Open-source code under the permissive MIT License"*; `spdx=NULL` di API) | 6.819 (**119**) · **5 commit/60d** (29–30 Okt 2026) | WebBuilder | ✅ **CADANGAN UTAMA** — pilih ini kalau butuh SVG tajam untuk cetak & tidak mau bergantung repo beku |
| **segno** | github.com/heuer/segno | QR **paling lengkap** di Python: Micro QR, QR bertata artistik (SVG/PDF/EPS), warna, error handling | Python (zero-dep) | ✅ **BSD-3-Clause** | 821 (**11**) · **0 commit/60d** (commit Jul 2026; rilis 1.6.6 Mar 2025) | WebBuilder | ⚠️ **BELUM DIUJI** — **`pip` tidak ada di venv ini**; pilih kalau skrip desa berjalan di PC user (Python ada) |
| **python-qrcode** | github.com/lincolnloop/python-qrcode | Generator QR Python klasik (PNG/SVG, `StyledPilImage`) | Python + Pillow | ✅ **BSD-2-Clause** — file `LICENSE` = teks BSD 2 klausul, tapi API bilang **`NOASSERTION`** (jebakan yang sama berulang) | 4.959 (**119**) · 🚩 **0 commit/60d** (Mar 2026) · **tanpa rilis** | WebBuilder | ⚠️ CADANGAN — jangan pilih kalau segno cukup |
| **qr-code-styling** | github.com/kozakdenys/qr-code-styling | QR **bergaya** (titik bulat/persegi, gradien, **logo di tengah**) untuk browser — yang dipakai kalau klien minta "QR cantik" | TypeScript (browser) | ✅ **MIT** | 2.984 (**31**) · 🚩 **0 commit/60d** (Apr 2025) | DesignerBot | 🔸 **UJI DULU** — fitur paling dicari untuk kartu UMKM, tapi repo diam 1,5 tahun |
| **etiket** | github.com/productdevbook/etiket | **Barcode + QR zero-dependency** → SVG/PNG, **40+ format** (Code128, EAN, QR), tree-shakeable — pengganti modern node-qrcode | TypeScript | ✅ **MIT** | 494 (**subs 0**) · push **10 Nov 2026** | WebBuilder | 🔸 **UJI DULU** — paling baru & aktif, tapi subs 0 = belum ada yang memakai |
| **wifi-card** | github.com/bndw/wifi-card | Generator **kartu WiFi** (QR + SSID) untuk dicetak & ditempel di balai desa/warung | JavaScript | ✅ **MIT** | 7.211 (**36**) · **11 commit/60d** (6 Nov 2026) | SocialAgent + DesignerBot | ✅ **PAKAI** — 1 halaman, hasil siap cetak; alasan paling sering warga minta tolong |
| **html5-qrcode** | github.com/mebjas/html5-qrcode | **Pembaca** QR lewat kamera browser (verifikasi surat oleh petugas) | TypeScript (22 MB repo) | ✅ **Apache-2.0** | 6.247 (**89**) · 🚩 **0 commit/60d** (Des 2025) | WebBuilder | 🔸 CADANGAN — ⚠️ **warga tidak butuh ini**: kamera HP sudah memindai QR sendiri |
| **jsQR** | github.com/cozmo/jsQR | **Decoder** QR murni JS (yang saya pakai untuk menguji semua QR hari ini) | TypeScript | ✅ **Apache-2.0** | 4.051 (**—**) · push Mei 2026 · **45,4 KB gz** | WebBuilder | ✅ **PAKAI untuk UJI/QA** — di produksi hanya *lazy-load* kalau ada fitur "pindai di halaman" |

### 📐 Yang DIUKUR, bukan dikira (URL verifikasi surat 71 byte, EC Q)

**1) Ukuran simbol = fungsi panjang URL, bukan keinginan desainer** (`node test3.js`):

| panjang URL | EC L | EC M | EC Q | EC H |
|---|---|---|---|---|
| 30 byte | 25 modul · cetak mín **13,2 mm** | 29 · 14,8 mm | 29 · 14,8 mm | 33 · 16,4 mm |
| **71 byte** (link verifikasi surat) | 33 · 16,4 mm | 37 · 18,0 mm | **41 · 19,6 mm** | 49 · 22,8 mm |
| 120 byte | 41 · 19,6 mm | 45 · 21,2 mm | 53 · 24,4 mm | 61 · 27,6 mm |
| 250 byte | 57 · 26,0 mm | 61 · 27,6 mm | 73 · 32,4 mm | 81 · 35,6 mm |
| 400 byte (mis. bawa data mentah) | 69 · 30,8 mm | 77 · 34,0 mm | **93 · 40,4 mm** | 101 · 43,6 mm |

(cetak = 300 dpi, aturan **0,4 mm per modul** + margin 4 modul tiap sisi; panjang maksimum URL: **~813 karakter** di EC Q, **~613** di EC H)

**2) Aturan cetak yang terbukti** (`node final.js`, PNG 300 dpi lalu dibaca balik `jsQR`):

| ukuran cetak | piksel @300dpi | px/modul | hasil |
|---|---|---|---|
| 2 cm | 236 px (2,5 KB) | 4,8 (**0,41 mm**) | ✅ terbaca |
| 2,5 cm | 295 px (2,9 KB) | 6,0 (0,51 mm) | ✅ |
| 3 cm | 354 px (3,2 KB) | 7,2 (0,61 mm) | ✅ |
| 4 cm | 472 px (4,0 KB) | 9,6 (0,82 mm) | ✅ |

⇒ **minimum 2 cm** untuk link verifikasi; **rekomendasi 2,5–3 cm** di surat/poster; **SVG 2,8 KB** kalau mau tajam di ukuran berapa pun (PNG 600 px cuma 4,8 KB — QR itu file termurah yang pernah kita hasilkan).

**3) Logo desa di tengah:** di gambar digital bersih EC **Q/H** masih terbaca sampai **tutupan 15% area** (EC M putus di 10%, **EC L putus di 5%**). ⇒ aturan aman: **EC H + logo ≤10% area + margin putih 2 modul**, dan **selalu pindai ulang setelah ditempel logo**. ⚠️ Uji "foto kertas" (blur+noise) tidak saya pakai sebagai angka: hasilnya tidak stabil di harness saya (gagal di 8–10 px/modul padahal 6 px/modul lolos) — jangan mengutip angka dari harness yang belum stabil.

**4) Payload praktis:** `WIFI:T:WPA;S:Balai-Desa-Pamekaran;P:rahasia123;;` (**48 byte**, PNG 500 px = **3,4 KB**) · link WhatsApp `wa.me/...?text=...` (**121 byte**, 5,6 KB). ⚠️ Di payload WiFi, karakter `\ ; , : "` harus di-*escape* dengan `\` — kalau password mengandung `;` dan tidak di-escape, QR-nya **valid tapi salah** (HP gagal konek).

### 🎯 Produk yang bisa langsung dijual (dari angka di atas)

1. **"Surat desa ber-QR"** — tiap surat keterangan/undangan diberi QR → halaman `desa.id/verifikasi/<kode>` yang menampilkan **nomor surat, jenis, tanggal, status sah** (+ hash). Ini jawaban paling murah untuk **pemalsuan surat** dan sangat disukai pemda. ⚠️ **Jangan taruh NIK/data pribadi di URL** (URL ikut ter-screenshot & terkirim di WA grup) — simpan **token pendek**, data di server.
2. **Menu/katalog UMKM** → QR 2,5 cm di meja/stiker; halaman menu **statis** (Astro) = biaya nol, tanpa aplikasi.
3. **WiFi balai desa/posyandu** → `wifi-card`, cetak A5, tempel di dinding.
4. **Kartu nama digital** (link-in-bio yang sudah ada di katalog) + QR di belakang kartu fisik.
5. **Bahan "kartu mutu situs"**: QR halaman verifikasi = bukti bahwa situs klien **dipakai**, bukan cuma jadi.

### 🔎 Catatan & jebakan QR
- **Kategori ini justru contoh "repo beku tapi tetap benar"**: `node-qrcode` (0 commit/60d, terakhir 2024), `python-qrcode` (0/60d), `qr-code-styling` (0/60d sejak Apr 2025) — semuanya masih dipakai dan jalan. **Sebabnya: QR = standar ISO/IEC 18004 yang tidak berubah.** Jadi untuk kelas *format/spesifikasi* (QR, barcode, iCal, vCard, PDF/A) **umur commit bukan gerbang utama** — gerbangnya **kebenaran spesifikasi** (uji baca balik) + lisensi. Ini pengecualian sadar dari aturan "commit 60 hari dulu".
- **Yang paling sering dipakai orang (QR generik di internet) bukan yang terbaik untuk cetak**: banyak generator online menghasilkan PNG 200×200 dengan **margin 0** → printer memotong *quiet zone* → tidak terbaca. **Selalu margin ≥4 modul** (kode: `margin: 4`).
- **Jangan pakai QR untuk data panjang.** 400 byte → 40 mm; lebih baik **token 8–12 karakter** → simbol 1,5–2 cm.
- **QR statis vs dinamis:** kita **tidak butuh** layanan QR dinamis berbayar (redirect) — cukup URL `desa.id/v/<kode>` milik kita; kalau URL berubah, **cetak ulang** (QR statis tidak bisa diubah).
- **Andalkan kamera HP, bukan library scanner** — 45,4 KB gz (`jsQR`) untuk fitur yang sudah ada di OS.

---

## 🚨 OpsAgent / WebBuilder — ERROR TRACKING SITUS KLIEN ("situsnya rusak, kita tahu duluan") — tanpa membayar 137 KB

> Riset **2026-11-11** — rotasi kedua: **ops/web dev**. `grep -iE "sentry|glitchtip|bugsink"` katalog = **0**: kita memantau **mati/hidup** situs (Uptime Kuma) dan **cron** (Healthchecks), tapi **tidak** memantau *error di browser warga* — form kontak yang gagal kirim, JS rusak setelah update, tombol WA mati. Ini kelas yang paling sering jadi keluhan pertama klien.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Sentry (self-host)** | github.com/getsentry/sentry · compose: `getsentry/self-hosted` | Standar industri error tracking (trace, release, sourcemap) | Python + Docker | ⚠️ **`NOASSERTION`** (FSL/BSL-1.1 — **bukan OSI**; lisensi inti berubah sejak 2024) | 45.746 (**664**) · 100 commit/60d · 975 MB repo | — | 🚫 **MUSTAHIL DI VPS KITA** — `docker-compose.yml` berisi **±40 service**: postgres, pgbouncer, redis, memcached, **kafka**, **clickhouse**, **seaweedfs**, **snuba-\* ×15**, relay, symbolicator, vroom, taskbroker + belasan worker |
| **Bugsink** | github.com/bugsink/bugsink | Error tracking **Sentry-SDK compatible**, **1 container** (`docker run` + DB embedded), UI ringan | Python (Django) | 🚩 **PolyForm Shield 1.0.0** (root `LICENSE`; **`ee/` proprietary**; `sentry/` = BSD-3; `api/LICENSE` = MIT untuk schema) — **bukan OSI** | 2.184 (**subs 4** = rasio **546:1** 🚩) · 100 commit/60d · **v2.6.3 (6 Nov 2026)** | OpsAgent | 🔸 **PAKAI INTERNAL SAJA** — paling ringan (1 service), **tapi** PolyForm Shield melarang menjadikannya **produk/layanan yang bersaing** → 🚫 kalau kita jual "monitoring" sebagai layanan; ✅ untuk memantau situs kita sendiri |
| **GlitchTip** | **gitlab.com/glitchtip/glitchtip-backend** ← *(GitHub `glitchtip/glitchtip` cuma **3⭐** = nama dipakai ulang/kosong)* | Error tracking Sentry-compatible, **MIT**, ada isu/uptime/performance | Python (Django) + Postgres + Redis + Celery | ✅ **MIT** (GitLab API `license.name = MIT License`) | 363⭐ di GitLab · aktif **10 Nov 2026** | OpsAgent | ✅ **PILIHAN KALAU SUDAH PUNYA VPS WEB** — MIT = aman dijual; ±4 service |
| **errorpush** | github.com/hauxir/errorpush | Kolektor error **minimalis** (kompatibel klien **Rollbar**) | Rust/Node kecil | ✅ **MIT** | 393 (**5**) · push Feb 2026 | OpsAgent | 🔸 **UJI DULU** — ringan tapi ekosistem SDK-nya sempit |
| **Airbroke** | github.com/icoretech/airbroke | Error catcher ringan, kompatibel **Airbrake/Sentry**, ambil sample event | TypeScript + **Postgres** | ✅ **MIT** | 220 (**4**) · push **10 Nov 2026** · repo 602 MB | OpsAgent | 🔸 CADANGAN |

### 📉 Angka yang menentukan: **berat SDK di halaman klien** (diukur via `bundlephobia`, cek ulang sebelum dipakai)

| SDK | ukuran ter-minify | **gzip** |
|---|---|---|
| `@sentry/browser` | 412,3 KB | 🚩 **136,9 KB** |
| `posthog-js` | 340,1 KB | 115,1 KB |
| `@bugsnag/js` | 50,2 KB | **15,1 KB** |
| **beacon buatan kita** (`beacon.js`) | 695 B | ✅ **434 B** |

⇒ Memasang error tracking "standar" = **46% dari janji kita "situs <300 KB"** untuk satu fitur yang **tidak dilihat klien**. Ini alasan teknis — bukan selera — untuk tidak memakai SDK penuh di situs desa.

### 🛠️ Yang saya BANGUN & UJI hari ini (bukan teori)

`/root/repos/qr-lab/beacon.js` → **743 B mentah / 449 B gz** (**434 B gz** versi minified `terser`). Menangkap 4 kejadian yang benar-benar penting untuk situs klien:
1. `window.onerror` (JS rusak) → `{t, m, u, x}` (pesan, halaman, file:baris)
2. `unhandledrejection` (fetch/form gagal senyap)
3. `submit` (form dikirim — dasar hitung **konversi**: "berapa warga benar-benar mengirim form")
4. klik `tel:` / `mailto:` / `wa.me` (**niat kontak** — metrik jualan paling jujur)

Diuji di Node dengan `navigator.sendBeacon` distub: **2 event terkirim**, payload benar → `{"t":"js","m":"X is not a function","u":"/kontak","x":"app.js:42"}`. Fallback `fetch(..., keepalive:true)` kalau `sendBeacon` tidak ada. **Ukurannya 315× lebih kecil** dari `@sentry/browser`.

### 🔎 Catatan error tracking
- **Jebakan lisensi ke-44 — "Error Tracking Made Simple" tapi lisensinya PolyForm Shield:** `bugsink` terbaca `NOASSERTION`, dan **file lisensi di root bukan teks lisensi, tapi daftar pembagian per folder** (root → PolyForm Shield · `ee/` → proprietary · `sentry/` → BSD-3 · `api/` → MIT). Persis pola `rtk-ai/rtk`. **PolyForm Shield ≠ Noncommercial**: boleh dipakai komersial, **kecuali** menawarkan produk/layanan yang **bersaing** dengan produk lisensor → jangan pernah menjual "layanan monitoring" di atas Bugsink.
- **Repo "kanonik" bisa berada di GitLab, dan nama GitHub-nya dipakai ulang jadi repo kosong** (`glitchtip/glitchtip` = 3⭐, 0 KB, 2022). Kalau `gh api` balas ⭐ sangat kecil untuk proyek yang jelas populer: **cari di GitLab** (`https://gitlab.com/api/v4/projects/<ns>%2F<repo>`) sebelum menyimpulkan "proyek mati" — pelajaran lama (#5/#11) sekarang bertambah satu arah.
- **Jangan self-host error tracking di VPS 2 GB** — angka servicenya objektif (Sentry ±40; GlitchTip ±4; Bugsink 1). Urutan yang benar: **beacon ke endpoint sendiri** (hari ini) → **Sentry SaaS/GlitchTip** begitu ada VPS web → **jangan** Sentry self-host, kapan pun, untuk skala kita.
- **Aturan main data:** payload error **jangan** memuat isi form (nama/NIK/HP). Yang kita butuh: halaman, pesan error, dan **penanda bahwa submit berhasil** — bukan datanya. Simpan ≤30 hari.

---

## 🖼️ WebBuilder / DesignerBot — "JANJI <300 KB" ITU SOALNYA GAMBAR: optimasi foto klien (angka nyata)

> Riset **2026-11-12** — rotasi: **web dev (performa)** + **agentic AI (QA browser)**. Katalog kita penuh repo komponen, analitik, error tracking — tapi **`grep -i "sharp|avif|webp"` = 0**: kelas **gambar** belum pernah dibahas, padahal gambar = **60–80% berat halaman** dan satu-satunya hal yang bisa membatalkan janji "situs <300 KB".

### 📏 Baseline nyata: halaman yang SUDAH kita punya

Diukur langsung dari service `desa-pamekaran` (port 8080, bind Tailscale) 12 Nov 2026:

| Bagian | mentah | **gzip** |
|---|---|---|
| HTML beranda | 25.427 B | 4.854 B |
| CSS (`_astro/apbdes.*.css`) | 40.825 B | 9.274 B |
| favicon | 451 B | — |
| **total** | **66.703 B (65 KB)** | ✅ **14,1 KB** |

Nol `<img>`, nol JS. **Artinya: seluruh "jatah" 300 KB praktis dipakai gambar.** Dan 3 foto HP 4000×3000 (yang biasa dikirim klien lewat WA) = **4,15 MB** → **62× lebih berat dari seluruh halaman kita.**

### 🔬 Uji konversi (sharp 0.35.x / libvips 8.18.7, VPS 2 vCPU, 3 foto 4000×3000 = 4,15 MB)

| lebar | JPEG q75 | WebP q70 | **AVIF q50** | AVIF q60 |
|---|---|---|---|---|
| 480 px | 90,1 KB | 64,1 KB | ✅ **42,3 KB** | 64,9 KB |
| 960 px | 331,7 KB | 228,9 KB | ✅ **147,1 KB** | 230,1 KB |
| 1200 px | — | — | ✅ **221,3 KB** (18,6 dtk) | — (q45 = 178,2 KB / 16,7 dtk) |
| 1600 px | 872,3 KB | 587,7 KB | 384,8 KB (**32,5 dtk** ⚠️) | 606,7 KB (38,7 dtk) |

**Mutu objektif (PSNR @960 vs lossless):** AVIF q50 **33,3–33,6 dB** · AVIF q60 **34,9–36,0 dB** · WebP q70 **32,0–34,7 dB** ⇒ AVIF q50 **lebih kecil DAN tidak lebih buruk** dari WebP q70 (>30 dB = layak, >35 dB = bagus).

**Biaya CPU (ini yang sering dilupakan):** AVIF `effort 4` butuh **7,8 dtk/foto @960** dan **10,8 dtk/foto @1600**. Uji `effort 2` vs `4` @960 q50: **102 KB / 1,7 dtk** vs 99 KB / 7,8 dtk, PSNR 33,34 vs 33,59 dB ⇒ **pakai `effort: 2`** (4,6× lebih cepat, beda 3% ukuran).

**EXIF/GPS:** foto HP membawa EXIF; `sharp` **membuangnya otomatis** saat resize (diverifikasi: input `Exif\0\0II*…` → output AVIF **STRIPPED**). Ini wajib untuk situs desa (privasi PDP), dan **jangan** pakai foto asli mentah.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **sharp** | github.com/lovell/sharp | Mesin resize/encode tercepat (libvips): JPEG/WebP/**AVIF**/TIFF, strip EXIF, `rotate()` ikut EXIF orientasi | Node.js (native) | ✅ **Apache-2.0** (file `LICENSE` dibaca) | 32.842 (**230**) · **63 commit/60d** · v0.35.5 (27 Sep 2026) · repo 60 MB | WebBuilder | ✅ **PAKAI — fondasi pipeline** (juga mesin di balik `astro:assets`) |
| **Astro `astro:assets`** | github.com/withastro/astro | `<Image>`/`<Picture>` + `srcset` otomatis saat build; **`sharp` = `optionalDependencies: ^0.35.4`** (terverifikasi di `packages/astro/package.json`, Astro **7.4.11**) | Astro | ✅ **MIT** (API bilang `NOASSERTION` — pola ke-4) | 63.899 | WebBuilder | ✅ **PAKAI** — cara paling murah: resize terjadi saat build, **nol service** |
| **IPX** | github.com/unjs/ipx | Server resize on-the-fly (dipakai Nuxt), URL-based | TypeScript | ✅ **MIT** | 2.463 (**subs 9** ⚠️ rasio 274) · 22 commit/60d · v4.1.0 (30 Okt) | OpsAgent | 🔸 **HANYA untuk gambar DINAMIS** (upload warga/klien). Situs statis **tidak butuh** service tambahan |
| **imgproxy** | github.com/imgproxy/imgproxy | Image proxy Go (1 container), resize/format/sign URL, cache | Go | ✅ **Apache-2.0** — ⚠️ ada **"imgproxy Pro"** berbayar (`imgproxy.net/#pro`) | 11.189 (**70**) · 79 commit/60d · v4.0.23 (9 Nov) | OpsAgent | 🔸 CADANGAN untuk galeri upload; **jangan** untuk situs statis (CPU per request di 2 vCPU) |
| **Squoosh** | github.com/GoogleChromeLabs/squoosh | Web app kompresi gambar (codec WASM, lokal di browser) | TypeScript/WASM | ✅ Apache-2.0 | 26.183 (**248**) · 🚩 **0 commit/60d** · app-nya sendiri pakai **Google Analytics** | DesignerBot | ⚠️ **ALAT MANUAL saja** (kompres 1–2 foto cepat), bukan pipeline — mandek & ada GA |

### 🎯 Aturan pipeline gambar (tulis di template Astro, jangan diingat-ingat)

1. **Hero ≤1200 px, AVIF q50, `effort: 2`** (±74 KB/foto) · **thumbnail 480 px AVIF q50** (±14 KB) ⇒ 1 hero + 4 thumb ≈ **130 KB gambar** + halaman 15 KB gzip = **~145 KB** ✅ masih di bawah 300 KB.
2. **Resize saat BUILD**, bukan runtime. AVIF 1600 px = **10,8 dtk/foto** di VPS ini; galeri 20 foto = 3,5 menit → encode sekali, simpan hasil, jangan ulang tiap deploy.
3. `<img width height srcset sizes loading="lazy" decoding="async">`; **hero jangan `lazy`** — pakai `fetchpriority="high"` (LCP).
4. **`rotate()` dulu** (hormati orientasi EXIF HP), lalu resize — kalau tidak, foto potret jadi miring.
5. **Tolak foto > 2000 px** dari klien: simpan master di arsip, yang masuk repo cuma hasil encode.
6. **Jangan pakai layanan "optimasi gambar" ber-API key** — sharp sudah lokal & gratis.

### 🔎 Catatan query hari ini (jujur: sebagian besar zonk)

- ❌ **`form backend in:name,description`** → anti-DDoS Lua (1.674), `survey-creator` (1.287), validasi backend (780), FormBee (771). ❌ **`formspree alternative`** → hampir semuanya **0–3⭐** (proyek satu orang). ❌ **`static site form … stars:>300`** → **0 hasil**. ✅ `form+builder+…+stars:>1500` → **heyform 9.073⭐ (AGPL-3.0, branch `next`, repo 178 MB)** & **OpnForm 4.004⭐ (AGPL, sudah di katalog, 7 service)**. ⇒ **Kesimpulan: untuk form di situs statis JANGAN cari "form backend"** — cukup endpoint sendiri/PocketBase + notifikasi (ntfy/email) atau form builder hanya kalau benar-benar butuh logic bercabang.
- ✅ `image+optimization+…` **berisik** (GUI macOS, gifsicle, PHP). ✅ `avif in:name,description` → langsung dapat sharp/libheif/libavif. Pola tetap: **nama proyek > kata kategori**.

---

## 🤖 OpsAgent + WebBuilder — MATA QA: Chrome DevTools MCP (bagus, tapi **bukan** untuk VPS ini)

> Riset **2026-11-12** — rotasi kedua (agentic AI). Katalog sudah punya `playwright-mcp` (baris MCP browser) & `Stagehand`; yang belum ada: **kemampuan mengukur**, bukan cuma mengklik — trace performa, Lighthouse, daftar request jaringan, console ber-*source map*.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Chrome DevTools MCP** | github.com/ChromeDevTools/chrome-devtools-mcp | 63 tool untuk agen: `performance_start_trace` + `performance_analyze_insight`, **`lighthouse_audit`**, `list_network_requests`, `list_console_messages` (stack trace ber-source map), `get_css_styles`, `emulate` (throttling), `take_screenshot`, `fill_form`… + **CLI** (`chrome-devtools start/status/stop`) | Node LTS + **Chrome stable** (puppeteer) | ✅ **Apache-2.0 murni** (file `LICENSE` 201 baris, **tanpa** Commons Clause/NonCommercial) | 55.111 (**245**) · 4.586 fork · **100 commit/60d** · **v1.13.0 (11 Nov 2026)** · repo 13,2 MB | OpsAgent + WebBuilder | 🔸 **PC USER / CI SAJA** — lihat blocker di bawah |

**Blocker yang saya BUKTIKAN di VPS ini (bukan dugaan):**
```
npx -y chrome-devtools-mcp@latest --version      → 1.13.0 ✅ (paket jalan)
chrome-devtools start                            → daemon hidup (pid, socket) ✅
chrome-devtools new_page "file:///tmp/desa.html" → ❌ "Could not find Google Chrome executable for channel
                                                    'stable' at: /opt/google/chrome/chrome"
                                                 → ❌ "chrome-devtools-mcp is running as root and Chrome does
                                                    not start as root (crbug.com/638180)"
```
⇒ Dua gerbang: **Chrome tidak ada** *dan* **root tidak boleh menjalankan Chrome** (butuh user non-root / container unprivileged). Di VPS 1,9 GB, jangan pasang Chrome; jalankan di **PC user** atau **GitHub Actions** untuk audit situs klien.

**Dua flag wajib kalau dipakai pada situs KLIEN** (baca README, bukan badge):
- `--no-performance-crux` → tanpa ini, **URL trace dikirim ke Google CrUX API** (bertentangan dengan narasi "situs desa PDP-ready").
- `--no-usage-statistics` (+ `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS`/env `CI`) → **statistik pemakaian ON secara default**; update-check bisa dimatikan via `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS`.
- README sendiri memperingatkan: seluruh **isi browser** (termasuk data pribadi) terekspos ke klien MCP.

**Bonus yang berguna:** repo memuat **7 folder skill** (`skills/*/SKILL.md`): `chrome-devtools`, `chrome-devtools-cli`, **`debug-optimize-lcp`**, `a11y-debugging`, `cookie-debugging`, `inspect-in-devtools`, `memory-leak-debugging`, `troubleshooting` → bisa **diadaptasi** ke skill Hermes (pola yang sama dengan skill pack lain). `debug-optimize-lcp` paling relevan: memecah LCP jadi TTFB / load delay / load duration / render delay.

**Celah nyata di tim kita:** `browser_exec` (Hermes) = CDP mentah (navigate, JS, screenshot) — **tidak ada** Lighthouse, trace insight, atau daftar request. Jadi untuk "bukti <300 KB & LCP <2,5 dtk" ke klien, alat ini mengisi lubang — di PC, sekali-jalan, hasilnya disimpan sebagai laporan.

## 🔐 WebBuilder / OpsAgent — LOGIN & AUTENTIKASI SITUS KLIEN (admin desa, area warga, passkey)

> Riset **2026-11-13** — rotasi topik (web dev). Sudut yang **belum ada** di katalog: katalog punya CMS (editor konten), backend ringan (PocketBase), keamanan form & header — tapi **belum pernah membahas login/sesi**: bagaimana warga login untuk "cek status surat", bagaimana admin desa masuk tanpa CMS, dan **library auth mana yang masih hidup**.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Better Auth** | github.com/better-auth/better-auth | Framework auth TypeScript: email/password, **passkey/WebAuthn**, magic-link, 2FA/TOTP, OTP email, organisasi, admin, multi-session, captcha — semua sebagai **plugin**; adapter DB bebas (SQLite/Postgres/MySQL, Drizzle/Kysely/Prisma) | TypeScript (Node/Bun/Deno, framework-agnostic) | ✅ **MIT murni** (`LICENSE.md` 1.099 B, "The MIT License (MIT)", **tanpa** Commons Clause/NonCommercial) | 30.724 (**45**) · **100 commit/60d** · **v1.7.22 (12 Nov 2026)** · repo **173 MB** ⚠️ jangan clone | WebBuilder | ✅ **PAKAI** kalau kita punya backend Node sendiri (panel admin) |
| **PocketBase** | github.com/pocketbase/pocketbase | **1 binary**: REST API + SQLite + **auth bawaan** (email/password, OTP, OAuth2, MFA) + upload file + realtime + dashboard admin. Sumber `users` auth collection langsung siap | Go (single binary 32 MB) | ✅ **MIT** | 61.598 (**323**) · v0.40.6 (23 Okt 2026) | OpsAgent + WebBuilder | ✅ **PAKAI DULU** — jalur tercepat buat "area warga" situs desa (sudah ada di bagian *backend ringan*, sekarang **diuji auth-nya**) |
| **Auth.js / NextAuth** | github.com/nextauthjs/next-auth | Auth untuk Next.js (v4 stabil, v5 "Auth.js" beta) | TypeScript | ✅ ISC | 28.377 (**112**) · **0 commit/60d** ⚠️ · commit terakhir **22 Jul 2026** · npm `latest` = **4.24.15**, `beta` = **5.0.0-beta.32** | — | 🚫 **JANGAN jadi fondasi baru** — lihat catatan |
| **Lucia** | github.com/lucia-auth/lucia | Dulu: auth library ringan (sesi + cookie) | TypeScript | ✅ MIT | 10.446 (**19**) · **0 commit/60d** · **DEPRECATED 2025-03** | — | 📖 **AMBIL POLANYA** (`code/auth_session.ts`), **bukan paketnya** |
| **SuperTokens** | github.com/supertokens/supertokens-core | Auth0-alternatif self-host (core Java) | Java | ⚠️ **NOASSERTION** → root `LICENSE.md` = **Apache-2.0**, **tapi `ee/` = Enterprise License** (produksi butuh langganan + jumlah seat) | 15.345 (**83**) · 100 commit/60d · v12.5.0 (6 Nov) | — | 🔸 Internal saja — **3 service** (core + Postgres + dashboard), Java |
| **authentik** | github.com/goauthentik/authentik | Identity provider lengkap (SSO, OIDC, LDAP proxy) | Python + Postgres + Redis | ⚠️ **NOASSERTION** → lisensi **terbagi per folder**: core MIT, `authentik/enterprise/` = **EE License**, `website/` = CC BY-SA | 26.326 (**83**) · repo **772 MB** | — | 🚫 **KEBERATAN** — IdP untuk perusahaan, bukan login warga |
| **Hanko** | github.com/teamhanko/hanko | Auth passwordless/passkey (Go) | Go | 🚫 **AGPL-3.0** | 9.072 (**36**) · v3.1.0 (Okt) | — | 🚫 **AGPL jaringan** → hanya untuk instalasi internal |
| **Zitadel** | github.com/zitadel/zitadel | IdP multi-tenant | Go | 🚫 **AGPL-3.0** | 15.570 (**65**) · repo 599 MB | — | 🚫 AGPL + berat |
| **Keycloak** | github.com/keycloak/keycloak | IdP raksasa (Java) | Java + Postgres | ✅ Apache-2.0 | 37.836 (**403**) · repo 630 MB | — | 🚫 **Berat** (JVM ≥1 GB RAM) — mustahil di VPS 1,9 GB |
| **Logto** | github.com/logto-io/logto | IdP untuk SaaS/AI app | TypeScript | ⚠️ **MPL-2.0** (copyleft **per file**) | 14.917 (**78**) | — | 🔸 Cadangan |
| **Ory Kratos** | github.com/ory/kratos | Headless identity API | Go | ✅ Apache-2.0 | 13.956 (**112**) · **0 commit/60d** (push 29 Jul 2026) | — | 🚫 **Mandek** |

### 🧪 Uji nyata di VPS ini (13 Nov 2026, Node 26.7.0, 2 vCPU / 1,9 GB) — bukan klaim artikel

**A. PocketBase 0.40.6 (1 binary 32,0 MB, data `data.db` 0,2 MB)**
```
./pocketbase superuser create dev@test.local …   → ✅
GET /api/health                                  → 200 dalam 0,0008 dtk (server siap ~1 dtk)
POST /api/collections/users/records (admin tok)  → 200 dalam 158 ms
POST /api/collections/users/auth-with-password   → 200 dalam 77 / 77 / 88 ms  (token 224 char)
password salah                                   → 400
RSS proses                                       → 28,9 MB
```
**B. Better Auth 1.7.22 (npm, `better-sqlite3` 13.1.1 — prebuilt Node 26 jalan)**
```
migrasi otomatis (getMigrations dari "better-auth/db/migration")
  → tabel: user, session, account, verification ✅
signUpEmail  → 231 ms   · signInEmail → 143 ms (token 32 char)
password salah → 158 ms, kode INVALID_EMAIL_OR_PASSWORD ✅
node_modules (better-auth + libsql + better-sqlite3) → 72 MB
⚠️ API-nya sendiri menolak secret lemah: "your BETTER_AUTH_SECRET appears low-entropy"
```

### 🎯 Keputusan produk (jangan dibalik)
1. **Situs desa statis + butuh login warga/admin → PocketBase** (1 binary, auth+DB+file+admin UI, login 77 ms, RSS 29 MB). **Tidak perlu** framework auth.
2. **Kalau kita bangun panel admin sendiri (Astro SSR/Next + Postgres) → Better Auth** (MIT, aktif tiap hari, pasang lewat plugin: `passkey`, `two-factor`, `magic-link`, `organization`).
3. **Jangan** pakai NextAuth/Auth.js untuk proyek baru: v5 masih **beta sejak 2024** (`latest` npm = **v4**), **0 commit dalam 60 hari** → kapal mandek (pola pelajaran #42).
4. **Lucia = pelajaran, bukan dependensi**: README sendiri menulis *"Lucia was deprecated on March 2025"* → ambil `code/auth_session.ts` (sesi + cookie satu file) sebagai **rujukan cara menulis sesi dengan benar**.
5. **Jangan simpan password sendiri-sendiri.** Kalau terpaksa (tanpa PocketBase/Better Auth): Node `crypto.scrypt`/`argon2id` + cookie `HttpOnly; Secure; SameSite=Lax` + tabel sesi — dan **jangan** bikin "enkripsi" buatan sendiri.
6. **Kelas yang tampak "gratis" tapi jebakan:** SuperTokens & authentik **NOASSERTION** karena lisensi terbagi per folder (`ee/`, `enterprise/`) — core boleh, fitur enterprise harus bayar. Hanko & Zitadel **AGPL-3.0** → situs klien yang di-host = wajib buka kode modifikasi.

### 🔎 Catatan query hari ini (jujur)
- `authentication+in:name,description+stars:>5000` → **berisik**: 2 dari 12 hasil adalah **alat penyerang** (`evilginx2` = phishing MITM 15,9k⭐) dan `fail2ban` (bukan auth), sisanya IdP berat. **Pola tetap: sebut NAMA PROYEK** (`better-auth`, `next-auth`, `lucia`, `supertokens`, `kratos`) → `gh api repos/O/R` langsung.
- Cek kematangan **wajib lewat `npm dist-tags`**, bukan README: `next-auth` → `latest 4.24.15` / `beta 5.0.0-beta.32` = **v5 tak pernah stabil**; `@auth/core` berhenti di 0.41.3 (Jul 2026).

---

## 🎥 WebBuilder / MotionAgent — VIDEO DI SITUS KLIEN (profil desa & drone: ukuran NYATA + cara menyajikan)

> Riset **2026-11-13** — rotasi kedua (web dev/design). Katalog sudah punya *optimasi GAMBAR* (AVIF/hero ≤1200 px) & *potong video jadi shorts*, **belum punya sisi web**: berapa MB video profil desa yang wajar, codec apa, dan berapa harga JS player-nya di janji "<300 KB".

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **FFmpeg** | github.com/FFmpeg/FFmpeg | Encode/transcode/poster/HLS dari CLI — **alat inti** (sudah terpasang di VPS: 9.0.1) | C (CLI) | ⚠️ **NOASSERTION** — inti LGPL-2.1+, **tapi build kita `--enable-gpl` + `--enable-libx264`** ⇒ binary = **GPL-2.0+** | 67.140 (**1.607**) · push 12 Nov | OpsAgent + MotionAgent | ✅ **PAKAI** sebagai **alat internal/CLI** (output tidak ikut GPL); jangan tanam binary ffmpeg GPL ke produk yang didistribusikan tanpa paham konsekuensinya |
| **`<video>` polos** | (bawaan browser) | Player untuk klip **< 3 menit**: `poster` + `preload="none"` + `controls` = **0 KB JS** | HTML5 | — | — | WebBuilder | ✅ **DEFAULT KITA** — 0 KB JS, paling ringan |
| **media-chrome** | github.com/muxinc/media-chrome | Web components kontrol player (tema bisa disesuaikan, aksesibel) | TypeScript (custom elements) | ✅ **MIT** | 2.768 (**28**) · v4.19.5 (**12 Nov 2026**) · 28 commit/60d | DesignerBot + WebBuilder | ✅ PAKAI kalau butuh kontrol custom — **41,2 KB gz** |
| **Video.js** | github.com/videojs/video.js | Framework player v10 (HLS/React) | TypeScript | ✅ **Apache-2.0** (file `LICENSE`; API bilang NOASSERTION) | 40.175 (**1.233**) · v10.3.0 (**4 Nov 2026**) · 100 commit/60d · repo 265 MB | WebBuilder | 🔸 Hanya kalau butuh HLS/subtitle/plugin lengkap — **berat** |
| **hls.js** | github.com/video-dev/hls.js | Putar **HLS** di browser tanpa Safari | TypeScript | ✅ **Apache-2.0** (API: NOASSERTION) | 17.049 (**303**) · v1.7.4 (28 Okt) · 88 commit/60d | WebBuilder | ⚠️ **174,3 KB gz** = 58% dari janji "<300 KB" → hanya untuk video **>10 menit** / adaptive bitrate |
| **Shaka Player** | github.com/shaka-project/shaka-player | Player DASH+HLS (DRM/TV) | JS | ✅ Apache-2.0 | 8.276 (**208**) · v5.3.4 (6 Nov) | — | 🚫 **280,7 KB gz** — bukan untuk situs desa |
| **Plyr** | github.com/sampotts/plyr | Dulu: player "cantik" 30k⭐ | JS | ✅ MIT | 29.987 (**414**) · README: *"Deprecated in favour of Video.js 10; security updates only"* | — | 🚫 **DEPRECATED** (walau masih dapat commit keamanan) |

### 📏 Angka NYATA (10 detik sumber 1080p30 bergrain ≈ rekaman HP, encode di VPS 2 vCPU)

| Variant | Ukuran | Bitrate | Kalau 60 detik | SSIM | Encode |
|---|---|---|---|---|---|
| H.264 **1080p** crf23 (veryfast) | 6.715.456 B | 5,37 Mbps | **38,4 MB** | 0,9603 | 14,3 dtk |
| H.264 **720p** crf23 | 1.734.474 B | 1,39 Mbps | 9,9 MB | 0,9807 | 7,4 dtk |
| H.264 **720p** crf28 | 849.101 B | 0,68 Mbps | **4,9 MB** | 0,9762 | 7,5 dtk |
| H.264 480p crf26 | 472.892 B | 0,38 Mbps | 2,7 MB | — | 5,1 dtk |
| **AV1 720p crf38** (SVT preset 8) | 1.168.359 B | 0,93 Mbps | 6,7 MB | 0,9813 | 10,2 dtk |
| **AV1 720p crf44** | **600.905 B** | 0,48 Mbps | **3,4 MB** | **0,9800** | 9,4 dtk |
| VP9 720p crf34 (cpu-used 5) | 2.511.673 B | 2,01 Mbps | 14,4 MB | 0,9671 | **45,0 dtk** |

**Bacanya:** (a) **1080p crf23 = 38 MB/menit** — video profil 1 menit menghabiskan **3,8% kuota 1 GB** warga dalam sekali tonton; (b) **AV1 crf44 lebih kecil (601 KB vs 849 KB) DAN lebih bagus (SSIM 0,9800 vs 0,9762)** dari H.264 crf28, encode cuma 1,25× lebih lama; (c) **VP9 dibuang** — paling besar & paling lambat (era AV1).

### 🎯 Aturan produksi video situs klien (tulis di template, jangan diingat)
```bash
# 1) master (jangan dipotong dari sumber 4K langsung ke web)
ffmpeg -i master.mov -vf scale=-2:720 -c:v libx264 -preset veryfast -crf 28 \
       -c:a aac -b:a 96k -movflags +faststart video-720.mp4
# 2) versi AV1 (browser modern pilih sendiri, hemat 30%)
ffmpeg -i master.mov -vf scale=-2:720 -c:v libsvtav1 -preset 8 -crf 44 \
       -pix_fmt yuv420p -c:a aac -b:a 96k -movflags +faststart video-720-av1.mp4
# 3) poster (jangan pakai frame 0 — sering hitam)
ffmpeg -ss 1 -i video-720.mp4 -frames:v 1 -c:v libwebp -quality 75 poster.webp
```
```html
<video controls preload="none" playsinline poster="poster.webp" width="1280" height="720">
  <source src="video-720-av1.mp4" type='video/mp4; codecs="av01.0.05M.08"'>
  <source src="video-720.mp4"     type="video/mp4">
  Maaf, browser Anda tidak mendukung video. <a href="video-720.mp4">Unduh</a>.
</video>
```
- ✅ **`-movflags +faststart` WAJIB** — dicek atom-nya: `ftyp → moov → free → mdat` (tanpa ini moov di akhir → video baru mulai setelah seluruh file terunduh).
- ✅ **Poster WebP 22 KB** vs JPEG q3 **49 KB** (frame sama, 1280×720) → pakai WebP.
- ⚠️ **AV1 butuh decode**: HP Android 2022+ & Chrome/Firefox aman (software dav1d), Safari 17+ hanya di perangkat baru → **selalu sediakan fallback H.264** (biaya: satu file lagi, browser pilih sendiri). Untuk HP kentang, H.264 720p selalu menang.
- 🚫 **Jangan autoplay** (kuota warga + etika). Kalau wajib: `muted playsinline loop` + tombol pause terlihat + **caption teks**.
- 🚫 **Jangan 1080p untuk web** — 3,9× lebih besar dari 720p tanpa beda terlihat di layar HP 6".
- 📌 **Video > 3 menit & ramai penonton** → taruh di **YouTube (embed) atau CDN**, bukan di VPS kita (bandwidth 1,9 GB RAM & kuota VPS). HLS (`hls.js` 174 KB gz) **hanya** kalau butuh adaptive/lebih dari 10 menit.

### 🔎 Catatan query & jebakan
- `video+player+in:name,description` → **separuh hasil bukan untuk web**: `iina` (player macOS 47k⭐), `GSYVideoPlayer` (Android), `streamlink` (CLI), `xgplayer` (CN). Yang relevan hanya video.js/plyr/media-chrome/shaka → **pola tetap: nama proyek**.
- ⚠️ **bundlephobia menipu untuk paket ESM/meta**: `video.js@10.3.0` dilaporkan **1,1 KB gz** (jelas salah) vs `hls.js` 174,3 KB gz & `media-chrome` 41,2 KB gz — **jangan kutip angka bundlephobia tanpa akal sehat**; ukur paket yang benar-benar kita `<script>`-kan.
- ⚠️ **"Deprecated" bisa tersembunyi di kalimat pertama README** (plyr 29.987⭐) — padahal ⭐ & commit masih terlihat sehat.

---

---

## 🕵️ OpsAgent / SalesAgent — LAPORAN KUNJUNGAN SITUS KLIEN TANPA COOKIE (analitik hemat: **1 binary, skrip 3,2 KB**)

> **Kebutuhan bisnis:** kades/bupati minta angka "berapa orang buka situs desa". Google Analytics = berat + butuh banner izin + data keluar. Yang kita butuh: **hitung kunjungan, tanpa cookie, tanpa layanan luar**. Diuji langsung di VPS ini **15 Nov 2026** (2 vCPU / 1,9 GB), bukan dikutip dari artikel.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **GoatCounter** | github.com/arp242/goatcounter | Analitik kunjungan **tanpa cookie**, panel + API, laporan per halaman/referrer/browser | Go (**1 binary 29,3 MB**) + SQLite/Postgres | ⚠️ server **EUPL-1.2** (copyleft, OSI) · `public/count.js` = **ISC** | 6.163 (**29**) · v2.7.0 **15 Des 2025** · **4 commit/60d** | OpsAgent | ✅ **PILIHAN UTAMA** untuk laporan kunjungan situs klien — terbukti jalan di VPS ini |
| **Umami** | github.com/umami-software/umami | Analitik produk + web, panel modern, multi-situs | Next.js + Postgres (**2 container**) | ✅ **MIT** (file `LICENSE`, murni) | 40.150 (**135**) · v3.5.0 **12 Nov 2026** · 100 commit/60d | OpsAgent | ✅ kalau butuh panel "cantik" untuk klien — **2 service** (app+PG) |
| **Plausible CE** | github.com/plausible/analytics (+ `plausible/community-edition`) | Analitik ringan, skrip **paling kecil** (1,3 KB gz) | Elixir + Postgres + **ClickHouse** (**3 container**) | ⚠️ **AGPL-3.0** (repo 721 MB) | 29.846 (**148**) · CE v3.2.1 (15 Mei 2026) · 100 commit/60d | — | 🚫 **BUKAN untuk VPS kita**: README CE sendiri minta **≥2 GB RAM** hanya untuk ClickHouse + Plausible |
| **Matomo** | github.com/matomo-org/matomo | Analitik "GA lengkap" self-host, plugin banyak | PHP + MySQL | ⚠️ **GPL-3.0** (+ `LEGALNOTICE`, lisensi per-libs) | 22.026 (**389**) · 6.1.0-alpha (13 Nov) · 100 commit/60d | — | 🔸 hanya kalau klien menuntut fitur GA; PHP stack = berat untuk 2 GB |
| **Shynet** | github.com/milesmcc/shynet | Analitik tanpa cookie, detail sesi | Django + Postgres + Redis | ✅ Apache-2.0 | 3.157 (**28**) · v0.14.0 **15 Mar 2026** · **0 commit/60d** | — | 🚫 **mandek** (8 bulan tanpa commit) |
| **Aptabase** | github.com/aptabase/aptabase | Analitik privasi untuk **mobile/desktop** | C# + ClickHouse | ⚠️ AGPL-3.0 | 1.872 (**5**) · 14 commit/60d | — | 🔸 bukan untuk situs web |

### 📏 Angka NYATA (GoatCounter v2.7.0, dijalankan di VPS ini)

| Yang diukur | Hasil |
|---|---|
| Binary | **29,3 MB** (rilis `.gz` 13,9 MB) — **1 berkas**, tanpa Docker |
| RAM (idle → setelah 224 pageview) | **65 MB → 98,6 MB** RSS, 8 thread |
| Simpan data | SQLite **672 KB** untuk 224 pageview + 214 halaman unik (**≈900 B per halaman baru**) |
| Latensi `/count` | **0,7–3,1 ms**/request · 200 request berurutan = **2,19 s (≈91 req/detik)** lewat curl serial |
| Skrip di halaman klien | `count.js` **8.940 B mentah / 3.255 B gzip** (server kirim `Content-Encoding: gzip`, `Cache-Control: max-age=86400`) |
| Cookie | **TIDAK ADA `Set-Cookie`** pada respons `/count` → tidak perlu banner izin cookie |
| Bot filter | UA `curl/8.18.0` **tidak dihitung** → masuk tabel `bots` (6 baris), `hits` tetap 0 |

**Perbandingan skrip (diunduh dari CDN vendor):** Plausible **1,3 KB gz** (2.841 B) · GoatCounter **3,2 KB gz** (8.940 B) · Umami **4,1 KB gz** (9.246 B). Semua **< 2%** dari janji "situs < 300 KB" — jadi analitik **boleh** dipakai; yang dilarang tetap SDK > 10 KB gz (`@sentry/browser` 136,9 KB).

### 🎯 Keputusan produk
- **Default Webuild:** **GoatCounter** self-host (1 binary + SQLite) di VPS yang sama dengan situs; satu instance bisa **banyak situs** (`db create site -vhost …`). Panel per klien = `stats.domainklien.com`, bukan berbagi akun.
- **Kalau RAM ketat / tak mau urus server:** Umami **Cloud** (hosted) atau Plausible Cloud — jangan self-host Plausible CE di 2 GB.
- **Jangan pasang** Matomo untuk situs desa (PHP + tabel besar), Shynet (mandek), Aptabase (bukan web).
- **Laporan ke kades:** halaman `/` + jumlah kunjungan + halaman terpopuler + sumber (Google/WA/FB) — semuanya sudah ada di panel GoatCounter **tanpa** menambah kode.

### ⚠️ Aturan teknis (penting, biar tidak salah baca angka)
- **`-store-every` = 60 detik (default).** Kalau habis kirim hit langsung cek database, hasilnya **0** — bukan berarti rusak. Untuk uji set `-store-every 5`.
- **Dedupe per sesi:** 10 request identik (UA + IP + path sama dalam 1 jam) dicatat **1 pageview**. Uji throughput harus **variasi path/UA** — kalau tidak, angka "hit hilang" itu artefak uji, bukan bug (pelajaran ke-74 berlaku).
- **EUPL-1.2 bukan MIT:** boleh dipakai & dijalankan bebas, tapi **kalau kita memodifikasi server-nya**, versi modifikasi wajib dibagikan. Simpan **tanpa patch** (pakai flag/env), atau catat sebagai temuan.
- **`count.js` memakai `localStorage`** hanya untuk penanda opt-out (`skipgc`), **bukan** cookie pelacak. Tetap tulis di halaman privasi: "kami menghitung kunjungan tanpa cookie & tanpa data pribadi".
- **Data pribadi:** GoatCounter tidak menyimpan IP (di-hash jadi sesi). Ini argumen "PDP-ready" yang **bisa dibuktikan** (`Set-Cookie` kosong + tabel `bots`/`paths` tanpa IP), bukan klaim.

### 🔎 Catatan query hari ini (jujur)
- `web+analytics+privacy+…` → 4 hasil bagus langsung (umami, plausible, shynet, aptabase) — **kata "privacy" adalah kunci kelas ini**; `analytics` sendirian = alat data/AI.
- Nama proyek tetap paling tajam: **`goatcounter`** → repo utama di urutan 1, sisanya plugin kecil (WordPress, Next.js) yang bisa jadi nilai tambah (`arp242/goatcounter-wordpress` 12⭐).
- ⚠️ **`agent-integrations`/`Dockerfile` tidak perlu**: GoatCounter resmi sudah punya `compose.yaml` (postgres + app) — tapi mode SQLite cukup.

---

## 🔎 WebBuilder / ContentWriter — PENCARIAN DI DALAM SITUS DESA (Pagefind: **0 KB saat muat**, ~2 ms/query)

> **Kebutuhan bisnis:** situs desa makin banyak berita/artikel → warga butuh kotak cari. Google Custom Search = iklan + data keluar; Algolia = berbayar. Diuji di VPS ini **15 Nov 2026**: bangun indeks nyata (61 & 300 halaman), lalu **cari di browser sungguhan**, ukur berat dan latensi.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Pagefind** | github.com/Pagefind/pagefind | Indeks pencarian statis saat build; runtime WASM kecil, indeks dipecah per bahasa | **Rust** (binary build) + WASM | ✅ **MIT** (file `LICENSE`, murni) | 5.558 (**16**) · v1.6.0 **1 Nov 2026** · **57 commit/60d** · repo 4 MB | WebBuilder | ✅ **PILIHAN UTAMA** — 1 perintah di build, 0 kode |
| **astro-pagefind** | github.com/shishkin/astro-pagefind | Integrasi resmi-komunitas untuk Astro | Astro | ✅ MIT | 570 (**3**) · v2.0.1 (3 Jul 2026) · 13 commit/60d | WebBuilder | ✅ dipakai kalau situs Astro (build otomatis) |
| **MiniSearch** | github.com/lucaong/minisearch | Pencarian full-text di browser/Node, indeks JSON | TypeScript | ✅ MIT | 6.200 (**31**) · **0 commit/60d** (push Sep 2025) | — | 🔸 alternatif **lebih ringan di wire**, tapi kita bangun indeks sendiri |
| **FlexSearch** | github.com/nextapps-de/flexsearch | Pencarian tercepat (indeks ekspor JSON) | JS | ✅ Apache-2.0 | 13.821 (**94**) · **0 commit/60d** (push 28 Jun 2026) | — | 🔸 tercepat (0,03 ms) tapi indeks **paling besar** |
| **Orama** | github.com/oramasearch/orama | Mesin cari + RAG di browser/edge | TypeScript | ✅ Apache-2.0 (file `LICENSE.md`; API `NOASSERTION`) | 10.608 (**44**) · **0 commit/60d** · repo **135 MB** | — | 🔸 23,8 KB gz, fitur berat yang tak kita pakai |
| **Lunr** | github.com/olivernn/lunr.js | Pencarian lama (dipakai banyak tema) | JS | ✅ MIT | 9.201 (**118**) · **mati sejak Jul 2024** | — | 🚫 jangan proyek baru |
| **Stork** | github.com/jameslittle230/stork | Pencarian statis WASM | Rust/WASM | ✅ Apache-2.0 | 2.761 (**16**) · **mati sejak 2023** | — | 🚫 |
| **Meilisearch** | github.com/meilisearch/meilisearch | Search engine server penuh | Rust | ⚠️ **MIT *AND* BUSL-1.1** (`LICENSE` → `LICENSE-EE`) | 59.863 (**293**) · v1.56.2 (9 Nov) · 100 commit/60d | — | 🚫 untuk situs statis desa: butuh **server terpisah** (RAM ≥ ½ GB) |
| **Typesense** | github.com/typesense/typesense | Search engine server | C++ | 🚫 **GPL-3.0** | 27.132 (**137**) · v30.2 (19 Apr) | — | 🚫 sama: server sendiri + GPL |

### 📏 Angka NYATA (diukur di VPS ini, bukan perkiraan)

| Skenario | Ukuran indeks | Waktu build | Pencarian pertama | Pencarian berikutnya |
|---|---|---|---|---|
| **61 halaman** (9,5 rb kata, 76 KB HTML) | **43,9 KB** (2 shard) | **0,084 s** | **144,8 ms** | 1,2–15,8 ms |
| **300 halaman** (32,2 rb kata, 382 KB HTML) | **184,8 KB** (7 shard) + fragment **223 KB** (unduh sesuai hasil) | **0,427 s** | **161,4 ms** | 0,6–35 ms (median ≈ 2 ms) |

**Rincian berkas runtime (mentah / gzip):** `pagefind.js` 47.228 / **13.201** · `pagefind-worker.js` 42.928 / **12.273** · `pagefind-highlight.js` 44.404 / **9.574** · `wasm.id.pagefind` **57.732 (gzip tidak menolong)** · indeks `.pf_index` **gzip juga tidak menolong** (format biner terkompresi). UI siap-pakai `pagefind-ui.js` 126.634 / **30.755 gz** + CSS 2.603 gz.

**Jadi biaya sebenarnya:** **0 KB saat halaman dimuat** (skrip hanya di-`import()` ketika kotak cari dibuka) → **±115 KB** untuk 61 halaman / **±268 KB** untuk 300 halaman saat pencarian pertama dibuka. Untuk 1.000 artikel: indeks ≈ **590 KB** (indeks tumbuh **≈590 B/halaman**).

### ⚖️ Pagefind vs MiniSearch (korpus SAMA: 300 halaman, 46,5 rb kata)
| | Pagefind | MiniSearch 7.2.0 | FlexSearch 0.8.212 |
|---|---|---|---|
| Berat indeks (mentah) | **184,8 KB** (biner) | 420,8 KB JSON | 1.114,4 KB JSON |
| Berat indeks (**gzip**, yang benar-benar lewat jaringan) | 184,8 KB (**tidak bisa digzip lagi**) | **98,5 KB** | 166,5 KB |
| JS runtime | 13,2 + 12,3 KB gz + wasm 57,7 KB | **5,6 KB gz** | 16,4 KB gz |
| Latensi query | 0,6–35 ms | 0,9–7,6 ms | **0,03–0,83 ms** |
| Excerpt/highlight/stemming/multi-bahasa | **bawa sendiri** | harus ditulis sendiri | harus ditulis sendiri |
| Keaktifan repo | **57 commit/60d, rilis 1 Nov 2026** | 0 commit/60d | 0 commit/60d |

**Bacanya:** kalau hanya butuh "cari judul & potongan teks", Pagefind menang karena **nol kode** dan **nol kerja build manual**; MiniSearch lebih hemat ±86 KB di jaringan tapi kita harus membangun indeks, excerpt, dan highlight sendiri — dan repo-nya sudah mandek.

### 🎯 Aturan pakai (tulis di template, jangan diingat)
- **Muat hanya saat diklik**: `const pf = await import('/pagefind/pagefind.js')` di dalam handler klik tombol cari — **jangan** di `<head>`. Ini yang membuat "0 KB saat muat halaman" jadi nyata.
- **Beri `data-pagefind-body`** di `<main>` agar navigasi/footer tidak ikut terindeks (default: seluruh `<body>` → hasil pencarian penuh menu).
- **`data-pagefind-ignore`** untuk elemen yang tak perlu dicari (form, tabel retribusi, dsb.).
- **Bahasa terdeteksi otomatis** (`Discovered 1 language: id`) — tidak perlu konfigurasi.
- **Relevansi diuji, bukan diasumsikan:** 6 kata kunci khas (sumur bor, jembatan gantung, stunting, bank sampah, koperasi, posyandu) → **6/6 hasil teratas benar**.
- ⚠️ **Nama berkas indeks ber-hash & berubah tiap build** (`pagefind-entry.json` menyimpan hash) → jangan cache `pagefind/` dengan `immutable` tanpa versi; biarkan server memakai ETag biasa.
- 🚫 **Jangan** pakai Meilisearch/Typesense untuk situs desa (server sendiri, RAM, lisensi BUSL/GPL) — dan **jangan** Algolia/Google CSE (berbayar/kunci keluar).

### 🔎 Catatan query hari ini (jujur)
- `static+site+search+in:name,description+stars:>500` → **cuma 2 hasil** (stork 2.761, astro-pagefind 570) — kata "static site search" terlalu sempit; **Pagefind sendiri tidak muncul** karena deskripsinya tidak memuat kata itu.
- Yang bekerja: **`pagefind+OR+orama+OR+flexsearch+OR+minisearch+in:name,description`** (nama proyek = cara paling andal) → 4 library utama langsung terlihat.
- ⚠️ `site+search` sendirian = **zonk** (nyeret plugin pencarian WordPress/Joomla).

## 📧 SalesAgent / ContentWriter — EMAIL PENAWARAN & PENGUMUMAN YANG TIDAK RUSAK (HTML email, dua-duanya DIJALANKAN)

> Riset **2026-11-16** — rotasi topik: **web dev (email)**. Katalog punya newsletter **pengirim** (listmonk/Ghost/BillionMail), tapi **belum punya cara MEMBUAT email-nya** — dan itu beda kelas: email HTML bukan HTML biasa (Outlook pakai mesin Word, Gmail memotong pesan, gambar diblokir default).
> **Kebutuhan nyata:** (1) SalesAgent kirim **penawaran** ke calon kepala desa/UMKM yang tampil benar di HP & Outlook; (2) desa kirim **pengumuman** (kerja bakti, posyandu, jadwal) ke warga; (3) kuitansi/notifikasi transaksional situs klien.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **MJML** | github.com/mjmlio/mjml | Framework markup → HTML email responsif. **Otomatis** keluarkan tabel ghost, fallback `mso` (Outlook), dan media query penumpuk kolom | Node/JS (`npx mjml`), CLI + API | ✅ **MIT** (`LICENSE.md`, Mailjet SAS) | 18.294 (**160**) · v5.4.1 (10 Sep 2026) · 6 commit/60d · repo **12,9 MB** | SalesAgent + ContentWriter | ✅ **PILIHAN untuk pengumuman panjang & Outlook** — pakai **`--config.minify`** |
| **react-email** | github.com/resend/react-email | Tulis email pakai **komponen React/TSX**, render ke HTML + **plain-text otomatis**; ada preview server | TypeScript / React 19 / Node | ✅ **MIT** (`LICENSE.md` + `license.md` per paket, Plus Five Five Inc) | 19.938 (**44**) · `@react-email/components` **1.0.12** / 6.11.13 (13 Nov 2026) · **100 commit/60d** · repo **175 MB** (jangan clone) | SalesAgent + WebBuilder | ✅ **PILIHAN untuk email transaksional pendek** — ⚠️ media query **tidak dibuat otomatis** |
| **Maizzle** | github.com/maizzle/maizzle | Framework email (Tailwind-like) | Vue/Node | ⚠️ **README menaut `./LICENSE` yang TIDAK ADA di repo**; npm `@maizzle/framework` 6.3.2 = **MIT**; engine aktif di repo terpisah `maizzle/framework` (MIT, **100 commit/60d**) | 2.861 (**26**) · **0 commit/60d** (push Jun 2026) | — | ⚠️ **UJI DULU** — repo yang dinamai "maizzle" justru mandek; pakai `maizzle/framework` |
| **Cerberus** | github.com/emailmonday/Cerberus | **Pola** HTML email (bukan library): tombol, kolom, dark-mode, 4 template | HTML murni | ✅ MIT | 5.147 (**138**) · **0 commit/60d** · rilis terakhir **3.4.1 (2022)** | DesignerBot | 🔸 **BAHAN BELAJAR** — pola-nya masih valid (format HTML tidak berubah), tapi jangan dijadikan dependency |

### 📏 Angka NYATA (email penawaran 600 px, 4 blok + tabel harga, dibangun & dirender di VPS ini)

| Metrik | **MJML 5.4.1** | **MJML + `--config.minify`** | **react-email 1.0.12** |
|---|---|---|---|
| Ukuran HTML | **17.659 B** (gzip 2.642) | **13.564 B** (gzip **2.430**) | **7.271 B** (gzip **1.569**) |
| `<table>` | 24 | 24 | 8 |
| Fallback Outlook (`mso`) | **31** | 31 | 8 |
| `@media` (kolom menumpuk di HP) | **1 (otomatis)** | 1 | 🚨 **0 — harus ditulis sendiri** |
| Inline style | 80 elemen | 80 | 35 |
| Waktu build | **1,7 dtk** | 1,6 dtk | **1,5 dtk** (render komponen) |
| Versi plain-text | ❌ harus ditulis manual | ❌ | ✅ **`render(el,{plainText:true})` → 77 B** |
| `<img>` | **0** (tidak ada gambar → tak ada yang diblokir) | 0 | 0 |

**Batas pemotongan Gmail (yang sebenarnya jadi masalah):**
- **Desktop ≈ 102 KB** — Gmail memotong HTML mentah **pesan sebagaimana diterima server** (ESP bisa menambah quoted-printable/BASE64; sumber: uji lapangan di `hteumeuleu/email-bugs` + dokumentasi vendor). Email dasar kita **17,7 KB = 17%** dari batas itu.
- 🚨 **Gmail iOS dilaporkan ≈ 20 KB** (Klaviyo, *"applied inconsistently"*) → email 17,7 KB kita sudah **86%** dari batas ini; **minify → 13,5 KB = 66%**. Klaviyo: klip di HP **mematikan tampilan responsif** → kolom 3 tetap 3 kolom di layar 360 px.
- **Isi email panjang:** tiap blok pengumuman ≈ **2.180 B** → **±39 blok** sebelum klip desktop, **0 blok** kalau mengejar batas 20 KB. ⇒ **pengumuman banyak item = tautan ke situs, bukan 40 blok di email**.

### 🎯 Aturan produksi email (tulis di template, jangan diingat)
- **Email penawaran/transaksional pendek → `react-email`** (paling kecil: 7,3 KB, plain-text otomatis, aktif 100 commit/60d) **tapi wajib** tambah sendiri blok `<style>` berisi `@media (max-width:480px){...}` kalau ada `Row/Column` — tanpa itu **kolom 33% = 119 px di HP 360 px** (≈18 karakter per baris).
- **Pengumuman panjang & audiens Outlook lama → `MJML`** + `npx mjml file.mjml -o out.html --config.minify true` (turun 23% tanpa kehilangan satu pun tabel/mso).
- **Tanpa gambar** kalau bisa (klien memblokir gambar default) — teks + tombol CSS lebih aman; kalau ada logo, `alt` wajib dan `<img width>` eksplisit.
- **Lebar 600 px**, satu kolom untuk isi utama, tabel harga pakai `<mj-table>`/`<table>` — **jangan** `flex`/`grid` (Outlook membuangnya; di uji kita dua-duanya **0**).
- **Uji kirim ke Gmail Android + Gmail iOS + Outlook web** sebelum kirim ke kades; cek juga **ukuran mentah** (`wc -c`) tiap kali isi bertambah.
- **Kirim lewat SMTP relay** (lihat bagian 📧 Email & Newsletter: listmonk + relay), **bukan** port 25 dari VPS.

### 🔎 Catatan query hari ini (jujur)
- `html+email+template+in:name,description+stars:>2500+pushed:>2025-06-01` → **1 hasil** (Cerberus) — frasa ini terlalu sempit.
- Yang bekerja: **`mjml+in:name,description`** & **`react-email+in:name,description`** (nama proyek), plus **`maizzle+in:name,description`**.
- ⚠️ `email` sendirian = zonk total; `newsletter` nyeret platform pengirim (sudah tercatat di bagian email/newsletter).

---

## 🎨 DesignerBot / WebBuilder — TOKEN DESAIN → CSS & TAILWIND (satu sumber, banyak klien, tanpa tema duplikat)

> Riset **2026-11-16** — rotasi topik: **design/UI**. Katalog sudah punya **hulu** (mengambil token dari situs referensi: `designlang`, `Dembrandt`) dan **hilir praktis** (shadcn/Tailwind), tapi **belum punya lapisan tengah**: mengubah satu file token → CSS variables + `@theme` Tailwind v4 + JSON — supaya 10 situs desa bisa punya warna berbeda **tanpa menyalin file CSS**.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Style Dictionary** | github.com/style-dictionary/style-dictionary | Build system token multi-platform: satu JSON → CSS vars, `@theme` Tailwind, JSON flat, Swift/Android/Compose (lewat format/transform) | Node/JS (**ESM only**, v5) | ✅ **Apache-2.0** (`LICENSE` + `NOTICE`) | 4.884 (**46**) · **v5.8.0 (3 Nov 2026)** · **35 commit/60d** · repo sejak 2016 · 16,8 MB | DesignerBot + WebBuilder | ✅ **REKOMENDASI** — format output bisa ditulis sendiri (sudah saya tulis format `@theme` kustom, jalan) |
| **Terrazzo** | github.com/terrazzoapp/terrazzo | Alternatif: DTCG token JSON → kode (CSS/JS/Swift) + lint & diff token | Node | ✅ MIT | 491 (**6**) · 19 commit/60d (push 21 Okt) | DesignerBot | 🔸 **CADANGAN** — lebih kecil & lebih baru, fitur lint-nya bagus |
| **designlang / Dembrandt** | (sudah tercatat di bagian Design & UI) | **Hulu**: URL situs → token DTCG | Node | MIT | — | DesignerBot | ✅ dipakai sebagai sumber token; **Style Dictionary = pasangan hilirnya** |
| **Tailwind CSS v4** | (sudah tercatat di bagian Astro/Web Builder) | `@theme` = token langsung jadi utility (`bg-brand`) | — | MIT | — | WebBuilder | ✅ **sudah jadi jalur produksi** — tidak butuh plugin token |

### 📏 Angka NYATA (dijalankan di VPS ini: 18 token, 1 base + 3 tema)
| Metrik | Hasil |
|---|---|
| Build 4 varian (base + 3 tema) → CSS + `@theme` + JSON | **210 ms total** (≈50 ms/varian) |
| Ukuran per varian | CSS **391–415 B** · `@theme` **438 B** · JSON **362 B** |
| Total 4 varian | **4.827 B** — jadi **30 tema klien ≈ 12 KB** CSS (dan tiap situs cuma butuh **±800 B**) |
| Tailwind v4.3.5 kompilasi `@theme` → utility | **71 ms**, `out.css` **4.714 B / 1.683 B gzip**, `.bg-brand{background-color:var(--color-brand)}` ✅, `.p-4` tetap dari skala spacing bawaan |

### ⚠️ Dua jebakan teknis yang SAYA KENA SENDIRI (bukan teori)
1. **Tanpa `transformGroup`, nama variabel kehilangan prefix grup** → keluar `--brand`, `--1`, `--sm` (bukan `--color-brand`, `--space-1`, `--radius-sm`). Akibatnya `radius.sm` dan `space.sm` **bertabrakan jadi `--sm`** dan CSS-nya tetap "jalan" — jadi bug-nya senyap. Terbukti A/B: tanpa transformGroup = `--brand`, dengan `transformGroup: "css"` = `--color-brand`.
2. **Style Dictionary v5 = ESM-only** (`"type": "module"`): `require('style-dictionary/package.json')` gagal **`ERR_PACKAGE_PATH_NOT_EXPORTED`** → pakai `import` / `.mjs`, dan baca versi dari `npm ls`.

### 🎯 Alur yang dipakai Webuild (tulis di template)
```
tokens/base.json        (warna netral, spacing, radius, font)  ← satu untuk semua proyek
tokens/themes/<klien>.json (hanya brand & brand-soft)          ← 2 baris per klien
      │  npx style-dictionary build  (atau API, 50 ms)
      ├─ dist/<klien>.css        → CSS variables, atribut :root / [data-theme]
      ├─ dist/<klien>.theme.css  → blok @theme Tailwind v4
      └─ dist/<klien>.json       → dipakai JS/PDF/email (warna sama di email & surat!)
```
- **Satu sumber warna = situs + email + PDF + kartu sosmed.** Ini yang bikin brand klien terasa "satu nafas" (dan menghapus kerja menyalin hex manual).
- **Jangan** commit file hasil build ke repo situs (auto-generated); build saat build situs.
- `@theme` **statis saat build** → warna per klien = **build terpisah per situs** (bukan runtime theme switcher, kecuali pakai `[data-theme]`).
- **Hulu → hilir lengkap:** ambil rasa desain referensi (`designlang`/`Dembrandt`) → *jadikan* token kita → **jangan jiplak**; ganti nama & rasio supaya bukan tiruan.

### 🔎 Catatan query hari ini (jujur)
- `design+tokens+in:name,description+stars:>1500` **berisik parah**: hasil teratas `VoxCPM` (TTS), `semi-design`, `china-dictatorship`, `devise_token_auth` — kata "token" menarik repo AI & autentikasi.
- Yang bekerja: **`style-dictionary+in:name,description`**, **`terrazzo+tokens+in:name,description`**, dan nama proyek hulu (`designlang`, `dembrandt`).
- ⚠️ `design system` / `design tokens` sendirian = bukan kelas alat, tapi daftar UI kit.

## 🧾 Dokumen PDF — surat, RAB, invoice, proposal (riset 2026-11-17)

> Riset **2026-11-17** — rotasi topik **web dev (hilir deliverable)**. Katalog sudah punya halaman web, email, token warna, kartu sosmed — tapi **belum punya PDF**, padahal dokumen inilah yang diterima klien/pemda: surat keterangan desa, RAB, invoice, penawaran. Catatan lama cuma bilang *"LibreOffice tidak ada di VPS → jangan janji PDF RAB"*; hari ini jalur itu **dibuka dan diukur** di VPS 2 vCPU / 1,9 GB.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Typst** | github.com/typst/typst | Bahasa tata letak → PDF (**bukan** HTML): surat, RAB, invoice, proposal; **satu binary 54 MB**, nol dependency sistem | Rust | ✅ **Apache-2.0** (`LICENSE` 9.723 B) · font bawaan: Libertinus **OFL-1.1** · New Computer Modern **GUST** · DejaVu **Bitstream Vera** — semuanya boleh di-embed & dikomersialkan | 57.236 (138) · v0.15.1, 95 commit/60d | WebBuilder + OpsAgent | ✅ **REKOMENDASI UTAMA** — surat 2 halaman: **52.859 B, compile 0,05 s, RSS 28,9 MB**; `pdftotext` membaca isinya utuh; **`--pdf-standard a-2b` = PDF/A-2b ASLI** (`pdfaid:part 2`, `conformance B`, GTS_PDFA1, font embedded+subset); Tagged PDF ✅; RAB **300 baris → 7 hal, 375 KB, 0,41 s** |
| **Chromium printToPDF** (bukan repo — pakai `browser_exec` yang sudah ada) | — | HTML+CSS → PDF lewat browser yang **sudah terpasang** | CDP / Skia | — (Chromium) | — | WebBuilder | ✅ **PAKAI** — `cdp('Page.printToPDF', printBackground=True, …)` untuk surat yang sama = **57.999 B / 0,06 s**, teks terbaca, 2 hal A4; ⚠️ **tidak bisa PDF/A**; browser = ratusan MB RAM (bukan untuk cron serentak) |
| **WeasyPrint** | github.com/Kozea/WeasyPrint | HTML/CSS → PDF **tanpa Chromium** (Python + Pango); docs: *"generation of PDF/A and PDF/UA documents is supported"* | Python | ✅ BSD-3-Clause | 9.794 (126) · 87 commit/60d | OpsAgent | ⏸️ **BELUM TERUJI di VPS ini** — `pip` tidak ada & paket apt tak tersedia ⇒ **jangan janjikan sebelum dipasang**; jalur kalau butuh render HTML tanpa browser |
| **Gotenberg** | github.com/gotenberg/gotenberg | PDF via **HTTP API** (Chromium di container) | Go + Chromium | ✅ MIT | 13.607 (77) · v9.6.0 (16 Nov 2026) | OpsAgent | 🔸 CADANGAN — hanya kalau sistem lain perlu **API HTTP**; 1 container tapi Chromium = RAM berat. Untuk kerja kita `browser_exec` sudah cukup |
| 🚫 **wkhtmltopdf** | github.com/wkhtmltopdf/wkhtmltopdf | (dulu) HTML→PDF paling populer | C++ / QtWebKit | LGPL-3.0 | 14.541 | — | 🚫 **JANGAN** — **`archived=true`, push terakhir 2022-11-22**; ini jawaban nomor-2 di query `html to pdf` (14,5k⭐) padahal mati & mesinnya WebKit 2016 (flexbox/grid rusak) |
| **pdfkit** | foliojs/pdfkit | Bikin PDF dari kode (bukan HTML) | Node | ✅ MIT | 10.733 (156) | WebBuilder | 🔸 CADANGAN — invoice sederhana headless; tabel & page-break manual |
| **jsPDF** | parallax/jsPDF | PDF di browser (client-side) | JS | ✅ MIT | 31.313 (469) | — | ⚠️ hanya kalau PDF dibuat **di perangkat pengguna** |
| **pdfme** | pdfme/pdfme | Template PDF WYSIWYG + isi data | TS / React | ✅ MIT | 5.069 (27) — repo **797 MB** | — | ⚠️ kalau klien mau desainer template sendiri |
| **dompdf** | dompdf/dompdf | HTML→PDF (PHP) | PHP | LGPL-2.1 | 11.212 | — | 🚫 tak relevan (stack kita bukan PHP) |

### ⚠️ Jebakan yang SAYA KENA SENDIRI hari ini (bukan teori)
1. **Compile "sukses" ≠ dokumen benar — verifikasi WAJIB `pdftotext`.** Dua kesalahan saya baru terlihat **di teks hasil**: `rp(62000)` tercetak mentah (di dalam `[...]` itu **markup**, kode butuh `#rp(…)`) dan judul jadi `RAB)nPembangunan` (`\n` bukan line-break di markup → pakai `\`). `pdfinfo` + `pdftotext -layout` = pemeriksa termurah; jangan kirim PDF ke klien tanpa itu.
2. **Typst 0.15 = API bergeser dari tutorial lama:** `text(underline: true)` **dihapus** → `#underline[...]`; `regex("(?=…)")` **error** (look-ahead tak didukung) → hitung pemisah ribuan manual; **`@` dan `<…>` = label reference** → email harus `desa\@domain.go.id`; plus **font bawaan cuma 19** (tak ada `Arial`) → set `#set text(font: "DejaVu Sans")`.
3. **PDF/A hanya dari jalur typst.** Chromium/Skia tidak menghasilkan PDF/A; arsip pemda (SRIKANDI/e-office) sering minta PDF/A → ini **fitur yang bisa dijual**, bukan detail teknis.
4. **PDF = SUBSET font** (`pdffonts` → `sub yes`) ⇒ font yang **melarang subsetting** (Fontshare/ITF FFL, pelajaran 65) **tidak boleh** di-embed ke PDF klien. Pakai **OFL** (`Plus Jakarta Sans`, Inter) lewat `--font-path`.
5. **Pilih berdasarkan bentuk dokumen:** dokumen **berulang & bernomor** (surat, invoice, RAB) → **typst** (0,05 s, PDF/A, teks rapi, 1 binary); dokumen yang **memang sudah HTML/CSS** (halaman web, kop desain yang sudah ada) → **Chromium printToPDF**.

### 🔎 Catatan query (jujur)
- `html+to+pdf+in:name,description` → **6 dari 8 hasil bukan alat itu** (`crawlee`, `pdf2htmlEX` = arah sebaliknya, `dashi-ppt-skill`); `pdf+generation+…` → `funNLP`, `OmniGen` nyasar.
- Yang bekerja: **nama proyek** — `typst`, `weasyprint`, `gotenberg`, `pdfkit`, `pdfme`. Pelajaran lama (40) berlaku lagi: begitu nama proyek diketahui, **`gh api repos/O/R` langsung**, jangan disaring lagi lewat search.

## ♿ Audit aksesibilitas situs klien (design/UI + QA) — riset 2026-11-17

> Kenapa ini kelas repo sendiri: pengguna situs desa = **lansia + HP murah**, dan pengadaan pemda mulai menuntut aksesibilitas. Nilainya bukan alatnya, tapi **angka**: "situs lama Anda 106 elemen gagal" jauh lebih menjual daripada "kami bikin aksesibel".

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **axe-core** | github.com/dequelabs/axe-core | Mesin audit a11y (WCAG 2.2 A/AA) — disuntik ke halaman apa pun, hasil **per elemen + CSS selector + snippet HTML** | JS (jalan di browser) | ✅ **MPL-2.0** (`LICENSE` 15.921 B; banner `axe.min.js` menyebut MPL-2.0; ada `LICENSE-3RD-PARTY.txt`) | 7.833 (171) · **v4.14.1 (16 Nov 2026)**, 68 commit/60d | WebBuilder + DesignerBot | ✅ **PAKAI sebagai ALAT DEV** — **91 aturan** dijalankan, `axe.run()` **1,06 s**; 653.780 B min / **179 KB gz** tapi **tidak dikirim ke situs klien** (jadi tak kena aturan "tak ada SDK >10 KB") |
| **pa11y** | pa11y/pa11y | CLI audit a11y | Node | ⚠️ **LGPL-3.0** | 4.601 (215) · 10.0.0, tapi **2 commit/60d** | OpsAgent | 🔸 CADANGAN — CLI rapi, ritme melambat; LGPL aman sebagai alat, **jangan** di-link ke produk |
| **Lighthouse** | GoogleChrome/lighthouse | Satu jalan: performa + a11y + SEO (a11y-nya **memakai axe** di dalam — lihat `third-party/axe/`) | Node + Chrome | ✅ Apache-2.0 | 31.133 (607) · v13.6.0, 100 commit/60d, repo **375 MB** | OpsAgent | ⚠️ **PC/CI saja** — butuh Chrome asli (di VPS ini gagal: pelajaran 79) |

### 📊 Bukti lapangan (dijalankan hari ini, bukan perkiraan)
| Halaman | Aturan dilanggar | Elemen | Rincian |
|---|---|---|---|
| `karangtengahprandon.desa.id` (situs desa nyata, beranda) | **11** | **106** | contrast **32** · button-name **25** · image-alt **25** · link-name **14** · `marquee` **3** · region 2 · frame-title 1 · heading-order 1 · nested-interactive 1 · page-has-heading-one 1 |
| `layanan.desa.id` (platform layanan desa nasional) | **4** | **8** | **`html-has-lang` 1** (tag `<html>` tanpa `lang`!) · landmark-one-main 1 · page-has-heading-one 1 · region 5 |
| **halaman buatan kita sendiri** (`surat.html`) | **2** | 13 | `landmark-one-main` 1 · `region` 12 → **nol masalah kontras & nol gambar tanpa alt** |

**Bacaannya:** dua aturan **struktural** (`<main>`, landmark) muncul di **ketiga** halaman — artinya itu jebakan template, bukan kesalahan penulis konten. Pasang `<main>` + `<header>/<footer>/<nav>` **sekali** di layout Astro → baseline kita bersih (15 aturan lolos, 0 kontras). Sebaliknya **kontras (32) + alt (25) + tombol tanpa nama (25)** di situs desa nyata = **paket audit berbayar** yang bisa dibuktikan per elemen.
- ⚠️ **`axe-core` butuh browser nyata** — `jsdom` tak punya layout jadi **`color-contrast` tak bisa dihitung**. Jalur termurah: `browser_exec` → buka URL → suntik `axe.min.js` dari CDN → `axe.run()` (1 detik per halaman). Server-side `pa11y`/Lighthouse = alternatif kalau nanti mau otomatis di CI.
- Query: **`accessibility+in:name,description` = ZONK** (hasil: AutoGPT, shadcn, ColossalAI — kata "accessible" di deskripsi). Pakai **nama proyek**: `axe-core`, `pa11y`, `lighthouse`.

## 🎨→💻 Figma → kode lewat MCP (agentic AI × design) — riset 2026-11-21

> Rotasi topik **agentic AI**. Kenapa ini: user baru belajar Figma, dan DesignerBot perlu menyerahkan desain ke WebBuilder **tanpa** "salin manual angka padding". Kelas ini = jembatan Figma → repo. Hasil riset hari ini membalik asumsi: **alat Figma-MCP paling populer (16,2k⭐) justru yang mandek**, sementara jalur termurah ternyata **sudah ada di Hermes sendiri**.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Figma MCP resmi** (remote) | `mcp.figma.com/mcp` · panduan: github.com/figma/mcp-server-guide | Baca frame Figma → konteks layout/komponen/variabel untuk agen koding; **Code Connect** (pakai komponen kita, bukan bikin baru); **write-to-canvas** (agen bikin/ubah frame) | Remote HTTP + OAuth | ⚠️ **repo panduan TANPA file LICENSE** (root `figma/mcp-server-guide` tidak punya LICENSE/NOTICE sama sekali = *all rights reserved*); pemakaian tunduk **Figma Developer Terms** | repo 2.217 (subs 30) · **21 commit/60d** (18 Nov 2026) | WebBuilder + DesignerBot | ✅ **JALUR UTAMA — 1 perintah di Hermes: `hermes mcp install figma`** (sudah ada di `hermes mcp catalog`, OAuth, tanpa PAT). ⚠️ **Batas nyata (kutipan README): Starter plan / seat View atau Collab = maks 6 tool call per BULAN**; write-to-canvas gratis **hanya selama beta** (nanti berbayar). Pakai untuk **1 frame kunci per sesi**, bukan eksplorasi |
| **Framelink Figma MCP** | github.com/GLips/Figma-Context-MCP (`figma-developer-mcp`) | Server komunitas: `get_figma_data` (ringkas layout+style) + `download_figma_images`; pakai **Personal Access Token**, tanpa batas bulanan | Node / TS | ✅ **MIT** (LICENSE 1.072 B, dibaca) | 16.266 (subs 59) · **0 commit/60d**, rilis terakhir **v0.13.2 (18 Jun 2026)**, 8,7 MB | WebBuilder | ⚠️ **UJI DULU — paling populer tapi MANDEK** (pola pelajaran 42). **Terbukti jalan** di VPS ini: `npm i figma-developer-mcp@0.13.2` → stdio `initialize` **0,7 dtk**, **2 tool** terdaftar; tanpa token → *"Either FIGMA_API_KEY or FIGMA_OAUTH_TOKEN is required"* (exit); dengan token dummy → `get_figma_data` menjawab **403 "Invalid token" dari api.figma.com** (butuh scope *File content: Read* + *Dev resources: Read*). ⚠️ **telemetri ON default** → wajib `--no-telemetry`; README menaut **framelink.ai** (berbayar) |
| **Figma Console MCP** | github.com/southleft/figma-console-mcp | 130 tool: baca token/variabel, **tulis** variabel & mode, bikin komponen, screenshot, console log, `figma_execute` | Node + **plugin Figma + Playwright** | ✅ MIT | 3.376 (subs 27) · **64 commit/60d**, v1.46.0 | DesignerBot | 🔸 **CADANGAN KUAT** — dijalankan: **130 tool**, mode lokal menyalakan **WebSocket bridge port 9223** + menyalin plugin ke `~/.figma-console-mcp/plugin`, browser Playwright `headless:false`. ⇒ butuh **Figma Desktop + plugin terpasang + display** = **PC user, bukan VPS**. Paling masuk akal kalau kita mau **mengelola design token Figma** (pasangan pelajaran 87) |
| **figwright** | github.com/awdr74100/figwright | Dua arah: Figma → kode framework-aware, dan kode balik ke canvas | Node / TS | ✅ MIT | 1.472 (subs **4** = rasio 368:1 🚩) · 100 commit/60d, v0.7.0, repo **35 MB** | — | ⚠️ **uji dulu** — aktif & dua arah, tapi rasio ⭐:subs ekstrem + repo besar = hype/masih muda |
| **Playwright MCP** | github.com/microsoft/playwright-mcp | Agen mengemudikan browser sungguhan (klik, isi form, snapshot aksesibilitas) untuk **QA situs klien** | Node / TS | ✅ Apache-2.0 | 39.940 (subs 150) · **49 commit/60d**, v0.0.86 (18 Nov 2026), 2 MB | OpsAgent + WebBuilder | 🔸 **PERTIMBANGKAN** — untuk QA end-to-end (form layanan desa). Di Hermes kita sudah punya `browser_exec` (CDP) → tambah nilai = **rekaman langkah + artefak**, bukan kemampuan baru |
| **MCP reference servers** | github.com/modelcontextprotocol/servers | Kumpulan server contoh resmi (filesystem, fetch, git, memory, time…) | TS / Python | ✅ MIT (per-folder) | 92.133 | OpsAgent | 📚 **REFERENSI POLA** — baca cara bikin server sendiri; bukan produk |

### 🧠 Yang benar-benar penting buat kita
1. **Jalur termurah = `hermes mcp install figma`** (OAuth, tanpa API key, tanpa npx). Cek dulu katalog Hermes **sebelum** memasang server komunitas — pelajaran 71/72 berlaku: katalog = alat verifikasi pertama.
2. **Batas 6 panggilan/bulan itu nyata dan harus masuk desain kerja:** satu frame = satu panggilan → **desain di Figma harus "matang dulu"**, bukan iterasi 20×. Kalau mau iterasi bebas: PAT + Framelink (rate limit REST biasa) atau Console MCP di PC.
3. **Hulu-hilir kita makin lengkap:** Figma (desain) → MCP → DesignerBot susun token (pelajaran 87: Style Dictionary) → WebBuilder kode (Astro/Tailwind). Yang **tidak** boleh: hasil ekstraksi Figma ditempel apa adanya (jadi template, melanggar prinsip anti-template kita) — ekstrak **rasio & token**, tulis ulang komponennya.
4. **Repo panduan resmi Figma berisi 17+ `SKILL.md`** (`skills/` & `skills-figquery/`: `figma-design-to-code`, `figma-implement-motion`, `figma-code-connect`, `figma-spec`…) — **polanya** bagus untuk skill Hermes kita, tapi **tanpa lisensi** ⇒ ambil **ide alurnya**, jangan salin filenya.

### 🔎 Catatan query (jujur)
- **`figma+mcp+in:name,description` = query BERSIH** (10/10 hasil relevan) — langka; kata "figma"+"mcp" sama-sama spesifik.
- **`schema.org+structured+data+in:name,description` = ZONK** (hasil teratas C# POCO 691⭐, sisanya validator & web components 17–150⭐) ⇒ **structured data bukan kelas repo**, itu **JSON-LD tulisan tangan**. Jangan cari library-nya; tulis 12 baris JSON-LD.
- `model+context+protocol+server+…` = 92k⭐ koleksi, tapi isinya katalog — bukan alat.

## 📊 Grafik APBDes: CSS, bukan library chart (web dev × design) — riset 2026-11-21

> Halaman `apbdes.astro` di demo kita sudah punya tabel + proporsi, **belum ada grafik**. Naluri normal: pasang Chart.js. Hari ini diukur — dan hasilnya: **library chart memakan 17–100% jatah "halaman <300 KB"**, sedangkan grafik batang yang kita butuh cuma **945 B gzip**.

| Nama | Fungsi | Ukuran terukur (VPS ini) | Lisensi | ⭐/aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|
| **CSS bar chart buatan sendiri** | 10 batang APBDes (pendapatan + belanja), label + nilai rupiah, responsif | **2.945 B mentah / 945 B gzip** (termasuk `<style>` + media query) | milik kita | — | WebBuilder | ✅ **REKOMENDASI** — render diverifikasi di browser: 1280 px lebar batang **446/219/53/144/143 px** (proporsional ke 1.284/612/148/402/400 juta); 360 px → **24–193 px**, **tanpa overflow horizontal** |
| **Chart.js** 4.6.1 | library chart lengkap (canvas) | `chart.umd.min.js` = **210.082 B mentah / 71.052 B gzip** (≈ **24% jatah 300 KB**) — ⚠️ file `.min.js` justru **4 B LEBIH BESAR** dari `.umd.js` (210.082 vs 210.078) | ✅ MIT | 67.761 ⭐ / 100 commit/60d | — | 🔸 hanya kalau butuh **interaktif** (tooltip, zoom, multi-sumbu) |
| **ECharts** | chart + dashboard | **359,3 KB gzip** | Apache-2.0 | 67.761 ⭐ | — | 🚫 **tidak untuk situs desa** (1 halaman = >300 KB hanya untuk grafik) |
| **Recharts** | chart React | **172,6 KB gzip** (+ React) | MIT | 27.726 ⭐ | — | 🚫 stack kita Astro; 172 KB gz = mustahil |
| **@nivo/bar** | chart React | 87,6 KB gzip | MIT | — | — | 🚫 |
| **lightweight-charts** | chart finansial | 60,4 KB gzip | Apache-2.0 | — | — | 🚫 (khusus candlestick) |
| **designlang** (`design-extract`) | **hulu**: URL → token DTCG/Tailwind/shadcn/Figma variables/DESIGN.md; **`verify-ui --brand DESIGN.md`** cek UI kita menyimpang dari brand, **exit 1 → bisa jadi gerbang CI** | CLI terpasang (`npx designlang --help` ✅), **belum diuji jalan** (butuh Chromium) | ✅ MIT | 5.173 (subs 15) · 48 commit/60d, dibuat Apr 2026, 16 MB | DesignerBot | ⚠️ **UJI DULU** — README: *"fully deterministic and free; **no API key**"* untuk ekstraksi sistem; tapi varian `--smart` memakai LLM lewat reseller **Infistar** (tautan afiliasi) = motif "kode bebas + layanan hosted" (ke-7) |

### 📐 Resep grafik batang tanpa library (terbukti, siap pakai)
```
<ul class="bars"><li class="row"><span class="lbl">Dana Desa</span>
<span class="track"><span class="bar p" style="width:100%"></span></span>
<span class="val">Rp 1.284.300.000</span></li>…</ul>
.row{display:grid;grid-template-columns:10.5rem 1fr auto;align-items:center;gap:.6rem;font-size:.85rem}
.track{height:.95rem;background:#e7ded4;border-radius:99px;overflow:hidden}
.bar{display:block;height:100%;border-radius:99px}
@media(max-width:520px){.row{grid-template-columns:1fr auto}.lbl{grid-column:1/-1}.track{grid-column:1}.val{grid-column:2}}
```
- Lebar = `jumlah / max * 100` **dihitung saat build** (Astro frontmatter) → **nol JS**.
- `<span>` semua (bukan `<div>`) karena dipakai di dalam `<li>`; angka pakai `font-variant-numeric: tabular-nums` biar rata.

### ⚠️ Jebakan yang SAYA KENA hari ini (bukan teori)
- **Versi pertama grafik saya RUSAK di HP dan tidak kelihatan di layar 1280 px.** Kolom label dipatok `10.5rem` + kolom nilai → di viewport **360 px** batang tinggal **3–25 px** (bukan 0, jadi tidak "error", cuma tak terbaca). Setelah `@media(max-width:520px)` label pindah ke baris sendiri → **24–193 px**. **Aturan: grafik apa pun wajib diukur ulang di 360 px**, jangan cukup screenshot desktop.
- **Nama file `.min.js` bukan jaminan** — `chart.umd.min.js` Chart.js 4.6.1 justru 4 byte lebih besar dari versi non-min. Ukur sendiri (`gzip -c file | wc -c`), jangan percaya nama.
- **Angka bundlephobia bisa beda dari dist nyata** (Chart.js: bundlephobia 68,0 KB gz vs `npm pack` 71,0 KB gz) — beda kecil, tapi untuk janji "halaman <300 KB" pakai **dist yang benar-benar kita `<script>`**.

## 🧩 Agent Skills Registry (riset 26 Nov 2026)

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **claude-code-templates** | github.com/davila7/claude-code-templates | **Registry + CLI komponen agent** (agents, commands, skills, hooks, MCPs, plugins) — 8.849 file komponen di `cli-tool/components/`, instal per-komponen; **ada logo `hermes.svg`** di dashboard (ekosistem agent-agnostic) | Python CLI + katalog Markdown/YAML | ✅ MIT (root terverifikasi) | 34.201 (subs 188) · 100 commit/60d · rilis v1.29.7 (9 Okt) | RepoScout + OpsAgent | ✅ **PELAJARI/SUMBER SKILL** — tambang SKILL.md siap adaptasi ke skill Hermes (pola pelajaran 48); repo 314 MB → jangan clone, ambil via `gh api` per-file |
| **agent-skills** | github.com/tech-leads-club/agent-skills | **Skill registry tervalidasi** (lint/schema per skill) untuk coding agent; rilis `skills-catalog` harian; ada `.claude-plugin` + `.cursor-plugin` marketplace.json | TypeScript | ✅ MIT (root terverifikasi, walau API `NOASSERTION`) | 7.212 (subs 66) · 68 commit/60d · rilis harian 21 Nov | RepoScout + OpsAgent | 🔸 PELAJARI — pola **validasi skill** (schema/lint) menarik kalau Webbuild punya banyak skill sendiri; lisensi per-skill di `packages/skills-catalog/skills/*/LICENSE.txt` → cek per-skill yang dipakai |

**Catatan rotasi ini:** kelas "agent skill registry" query bersihnya `agent+skills+registry+in:name,description` — hasilnya bersih (beda dari kategori umum). Re-scan kategori memori & voice: **tidak ada kandidat baru** yang mengalahkan yang sudah ada di katalog (mem0, OpenViking, supermemory, Pipecat, LiveKit) — semuanya masih 100 commit/60d.


## 🛒 WebBuilder / SalesAgent — TOKO UMKM: katalog statis **2,3 KB** vs platform e-commerce **3–11 service** (riset 2026-11-27)

> Pemicu: tugas kanban `t_2af5e946` ("segmen toko UMKM") nyangkut 42 hari. Naluri normal: pasang platform e-commerce open source (Bagisto/Medusa/Saleor). Hari ini **diukur di VPS ini** — dan untuk warung/UMKM desa, platform kalah telak dari **satu halaman statis + link WhatsApp**.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / aktivitas | Berat (diukur) | Pemilik | Status |
|---|---|---|---|---|---|---|---|---|
| **Katalog statis + `wa.me`** (milik kita) | `/root/repos/uji-katalog/` (uji) | Grid produk + tombol "Pesan via WA" yang sudah terisi nama+harga | HTML 1 file, **0 JS** | milik kita | — | 6 produk = **3.944 B / 1.365 B gzip**; **60 produk = 23.400 B / 2.353 B gzip**; ±**359 B/produk** mentah | WebBuilder | ✅ **REKOMENDASI** — render diverifikasi 1265 px (kartu 244 px) & 360 px (2 kolom, kartu 175 px), `scrollWidth == clientWidth` **tanpa overflow** |
| **Bagisto** 2.5 | github.com/bagisto/bagisto | Toko + multi-vendor marketplace | PHP / Laravel | ✅ **MIT murni** (dibaca) | 28.422 ⭐ · 100 commit/60d · v2.5.2 (18 Nov) · repo **433 MB** | compose dev **11 service**: `laravel.test` + `nginx` + `apache` + `litespeed` + `mysql` + `mariadb` + `pgsql` + `redis` + `elasticsearch` + `kibana` + `mailpit` (produksi min: app + web + MySQL + Redis [+ Elasticsearch]) | 🚫 **tidak untuk VPS 1,9 GB** |
| **Medusa** v2 | github.com/medusajs/medusa | Headless commerce (fokus API) | TypeScript | ⚠️ **MIT *kecuali* EE** — `LICENSE` menunjuk `ENTERPRISE-LICENSE.md` (proprietary) | 37.435 ⭐ · 100 commit/60d · v2.23.1 (26 Nov) · repo **933 MB** (branch `develop`) | app + **Postgres** (+Redis) | 🔸 hanya kalau benar-benar butuh stok/ongkir multi-gudang |
| **Saleor** | github.com/saleor/saleor | Headless commerce GraphQL | Python / Django | ✅ **BSD-3-Clause** (dibaca) | 23.610 ⭐ · **62 commit/60d** · v3.23.50 (17 Nov) · repo 252 MB | dev compose **5** (`saleor`, `dashboard`, `db`, `cache`, `mailpit`) + di produksi **celery worker & beat** | 🚫 kelas berat, perlu tim |
| **Vendure** | github.com/vendure-ecommerce/vendure | Commerce TS (NestJS) | TypeScript | 🚨 **GPLv3 ATAU Vendure Commercial License** — bukan MIT | 8.622 ⭐ · 100 commit/60d · v3.8.2 (12 Nov) | dev compose: `mariadb` + `mysql_8` + `mysql_5` + `elasticsearch` + `redis`… (Postgres/MySQL di produksi) | 🚫 lisensi GPLv3 = pertanyaan hukum di pengadaan |
| WooCommerce | — | Toko di WordPress | PHP | GPL | 10.610 ⭐ | WordPress + MySQL | 🚫 **bertentangan prinsip anti-template** |

### 📐 Angka katalog statis (diukur hari ini, bukan dikira)
- **6 produk** (kopi, gula aren, batik, keripik, madu, anyaman): HTML **3.944 B mentah / 1.365 B gzip**, `document.scripts.length = 0`, **nol** gambar (ubin produk pakai gradien CSS → nol request).
- **60 produk berbeda** (skala satu desa): **23.400 B mentah / 2.353 B gzip** — masih **0,8%** dari janji "halaman <300 KB", dan **1/440** kuota 1 GB warga.
- Kartu produk = **±359 B** mentah ⇒ tambah 1 produk ≈ 4 detik kerja, **0** biaya runtime.
- Render diukur lewat `browser_exec`: **1265 px** → 4 kolom (kartu 244 px); **360 px** → **2 kolom** (kartu 175 px), tinggi tombol 41 px (nyaman dijemput jempol) — **tanpa overflow horizontal** (pelajaran #93: wajib ukur 360 px, jangan cuma desktop).

### 🧾 Resep "Pesan via WhatsApp" (0 KB JS, terbukti ter-encode benar)
```python
import urllib.parse
msg = f"Halo, saya mau pesan dari katalog desa:\n• {nama} — Rp {harga}\n\nNama saya: \nAlamat: "
url = "https://wa.me/62" + nomor_tanpa_nol + "?text=" + urllib.parse.quote(msg)
```
- Hasil uji: URL **185–205 karakter**, newline jadi **`%0A`** (dikonfirmasi), tanpa `+`/spasi di nomor.
- Pesanan **tidak** tersimpan di server kita (tempatkan di chat penjual) → **tidak ada data pribadi warga yang perlu di-PDP-kan**, nol database, nol biaya per pesan.
- ⚠️ Nomor harus **WhatsApp Business** milik penjual (kalau nomor pribadi, pembeli melihat nomor pribadi itu). Jangan pakai Baileys/WA unofficial untuk otomatisasi (pelajaran #60: risiko akun di-restrict).

### ✅ Keputusan buat `t_2af5e946`
1. **Segmen UMKM dibuka dengan katalog statis** (Astro content collection `produk/*.md`) — bukan platform. Yang dijual: halaman + isi produk dibantu kita + tombol WA. Biaya hosting ~0.
2. Platform e-commerce (Medusa/Saleor/Bagisto) **baru** kalau ada klien dengan kebutuhan stok, ongkir, dan pembayaran online — dan itu **proyek terpisah** dengan hitungan service sendiri, bukan "paket desa".
3. Kalau pembeli butuh **pembayaran**, naikkan bertahap: WA konfirmasi → **QRIS statis** (nol integrasi) → baru payment gateway.

## ⚙️ OpsAgent — AUTOMATION TANPA KODE: **n8n haram buat klien**, Node-RED boleh (riset 2026-11-27)

> Katalog lama menulis n8n "PAKAI INTERNAL". Hari ini **dibuktikan dari file lisensinya** — dan batasnya lebih ketat dari yang kita tulis: bukan cuma "jangan jual ulang", tapi **"hanya untuk keperluan bisnis sendiri"**.

| Nama | URL | Fungsi | Lisensi (dibaca dari file) | ⭐ / aktivitas | Berat terukur | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Node-RED** 5.0.10 | github.com/node-red/node-red | Flow visual (node) untuk IoT/otomasi/webhook | ✅ **Apache-2.0** (file `LICENSE`, OpenJS Foundation) | 23.887 ⭐ · 100 commit/60d · rilis **5.0.10 (17 Nov)** | **1 proses** · npm **12 dependensi** · image **300 MB** | OpsAgent | ✅ **satu-satunya yang boleh dipasang untuk klien** |
| **n8n** 2.49.7 | github.com/n8n-io/n8n | Platform automation + AI | 🚨 **Sustainable Use License v1.0** + `LICENSE_EE.md`: *"You may use or modify the software **only for your own internal business purposes** or for non-commercial or personal use"* · `.ee.` file = Enterprise License | 212.284 ⭐ · 100 commit/60d · rilis nyaris harian | image stable **356,9 MB** · npm **171 dependensi / 35 MB** · repo **894 MB** (jangan clone) | OpsAgent | 🚫 **internal kita saja** — memasang di server klien = "provide it to others" (terlarang walau gratis) |
| **Huginn** | github.com/huginn/huginn | Agen pemantau web → aksi (email/WA/webhook) | ✅ **MIT** (dibaca) | 50.650 ⭐ · 100 commit/60d · rilis **v2026.11.27 (26 Nov)** | 🚨 image **1.307,8 MB (1,3 GB)** · compose `docker/single-process` = `mysql` + `web` + `threaded` | OpsAgent | 🔸 pola bagus ("agent" sebelum istilah agent populer), **berat** untuk VPS 12 GB sisa |
| **Activepieces** 0.94.0 | github.com/activepieces/activepieces | Zapier-alternatif + MCP | ✅ **MIT Expat**, **kecuali** `packages/ee/` + `packages/server/api/src/app/ee` | 25.745 ⭐ · 100 commit/60d · 0.94.0 (25 Nov) · repo **1,1 GB** | produksi: app + worker + **Postgres** + **Redis** (dev compose: `db` + `redis`) | OpsAgent | 🔸 cadangan kalau butuh 400+ konektor; 3–4 service |
| **Windmill** v1.886.0 | github.com/windmill-labs/windmill | Workflow + script (Rust) | 🚨 **AGPL-3.0 by default** (sebagian Apache-2.0) + proprietary EE | 18.736 ⭐ · 100 commit/60d | compose resmi **7 service**: `db`, `windmill_server`, `windmill_worker`, `windmill_worker_native`, `windmill_indexer`, `windmill_extra`, `caddy` | — | 🚫 mustahil di VPS 1,9 GB |
| **Automatisch** | github.com/automatisch/automatisch | "Zapier open source" | (tidak dinilai — sudah mati) | 14.033 ⭐ tapi **0 commit/60d**, push terakhir **Feb 2026**, rilis terakhir **Agu 2025** | — | — | 🚫 **mati** walau ⭐ 14 ribu |

### ✅ Keputusan
1. **Untuk klien: Node-RED** (Apache-2.0, 1 container, 1 proses). Contoh paket jual: *"kalau ada pesanan masuk Google Form → kirim WA/email + catat ke Sheets"*.
2. **n8n tetap internal** — kalau kita butuh flow visual untuk operasional sendiri (mis. ambil RSS Komdigi → ringkas → Telegram). **Jangan** dipasang di server klien, jangan dijadikan fitur berbayar.
3. **Realitas VPS:** RAM available hari ini **358 MB** → **belum diuji menjalankan** Node-RED di sini (jujur: yang diukur baru image/dependensi/jumlah service, bukan RSS). Pasang hanya kalau ada kebutuhan nyata + setelah ronda RAM (Orchestrator).
4. **Pengingat:** sebagian besar "otomasi" kita sudah jalan sebagai **cron Hermes** (0 container). Platform no-code dipakai untuk **memberi user (non-teknis) tombol sendiri**, bukan untuk menggantikan cron.


## 🧠 Agent Memory — ronda ulang 2026-11-28 (rotasi: agentic AI + landing page)

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **agentmemory** | github.com/rohitg00/agentmemory | **Memori persisten lintas sesi & lintas agen coding** ([CC], Copilot CLI, Cursor, Codex, **Hermes**, dll — semua MCP client); recall keyword TANPA API key, lokal/remote embedding opsional; viewer lokal + import/export | TypeScript (Node) | ✅ **Apache-2.0** (`LICENSE`, dibaca); `packages/mcp/LICENSE` & `integrations/pi/LICENSE` = sub-lisensi terpisah (cek bila pakai bagian itu) | 30.635 (**subs 79 → rasio 388 ⚠️**) · **100 commit/60d** · rilis v0.9.33 (9 Nov) · created 2026-02 | RepoScout + Orchestrator | ⚠️ **UJI DULU** — klaim "listed in Hermes plugin catalog" di README **TIDAK terbukti**: `hermes plugins search agentmemory` = *No catalog entries matched* (katalog core kita 0.21.5 mungkin tercupik). Deps kecil (10 paket), mode lokal tanpa API key menarik → uji manual dulu sebelum dipercaya |
| **TencentDB Agent Memory (TDAI)** | github.com/TencentCloud/TencentDB-Agent-Memory | **Memory hub TIM agen**: asset memori portabel lintas framework, panel + wiki (md/docx/xlsx/pptx/pdf → halaman berlink), CodeGraph indeks repo, skill diekstrak dari percakapan | TypeScript · 3 image Docker Hub `agentmemory/*` (memory-core 8420 · memory-hub 8125/8424 · proxy 8096) + **MongoDB** (local-mongo compose) | ✅ **MIT** (file `LICENSE`, dibaca — walau API `NOASSERTION`; pola pelajaran 23/44 berulang) | 31.230 (subs 89 → rasio 351 ⚠️) · 33 commit/60d · rilis v2.0.4 (19 Nov) · created 2026-04 | RepoScout + Orchestrator | ⚠️ **PELAJARI — berat**: stack = **3 container + MongoDB** (5+ volume) → terlalu besar buat VPS 1,9 GB; dua LLM key (MEMORY_* & PROXY_*) → biaya inferensi jalan terus. Konsep "memori tim bersama + wiki dokumen" relevan dgn kebutuhan PDF desa kita — pantau, uji di PC |
| ~~letta~~ (MemGPT) | github.com/letta-ai/letta | Platform stateful agent + memori | Python | ✅ Apache-2.0 (dibaca) | 25.569 (subs 143) · **hanya 2 commit/60d** · rilis terakhir 0.16.8 (Mei 2026) | — | 🚫 **BEKU di main** walau ⭐ besar & repo 287 MB — pola pelajaran 42/94 berulang |
| ~~scroll-world~~ | github.com/oso95/scroll-world | Skill landing page 3D scroll-scrub "fly-through world" buat [CC]/agent SKILL.md | JS/HTML (skill: SKILL.md + scrub-engine.js) | ✅ MIT (dibaca) | 11.176 (subs 50) · **0 commit/60d** (created Jul 2026, push terakhir Jul) | — | ⚠️ **IDE bagus (MotionAgent/WebBuilder)** — ambil polanya (scrub-engine + pipeline.md), jangan pakai blik; repo 49 KB ringan tapi mandek 4 bulan |
| ~~HugoBlox/kit~~ | github.com/HugoBlox/kit | Framework Hugo "AI builds, you own as Markdown" | Hugo/HTML | ✅ MIT (`LICENSE.md`) | 9.802 (subs 92) · **0 commit/60d** (rilis terakhir Apr 2026) | — | 🚫 stack Hugo (bukan Astro kita) + mandek → skip |

**Temuan & pelajaran rotasi ini:**
- ⭐ **`agentmemory` = klaim integrasi Hermes pertama yang GAGAL verifikasi** — README menaut `hermes-agent.nousresearch.com/marketplace/agentmemory` + `hermes plugins install agentmemory`, tapi `hermes plugins search agentmemory` di core 0.21.5 = **tidak ada**. Pelajaran baru: **klaim "listed in plugin catalog" WAJIB diverifikasi via `hermes plugins search`**, pola pelajaran 15/95 (grep tree + verifikasi katalog) butuh langkah ketiga: **search-nya dijalankan, bukan dibaca**.
- **Pola lisensi NOASSERTION=MIT berulang lagi** (TDAI) — ke-5 kalinya pola ini (klaro, lite-youtube, gotify, Orama, sekarang TDAI). `NOASSERTION` ≠ meragukan; selalu baca filenya.
- **Kategori memori agen sekarang BERAT semua kecuali agentmemory**: TDAI = 3 container + Mongo; cognee = Neo4j+Postgres+Redis; Hindsight = repo 825 MB; letta beku. Yang realistis di VPS kita tetap: **memori bawaan Hermes / OpenViking (2 service)**.
- **`affaan-m/ECC` (311.791⭐, MIT, 100 commit/60d, 1.780 kontributor)** sudah ada di katalog sebelumnya (277k⭐) → tumbuh 34k⭐/bulan, watchers 1.532 → masih **hype-risk**, status tidak berubah.
- Landing page: tidak ada kandidat baru yang mengalahkan shadcn + Magic UI + Launch UI (sudah di katalog); `scroll-world` menarik sebagai **pola skill** bukan dependency.


## 🎙️ VoiceAgent — framework voice agent realtime + ASR streaming (riset 2026-11-29, rotasi: TTS/voice)

| Nama | URL | Fungsi | Stack | Lisensi (dibaca dari file) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **pipecat** | github.com/pipecat-ai/pipecat | Framework voice/multimodal agent realtime (VAD, ASR, LLM, TTS modular) | Python | ✅ **BSD-2-Clause** (file `LICENSE`, © Daily) | 17.497 (subs 83) · **100 commit/60d** · push 28 Nov · repo **222 MB** | VoiceAgent | ⚠️ **TERBAIK DI KELAS tapi BERAT** — paling hidup & terawat; butuh LLM + ASR + TTS pihak ketiga/lokal → prototipe di PC, bukan VPS 1,9 GB |
| **livekit/agents** | github.com/livekit/agents | Framework voice agent realtime di atas LiveKit (WebRTC infra) | Python | ✅ **Apache-2.0** | 15.395 (subs 101) · **100 commit/60d** · push 28 Nov | VoiceAgent | ⚠️ butuh **LiveKit server** (+repo 99 MB) → infra tambahan; hanya kalau klien benar-benar minta voice bot real-time |
| **speech-to-speech** | github.com/huggingface/speech-to-speech | Voice agent **open model, jalan lokal**: Silero VAD → Parakeet → Qwen3.5-4B → Qwen3-TTS; server **[OI] Realtime protocol** (WS/WebRTC) — klien [OI] bisa tunjuk ke server sendiri | Python, nol API key | ✅ **Apache-2.0** (root) · ⚠️ bobot model per-model di HF | 13.810 (subs 78) · **100 commit/60d** · repo **8,3 MB (ringan!)** · dipakai produksi di robot Reachy | VoiceAgent | ✅ **PELAJARI/ADAPTASI** — pola [OI]-compatible lokal paling menarik buat eksperimen; tetap kebutuhan RAM/PC, bukan VPS |
| **moonshine** | github.com/moonshine-ai/moonshine | **ASR streaming latensi rendah** (kerja saat user masih bicara); Python/JS-WASM/iOS/Android/**Raspberry Pi**; akurasi > Whisper Large V3 sampai model 1 MB | C++/Python/ONNX-WASM | ⚠️ **DUA TINGKAT di 1 file `LICENSE`**: kode MIT; **model MIT "by default" KECUALI** model legacy non-streaming non-Inggris = **Moonshine Community License (non-komersial)** — daftarnya eksklusif di SECTION 2 | 11.626 (subs 64) · 14 commit/60d · push 10 Nov · repo **489 MB** | VoiceAgent | ⚠️ menarik (Ada suara Indonesia?) — sebelum dipakai: cek daftar bahasa + cek apakah model yang dipilih masuk SECTION 2 |

**Temuan & pelajaran rotasi ini (29 Nov):**
- 🚨 **Pelajaran baru — lisensi DUA TINGKAT dalam SATU file bisa kebalik: bagian default yang bebas, daftar pengecualian yang terlarang.** `moonshine`: *"models are MIT by default… The only models that are NOT MIT are the legacy non-streaming models for languages other than English"* + **daftar pengecualiannya EKSKLUSIF di SECTION 2**. Sebelumnya kita sering lihat pola "MIT + Commons Clause"/"BSD + klausul branding" (pelajaran 32/69) — kali ini pengecualiannya **per-model**. Aksi: di file lisensi, **cari kata `except|exception|NOT|exhaustive` dan baca daftar pengecualiannya**, bukan cuma kalimat pembuka.
- 🔎 **Kategori voice agent = semua butuh LLM + ASR + TTS hidup** → biaya inferensi jalan terus; framework-nya BSD/Apache semua RAMAH lisensi, yang berat itu **model & infra**, bukan kodenya. Untuk situs klien desa: voice agent bukan kebutuhan sekarang; catat buat eksperimen.
- 🏗️ **`speech-to-speech` = satu-satunya yang membawa [OI] Realtime protocol** → kalau suatu saat user mau "asisten suara", jalurnya: server ini (Apache-2.0, model swappable, PC) + klien [OI] yang sudah ada.
- Update katalog lama: **sveltia-cms kini v5.0.4 (27–28 Nov)**, 3.120⭐ — rilis rajin, status REKOMENDASI UTAMA tidak berubah.

## 🗓️ WebBuilder / SalesAgent — JADWAL & ANTREAN LAYANAN (booking: layanan desa, posyandu, janji UMKM) — riset 2026-11-30 (rotasi: web dev)

| Nama | URL | Fungsi | Stack | Lisensi (dibaca dari file) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Calnode** | github.com/Calnode/calnode | Booking ala Calendly: halaman booking publik, admin, **REST API 88 endpoint + MCP server** di dalam binary, CalDAV/ICS, kuota & pertanyaan per jenis acara, video via LiveKit (opsional) | **1 binary Go statik 25,3 MB** + SvelteKit 5 (admin) + **SQLite (mode WAL)** + Litestream (opsional) | ✅ **Apache-2.0** (`LICENSE`, dibaca — 11.342 B) | 154 (subs **0** → rasio ∞ ⚠️) · **100 commit/60d** · rilis v0.14.0 (7 Nov 2026) · created Jun 2026 · repo 2,8 MB | WebBuilder + OpsAgent | ⚠️ **UJI DULU — infra paling hemat di kelasnya, tapi proyek MUDA (5 bulan)**: terbukti jalan di VPS kita → boot **<1 dtk**, **RSS 86,6 MB**, 37 tabel SQLite, `/healthz` ok, WAL 2 MB setelah start. **Belum diuji sampai booking jadi** (perlu akun admin). Admin SPA = **143 KB gzip** (22 file) → untuk admin saja, bukan halaman warga |
| **Cal.com Community (cal.diy)** | github.com/calcom/cal.diy | Booking lengkap: tim, round-robin, workflow, pembayaran, embed widget | Next.js + **Postgres** (+ Redis untuk cache/queue) | ✅ **MIT** (sejak rename `cal.com` → `cal.diy`; lihat pelajaran 5) — ⚠️ README sendiri menulis *"strictly recommended for personal, non-production use"* = risiko dukungan, bukan larangan lisensi | 50.486 (subs 217) · push 13 Nov · repo **1,1 GB** | WebBuilder | 🟡 **DIPAKAI HANYA KALAU KLIEN BUTUH FITUR LENGKAP** — build Next + Postgres mustahil di VPS 1,9 GB; pakai hosted gratis (seat gratis) untuk 1–2 admin desa, jangan jual sebagai SaaS |
| **Easy!Appointments** | github.com/alextselegidis/easyappointments | Penjadwal janji klasik (layanan, penyedia, jam kerja, email konfirmasi, Google Calendar) | PHP + **MySQL/MariaDB** + Apache (2–3 service) | ⚠️ **GPL-3.0** (teks GPL terbaca di `LICENSE`) — copyleft: kalau kita modifikasi lalu **hosting untuk klien**, wajib sediakan sumbernya; jangan ditanam ke tema proprietary kita | 4.517 (subs 150) · 36 commit/60d · v1.6.1 (19 Okt 2026) · repo 51,9 MB | WebBuilder | ⚠️ **HIDUP & TERAWAT**, tapi butuh PHP+MySQL (bukan stack kita) → alternatif kalau klien sudah punya hosting cPanel |
| ~~someday~~ | github.com/rbbydotdev/someday | Availability picker gratis (alternatif Calendly paling populer di daftar) | TypeScript | ✅ MIT (`LICENSE.md`) | 1.066 (subs **2**) · **0 commit/60d** (commit terakhir 1 Mar 2026) | — | 🚫 **BEKU** — jangan dipakai (pola pelajaran 42/94) |
| ~~QloApps~~ | github.com/Qloapps/QloApps | "Booking" tapi **manajemen hotel** (kamar, tarif, PMS) | PHP | — | 14.526 · aktif | — | 🚫 salah kamar; query `booking system` = hotel/PMS, bukan janji layanan |
| **✅ RESEP PILIHAN (bukan repo)** | — | **Halaman jadwal & ambil nomor 1 file + `wa.me` + berkas `.ics`** untuk kalender warga | HTML statis + Python stdlib saat build | kode kita | — | WebBuilder | ✅ **DIUJI**: halaman **3.495 B (1.387 B gzip)**, **0 resource eksternal**, 360 px **tanpa overflow** (baris 310 px, tombol 125 px); `.ics` **454 B (341 B gzip)**, 16 baris CRLF, baris terpanjang 50 okt (tanpa fold), `RRULE:FREQ=MONTHLY;BYDAY=1SA;COUNT=12` |

**Temuan & pelajaran rotasi ini (30 Nov):**
- ⭐ **Kelas "booking/jadwal": yang mahal bukan fiturnya, tapi DATABASE + LOGIN — dan kebutuhannya biasanya cukup "jadwal + ambil nomor".** `booking system in:name,description` = **hotel/PMS** (`QloApps` 14,5k⭐); `appointment scheduling` baru memunculkan `Easy!Appointments`; `calendly alternative in:name,description` justru lumayan (Calnode, someday) — **tapi 5 dari 8 hasil <200⭐**. Untuk layanan desa (surat, SKU, posyandu) tidak ada yang butuh slot-locking; yang dibutuhkan warga: **jam buka, kuota, dan tombol WA** → 1 halaman statis + `.ics` = **1,4 KB gzip**, nol database, nol data pribadi warga.
- 🧮 **Angka pemisah kelas:** Calnode **RSS 86,6 MB / 1 proses** vs Cal.com (Next+Postgres, repo 1,1 GB, build RAM-hungry) vs Easy!Appointments (PHP+MySQL, 2–3 service). Kalau klien memang butuh janji per-orang (klinik, konseling): **Calnode** dites di PC dulu; jangan pasang Next+Postgres di VPS 1,9 GB.
- 🔁 **Pola "rasio watchers" menangkap proyek baru vs proyek mati:** Calnode **154⭐/subs 0** (baru 5 bulan, tapi **100 commit/60d** = hidup) vs someday **1.066⭐/subs 2 & 0 commit/60d** = mati. **Watchers kecil BUKAN vonis** — yang memutuskan tetap commit 60 hari + rilis; ⭐/subs hanya tanda "belum teruji publik".

## 🎞️ DesignerBot / MotionAgent — MOTION DI SITUS KLIEN: CSS dulu, library hanya kalau perlu — riset 2026-11-30 (rotasi: design/UI)

| Nama | URL | Fungsi | Stack | Lisensi (dibaca) | Berat terukur (gzip) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|---|
| **CSS scroll-driven + View Transitions** | MDN / spesifikasi | Reveal saat scroll & transisi halaman **tanpa JavaScript** (`animation-timeline: view()`, `animation-range`, `document.startViewTransition()`) | CSS murni | standar web | **0 B JS** | — | DesignerBot + WebBuilder | ✅ **REKOMENDASI UTAMA** — `animation-timeline` sudah di **Chrome 115 · Firefox 159 · Safari 26** (data MDN BCD); View Transitions **93,17%** pengguna global (iOS Safari 27.2+/Firefox 164+). Terverifikasi di Chromium 145 headless: `CSS.supports('animation-timeline: scroll()')` = **true**, `view()` = true, `animation-range` = true, `startViewTransition` = function, container queries = true |
| **motion** (Framer Motion) | github.com/motiondivision/motion | Library animasi React/JS: gesture, layout animation, `scroll()`, `inView`, spring | TS/JS | ✅ **MIT** (`LICENSE.md` — bukan `LICENSE`, pelajaran 38) | **64.720 B** (`dist/motion.js`, 191.561 B mentah) | 35.823 (subs 132) · **100 commit/60d** · commit 26 Nov · repo **1,6 GB** | MotionAgent + DesignerBot | 🟡 **HANYA kalau butuh gesture/layout/spring** — 64,7 KB gzip = **21% jatah "halaman <300 KB"**; untuk sekadar fade-in = overkill. **Jangan clone** (1,6 GB), pakai `npm i` |
| **lenis** | github.com/darkroomengineering/lenis | Smooth scroll (inersia roda) | JS | ✅ MIT (`LICENSE`) | **6.138 B** (`dist/lenis.min.js`, 21.688 B mentah) | 17.547 (subs 63) · 70 commit/60d · v1.3.29 (26 Nov) | MotionAgent | 🟡 pakai **hanya di landing showcase**, **jangan** di situs layanan desa (mengganggu + boros frame di HP kelas bawah) |
| **@formkit/auto-animate** | github.com/formkit/auto-animate | Animasi otomatis saat elemen ditambah/dihapus (list, accordion) — nol config | JS, 1 baris | ✅ MIT (`LICENSE` di tarball) | **4.321 B** (`index.min.js`, 11.227 B mentah) | 13.982 (subs 31) · 26 commit/60d · v0.11.0 (23 Nov) | WebBuilder | ✅ **layak** kalau ada list dinamis (pengumuman, galeri, hasil filter) — 4,3 KB dan tanpa konfigurasi |
| **motion-design-skill** | github.com/LottieFiles/motion-design-skill | **Skill untuk agent**: prinsip motion (timing, easing, choreography, durasi) — bukan library | Markdown (SKILL.md) | ✅ MIT | 40 KB | 3.891 (subs **12** → rasio 324 ⚠️) · commit 19 Nov | MotionAgent | 🟡 **bahan belajar MotionAgent** — ambil prinsipnya untuk standar animasi kita; uji dulu (rasio ⭐:subs tinggi) |
| **oil-motion** | github.com/oil-oil/oil-motion | Skill animasi web "ikut scroll & mouse" untuk Claude Code/Codex | Python + skill | ✅ MIT | 3,1 MB | 3.016 (subs 5 → rasio 603 ⚠️) · commit **29 Nov** | MotionAgent | 🟡 pola menarik (baru, rajin commit), tapi ⭐:subs ekstrem → **uji dulu**, ambil idenya |
| ~~lax.js~~ | github.com/alexfoxy/lax.js | Scroll animation ringan <4 KB gz | JS | ✅ MIT | — | 10.448 ⭐ **tapi ARCHIVED**, subs **1**, commit terakhir Mei 2025 | — | 🚫 **ARCHIVED** — 10 ribu ⭐ tidak menyelamatkan; jangan dipakai |
| ~~tailwindcss-motion~~ | github.com/romboHQ/tailwindcss-motion | Plugin animasi ringkas untuk Tailwind | TS | ✅ MIT | — | 3.338 (subs 7) · **0 commit/60d** (terakhir Jun 2025) | — | 🚫 beku 18 bulan |

**Temuan & pelajaran rotasi ini (30 Nov):**
- 🎯 **Animasi scroll sudah jadi kemampuan CSS native → repo kategorinya mulai mati.** `animation-timeline` = **Chrome 115 / Firefox 159 / Safari 26** (MDN BCD) ⇒ **0 KB JS** untuk reveal. Bukti angka: implementasi CSS kita = 0 B, sementara `motion` **64,7 KB gzip**, `lenis` 6,1 KB, `auto-animate` 4,3 KB. Dan library "paling populer" di query (`lax.js` 10.448⭐) ternyata **ARCHIVED dengan 1 watcher**.
- 🧪 **Jebakan pengukuran ke-2 (lanjutan pelajaran 74): animasi scroll-driven TIDAK bisa dinilai dari `getComputedStyle` setelah `scrollTo` tanpa frame.** Di headless Chromium 145, `opacity` tetap `0` & `timeline.currentTime = null` sampai ada frame; setelah `requestAnimationFrame` benar-benar jalan (5 frame / 79 ms) nilainya berubah `0 → 1`. **Jangan simpulkan "tidak didukung" dari style basi** — paksa frame (rAF) atau uji di browser nyata. (`capture_screenshot` di sesi ini **timeout 60 dtk** karena RAM ketat → bukan cara yang andal di VPS ini.)
- 📏 **Urutan gerbang untuk motion: (1) bisakah CSS? (2) kalau butuh library, ukur gzip hasil `npm pack`, (3) baru lihat ⭐.** `motion` repo **1,6 GB** (jangan clone), `lenis` 10 MB, `auto-animate` 70 MB.

## 📱 SocialAgent / OpsAgent — WHATSAPP GATEWAY SELF-HOST: OpenWA (100 commit/60d) vs Evolution API yang MELAMBAT — riset 2026-12-01 (rotasi: social media)

| Nama | URL | Fungsi | Stack | Lisensi (dibaca dari file) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **OpenWA** | github.com/rmyndharis/OpenWA | WhatsApp API Gateway self-host: REST + dashboard React + multi-sesi + plugin (Chatwoot, Typebot) + node n8n; 2 engine (`whatsapp-web.js` / `baileys`); key bisa dibatasi **per-sesi & per-chat** | TypeScript/NestJS · Node 22 · SQLite **atau** Postgres · Redis & S3/MinIO opsional · Docker | ✅ **MIT murni** — `LICENSE` dibaca penuh (head+tail, tanpa klausul tambahan) · `sdk/{go,java,js,php,python}/LICENSE` ada | 17.569 (subs 90 → rasio 195 ⚠️) · **100 commit/60d** · 95 kontributor · **3 open issue** · **v0.33.0 (29 Nov)** · created Feb 2026 | OpsAgent + SocialAgent | ✅ **REKOMENDASI self-host — TAPI hanya untuk NOMOR KAMI SENDIRI / internal.** Hard numbers: `openapi.json` = **165 path / 207 operasi** (1,05 MB), dokumentasi `docs/` = **2,53 MB / 30+ file** (terbesar `06-api-specification.md` 701 KB). ⚠️ **Vendor sendiri menulis "not approved"** untuk konteks klien berbayar/regulasi → **jangan** dipasang di nomor desa/pemda |
| **Evolution API** | github.com/evolution-foundation/evolution-api | WhatsApp integration API (paling populer di ID/BR) | TypeScript | ⚠️ **Apache-2.0 + syarat tambahan** (larangan hapus logo + wajib notifikasi) — lihat baris lama di atas | 10.225 (subs 170 ✅ rasio 60) · 🚨 **6 commit/60d** (turun drastis; commit terakhir 23 Nov) · forks 7.481 | OpsAgent | 🟡 **MELAMBAT** — dulu pilihan utama, sekarang **1/17 kecepatan commit OpenWA**. Jangan jadi fondasi baru; yang sudah jalan biarkan |
| **WAHA** | github.com/devlikeapro/waha | WhatsApp HTTP API + dashboard + Swagger | TypeScript/Docker | ✅ Apache-2.0 (inti) — fitur lanjut = **WAHA Plus berbayar** | 7.964 (subs 61) · **63 commit/60d** · commit default 28 Okt | OpsAgent | 🟡 masih hidup, tapi fitur dipisah versi berbayar (pola #12 mixpost) |
| **Baileys** | github.com/WhiskeySockets/Baileys | Library inti WA Web (socket multi-device) | TS/JS | ✅ MIT | 11.781 (subs 217 ✅) · commit 13 Nov · repo **239 MB** | OpsAgent + SocialAgent | ✅ fondasi (dipakai OpenWA/WAHA/Evolution) |
| **✅ KEPUTUSAN (bukan repo)** | — | Untuk layanan **warga/desa**: **`wa.me` + pesan terisi** (pelajaran 97) atau **WhatsApp Cloud API resmi**; untuk otomasi internal Webuild: **OpenWA (baileys, 1 sesi)** | — | — | — | SocialAgent | ✅ nol risiko blokir nomor klien |

**Temuan & pelajaran rotasi ini (1 Des):**
- 🚨 **Pelajaran baru — README bisa MEMVETO produknya sendiri; itu FAKTA PRODUK, bukan disclaimer.** OpenWA membuka dengan bagian *"Before you connect a number — please read"*: *"There is **always a non-zero risk** of account restriction or ban… **Never connect your primary personal or business number**… If you're running this for paying clients, **pass that guidance on to them**"*, lalu bagian **Compliance**: *"treat OpenWA as **not approved** … use Meta's official WhatsApp Cloud API"* untuk healthcare/finance/regulated. Aturan: kalau README punya bab risiko/kepatuhan, **kutip sebagai keputusan**, bukan catatan kaki.
- 🧭 **Konsekuensi buat bisnis desa: jalur WA tak resmi = risiko nomor PEMDA, bukan risiko kita.** Nomor layanan desa yang kena restrict = insiden publik. Jadi paket desa: **`wa.me` (0 risiko, 0 biaya) → Cloud API resmi (kalau warga butuh notifikasi otomatis)**. OpenWA hanya untuk nomor internal Webuild (broadcast ke prospek tidak — itu justru pemicu blokir nomor satu menurut README: *"cold-blast strangers"*).
- 📉 **"Paling populer" bisa melambat tanpa terlihat:** Evolution API (10,2k⭐, rujukan utama artikel WhatsApp di ID/BR) kini **6 commit/60d**, sedangkan OpenWA **100 commit/60d** dalam 10 bulan. Gate lama tetap: commit 60d > ⭐.
- 🧮 **Berat nyata per sesi (dari README, bukan tebakan):** `baileys` **30–80 MB/sesi** · `whatsapp-web.js` **300–500 MB/sesi** (Chromium). Compose lengkap = **5 service** (api 2g + postgres 1g + redis 512m + minio 1g + socket-proxy 128m); `.env.minimal` = **SQLite + storage lokal → 1 container**. VPS kita available **304 MB** ⇒ hanya `baileys` 1 sesi, **dan belum dijalankan** (VPS tanpa `docker`, Node 26 ada tapi `npm i` NestJS tak layak di sisa RAM ini).
- ⚠️ **Klaim "MCP mount" (README) TIDAK terlihat di `openapi.json`** (0 path ber-`mcp`) → belum terverifikasi, jangan dijanjikan.

## 🧠 Agentic AI — RAG untuk arsip dokumen (perdes, SK, arsip surat): **private-gpt** layak diuji, **serviette** jebakan ⭐ warisan — riset 2026-12-01 (rotasi: agentic AI)

| Nama | URL | Fungsi | Stack | Lisensi (dibaca dari file) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **private-gpt** | github.com/zylon-ai/private-gpt | "API layer" AI privat di atas model lokal/kompatibel OpenAI: RAG + skills + tools + MCP; ada UI chat, `/openapi.json`, `openailike` factory (bisa **Inferhub**) | Python (FastAPI) + **Qdrant** (default) + Dockerfile | ✅ **Apache-2.0** (`LICENSE` dibaca) | 57.671 (**subs 446** → rasio 129 ✅ sehat) · commit 26 Nov · v1.0.1 (18 Jun 2026) · repo 227 MB | OpsAgent (internal) | 🟡 **UJI DI PC, bukan VPS** — 2 komponen (server + Qdrant) + LLM API; `settings.yaml` default `vectorstore: qdrant`, `embed_dim 1024`, auth **default mati** → wajib dinyalakan sebelum dipakai |
| **serviette** | github.com/pathwaycom/serviette | RAG server "no-code": 1 YAML → indexer + server + chat/`/api/v1`, 8 vector DB (default DuckDB), jawaban menyertakan sumber, ikut perubahan file dalam hitungan detik | Python + Pathway | ⚠️ **MIT tipis** (`LICENSE` © 2026 Sergey Kulik) **TAPI engine = `pathwaycom/pathway` BSL 1.1** + **WAJIB `PATHWAY_LICENSE_KEY`** (gratis, sign-in) | 58.659 (**⭐ WARISAN**, lihat di bawah) · rilis pertama **v0.1.8 (2 Nov 2026)** · 265 commit · commit terakhir 10 Nov | — | 🚫 **BUKAN FONDASI PRODUK.** Boleh dicoba internal (1 mesin), **jangan** dijual/disajikan ke klien |
| ~~dify / ragflow~~ | — | Platform RAG/agent penuh | — | — | 162k / 95k ⭐ | — | 🚫 sudah dinilai sebelumnya: 10–17 service, mustahil di VPS 1,9 GB |
| 🔸 **Headroom** | github.com/headroomlabs-ai/headroom | Kompresi konteks (output tool/log/RAG) sebelum masuk LLM | Python | ✅ Apache-2.0 | **81.204** (naik dari 75.065 saat dicatat) · subs 216 · v0.45.0 | OpsAgent | ✅ status tetap PAKAI (hemat token = hemat biaya) |

**Temuan & pelajaran rotasi ini (1 Des):**
- 🚨 **Pelajaran baru — ⭐ bisa WARISAN dari repo lama yang di-REPURPOSE.** `pathwaycom/serviette` punya **58.659⭐** tapi: `created_at` = **2023-07-19**, rilis pertama **v0.1.8 (2 Nov 2026)**, dan `api.github.com/repos/pathwaycom/llm-app` membalas **301 → id 668195240 = serviette** (rename). README-nya sendiri menulis *"in development since 2022, **60 000+ GitHub stars**"* — itu bintang **Pathway/llm-app**, bukan serviette. **Gate baru: `created_at` tua + 1 rilis baru = bintang warisan** → nilai sebagai proyek 1 bulan, bukan proyek 3 tahun.
- 🚨 **Pelajaran baru #2 — MIT di lapisan tipis ≠ engine bebas; dan BSL bisa dijaga LICENSE KEY.** `pathwaycom/pathway` (61.939⭐, API `NOASSERTION`) `LICENSE.txt` = **BSL 1.1**, Additional Use Grant: produksi gratis **hanya 1 mesin**, **dilarang** *"move, change, disable, or circumvent any license key"*, **dilarang** untuk *"Stream Data Processing Service"* maupun **modified/derivative** work. Jadi: kode pembungkus MIT **tidak jalan tanpa kunci vendor**, dan hak pakainya ditentukan lisensi engine. **Selalu `grep` dependency inti sebuah "MIT wrapper"** sebelum menyebutnya bebas.
- 🧮 **RAG = wajib LLM.** Di VPS 1,9 GB mustahil lokal (pelajaran 68: 1,5B ≈ 1,7 GB RSS) ⇒ jalurnya **API Inferhub + Qdrant**, artinya biaya per pertanyaan & dokumen warga keluar ke pihak ketiga. Untuk tanya-jawab internal (prosedur, template, RFP) **masuk akal**; untuk layanan warga **belum** — risiko jawaban salah soal persyaratan surat terlalu mahal.

## 🔄 VERIFIKASI ULANG — CMS git-based (login = gerbangnya) & data wilayah (lisensi DATA terpisah) — riset 2026-12-02

> **Ini bukan topik baru** — CMS sudah masuk katalog 11 Okt dan data wilayah 16 Okt. Hari ini keduanya **diverifikasi ulang + diukur/dijalankan**, karena dua catatan lama ternyata **basi ke arah sebaliknya** (dulu "melambat", sekarang justru hidup). Bukti: repo, file lisensi, bundle size, dan **boot test nyata** di VPS ini.

### A. CMS untuk serah-terima situs klien

| Nama | URL | Fungsi | Lisensi (dibaca dari file) | Berat terukur | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Sveltia CMS** | github.com/sveltia/sveltia-cms | CMS git-based: konten tetap di repo, SPA dari CDN, **tanpa server & tanpa DB**; klaim kompatibel drop-in dgn Decap | ✅ **MIT** (`LICENSE.txt`, © 2026 Kohei Yoshino) | bundle `sveltia-cms.js` **2.693.448 B / 822.186 B gzip** — **hanya dimuat di `/admin`** (pengunjung situs = **0 B**) | 3.128 (subs 20) · **100 commit/60d** · **v5.1.0 (30 Nov)** · 27 open issue · repo 57 MB | WebBuilder + ContentWriter | ✅ **REKOMENDASI UTAMA** — **TERBUKTI BOOT** di VPS ini: 2 file (`index.html` 192 B + `config.yml` 439 B) + bundle → layar login tampil dengan 3 pilihan |
| **Pages CMS** | github.com/hunvreus/pagescms | CMS untuk repo GitHub, ada **versi hosted gratis** (app.pagescms.org) → staf desa tidak install apa pun | ✅ MIT | — | 4.339 (subs 24) · **45 commit/60d** · 🚨 **v3.0.0 rilis 1 Des 2026** | WebBuilder + ContentWriter | ✅ **PAKAI untuk klien non-teknis** — ⚠️ **catatan lama katalog (11 Okt) SALAH sekarang**: ditulis "ritme santai, commit terakhir 2026-06-08", padahal v3.0.0 baru rilis kemarin |
| **Decap CMS** | github.com/decaporg/decap-cms | CMS git-based kanonik (dulu Netlify CMS) | ✅ **MIT** (`LICENSE`, © 2016 Netlify) | bundle **5.046.481 B / 1.439.391 B gzip** (1,75× Sveltia) | 19.511 (subs 239) · **100 commit/60d** · **v3.18.0 (18 Nov)** · **393 open issue** | WebBuilder | 🟡 **CADANGAN** — ⚠️ **catatan lama "melambat" sudah basi** (dulu 609 open issue & commit Sep); tapi versi "gampang"-nya kini **Decap Turbo = backend HOSTED BERBAYAR** (Free/Pro, Paddle, media library S3 = Pro+) |
| **Sveltia CMS Additions** | github.com/sveltia/sveltia-cms-additions | Tambahan server-side untuk Sveltia: **role admin/editor/viewer + login email–password (tanpa akun GitHub)**, entry lock, komentar | ✅ **MIT** | Cloudflare Worker (gratis, self-host) | **3⭐** · push 22 Nov · org resmi `sveltia` | WebBuilder + OpsAgent | 🟡 **JAWABAN untuk staf desa** — tapi **3⭐ = belum teruji publik**; wajib dites sebelum dijual |
| **sveltia-cms-auth** | github.com/sveltia/sveltia-cms-auth | Worker Cloudflare untuk login GitHub (jalur OAuth klasik) | ✅ MIT | — | 186⭐ · push 23 Nov | OpsAgent | 🔸 hanya kalau pilih OAuth GitHub |
| **Agent Skill resmi Sveltia** | `sveltiacms.app/.well-known/agent-skills/sveltia-cms.tar.gz` | **SKILL.md + 20+ file referensi** (config, fields, backends, additions, migrasi) — 429.370 B | ✅ MIT (di frontmatter) | — | — | RepoScout → WebBuilder | ✅ **SIAP DIPAKAI sebagai skill Hermes** — pola pelajaran #14/#15 (repo menyediakan integrasi agen resmi) |

**Hasil boot test (bukan dari README):** `python3 -m http.server` → `new_tab('http://127.0.0.1:8899/admin/')` → log server: `GET /admin/ 200`, `GET /admin/sveltia-cms.js 200`, `GET /admin/config.yml 200`; `document.body.innerText` memuat **"Work with Local Repository" · "Sign In with GitHub" · "Sign In Using Access Token"**. Artinya CMS benar-benar jalan dari 2 file, dan **config kita terbaca** (judul repo `webuild-vault` muncul di prompt).

**Gerbang sebenarnya = LOGIN, bukan ukuran.** Opsi dari docs resmi GitHub backend: **Access Token** (paling cepat, tapi butuh akun GitHub) · **PKCE Authorization** (OAuth **tanpa proxy/worker**) · Authorization Code Flow · *Sveltia CMS Authenticator* · third-party OAuth (Netlify) · **Additions** (email+password di Worker sendiri). Untuk operator desa yang tidak punya GitHub → **Additions** atau **Pages CMS hosted**; jangan janji "tinggal login" tanpa memilih salah satunya.

### B. Data wilayah administratif (form alamat, validasi kode desa)

| Nama | URL | Fungsi | Lisensi | Ukuran data | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **cahyadsn/wilayah** | github.com/cahyadsn/wilayah | SQL/Kepmendagri: provinsi→desa + pulau + luas + penduduk; ada app PHP demo | ✅ **MIT** (seluruh repo) | `wilayah.sql` **2.947.579 B** = **91.599 baris** (38 prov · 514 kab · 7.285 kec · 83.762 desa/kel) | 1.355 (subs 49) · **35 commit/60d** · push 1 Des · dibuat 2017 | WebBuilder | ✅ **PAKAI** — **Kepmendagri 300.2.2-2430 Tahun 2025**; sumber paling jelas versinya + ada arsip tahun lama (2020/2022/2023) untuk audit |
| **idn-area-data** | github.com/fityannugroho/idn-area-data | Data CSV provinsi/kab/kec/desa/pulau siap impor DB; ada paket npm | ✅ kode **MIT** — ⚠️ **DATA = ODbL** (`data/LICENSE.md`, 24.999 B) | `villages.csv` **2.807.375 B** = **83.762 desa**; prov 38 · kab 514 · kec 7.285 | 79 (subs 0) · 1 commit/60d | WebBuilder | 🟡 **pakai kalau butuh CSV/npm** — **angka IDENTIK** dgn cahyadsn (cross-check lolos), tapi lisensi data ODbL = wajib atribusi + share-alike untuk DB turunan |
| **idn-area** | github.com/fityannugroho/idn-area | API (Node) di atas idn-area-data — kalau butuh endpoint `/provinces` dll | ✅ MIT | — | 118⭐ · 3 open issue | OpsAgent | 🔸 hanya kalau butuh API hidup; untuk dropdown statis tidak perlu server |
| ~~emsifa/api-wilayah-indonesia~~ | github.com/emsifa/api-wilayah-indonesia | "Generator API statis" (GitHub Pages) — paling sering dipakai tutorial | 🚫 **TANPA file LICENSE** (`spdx=null`) | repo **831 MB** (!) | 777⭐ · **0 commit/60d** (terakhir 7 Sep) | — | 🚫 **JANGAN** — tanpa lisensi = all rights reserved + beku + repo raksasa |
| ~~maftuh23/sqllite-api-wilayah-indonesia~~ | github.com/maftuh23/... | SQLite wilayah | ✅ MIT | 16 MB | 329⭐ · **0 commit/60d** (beku Agu 2025) | — | 🚫 beku; pakai cahyadsn |

**Angka produk (diukur, bukan dikira):** semua 83.762 desa sebagai JSON = **2.388.508 B / 607.911 B gzip** → **tidak boleh** dikirim ke browser. Satu kabupaten (contoh **Pamekasan 35.28 = 13 kecamatan, 189 desa**) = **5.320 B / 1.547 B gzip**. ⇒ pola yang benar: **potong per kabupaten saat build**, bukan satu file nasional.

**Temuan & pelajaran rotasi ini (2 Des):**
- 🚨 **Pelajaran #109 — lisensi DATA terpisah lagi (ODbL kedua kalinya):** `idn-area-data` kode MIT, tapi `data/LICENSE.md` = **Open Database License** → atribusi wajib & DB turunan ikut ODbL. Sumber yang benar-benar "satu lisensi" = **cahyadsn/wilayah (MIT)**. Dan **dua repo bisa cocok angkanya** (38/514/7.285/83.762) — cross-check antar-sumber = verifikasi murah 1 perintah, jangan percaya satu repo.
- 🚨 **Pelajaran #110 — git-based CMS: biaya pengunjung 0 B, gerbangnya LOGIN.** Bundle Sveltia **822 KB gzip** & Decap **1,44 MB gzip**, tapi dua-duanya **hanya di `/admin`** → halaman publik tetap 0 B. Yang menentukan bisa/tidak dipakai klien adalah **siapa yang bisa login**: tanpa GitHub account, jalurnya cuma **Additions (email+password, Cloudflare Worker)** atau **Pages CMS hosted**. Decap versi mudah = **Turbo berbayar** (pola "kode bebas + backend hosted").
- 🚨 **Pelajaran #111 — katalog lama bisa basi ke arah SEBALIKNYA.** Dua entri katalog (11 Okt) menyebut Decap "melambat, commit Sep, 609 open issue" dan Pages CMS "ritme santai, commit Jun" — hari ini Decap **100 commit/60d, 393 issue (turun)**, dan Pages CMS **v3.0.0 rilis 1 Des**. ⇒ "verifikasi ulang" bukan cuma untuk repo yang dicurigai mati, tapi juga untuk **vonis mati** yang sudah berumur >1 bulan.
- ⚠️ **Bus-factor Sveltia = 1 orang** (`kyoshino` 6.252 dari ~6.270 commit) walau MIT & rilis 2× seminggu → catat sebagai risiko dukungan, bukan alasan menolak (bandingkan pelajaran #94).

## 📡 NewsWatch — RSS READER SELF-HOST (sumber berita milik sendiri) — riset 2026-12-03 (rotasi: social media/agentic AI)

> **Kebutuhan:** NewsWatch & RepoScout bergantung pada scraping portal + `web_search` yang kadang gagal. RSS = jalur **resmi, ringan, anti-block** untuk pantau situs pemerintah/blog. Katalog belum punya kelas "RSS reader" (grep = 0).

| Nama | URL | Fungsi | Stack | Lisensi (dibaca) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Fusion** | github.com/0x2E/fusion | RSS reader **1 binary Go** + SQLite, API **Fever** (kompatibel client Reeder/FeedMe), feed auto-discovery, **tanpa AI by design** | Go, 1 binary (release linux-amd64 tersedia) | ✅ **MIT** (`LICENSE` dibaca) | 2.451 (subs **7** ⚠️) · **15 commit/60d** · **v1.3.2 (24 Nov)** | NewsWatch + RepoScout | ✅ **KANDIDAT UTAMA UNTUK VPS** — paling ringan di kelasnya; ⚠️ subs 7 → komunitas kecil, tapi 15 commit + rilis 2× sebulan = hidup |
| **Miniflux** | github.com/miniflux/v2 | RSS reader minimalis Go + Postgres, API Fever/Google Reader, **fullscreen keyboard-driven** | Go + Postgres (compose `basic.yml` = 2 service) | ✅ **Apache-2.0** | 9.998 · **100 commit/60d** · **v2.3.6 (29 Nov)** | NewsWatch | 🟡 **CADANGAN KOKOH** — jauh lebih besar komunitasnya, tapi +1 service Postgres di VPS 2 GB |
| **FreshRSS** | github.com/FreshRSS/FreshRSS | RSS reader PHP paling populer, WebSub, ekstensi | PHP | ⚠️ **AGPL-3.0** | 16.724 · **100 commit/60d** | NewsWatch | 🔸 kalau sudah ada stack PHP; AGPL |
| ~~Stringer~~ | github.com/stringer-rss/stringer | "Anti-social" RSS reader | Ruby/Rails + Postgres | ✅ MIT | 4.125 (subs 65) · **100 commit/60d** | — | 🔸 Rails terlalu berat untuk VPS kita; menarik sebagai filosofi (read-once) |
| ~~CommaFeed~~ | github.com/Athou/commafeed | Google Reader ala Quarkus | Java/Quarkus + React | ✅ Apache-2.0 | 3.657 · 100 commit/60d | — | 🔸 JVM + Postgres = berat |
| 🚫 **RSS-to-Telegram-Bot** | github.com/Rongronggg9/RSS-to-Telegram-Bot | RSS → Telegram | Python | ⚠️ **AGPL-3.0** | 2.185 · 14 commit/60d · README: **"calling for new maintainers"** | — | 🚫 **JANGAN jadi fondasi** — maintainer minta pengganti = proyek sekarat walau commit Jun 2026 masih ada |

**Pelajaran rotasi ini:** README bisa jadi **warna kematian yang jujur** — "calling for new maintainers" di README `RSS-to-Telegram-Bot` = sinyal sekarat yang lebih kuat dari angka commit; dan query `rss to telegram` = berisik (china-dictatorship 2×, `.github` gege-circle) → pakai nama proyek. Untuk NewsWatch: **Fusion (1 binary, MIT)** sekarang, **Miniflux** kalau butuh ekosistem lebih besar.

## 🤖 SocialAgent/RepoScout — POSTIZ-AGENT & REGISTRY SKILL AGENT — riset 2026-12-03 (lanjutan)

| Nama | URL | Fungsi | Lisensi (dibaca dari file) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|
| **Postiz Agent CLI** | github.com/gitroomhq/postiz-agent | CLI + **skill `postiz`** (SKILL.md resmi) yang menghubungkan agent apa pun ke API Postiz: jadwal posting ke **28+ kanal** (X, LinkedIn, IG, FB, Threads, TikTok, YouTube, Telegram, WordPress, **ListMonk**…), upload media, MCP hosted `mcp.postiz.com` | ⚠️ **AGPL-3.0** (`LICENSE` dibaca) | 603 (subs ?) · **41 commit/60d** · push 18 Nov | SocialAgent | ✅ **JALUR RESMI "agent → sosmed"** — README memuat logo **Hermes Agent** (`postiz.com/hermes`); `npx skills add gitroomhq/postiz-agent`; butuh **akun Postiz** (self-host Postiz = 9 service, atau cloud) |
| **Brightbean Studio** | github.com/brightbeanxyz/brightbean-studio | Platform sosmed self-host (kalender, posting, AI) | ⚠️ **AGPL-3.0** (`LICENSE` dibaca) | 2.703 · **48 commit/60d** · created Mar 2026 | SocialAgent | 🔸 PANTAU — compose = **4 service** (migrate/app/worker/postgres), muda (9 bulan) & AGPL |
| **postiz-cheap** | github.com/SamurAIGPT/postiz-cheap | "Alternatif Postiz": penjadwal sosmed **1 app Next.js 16** | ✅ **MIT** | 1.441 · **29 commit/60d** | SocialAgent | 🔸 **UJI DULU** — README jujur: "hosting, AI, social publishing, payment providers may charge separately" → tetap butuh provider pihak ketiga (motif ke-N) |
| **Tech Leads agent-skills** (update 2 Des) | github.com/tech-leads-club/agent-skills | (sudah di katalog) | ✅ MIT | 7.241 · **74 commit/60d** · rilis harian 1 Des | RepoScout | ✅ tetap hidup & tumbuh |
| **SkillHub (iflytek)** | github.com/iflytek/skillhub | **Skill registry enterprise self-host**: publish/versioning/scan, UI React, **Java 21** | ✅ **Apache-2.0** | 5.518 (subs 40) · **100 commit/60d** · repo 80 MB | RepoScout + OpsAgent | 🔸 **PELAJARI** — compose release = **6 service** (scanner, postgres, redis, server×2, web, github-sync) → terlalu berat untuk VPS kita; konsep governance-nya menarik |
| **Skill Dock** | github.com/ZenlixAI/skill-dock | Control plane skill: catalog server + `skills` CLI (instal via `skills add`) | ✅ **MIT** (`LICENSE` dibaca) | 891 (subs **0**) · **10 commit/60d** · created Jul 2026 | RepoScout | 🔸 MUDA — subs 0, tapi MIT & CLI-nya kompatibel pola `npx skills add` |
| **Mercury Agent Skills** | github.com/cosmicstack-labs/mercury-agent-skills | **132 SKILL.md playbook dalam 23 kategori** (ai-ml, marketing, pdf-generation…) — README klaim kompatibel Hermes | ✅ **MIT** | 496 · **0 commit/60d** (push Agu 2025) · 1 kontributor | RepoScout | 🔸 **AMBIL ISINYA, BUKAN PASANG** — beku, tapi tiap skill = SKILL.md polos yang bisa diadaptasi jadi skill Hermes (pola pelajaran #96) |

**Pelajaran:** (1) **`npx skills add <repo>`** mulai jadi standar distribusi skill lintas agent (Postiz, Skill Dock, Tech Leads) — pola baru yang wajib dipantau RepoScout: **repo dengan SKILL.md di root = installable**. (2) Postiz agent CLI **jelas menyebut ListMonk** di kanal-nya → pasangan "newsletter (listmonk) + agent posting" bisa dipasang. (3) `postiz-agent` **AGPL** (bukan MIT seperti Postiz-app yang sering dikira) — cek lisensi per-repo dalam satu organisasi.

## 🎨 DesignerBot/WebBuilder — BEDAH DALAM `Leonxlnx/taste-skill` — riset 2026-12-04

Repo sudah dicatat 6 Des di riset browser-agent (⭐ 96,4k saat itu, sekarang **125.164⭐**). Rotasi hari ini = bedah ISI-nya, karena ini **skill anti-template** yang persis prinsip produk Webuild.

**Fakta repo:** MIT (`LICENSE` dibaca, copyright 2026 Leonxlnx) · commit terakhir `main` 26 Nov 2026, **100 commit/60d** · rilis v2.5.1 (7 Nov) · repo **105 MB** (jangan clone — ambil per-file). Skill-nya SATU folder: `skills/taste-skill/` = SKILL.md 31 KB + **1.631 file** (1594 di `assets/`).

**Anatomi skill (yang menarik buat Webuild):**
- **SKILL.md 31 KB + hooks Stop** — hook `gate.mjs` dijalankan otomatis saat agent selesai → build yang belum lolos checker **tidak bisa dianggap selesai** (pola "finish gate" yang bisa kita tiru untuk skill sendiri).
- **"Deal, never choose by taste"** — palet warna, pairing font, dan layout hero **dibagikan acak dari library JSON** (`palettes.json` + `type.json` + `deal.mjs`) dengan riwayat per-proyek, supaya 2 situs klien tidak pernah kembar → jawaban langsung atas masalah "AI-generated = semua mirip".
- **1.594 file aset**: 22 komponen efek siap pakai (`fx-avatar` s/d `fx-tabs`) + `sections-library.md` + `layout-v4.md` (22 file referensi di `references/`).
- **Layer copy anti-slop** (`copy-voice.md`, `copy-tells.md`, `copy-lint.mjs`): daftar kata ban (delve, seamless, robust…), **device budget** (tiap trik copy boleh 1× per halaman), deteksi "slop generasi baru" (satu voice untuk semua klien, angka inventif, nama tokoh yang sama di situs tak terkait).
- **Kebijakan foto ketat**: foto stok hanya boleh mengisi slot DETAIL, maks **1 dari 3 foto** halaman, hero wajib foto milik klien; tiap `<img>` wajib `data-source` (`client`/`stand-in`/`library-057`).
- **"Never" list**: larang fade-in scroll per-section, parallax teks, scroll-jacking, **violet/lavender sebagai warna desain**, ulasan/angka inventif.
- Butuh **Node 22+ & Chrome/Chromium** (gate membuka halaman lokal) → jalankan di **PC**, bukan VPS. Install: `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend`.

**Pelajaran (baru, #113):** Skill kelas "taste/design" terbaik = bukan deskripsi gaya, tapi **MESIN KEPUTUSAN**: RNG berriwayat (deal) + gate terprogram (checker Stop-hook) + linter copy. Deskripsi prose di SKILL.md bisa diabaikan model; gate.mjs tidak bisa. Pola ini yang harus ditiru skill Webuild sendiri.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Taste Skill (bedah dalam)** | github.com/Leonxlnx/taste-skill | Skill agent anti-template: deal palet/font/layout acak, finish gate, copy-lint, 22 komponen fx, kebijakan foto ketat | Node 22+, Chrome; SKILL.md + hooks | ✅ MIT (dibaca) | 125.164 (subs 303 ⚠️) · 100 commit/60d · v2.5.1 | DesignerBot + WebBuilder | ✅ **PELAJARI & ADAPTASI POLANYA** — hype-driven tapi kerja nyata; jalankan di PC; jangan pasang mentah-mentah di deliverable klien sebelum diuji |
| **NotFair Plugin** | github.com/nowork-studio/notfair-plugin | **46 skill marketing/SEO buat agent** (SKILL.md + WORKFLOW.md): seo-analysis, local-seo, schema-markup-generator, google-analytics, content-planner; README sebut **Hermes** + install via Codex/Gemini CLI | Markdown skills + MCP | ✅ **MIT** (dibaca, © 2026 Toprank Contributors) | 4.367 (**17**, forks 545) · **29 commit/60d** · tanpa rilis · created 2026-03 · 1 maintainer dominan (ununununium 332) | ContentWriter + SalesAgent + RepoScout | ✅ **PELAJARI/PORTING PER-SKILL** — muda & hype-driven (subs 17), tapi MIT bersih & struktur rapi; ambil local-seo + schema-markup-generator untuk situs desa; MCP-nya OAuth — cek kuota/berbayar sebelum dipakai |

## 🏛️ WebBuilder / SalesAgent — **OpenSID**: STANDAR SID DESA (kompetitor + jalur integrasi) — riset 2026-12-06 (rotasi: web dev × bisnis desa)

> **Kenapa ini penting:** hampir semua desa yang sudah "digital" memakai **OpenSID**. Sebelum menjual situs, kita harus tahu (a) apa yang sudah dimiliki desa, (b) bagaimana situs modern kita bisa **mengambil data** dari SID, dan (c) apa yang **tidak boleh** kita pakai. Semua angka di bawah diukur hari ini (curl live + `gh api`), bukan dari artikel.

| Nama | URL | Fungsi | Stack | Lisensi (dibaca) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **OpenSID (publik/UMUM)** | github.com/OpenSID/OpenSID | SID lengkap: penduduk, surat, APBDes, inventaris, lapak, web desa | PHP / Laravel + MySQL | ✅ **GPL-3.0** (`LICENSE` = teks GPLv3 murni; API bilang `NOASSERTION` — pola ke-6×) | 1.242 (subs 110, **forks 1.198** > ⭐) · **2 commit/60d** · rilis terakhir **v2607.0.1 (24 Jul 2026)** · **340 issue** · repo **286 MB** · branch default **`umum`** (bukan main/master) | WebBuilder (integrasi) | ✅ **DIPAKAI SEBAGAI SUMBER DATA** — jangan jadi fondasi kode kita; edisi publik **mandek** (lihat catatan) |
| ⚠️ **rilis-premium** | github.com/OpenSID/rilis-premium | Kode **OpenSID Premium** (rilis bulanan) | PHP / Laravel | 🚨 `LICENSE` = **GPLv3** **TAPI** `EULA.md` tegas: *"BUKAN open source dan BUKAN berlisensi GPL v3"* + **token aktivasi** + larangan redistribusi & komersialisasi ulang; `TERMS.md`: **Rp 1.000.000/tahun**, non-refundable | 32 (subs 14) · 13 commit/60d · **v2612.0.1 (2 Des 2026)** · repo **1,2 GB** | — | 🚫 **JANGAN DIPAKAI/DISEBAR** (EULA > LICENSE). Boleh dibaca untuk **intel fitur & harga** saja |
| **OpenKab** | github.com/OpenSID/OpenKab | **Dasbor kabupaten** yang membaca **database gabungan OpenSID** (statistik desa/penduduk/kesehatan/pendidikan) + SSO ke panel admin OpenSID | PHP / Laravel | ✅ **GPL-3.0** | 17 (subs 8) · **100 commit/60d** · **v2611.0.2 (23 Nov 2026)** · 234 MB | WebBuilder / SalesAgent | 🔸 **PELAJARI** — ini lapisan **kabupaten** (relevan target skala kita); hidup & resmi, tapi komunitas kecil |
| **tema-esensi** | github.com/OpenSID/tema-esensi | Tema web OpenSID "modern" (Tailwind) — dipakai situs desa baru | Blade / Tailwind | ⚠️ **tanpa file LICENSE** di repo tema (kode di dalam OpenSID = GPL) | 13 (subs 10) · 11 commit/60d · v2610.0.0 (8 Sep) | DesignerBot | 🔸 pembanding tampilan; jangan salin file-nya (tanpa lisensi) — tiru polanya |
| **tema-natra** | github.com/OpenSID/tema-natra | Tema lama (bundled) | Blade + **Bootstrap + FontAwesome + Owl Carousel + Slick + Animate.css** (**193 file**) | ⚠️ **tanpa file LICENSE** di repo tema | 29 · **0 commit/60d** | — | 🚫 referensi "tampilan yang kita gantikan" |
| ~~cosmo~~ | github.com/dikisiswanto/cosmo | Tema OpenSID minimalis pihak ketiga | CSS | ✅ MIT | 57 · **ARCHIVED** (2022) | — | 🚫 mati |

### 🔌 Jalur integrasi yang TERBUKTI hari ini: `internal_api` (JSON publik, tanpa auth)

Diuji live ke demo resmi `demosid.opendesa.id` (read-only, tanpa login):

| Endpoint | Hasil |
|---|---|
| `/internal_api/arsip` | **200** JSON **5.282 B** · `meta.pagination {total:2, per_page:30, total_pages:1}` · isi artikel = HTML utuh (1.786 char) · **tanggal artikel terbaru 06-12-2026** |
| `/internal_api/produk-hukum` · `galeri` · `pemerintah` · `pembangunan` · `informasi-publik` · `lapak/produk` · `lapak/kategori` | **200**, ~430–490 B (demo kosong → `data: []`) |
| `/internal_api/peta` | **200** · 6.497 B (1 objek) |
| `/internal_api/sdgs` | **200** · 1.769 B (lambat: **1,39 dtk**) |
| `/internal_api/idm/2025` | **404** (format/route tak cocok) |
| `/internal_api/statistik/penduduk` | **500** (kunci statistik salah / rapuh) |

- ⚠️ **TANPA `Access-Control-Allow-Origin`** → tidak bisa `fetch()` dari browser situs kita; **ambil saat build / server-side** (Astro `getStaticPaths`/route server) → hasilnya situs statis 0 database, **tanpa menyimpan data warga**.
- ⚠️ **Versi menentukan:** `karangtengahprandon.desa.id` (tema **Esensi v2311.1.1**, OpenSID ~2023) → **404** untuk `/internal_api/arsip` dan `/index.php/internal_api/arsip`. ⇒ integrasi hanya untuk instalasi **baru**; desa lama = ekspor manual/scraping halaman.
- 🔒 **Privasi:** `internal_api/dpt` (daftar pemilih) & `stunting` = **data pribadi** → **jangan** diambil, jangan dicache, jangan dipublikasikan. Yang kita pakai hanya konten publik + statistik **agregat**.

### 📏 Beban halaman SID yang ada vs halaman kita (diukur hari ini)

| Situs | HTML | Aset CSS/JS | Blocking | Catatan |
|---|---|---|---|---|
| Demo OpenSID (tema **Natra**) | 74.466 B (gzip **14.209 B**) | **26 file = 2.300.422 B / gzip 646.191 B** | **25 dari 26** | mapbox-gl **195 KB gz**, Highcharts 101+34 KB gz, Leaflet 42 KB gz, **2 salinan jQuery**, DataTables |
| Desa nyata (tema **Esensi**) | 138.260 B | **33 file = 3.516.035 B / gzip 931.737 B** | **32 dari 33** | **mapbox-gl dimuat 2× (819 KB + 763 KB)** & **leaflet 2×**, Highcharts 93 KB gz |
| **Halaman kita (APBDes, 12 Nov)** | 25.427 B + CSS 40.825 B = **14,1 KB gzip** | **0 file, 0 JS** | — | pembanding jualan yang sah |

### 🎯 Keputusan produk (jangan dibalik)
1. **Jangan bikin SID baru & jangan jual ulang Premium** (EULA melarang redistribusi/komersialisasi; token bisa dicabut). Kita **tidak bersaing di administrasi desa** — di situ OpenSID sudah standar de-facto.
2. **Produk kita = front-end modern** (Astro) yang menarik `internal_api` **saat build** → HTML 14 KB vs 646–932 KB incumbent, nol database, nol data pribadi.
3. **Pitch angka, bukan kata "modern"**: "halaman desa Bapak mengunduh **±0,9 MB** sebelum konten tampil (mapbox 2×, jQuery 2×); halaman kami **14 KB**."
4. **Desa lama**: tawarkan **migrasi bertahap** — ekspor konten (artikel, produk hukum, galeri) sekali, lalu situs baru berdiri sendiri; SID tetap dipakai untuk administrasi.
5. **Kabupaten**: OpenKab (GPL, aktif) = lapisan dashboard kabupaten → peluang **kolaborasi**, bukan lawan; sekaligus bukti bahwa data desa bisa diagregasi (selaras target skala kita).

## 🗃️ OpsAgent / WebBuilder — ARSIP DESA (DMS): **paperless-ngx** — 49k⭐, GPL-3.0, 2–5 service — riset 2026-12-06

| Nama | URL | Fungsi | Stack | Lisensi (dibaca) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **paperless-ngx** | github.com/paperless-ngx/paperless-ngx | **DMS lengkap**: scan → OCR otomatis → arsip PDF/A, tag/koresponden/tipe, pencarian teks penuh, versi dokumen, API | Python (Django) + Postgres/SQLite + Redis/Valkey + Gotenberg + Tika | ✅ **GPL-3.0** (`LICENSE` = teks GPLv3 murni) | **48.990** (subs 164) · **100 commit/60d** · **v3.5.1 (18 Nov 2026)** · repo **239 MB** | OpsAgent | ✅ **REKOMENDASI untuk arsip multi-user** — TAPI **belum diuji di VPS ini** (tak ada `docker`, RAM available 255 MB) |
| **paperless-ai** | github.com/clusterzx/paperless-ai | AI companion: auto judul/tag/koresponden untuk dokumen paperless-ngx | TypeScript / Node | ✅ **MIT** | 6.211 · push 5 Des 2026 | OpsAgent | 🔸 **TAMBAHAN** — pakai kalau jumlah dokumen ribuan; butuh LLM API (biaya per dokumen) |
| **paperless-gpt** | github.com/icereed/paperless-gpt | OCR + judul/tag via LLM (Go, 1 binary) | Go | ✅ **MIT** | 2.870 · push 2 Des 2026 | OpsAgent | 🔸 alternatif AI yang lebih ringan dari paperless-ai |
| **OCRmyPDF** (sudah di katalog) | — | Jalur **termurah** sekarang: lapisan teks di PDF scan, sekali-jalan | Python CLI | ✅ MPL-2.0 | — | OpsAgent | ✅ **PAKAI DULU** — nol service, nol database |

**Hitungan service (dari compose resmi, bukan tebakan):**
- `docker/compose/docker-compose.sqlite.yml` = **2 container** (`webserver` + `broker` valkey).
- `docker/compose/docker-compose.postgres-tika.yml` = **5 container** (`broker`, `db` postgres:18, `webserver`, `gotenberg` 8.38, `tika` 3.3.1).
- Docs resmi punya bab **"Running Paperless-ngx on less powerful devices"** (Raspberry Pi): `PAPERLESS_WEBSERVER_WORKERS=1`, `OCR_PAGES=1`, `OCR_CLEAN=none`, `ARCHIVE_FILE_GENERATION=never`, SQLite → **bisa, tapi lambat**.

**Verdict jujur:** di VPS 2 vCPU / 1,9 GB (available **255 MB**) **jangan** dipasang — GPL-3.0 juga berarti kalau kita menyerahkan box ke desa, source wajib ditawarkan (aman: tersedia upstream, kita tidak memodifikasi). Untuk sekarang paket arsip desa = **OCRmyPDF + folder terstruktur + Pagefind** (indeks pencarian, sudah terbukti); paperless-ngx kalau klien butuh **multi-user + tag + retensi** dan mau bayar VPS 4 GB atau jalan di PC.

### 🔎 Catatan query hari ini (jujur)
- ✅ **`opensid`** = tepat sasaran (310 hasil, langsung ketemu inti + tema + OpenKab + rilis-premium). ❌ **`sistem informasi desa`** = akan tenggelam di skripsi/repo kosong — **pakai nama proyek** (`opensid`, `opendk`, `openkab`).
- ✅ **`paperless-ngx`** = langsung; ⚠️ **`document management`** (4 hasil, `notebooklm-skill` nyempil) & **`document management in:name,description+stars:>3000`** = nyaris kosong → untuk kelas DMS pakai **nama proyek**.
- 🚫 Hindari endpoint data pribadi OpenSID (`dpt`, `stunting`) walau terbuka — itu bukan "fitur", itu **risiko**.

## 🕌 WebBuilder — JADWAL SHOLAT & KALENDER HIJRIAH UNTUK SITUS DESA: kalkulasi OFFLINE (MIT, 5 KB gz) menggantikan API pihak ketiga — riset 2026-12-07 (rotasi: web dev × kelas belum tersentuh)

Kelas baru di katalog: widget ibadah (jadwal sholat, qibla, tanggal Hijriah) — kebutuhan wajar situs desa (musala/masjid, imsakiyah Ramadan) yang **belum pernah** kita riset.

| Nama | URL | Fungsi | Stack | Lisensi (dibaca) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **adhan-js** | github.com/batoulapps/adhan-js | **Kalkulasi jadwal sholat astronomis OFFLINE** (tanpa API): fajr/dhuhr/asr/maghrib/isha + sunrise + qibla, 13 metode bawaan + sudut kustom | TypeScript / npm `adhan` (ESM+UMD, jalan di Node & browser) | ✅ **MIT** (file `LICENSE`, teks MIT murni) | 546 (subs 14) · **48 commit/60d** · **v4.4.6 (30 Agu 2026)** · push 6 Des | WebBuilder | ✅ **PAKAI** — teruji di VPS (lihat bukti di bawah); repo induk multi-bahasa `batoulapps/Adhan` (418⭐, MIT) kalau butuh versi Go/Java/Swift |
| **moment-hijri** | github.com/xsoh/moment-hijri | Konversi tanggal Hijriah↔Gregorian (Umm al-Qura) | JS plugin moment | ✅ MIT | 231 · push 13 Sep 2026 | WebBuilder | 🔸 CADANGAN — hanya kalau butuh tanggal Hijriah; moment.js itu legacy, untuk Astro modern pertimbangkan `Intl.DateTimeFormat('id-ID-u-ca-islamic')` bawaan browser dulu |
| api-jadwal-sholat-kemenag (scraper Kemenag) | aproxtimedev/api-jadwal-sholat dkk (⭐0–15) | Scraper/API jadwal dari web Kemenag | TS/Python | campur, proyek mini | ≤15 | — | 🚫 **JANGAN** — pihak ketiga tak resmi, bisa mati/bisa berubah tanpa notice; adhan-js menghitung sendiri |

### 🧪 Bukti uji nyata (VPS 7 Des 2026, Pamekasan -7.10 / 113.47)
- `npm i adhan` → bundle UMD min **15.356 B / gzip 5.181 B** (ESM 39 KB / gz 8.9 KB) → **muat di situs statis tanpa service**.
- Kode: `CalculationMethod.Other()` + `fajrAngle=20, ishaAngle=18, madhab=Shafi` = sudut **Kemenag RI** (20°/18°).
- Hasil: **Subuh 03.37 · Terbit 05.02 · Dzuhur 11.17 · Ashar 14.44 · Maghrib 17.33 · Isya 18.49** — **identik 100%** dengan api.aladhan.com `method=17` (KEMENAG) untuk tanggal & koordinat yang sama.
- `Qibla()` = **293.85°** (arah kiblat Madura, masuk akal); `nextPrayer()`/`currentPrayer()` jalan.
- ⚠️ Awas typo buatan sendiri (eval multiline di terminal) — tulis ke file `.mjs` dulu, jangan `node -e` panjang.

### 🎯 Keputusan produk
1. **Jadwal sholat = kalkulasi lokal saat build/runtime browser, BUKAN embed API pihak ketiga** → nol request keluar, nol cookie, nol risiko API mati (PDP-friendly + andalan di desa yang internetnya lemot).
2. Widget cukup 1 file JS 5 KB gz + koordinat desa; format imsakiyah bulanan bisa digenerate saat build (365 hari = array statis).
3. Kalender Hijriah: coba dulu `Intl.DateTimeFormat` (`calendar:islamic`) bawaan platform sebelum memasang moment-hijri.

### 🔎 Catatan query
- ❌ `prayer times in:name,description` berisik (hasil #1 = statusline Claude Code, #2 = MCP islamic 384⭐ — kelasnya beda); ✅ **`adhan`** satu kata = tepat sasaran (adhan = istilah teknis).
- ✅ `hijri in:name language:javascript/typescript` = bersih; ⚠️ `jadwal sholat` = semuanya aplikasi, bukan library.

## 🖼️ WebBuilder — LIGHTBOX & GALERI GAMBAR SITUS DESA: kelas komponen pertama yang semua "populer" beku — riset 2026-12-08 (rotasi: design/UI)

Kelas baru: **lightbox** (buka foto galeri desa fullscreen) + sekaligus verifikasi dua repo galeri yang mungkin sudah ada. Kebutuhan nyata: galeri kegiatan/dokumentasi pembangunan di situs desa, tanpa framework, muat di budget <300 KB.

| Nama | URL | Fungsi | Stack | Lisensi (dibaca) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **PhotoSwipe** | github.com/dimsemenov/PhotoSwipe | Galeri/lightbox paling matang: swipe, pinch-zoom, a11y, lazy-load, framework-independent | Vanilla JS ESM (npm `photoswipe`) | ✅ **MIT** (file `LICENSE`, © Dmitry Semenov) | 25.316 (subs ~230) · **0 commit/60d** · v5.4.4 (Mei 2024) · push Des 2025 · 30 MB | WebBuilder / DesignerBot | ✅ **PAKAI** — kelas format/maturitas (lihat pelajaran #73): 0 commit 1,5 th tapi v5 stabil sejak 2021, kategori tidak berubah. Terukur: esm.min **54,3 KB / gzip 16,4 KB** + lightbox esm.min 14,3 KB (**gzip 4,5 KB**) + CSS 7,4 KB (**gzip 2,4 KB**) ≈ **23 KB gz total** — muat di budget |
| **glightbox** | github.com/biati-digital/glightbox | Lightbox ringan: gambar/video/iframe, mobile support, tanpa dependensi | Vanilla JS (npm `glightbox`) | ✅ **MIT** (file `LICENSE.md`, teks MIT murni, verifikasi npm `license: MIT`) | 2.540 (subs ?) · **0 commit/60d** · v3.3.1 (Jan 2025) · push Des 2025 · 70 MB (repo berat, jangan clone) | WebBuilder | 🔸 **CADANGAN** — lebih kecil (js min 56,3 KB / **gzip 15,3 KB** + css gzip 2,6 KB) tapi fiturnya di bawah PhotoSwipe (zoom/pinch lebih lemah); kontribusi 151/193 = satu-orang (biati-digital) |
| **Fancybox (fancyapps/ui)** | github.com/fancyapps/ui | "Best lightbox" — TAPI lisensi **komersial berbayar** di fancyapps.com/pricing | JS | 🚨 **BUKAN open source** (`LICENSE.md`: "Fancyapps UI license… License Agreement"; hanya `docs/` CC BY-SA) | 1.093 · 0 commit/60d · v6.1.15 (Sep 2026) | — | 🚫 **JANGAN** untuk klien — gratis hanya non-komersial; pola pelajaran #10 (lisensi di vendor site, ⭐ besar) |
| baguetteBox.js | github.com/feimosi/baguetteBox.js | Lightbox minimal gambar-only, 3,7 KB | Vanilla JS | ✅ MIT | 2.506 · **0 commit/60d** · v1.13.0 · satu-orang (282/314) | WebBuilder | 🔸 CADANGAN ketiga — sudah matang untuk gambar sederhana, tapi tidak dikembangkan |
| TW-Elements | github.com/mdbootstrap/TW-Elements | Koleksi komponen Tailwind | Tailwind + JS | ✅ MIT (koleksi komponen; perhatikan TW Elements "Pro" terpisah) | 13.192 · 0 commit/60d · v2.0.0 Mar 2024 | DesignerBot | ❌ **ANTI-TEMPLATE** — bertentangan prinsip produk kita; hanya referensi pola |

### 🎯 Keputusan produk
1. **PhotoSwipe v5 = pilihan default galeri situs desa** (MIT, 23 KB gz, a11y + swipe native, jalan tanpa framework). Muat via ESM saat halaman galeri saja.
2. Untuk galeri super-minimal (1–5 foto), pertimbangkan **tanpa library**: `<a href="foto.jpg" target="_blank">` + CSS — 0 KB.
3. ⚠️ Fancybox sering direkomendasikan tutorial — **ternyata komersial**. Selalu cek `LICENSE.md` isi, bukan nama repo.

### 🔎 Catatan query
- ✅ `lightbox+javascript+in:name,description+stars:>800+pushed:>2025-09-01` = bersih, tepat kelas.
- ⚠️ `tailwind+sections+in:name,description` hanya 1 hasil ≥1000⭐ dan arahnya anti-template (TW-Elements).
- Pelajaran besar: **kelas lightbox = SEMUA kandidat topik 0 commit/60d** — ini kelas "format/maturitas" seperti QR (pelajaran #73): komponen UI stabil yang kategorinya selesai → gerbangnya lisensi + uji jalan + ukuran gzip, BUKAN commit 60 hari.


## 📝 WebBuilder — RICH-TEXT EDITOR CMS DESA: riset 2026-12-09 (rotasi: design/UI)

Kebutuhan: editor konten buat admin desa nulis pengumuman/artikel (CMS git-based / form admin). Query: `shadcn editor in:name,description stars:>500 pushed:>2026-06-01`.

| Nama | URL | Fungsi | Stack | Lisensi (dibaca) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Tiptap** | github.com/ueberdosis/tiptap | Headless rich-text editor paling matang (ProseMirror) | TypeScript, framework-agnostic | ✅ **MIT** (spdx MIT + verified) | 39.252 · **100 commit/60d** · v3.35.2 (7 Des 2026) · repo 93 MB (jangan clone) | WebBuilder | ✅ **PAKAI** — inti MIT, ekosistem pro berbayar terpisah; ukur gzip core saat integrasi (pola #82: bundlephobia menipu utk ESM) |
| **Plate** | github.com/udecode/plate | Rich-text editor + AI, komponen shadcn/ui | TypeScript (Slate) | ✅ **MIT core** (LICENSE root MIT; pola #64: tier komersial terpisah) — `content/docs/license.mdx`: semua `platejs` + `@plate/*` = MIT; `@plate-pro/*` (41 modul), Space, Agent = **Pro $1.490/th**; `@plate-business/*` = $4.990/th | 16.743 · 100 commit/60d · beta rilis harian (v54 beta) · repo 401 MB 🚫 jangan clone | WebBuilder | 🔸 **ALTERNATIF** — inti MIT boleh komersial, tapi mayoritas fitur menarik ada di tier Pro; rilis beta cepat → pin versi |
| shadcn-editor | github.com/htmujahid/shadcn-editor | Editor Lexical + shadcn/ui | React | ✅ MIT (API) | 1.398 · 4 commit/60d · tanpa rilis | WebBuilder | 🔸 UJI DULU — kecil, 1 orang, tanpa release |
| reactjs-tiptap-editor | github.com/hunghg255/reactjs-tiptap-editor | WYSIWYG tiptap + shadcn | React | ✅ MIT (API) | 750 · 17 commit/60d · v1.0.49 | WebBuilder | 🔸 UJI DULU — wrapper 1 orang |

### 🎯 Keputusan
1. **Tiptap v3 = default** kalau admin desa butuh editor rich-text (MIT, paling aktif & matang).
2. Kalau konten cukup **Markdown** → jangan pasang editor WYSIWYG sama sekali (textarea + preview = 0 KB); editor hanya kalau user minta format visual.
3. Plate: inti MIT layak dicatat, tapi seret paket `@plate-pro/*` = berbayar — cek nama paket sebelum `npm i`.

### 🔎 Catatan query
- ✅ `shadcn+editor+in:name,description+stars:>500+pushed:>2026-06-01` = bersih, langsung tepat kelas.

## 💬 SocialAgent — KOMENTAR SITUS DESA + TEMPLATE ASTRO (update): riset 2026-12-10 (rotasi: web dev × social media)

Kebutuhan: (1) sistem komentar/kritik-saran buat pengumuman desa — katalog `grep komentar` = **0** (lubang!); (2) update keputusan template Astro (10-05: AstroWind jadi "basis" — kini **0 commit/60d**, perlu revisi). Query: `self-hosted+comment+in:name,description+stars:>200+pushed:>2026-03-01` & `astro+theme+…`.

| Nama | URL | Fungsi | Stack | Lisensi (dibaca) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Artalk** | github.com/ArtalkJS/Artalk | Sistem komentar self-host: sidebar/bandeau, notif email, moderasi, multi-situs, API | Go (1 binary + SQLite) | ✅ **MIT** (`LICENSE` dibaca: "The MIT License (MIT), (c) 2018-present qwqcode") | 2.383 (subs 10) · **75 commit/60d** · v2.10.1 (25 Okt 2026) · repo 14,7 MB | SocialAgent + WebBuilder | ✅ **PAKAI kalau klien mau komentar** — 1 binary Go + SQLite = pola ringan Calnode/PocketBase; bukan iframe pihak ketiga (PDP-friendly) |
| **shishkin/astro-pagefind** | github.com/shishkin/astro-pagefind | Integrasi Pagefind ke Astro (build-time index, zero-JS kecuali saat cari) | Astro integration | ✅ **MIT** (`LICENSE` dibaca, © 2022 Sergey Shishkin) | 570 (subs 3) · **24 commit/60d** · commit terakhir 30 Nov 2026 · v2.0.1 | WebBuilder | ✅ **PAKAI** — pasangan langsung Pagefind yang sudah teruji (pelajaran #84); mengganti pasang Pagefind manual |
| **codiume/orbit** | github.com/codiume/orbit | Kumpulan integrasi & komponen Astro (webhooks, useragent, dll., monorepo multi-paket) | Astro / TS | ✅ **MIT** (`LICENSE` dibaca, © 2024 Codiume; cek juga per-paket) | 629 (subs **2** ⚠️) · 12 commit/60d · rilis per-paket 11 Nov 2026 | WebBuilder | 🔸 **UJI DULU** — per-paket berguna, tapi subs 2 = hype-driven; ambil paket yang dibutuhkan saja |
| **astro-paper** | github.com/satnaing/astro-paper | Blog minimal accessible+SEO (kabar desa) | Astro + Tailwind | ✅ **MIT** (dibaca, © 2023 Sat Naing) | 5.247 · **39 commit/60d** · v7.2.1 (21 Nov) | WebBuilder | ✅ PAKAI (sudah dicatat 10-13) — tetap hidup, rilis rutin |
| **astrowind** | github.com/arthelokyo/astrowind | Template landing/business terpopuler | Astro + Tailwind | MIT | 6.183 · **0 commit/60d** (rilis terakhir v1.0.0-beta.65 Sep 2026, masih beta) | WebBuilder | ⚠️ **REVISI dari 10-05: REFERENSI SAJA** — mandek di main & belum 1.0; jangan jadi fondasi (pelajaran #34) |

### 🎯 Keputusan
1. **Komentar desa = Artalk** (MIT, 1 binary, SQLite) kalau diminta; default tetap **tanpa komentar** (kontak `wa.me` + form endpoint sendiri) — komentar publik = beban moderasi + PDP untuk pemda.
2. **Pencarian situs = `astro-pagefind`** (MIT) sebagai integrasi resmi Pagefind di semua situs Astro kita.
3. **AstroWind diturunkan status** jadi referensi pola section, bukan basis (0 commit/60d, beta). Fondasi tetap astro-paper + komponen a11y dari accessible-astro-starter.
4. orbit: catat, ambil per-paket kalau terbukti; jangan pasang monorepo utuh.

### 🔎 Catatan query
- ✅ `self-hosted+comment+…` = bersih (vanblog muncul tapi itu blog platform, bukan komentar; sisanya DM-automation IG → abaikan).
- ✅ `astro+integration+in:name,description+stars:>100+pushed:>2026-06-01` = bersih, langsung tepat kelas.

## 🌐 Browser untuk agen (agentic AI) + Audit TLS situs klien (web dev) — riset 2026-12-11

Dua topik: (1) **mata agen yang muat di VPS 1,9 GB** — sekaligus menutup separuh tugas kanban `t_2af5e946` (Lightpanda vs Stagehand); (2) **kelas audit TLS/header** yang belum ada di katalog, padahal ini "aspek keamanan" yang bisa dijual ke finalis lomba desa.

### A. Browser headless untuk agen

| Nama | URL | Fungsi | Stack | Lisensi (dibaca) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Lightpanda** ⭐ | github.com/lightpanda-io/browser | Headless browser **dibuat dari nol (Zig)**, bukan fork Chromium: `fetch`, `serve` (CDP), **`mcp` (40 tool)**, `agent`, `run` | Zig → **1 binary 77,5 MB** + V8 | ⚠️ **AGPL-3.0** (`LICENSE` dibaca: "GNU AFFERO GENERAL PUBLIC LICENSE Version 3") | 43.102 (subs 107) · **100 commit/60d** · **v1.0.7 (4 Des 2026)**, 1.0.8-rc1 (9 Des) · repo 52 MB | OpsAgent + RepoScout | ✅ **PAKAI (internal)** — **terukur di VPS ini**: example.com **0,34 s / MAXRSS 25,2 MB** · halaman desa nyata **2,73 s / 78,9 MB** · halaman ber-JS lokal **0,26 s / 23,7 MB** dan JS **benar dieksekusi** (`JS-JALAN:3`, UA `Lightpanda/1.0`) · `lp mcp` → **40 tool** (`tree`, `markdown`, `extract`, `detectForms`, `structuredData`, `acceptCookies`, `login`, `session_*`), `markdown` halaman desa **36.518 char / 2,81 s**. ⚠️ **telemetri ON default** → `LIGHTPANDA_DISABLE_TELEMETRY=true` |
| **agent-browser** | github.com/vercel-labs/agent-browser | CLI Rust untuk agen: buka/klik/ekstrak lewat perintah | Rust (npm) | ✅ **Apache-2.0** | 56.050 (subs 111) · 100 commit/60d · v0.45.0 (25 Nov) · **created 2026-01-11 → 56k⭐ dalam 11 bulan** 🚩 | OpsAgent | ⚠️ **HANYA DI PC USER** — tetap **mengunduh Chrome for Testing**; VPS kita tanpa Chrome & Chrome menolak jalan sebagai root (pelajaran #79). Belum diuji jalan |
| **Stagehand** | github.com/browserbase/stagehand | SDK TypeScript `act`/`extract`/`observe`/`agent` di atas Playwright | TS + Chromium | ✅ MIT | 26.298 (subs 102) · 100 commit/60d · v3.7.4 (18 Nov) · repo 208 MB | WebBuilder + OpsAgent | ✅ tetap untuk **"agen QA" di PC**, bukan VPS (butuh Chromium) |
| **ego-lite** | github.com/citrolabs/ego-lite | "Browser tercepat untuk agen", **memakai state browser login pengguna** | JS | ✅ MIT | 27.261 (subs 58 = rasio **470:1** 🚩) · created 2026-04-16 (8 bulan) · v2.3.0 (8 Des) | — | 🚫 **JANGAN** — berbagi sesi login = permukaan risiko kredensial; belum diuji & jelas hype (pelajaran #23/#37) |
| **browser-act/skills** | github.com/browser-act/skills | CLI automation + "menembus anti-bot" | Python | ✅ MIT | 6.489 · **3 commit/60d** | — | 🚫 jangan — mandek + klaim anti-bot (etika ToS) |
| **browser-use** | github.com/browser-use/browser-use | (sudah di katalog) framework agen browser paling populer | Python | ✅ MIT | 117.993 (subs 481) | OpsAgent + RepoScout | ✅ tetap — paling fleksibel, **paling berat**; sekali-jalan saja |

- 🎯 **Keputusan:** **Lightpanda = mata agen default di VPS** (25–79 MB vs Chromium ratusan MB–2 GB) → dipanggil **sekali-jalan**, bukan service menetap. Chromium-based (`agent-browser`, Stagehand, browser-use) hanya di **PC user**.
- 🔌 **Sudah dipasang sebagai MCP Hermes** (terverifikasi): wrapper `/root/repos/lightpanda/lp-mcp.sh` → `hermes mcp add lightpanda --command /root/repos/lightpanda/lp-mcp.sh` → **40/40 tool**, `hermes mcp test lightpanda` ✅. Telemetri dimatikan di wrapper.
- ⚖️ **AGPL-3.0 = aman untuk pemakaian internal**, tapi kalau nanti Lightpanda dijadikan **layanan jaringan untuk klien** (mis. endpoint "baca halaman" multi-tenant) → wajib menawarkan source. Untuk deliverable klien tetap pakai `browser_exec`/manual.
- 🔍 Query yang bekerja: **`lightpanda+in:name,description`** (tepat sasaran, memunculkan ekosistemnya: `agent-skill` Apache-2.0, `gomcp`) · `browser+automation+agent+in:name,description+stars:>2000` (bagus, tapi 6/8 hasil = browser "pakai sesi login Anda" → saring).

### B. Audit TLS & header keamanan (bahan paket audit situs klien)

| Nama | URL | Fungsi | Stack | Lisensi (dibaca) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **testssl.sh** | github.com/testssl/testssl.sh | Uji TLS/SSL end-to-end: versi protokol, cipher, forward secrecy, vuln (heartbleed/CCS), **grade ala SSL Labs** — tanpa agent | Bash + OpenSSL (nol install) | ✅ **GPL-2.0** (dipakai sebagai **alat CLI internal**, bukan ditanam ke produk) | 9.337 (subs 164) · **99 commit/60d** · v3.2.5 · repo 152 MB (**ambil tarball tag 7 MB**) | OpsAgent + SalesAgent | ✅ **PAKAI** — terukur di VPS: **46 s / MAXRSS 18,4 MB** per domain |
| **hsecscan** | github.com/riramar/hsecscan | Scanner header respons HTTP | Python | ✅ GPL-2.0 | 298 · **0 commit/60d** | — | 🚫 tidak dipakai — header cukup `curl -sD -` (nol install) |

**Hasil lapangan 11 Des 2026 (pasif, hanya handshake/GET publik):**

| Situs | testssl (--fast) | Temuan header |
|---|---|---|
| `karangtengahprandon.desa.id` | **A- (skor 84)** — TLS 1.2 saja, **TLS 1.3 tidak didukung** | HSTS **dobel** (dua nilai `Strict-Transport-Security`), `X-Frame-Options: SAMEORIGIN`, `nosniff`, Referrer-Policy — **CSP tidak ada** |
| `layanan.desa.id` | **B (skor 79)** — **TLS 1.0 & TLS 1.1 masih ditawarkan** (deprecated), tanpa TLS 1.3 → grade di-cap B | **CSP-Report-Only** (bagus tapi **belum menegakkan**), Permissions-Policy lengkap, HSTS, nosniff, Referrer-Policy `strict-origin` |
| `desa.id` | tidak menjawab (dilewati) | — |

- 💰 **Cara jualnya:** "situs Bapak masih menerima TLS 1.0/1.1 (protokol 1999) dan belum menegakkan CSP" = **temuan konkret ber-grade**, bukan kata "kurang aman". Cukup 2 perintah, 46 detik, 0 biaya.
- 🧪 **Pola pengerjaan:** `testssl.sh --quiet --color 0 --fast --severity HIGH <url>` → ambil baris `Overall Grade`, `Grade cap reasons`, `TLS 1`; lalu `curl -sD -` untuk header. Jangan pernah pakai scanner invasif (`nuclei`, `nikto`, `zap`) ke situs **pihak ketiga** — hanya ke situs klien **dengan izin**, dan itu pun di luar paket audit standar kita.
- ⚠️ **Jebakan nama repo:** `drwetter/testssl.sh` kini **1⭐** — ternyata **`fork: true`, `parent: testssl/testssl.sh`, created 2026-11-25**. Repo kanonik **pindah org** ke `testssl/`; tutorial lama masih menunjuk `drwetter/`. Cek `.fork`/`.parent` sebelum menyimpulkan "repo mati/squatter".

### C. Template blog Astro (rotasi 15 Des)

| **Firefly** | github.com/CuteLeaf/Firefly | Template blog Astro aesthetic (fresh theme, koleksi konten) | Astro + Tailwind | ✅ **MIT** (LICENSE dibaca, © saicaca — beda dari owner org) | 2.570 (subs **5**) · **27 commit/60d** · tanpa rilis · repo **132 MB** (jangan clone) | WebBuilder + DesignerBot | ⚠️ **PANTAU** — ada `src/config/licenseConfig.ts` = kontrol lisensi internal → baca dulu sebelum pakai; **subs 5 = rasio 514:1** 🚩 |

- Kelas ini katalog sudah penuh (astro-erudite jadi referensi). Firefly = kandidat baru satu-satunya di atas 300 bintang yang aktif. Pola pelajaran #123 berulang: pilih berdasar struktur tipis, bukan bintang.

### D. Social scheduler - kandidat baru (rotasi 15 Des)

| **cogsend** | github.com/cogsend/cogsend | Social scheduler self-host: Mastodon/Bluesky/Telegram/LinkedIn/Threads/IG/FB/YT/X — draft 1x, kustom per platform, auto-split thread, video dikonversi di browser | TypeScript (Cloudflare Workers + R2, single-admin) | ✅ **MIT** (LICENSE dibaca, © DeepakNess) | 319 (subs **1**) · **100 commit/60d** · v1.34.1 (14 Des) · repo **2,5 MB** | SocialAgent | 🆕 **PANTAU/uji dulu** — muda (Sep 2026) & subs 1, tapi **MIT murni** + sangat aktif; infra = **Cloudflare Workers** (bukan VPS) → tanpa CF tidak jalan; free plan = backlog drain perlahan |

| **trypost** | github.com/trypostit/trypost | Social scheduler untuk AI agent + tim | PHP/Laravel + Vue | ⚠️ **AGPL-3.0** (LICENSE.md dibaca) | 1.676 (subs 11) · **91 commit/60d** · v2.1.0 (19 Nov) · repo 49 MB | SocialAgent | ⚠️ AGPL — instalasi internal OK, layanan publik klien ikut AGPL; belum diuji |

- Re-verify (pelajaran #111/#124): **Postiz** tetap AGPL-3.0 + 100 commit/60d (push 14 Des) - status katalog tidak berubah. Mixpost: catatan lama <1 bulan, tidak dicek ulang.
- Pola makin jelas: kelas scheduler social = hampir semua **AGPL** (Postiz, trypost, brightbean) - **cogsend = MIT murni** = pembeda utamanya, bukan fitur. Untuk klien desa: `wa.me` tetap jalur utama.
- Bukan kandidat: brightbean-studio (2.722, AGPL, 20 commit/60d), postmill-app (372, AGPL, repo 297 MB) - kelas sama dengan Postiz.


### E. Browser agen (rotasi 16 Des — re-verify kelas "mata agen")

| **BrowserSkill** | github.com/Tencent/BrowserSkill | Ekstensi + CLI `bsk`: agen memakai browser yang SUDAH login user (Chrome/Edge/Firefox), jendela Agent terpisah, tab bisa dipinjam-dikembalikan | TypeScript (800 file kode) | ✅ **MIT** (API) · PRIVACY.md + operation-audit: **tanpa cloud wajib, tanpa telemetri** | 11.098 (subs 28) · **100 commit/60d** · v0.7.0 (14 Des) · repo 26 MB | OpsAgent | 🆕 **PANTAU — PC user saja** (butuh browser desktop; VPS root tak bisa). Harness list README mencantumkan **Hermes Agent** (logo `docs/assets/harnesses/hermes.png`) → cek `bsk install-skill --harness ...` saat diuji di PC. Model "pakai login user" = risiko kredensial (pola ego-lite #119) tapi di sini audit privacy jelas — bedanya: jendela terpisah + tab eksplisit dipinjam |

- Re-verify kelas (pelajaran #111/#124): **agent-browser** v0.45.1 (15 Des), Apache-2.0, 100 commit/60d — status "PC user saja" tetap. **browser-act/skills** tetap mandek (3 commit/60d). **stealth-browser-mcp** (MIT, 24 commit/60d, repo 23 MB) = kandidat MCP kecil tapi klaim "stealth" → etika ToS sama dengan kelas anti-bot, tidak dinaikkan. **nanobrowser** (Apache-2.0, ekstensi Chrome) 10 commit/60d = pelan, pantau. **notte** = NOASSERTION + repo 90 MB + cloud infra → skip.
- LEMAS-TTS (rotasi 14 Des) tetap 0 commit/60d — tidak berubah.

## 📋 WebBuilder / SalesAgent — PANEL DATA KLIEN (“Airtable alternatif”): yang paling populer justru HARAM — riset 2026-12-17 (rotasi: web dev)

> **Celah yang diisi:** begitu klien desa/UMKM bilang *“data ini mau saya ubah sendiri”*, jawaban kita sekarang cuma **PocketBase** (DB+API, tanpa tampilan tabel) atau **CMS git** (khusus konten). Belum ada **UI tabel/spreadsheet untuk staf desa**. `grep -ic "nocodb\|baserow\|teable"` di katalog = **0** → kelas ini benar-benar baru.
> Semua kandidat besar bertanda **`NOASSERTION`** di API → lisensi **dibaca dari file** (semuanya menarik biaya waktu, dan hasilnya menentukan segalanya).

| Nama | URL | Fungsi | Stack | Lisensi (dibaca dari file) | ⭐ (subs) / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **NocoDB** | github.com/nocodb/nocodb | “Airtable alternatif” paling populer: UI tabel/grid/kanban di atas SQLite/Postgres/MySQL, API otomatis, form & view | TypeScript (Node) + DB; image **246,7 MB** | 🚫 **Sustainable Use License v1.0** (`LICENSE.md`, *updated 29 Jan 2026*) — **BUKAN open source** | 65.750 (400) · **100 commit/60d** · rilis **2026.11.0 (26 Nov)** · repo **1,55 GB** (jangan clone) | — | 🚫 **JANGAN** dipakai untuk deliverable klien — lihat kotak merah di bawah |
| **Teable** | github.com/teableio/teable | “AI spreadsheet for business”: grid ala Airtable + view/relasi/form | TS (NestJS + Next.js) + **Postgres + Redis**; image **639,6 MB** | ⚠️ **AGPL-3.0** untuk inti (`apps/nestjs-backend`, `apps/nextjs-app`) **+ MIT** untuk `packages/*` **+ tambahan §7(e) proteksi merek** | 22.103 (91) · **29 commit/60d** · rilis harian (15 Des) · repo 106 MB | WebBuilder (internal saja) | ⚠️ **internal/uji** — AGPL: memasang untuk situs klien = kewajiban buka kode; **3 service** (teable + postgres + redis) = 640 MB image → bukan buat VPS 1,9 GB |
| **Baserow** | github.com/baserow/baserow | Database no-code: tabel, view, form, automasi, “apps” | Python (Django) + Vue; image **616,2 MB** | ✅ **MIT Expat** untuk **Baserow OSE** — `LICENSE` menyebut eksplisit `premium/` & `enterprise/` **berlisensi proprietary terpisah** | 6.564 (46) · **100 commit/60d** · **v3.0.1 (10 Des)** · repo 306 MB | WebBuilder | ✅ **PILIHAN AMAN** untuk “panel data klien” (MIT murni) — **tapi** compose all-in-one = **2 service** (baserow + mailhog) & 616 MB → **jangan** dipasang bareng gateway di VPS ini |
| **Grist** | github.com/gristlabs/grist-core | Spreadsheet-database: **formula + Python, SQLite**, tampilan tabel/kartu, kolom bertipe | Node + SQLite; **1 service**, image **329,2 MB** | ✅ **Apache-2.0** (`LICENSE.txt` — pelajaran #38: nama filenya bukan `LICENSE`) + `NOTICE.txt` | 12.209 (68) · **100 commit/60d** · **v1.7.23 (28 Nov)** · repo 57 MB | WebBuilder + OpsAgent | ✅ **REKOMENDASI #1 kelas ini** — 1 container, lisensi paling bersih, dan **paling pas untuk staf desa** (mereka sudah kenal spreadsheet) |
| **grist-static** | github.com/gristlabs/grist-static | Menampilkan file `.grist` **di situs statis tanpa backend** (seperti PDF, tapi bisa diklik & diberi angka) | JS (WASM) | ✅ **Apache-2.0** (`LICENSE.txt`) | 207 (6) · tanpa rilis | WebBuilder | ✅ **JALUR PUBLIKASI** — staf desa isi Grist → ekspor `.grist` → situs Astro menampilkan **tanpa server & tanpa DB**. ⚠️ loader resmi `https://grist-static.com/latest.js` (CDN vendor) → **vendor sendiri** file-nya, jangan gantung ke CDN pihak ketiga |
| **APITable** | github.com/apitable/apitable | Airtable alternatif (open-core) | TS | ⚠️ AGPL-3.0 | 15.693 (95) · **0 commit/60d** (push 6 Sep) · rilis terakhir `v1.14.0-beta` | — | 🚫 **MATI** — jangan dipakai |
| **undb** | github.com/undb-io/undb | Airtable alternatif ringan | TS | — | 2.971 · **ARCHIVED** (README: *“Moved to Teable”*) | — | 🚫 arsip |

### 🚨 Kotak merah: NocoDB (⭐ terbanyak, artikel paling sering merekomendasikan) = **Sustainable Use License**

- Kutipan **`LICENSE.md`** (dibaca langsung): *“You may use or modify the software **only for your own internal business purposes** or for non-commercial or personal use. **You may distribute the software or provide it to others only if you do so free of charge for non-commercial purposes.**”* + *“Content of branches **other than** master and develop are **not licensed**.”*
- Artinya: **memasang NocoDB sebagai bagian paket berbayar ke klien = melanggar klausul distribusi** (kita menagih jasa). Boleh: NocoDB di server kita **untuk kebutuhan internal Webuild** (mengelola data/prospek sendiri).
- Ini **keluarga yang sama dengan n8n (#98)** — dan sekarang kejadiannya di kelas “database UI”. Jangan percaya kata “Free & Self-hostable” di deskripsi repo: itu **klaim pemasaran**, bukan lisensi.

### 🧾 Gerbang ketiga (service & image) — angka 17 Des 2026, dari Docker Hub API

| | service dari compose | image | catatan |
|---|---|---|---|
| Grist | **1** (`grist`) | **329,2 MB** | paling ringan + lisensi Apache-2.0 |
| NocoDB | 1 (SQLite) s/d +Postgres+Redis | **246,7 MB** | image ringan — **tapi lisensinya yang memblokir**, bukan beratnya |
| Baserow | **2** (`baserow_all_in_one` + `mailhog`) | **616,2 MB** | MIT, tapi Django+Postgres = berat untuk VPS 1,9 GB |
| Teable | **3** (`teable` + `postgres:15.4` + `redis:7.2.4`) | **639,6 MB** | AGPL |

> ⚠️ **Jujur:** VPS ini **tidak punya `docker`/`podman`** (`docker: command not found`) → semua angka di atas = **analisis statis** (compose + registry), **bukan** hasil menjalankan container. Jangan tulis “sudah diuji jalan” untuk kelas ini sampai ada mesin ber-docker (PC user/CI).

### 🎯 Keputusan produk
1. **Default tetap halaman statis + `wa.me`** (nol DB, nol data pribadi warga — pelajaran #97/#103).
2. Klien **minta kelola data sendiri** → **Grist (Apache-2.0, 1 container)**; untuk **publikasi publik** pakai **grist-static** (ekspor → situs statis, **tanpa** server).
3. Butuh **form + API + login** → **PocketBase** (tetap rekomendasi utama, 1 binary).
4. 🚫 **NocoDB** (Sustainable Use) dan **Teable** (AGPL) **hanya** untuk internal; **jangan** pernah masuk paket klien.

### 🔍 Catatan query
- ✅ **`airtable+alternative+in:name,description`** di kelas ini **bukan zonk** (beda dari pelajaran #17): hasil teratas tepat sasaran (NocoDB, APITable, Baserow) — karena “airtable” itu **nama produk**.
- ✅ **`nocodb+OR+baserow+OR+teable`** = memunculkan keempat kandidat + `undb` (archived).
- ⚠️ **`database+gui+in:name,description+stars:>3000`** = **zonk** (Beekeeper Studio, adminMongo = klien SQL desktop, bukan panel data untuk klien).
- ⚠️ **`spreadsheet+database+...`** juga tipis (Rowy = mati sejak 2024).

---

## 📈 WebBuilder / SalesAgent — MUTU SITUS: mengukur pengalaman **WARGA NYATA** (RUM) dengan 3,7 KB, bukan dashboard — riset 2026-12-17

> Katalog sudah punya alat **lab** (Lighthouse/Unlighthouse/axe/Pagefind). Yang belum: **angka dari HP warga sendiri** — LCP/INP/CLS nyata di jaringan 3G desa, bukan MacBook kita. Itu justru angka yang paling menjual ke pemda/pokja lomba.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **web-vitals** | github.com/GoogleChrome/web-vitals | Library **resmi Google** untuk mengukur CWV di browser pengguna (LCP, INP, CLS, FCP, TTFB) — tanpa dashboard, tinggal callback → kirim sendiri | JS (npm/iife) | ✅ **Apache-2.0** | 8.728 (123) · 6 commit/60d (spesifikasi stabil — kelas format #73) · repo **3,3 MB** | WebBuilder + OpsAgent | ✅ **PAKAI** — **terukur**: `dist/web-vitals.iife.js` **8.991 B / 3.345 B gzip**; build *attribution* 15.697 B / 5.503 gz |
| **Beacon kita sendiri** | (kode di `/root/repos/rum-test/rum.js`) | Kirim metrik via `sendBeacon` + fallback `fetch(keepalive)`; flush saat `pagehide`/`visibilitychange` | JS 952 B | ✅ milik kita | — | WebBuilder | ✅ **PAKAI** — **549 B gzip**; digabung web-vitals (core) = **9.943 B raw / 3.782 B gzip** → **masih 2,6× di bawah** kebijakan “tak ada SDK >10 KB gz” (#76) |
| **perfume.js** | github.com/Zizzamia/perfume.js | Library performa + **pengiriman sendiri** (punya `reportPerf`) | TS | ✅ MIT | 3.199 · repo 13 MB | WebBuilder | 🔸 cadangan — `perfume.umd.min.js` **20.678 B / 7.101 gz** (lebih besar, tapi sudah termasuk jalur kirim) |
| **Grafana Faro** | github.com/grafana/faro-web-sdk | SDK RUM lengkap: error, trace, session, korelasi ke Grafana | TS | ✅ Apache-2.0 | 1.160 (138) · **44 commit/60d** · v2.16.1 (14 Des) | OpsAgent | 🚫 **untuk situs klien** — bundle `faro-web-sdk.iife.js` **127.861 B / 42.190 B gzip** = **4×** batas kebijakan kita. Hanya kalau klien memang punya stack Grafana |

### 🧪 Bukti uji (VPS ini, 17 Des 2026 — halaman sintetis 914 B + foto 12 KB, disajikan `python3 -m http.server`)
- **Beacon bekerja end-to-end:** log server menerima `{"u":"/page.html","w":1280,"c":[["TTFB",275.5,""]]}` — jalur `sendBeacon` → HTTP 204 **terbukti**, payload benar (path + lebar layar + metrik).
- **TTFB terukur** (6,8–275,5 ms tergantung run) lewat `PerformanceObserver`.
- ⚠️ **LCP/CLS/FCP TIDAK muncul di harness ini**: `performance.getEntriesByType('paint')` = **`[]`** dan `largest-contentful-paint` = **`[]`** meski sudah dipaksa `Page.setWebLifecycleState(active)` + `Emulation.setDeviceMetricsOverride` (390×844, DSF 2). Backend headless ini **tidak melukis** (sama seperti pelajaran #105) → **bukan** bug web-vitals. Uji LCP/CLS/INP wajib di **Chrome PC user** (atau `chrome-devtools-mcp`, #79).
- 📌 Konsekuensi jujur: untuk paket klien, RUM = **sumber data**, tapi angka LCP/INP/CLS harus dari **browser nyata**. Jangan pernah menulis “LCP terukur X ms” dari harness ini.

### 🎯 Cara pakai (urutan termurah)
1. **Lab dulu** (Lighthouse/Unlighthouse di PC) → perbaiki temuan besar.
2. **Field (RUM)** untuk membuktikan ke klien: `web-vitals` + beacon 549 B → kirim ke **PocketBase/endpoint sendiri** (bukan Google Analytics — PDP).
3. Simpan **p75 per halaman per minggu** → itulah “kartu mutu” yang bisa ditunjukkan ke pemda: *“LCP p75 di HP warga = 1,8 s, CLS 0,02”*.

### 🎁 Bonus (agentic AI): `addyosmani/web-quality-skills`
- **3.318⭐** (subs 25), **MIT** (`LICENSE`, © 2026 Addy Osmani), **86 KB**, created **18 Jan 2026**, **0 commit/60d** = **handbook**, bukan kode aktif (pola kelas format #73).
- Isi (terverifikasi dari tree): **6 SKILL.md** — `web-quality-audit`, `performance`, `core-web-vitals`, `accessibility`, `best-practices`, **`seo`** + `references/` (LCP, INP, CLS, WCAG, A11Y-PATTERNS, SECURITY, **MEASUREMENT**, **RUM**, **STRUCTURED-DATA**) + manifest plugin untuk **Claude/Codex/Gemini** (`.claude-plugin/`, `codex/.codex-plugin/`, `.agents/plugins/marketplace.json`).
- Nilainya: **pasangan alami `chrome-devtools-mcp` (#79)** dan bahan skill Hermes kita sendiri (`core-web-vitals` + `accessibility`) — **ambil polanya**, tulis ulang ke format Webuild (pelajaran #115: prose bisa diabaikan model, jadi tambahkan gate/linter).
- ⚠️ Repo ini **tidak** menyebut Hermes secara resmi → jangan tulis “integrasi Hermes”; ini bahan mentah.

## 💬 WebBuilder / ContentAgent — WIDGET TANYA-JAWAB SITUS KLIEN (chat/FAQ, opsional AI): **dua repo "AI agent UI" terpopuler sudah ARCHIVED** — riset 2026-12-18 (rotasi: agentic AI × web dev)

> Pertanyaan yang dijawab: kalau warga buka situs desa jam 9 malam dan mau tanya "syarat SKTM?", apa yang kita pasang? Katalog belum pernah menyentuh kelas **widget chat/FAQ yang bisa ditanam di situs klien** (Postiz = sosial, RAG arsip = private-gpt, Open WebUI = app berat). Hasilnya: kelas ini **kuburan** — sebagian besar kandidat populer mati/arsip.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Widget kita sendiri** | (kode: `/root/repos/icon-bench/widget.html`) | Bubble "Tanya Desa": 3 FAQ akordeon (`<details>`, **0 JS** untuk akordeon) + tombol `wa.me` berisi pesan terisi + 1 handler toggle (aria-expanded) | HTML+CSS+JS 1 file, ikon inline SVG | ✅ milik kita | — | WebBuilder | ✅ **PAKAI** — **3.832 B / 1.742 B gzip** (= **12%** halaman APBDes 14,1 KB gz). Terverifikasi headless: klik → `hidden:false`, `aria-expanded:true`, 3 `details`, 1 akordeon terbuka; **360 px tanpa overflow** (panel 328 px, `scrollWidth 360 = innerWidth`) |
| **Flowise** | github.com/FlowiseAI/Flowise | Builder agent/chatflow **visual** (drag-drop), punya `FlowiseChatEmbed` untuk widget di situs | Node/TS | 🚫 arsip | 55.620 (392) · **ARCHIVED 13 Agu 2026**, 0 commit/60d, rilis terakhir **3.1.4 (29 Jul 2026)** | — | 🚫 **JANGAN** — README baris pertama: *"Flowise has been archived"*; discussion #6727 (**EOL**): *"we've decided to wind down our operations… As AI models become more capable at reasoning, developers are increasingly relying on new coding agents… The typical rigid workflow low-code approach quickly hits the limit"*. Seluruh org ikut diarsipkan (ChatEmbed, EmbedReact, Docs, SDK) |
| **Chainlit** | github.com/Chainlit/chainlit | Framework UI chat untuk app LLM Python (paling sering direkomendasikan artikel "chatbot RAG") | Python | ✅ Apache-2.0 | 12.490 (58) · **ARCHIVED Sep 2026**, rilis terakhir 2.12.0 (25 Agu 2026) | — | 🚫 **JANGAN untuk fondasi** — notice di README: *"Chainlit is now community-maintained… original team has stepped back (1 Mei 2025)"* → lalu diarsipkan. Pola pelajaran #112 ("memanggil maintainer baru" = sekarat) |
| **Typebot** | github.com/baptisteArno/typebot.io | Form/chat percakapan (typeform-like) + embeddable bubble viewer | Next.js + Postgres + Redis | ⚠️ **FSL-1.1-Apache-2.0** | 10.757 (63) · 24 commit/60d · v3.19.1 (20 Okt 2026) · 94 kontributor · repo **400 MB** | OpsAgent | 🔸 **boleh untuk klien** (lihat catatan lisensi) tapi **4 container** (`typebot-db`+`redis`+`builder`+`viewer`) → berat untuk VPS 1,9 GB. Repo tidak di-clone |
| **Chatwoot** | github.com/chatwoot/chatwoot | Live-chat + email + omni-channel desk (Intercom alternative), widget bisa ditanam | Ruby on Rails + Postgres + Redis + Sidekiq | ✅ **MIT Expat** untuk semua di luar `enterprise/`; `enterprise/LICENSE` = Enterprise License (butuh langganan berbayar) | 41.607 (300) · 100 commit/60d · **v4.21.0 (17 Des 2026)** · 414 kontributor | OpsAgent | 🔸 **aman lisensi, berat infra**: compose = `rails` + `sidekiq` + `postgres` + `redis` + (`vite`/`mailhog` dev) = **±5 container**, Rails+Sidekiq butuh RAM besar → bukan untuk VPS kita, **jangan pasang `enterprise/`** (butuh ToS berbayar) |
| **intergram** | github.com/idoco/intergram | Widget live-chat yang meneruskan pesan ke **Telegram** kita (tanpa DB, stateless) | Node (era Node 6.9) | ✅ MPL-2.0 | 1.416 (35) · **0 commit/60d** · repo 4,8 MB | OpsAgent | 🚫 **jangan** — README-nya sendiri: versi hosted-nya *"will soon start bundling a Loadmill component with the Intergram script"* (injeksi pihak ketiga), dependency 2017, tanpa rilis. Kalau butuh pola: **ambil idenya** (Telegram sebagai backend chat) |
| **ConvoStack** | github.com/ConvoStack/convostack | "Embeddable AI chatbot widget + backend" (paling dekat dengan kebutuhan) | TS/React | ✅ MIT | 260 (5) · **mati sejak Jun 2023** | — | 🚫 mati |
| **sitechat** | github.com/raksbisht/sitechat | Self-hosted AI chatbot dari isi website (RAG + embed) | Python | ? | 46 · proyek satu orang | — | 🚫 terlalu mentah (subs & ⭐ tidak layak jadi fondasi) |

### 🧠 Catatan lisensi Typebot (penting, jangan salah vonis)
`LICENSE` baris 1 = **Functional Source License 1.1, Apache 2.0 Future License (FSL-1.1-Apache-2.0)** — **bukan** AGPL (banyak artikel menyebut AGPL):
- *"Permitted Purpose is any purpose other than a Competing Use"*; Competing Use = *"making the Software available to others in a commercial product or service that substitutes for the Software"*.
- Tapi **Permitted Purposes secara eksplisit mencakup**: *"in connection with **professional services that you provide to a licensee** using the Software"* ⇒ **agensi memasang Typebot untuk klien = diizinkan**.
- Yang 🚫: menjual **layanan "form/chatbot builder" hosted** yang menyaingi Typebot. Setelah **2 tahun** tiap rilis otomatis jadi **Apache-2.0**.
- Bandingkan keluarga lain: **Sustainable Use** (n8n #98, NocoDB #127) = larang memberi ke pihak lain; **Commons Clause** (#32) = larang jual komponen; **FSL** = izin jasa, larang substitusi.

### 🎯 Keputusan produk
1. **Default untuk situs desa = widget FAQ 1 file (1,7 KB gz) + `wa.me`.** Nol backend, nol data pribadi warga, nol SDK pihak ketiga (PDP-friendly).
2. Kalau klien benar-benar minta "AI jawab otomatis": **`llama-server` lokal (pelajaran #68) + RAG arsip (#private-gpt)** di belakang endpoint sendiri — **jangan** pasang Flowise/Chainlit (arsip) atau Chatwoot (Rails, 5 container).
3. Kalau butuh **manusia** yang jawab (bukan AI): Chatwoot satu-satunya yang lisensi bersih & hidup, tapi harus di VPS lain/PC; alternatif termurah tetap **tombol `wa.me`** yang sudah ada di widget.

---

## 🎨 DesignerBot / WebBuilder — IKON & ASET VISUAL: webfont **142 KB** vs inline SVG **608 B** (234×), dan lisensi ikon ≠ lisensi repo — riset 2026-12-18 (rotasi: design/UI)

> Prinsip anti-template kita butuh **ikon sendiri**, bukan ikon font bawaan tema. Yang diukur: berapa berat tiap pendekatan, dan **lisensi mana yang benar-benar berlaku** (set ikon sering "kumpulan lisensi", bukan satu lisensi).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ (subs) / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Lucide** | github.com/lucide-icons/lucide | Set ikon stroke konsisten (1.600+), SVG per file, dipakai shadcn | SVG/JS | ✅ **ISC** (dibaca: `LICENSE` © 2026 Lucide Icons) | 26.580 (62) · **100 commit/60d** · push hari ini | DesignerBot | 🏆 **PILIHAN #1** — **terukur**: 10 ikon inline (phone, map-pin, clock, calendar-days, file-text, chevron-right, menu, search, arrow-right, download) = **3.364 B mentah / 608 B gzip**. Nol request eksternal |
| **Tabler Icons** | github.com/tabler/tabler-icons | 7.000+ ikon, MIT, grid 24 px | SVG | ✅ MIT | 23.058 (108) · **100 commit/60d** · ⚠️ **repo 1,15 GB** | DesignerBot | ✅ cadangan — 10 ikon sama = **4.067 B / 1.008 B gzip** (file-nya lebih verbose). **Jangan clone** (1,15 GB) — ambil per-file via raw |
| **Heroicons** | github.com/tailwindlabs/heroicons | Ikon Tailwind Labs, 24/20/16 px | SVG | ✅ MIT | 23.959 (164) · **0 commit/60d** (push 12 Mei 2026) | DesignerBot | 🔸 **beku** — masih benar (kelas format #73) tapi jangan jadi fondasi baru |
| **Phosphor Icons** | github.com/phosphor-icons/react (core: `phosphor-icons/core`) | 9.000+ ikon, 6 bobot | SVG/React | ✅ MIT | 1.821 (8) core 428 · **0 commit/60d** keduanya | DesignerBot | 🔸 beku |
| **Simple Icons** | github.com/simple-icons/simple-icons | SVG **logo merek** (WhatsApp, DANA, Instagram…) | SVG | ⚠️ repo **CC0-1.0**, **tapi** `DISCLAIMER.md`: *"Simple Icons is released under CC0 — though that doesn't mean to imply that all icons within the project are also CC0"* + **brand guidelines** + data lisensi per-ikon | 26.371 (180) · 43 commit/60d · repo 69 MB | DesignerBot | ⚠️ **hanya untuk logo pihak ketiga, dengan izin merek** — logo bank/e-wallet di footer situs klien = **merek dagang**, bukan soal lisensi kode |
| **Font Awesome Free** | github.com/FortAwesome/Font-Awesome | Ikon + webfont (cara "praktis" yang biasa dipakai tema) | CSS + webfont | ⚠️ **campur, dibaca dari `LICENSE.txt`**: ikon SVG/JS = **CC BY 4.0** (atribusi wajib), webfont = **SIL OFL 1.1**, kode = MIT | 77.085 (1.328) · **0 commit/60d** (push 15 Jul 2026) | DesignerBot | 🚫 **untuk situs klien baru** — **terukur**: `fa-solid-900.woff2` **119.488 B** + `all.min.css` **90.336 B / 22.503 B gz** = **141.991 B over wire** vs **608 B** ikon inline = **234× lebih berat**. Atribusi hilang kalau SVG di-inline |
| **Iconify** | github.com/iconify/iconify | Agregator **289 set ikon** (API JSON, `iconify-icon` web component) | TS/JS | ✅ MIT (kode) — **lisensi mengikuti SET-nya** | 6.452 (23) · 29 commit/60d | DesignerBot | ⚠️ **pakai hanya untuk mencari nama ikon** — komposisi lisensi terverifikasi dari `api.iconify.design/collections`: **154 MIT · 57 CC-BY-4.0 (atribusi wajib) · 32 Apache-2.0 · 12 OFL · 10 CC0 · 7 CC-BY-SA-4.0 (share-alike) · 4 ISC · 5 GPL** (mis. `entypo`, `typcn`, `openmoji` = CC-BY-SA; `dashicons`, `wordpress` = GPL; `fa6-solid` = CC-BY-4.0). Web component-nya **22.529 B / 8.230 gz** |
| **unplugin-icons** | github.com/unplugin/unplugin-icons (bukan `unplugin-icons/…` → 404, pindah org) | Import ikon **saat build** di Vite/Astro (hanya yang dipakai ikut ter-bundle) | TS/Vite | ✅ MIT | 4.960 (10) · 8 commit/60d | WebBuilder | ✅ **alat**, bukan set ikon — jalur kalau ikon dipakai dinamis. Pasang paket data per-set, **jangan** `lucide-static` |

### 🧪 Bukti ukur (VPS ini, 18 Des 2026)
```
lucide 10 ikon inline : 3.364 B mentah / 608 B gzip
tabler 10 ikon inline : 4.067 B / 1.008 B gzip
Font Awesome (woff2 119.488 B + all.min.css gzip 22.503 B) = 141.991 B over wire
  → 234× lebih berat dari lucide inline
iconify-icon web component (CDN) : 22.529 B / 8.230 B gzip + request ke CDN pihak ketiga
@iconify-json/lucide (npm)  : 728 KB unpacked   ← pakai ini
lucide-static (npm)         : 60,5 MB unpacked  ← JANGAN
tabler/tabler-icons (repo)  : 1,15 GB           ← JANGAN clone
```
### 🎯 Aturan ikon Webuild
1. **Ikon = inline SVG saat build** dari **Lucide (ISC)**; salin hanya file yang dipakai (200–500 B/ikon) → 10 ikon ≈ **608 B gz**.
2. **Jangan pakai webfont ikon** (FA/ikon-font lain): 141 KB over wire + atribusi CC BY 4.0 + FOUT.
3. **Kalau menarik dari Iconify, cek `license` set-nya** (`curl api.iconify.design/collections`): CC-BY = atribusi, CC-BY-SA = ikon turunan wajib CC-BY-SA, GPL = hindari.
4. **Logo merek** (WA/DANA/bank/IG) = **merek dagang**: hanya kalau klien memang punya hak/kerja sama, dan jangan dimodifikasi.
5. Tidak ada satupun request ke CDN ikon (PDP + tahan internet lemot).

## 🧬 OpsAgent / WebBuilder — BANYAK SITUS KLIEN DARI SATU TEMPLATE: yang menentukan `update`, bukan `generate` — riset **2026-12-19** (rotasi: web dev)

> Konteks bisnis: dari 1 desa → 1 kecamatan → kabupaten artinya **puluhan situs dari satu kerangka**. Pertanyaan yang benar bukan "apa alat scaffold-nya", tapi **"kalau template kita perbaiki (bug a11y, CSP, ukuran gambar), bagaimana 40 situs klien ikut ter-update tanpa menimpa isi yang sudah ditulis staf desa?"**

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **Copier** | github.com/copier-org/copier | Generator proyek **+ `copier update` (3-way merge)**: template naik versi → proyek klien ikut berubah, jawaban disimpan di `.copier-answers.yml`, file milik klien tidak disentuh | Python 3.10+ (pip/`uvx`) | ✅ **MIT murni** (`LICENSE` dibaca, tanpa klausul tambahan) | **3.791** (subs 18) · **89 commit/60d** (34 manual + 45 bot) · **v9.19.1** 13 Okt · **push 18 Des** · repo 6,9 MB | OpsAgent / WebBuilder | ✅ **REKOMENDASI — satu-satunya di kelas ini dengan jalur update** |
| **cookiecutter** | github.com/cookiecutter/cookiecutter | Generator proyek klasik (Python), paling banyak dipakai artikel | Python | ✅ BSD-3-Clause | 25.205 (subs 220) · **0 commit/60d** · rilis terakhir **v2.7.1 Mar 2026** | — | ⚠️ **BEKU + tanpa `update`** (README tak menyebut update sama sekali). Jangan jadi fondasi |
| **degit** | github.com/Rich-Harris/degit | Salin template repo jadi proyek baru (tanpa `.git` history) | Node | ✅ MIT | 7.967 · 9 commit/60d · v3.10.1 | OpsAgent | 🟡 hanya untuk **sekali buat**; tidak ada update |
| **plop** | github.com/plopjs/plop | Generator file/komponen di dalam repo (micro-generator) | Node | ✅ MIT | 7.688 · **0 commit/60d** · rilis Jan 2026 | — | 🟡 beku; berguna hanya untuk "tambah halaman baru" |
| **hygen** | github.com/jondot/hygen | Generator file berbasis folder `_templates` | Node | ✅ MIT | 5.918 · **mati** (push Jul 2024, rilis 2022) | — | 🚫 |

### 🧪 Bukti uji nyata (VPS ini, 19 Des 2026 — dicoba, bukan dibaca)

`pip` di venv profil tidak ada, **tapi `pip3` ada di tool Python Hermes** (`/root/.hermes/tools/python-3.14.7.../pip3`, pip 26.2.1) → `python3 -m venv` + `pip install copier` = **copier 9.19.1** siap.

```
template mini (copier.yml + template/src/{index.html.jinja,style.css.jinja})
copier copy  -d name_desa=Pamekaran -d warna="#b91c1c" tpl-site desa-pamekaran   → 0,66 s
copier update --trust --defaults desa-pamekaran                                  → 1,49 s
```

| Yang diuji | Hasil nyata |
|---|---|
| Generate situs baru | ✅ `src/index.html` + `style.css` terisi jawaban (judul `<h1>Pamekaran</h1>`, `--brand:#b91c1c`) — **0,66 s** |
| Update template v1→v2 (nav ditambah, file `layanan.html` baru) | ✅ file baru **otomatis dibuat**, `style.css` **di-merge**, `_commit: v2` |
| Klien juga mengedit baris yang sama | 🚨 **KONFLIK git nyata**: `UU src/index.html` + marker `<<<<<<< before updating` → **wajib diselesaikan manusia** |
| Klien punya file sendiri (`src/kontak.html`, `src/klien.css`) | ✅ **tak tersentuh**, update **nol konflik** |
| Isi yang ditulis staf desa di `src/content/*` | ✅ **dipertahankan** setelah template berubah — pakai `_skip_if_exists: ["src/content/*"]` (diuji: profil desa tetap versi staf) |

### 🚨 3 jebakan operasional (semua kena hari ini)

1. **`.copier-answers.yml` TIDAK dibuat otomatis.** Tanpa file itu `copier update` mustahil. Template **wajib** memuat file bernama **`{{ _copier_conf.answers_file }}.jinja`** berisi `{{ _copier_answers|to_nice_yaml }}`. Generate pertama saya sukses tapi senyap tanpa answers file → ketahuan hanya karena `ls -la` (jebakan "sukses tapi tak bisa di-update").
2. **Pisahkan file milik klien dari file template.** Konflik muncul **hanya** kalau kedua pihak menyentuh baris yang sama (terbukti: `UU`). Aturan kerja: template mengelola `src/**` kerangka; **isi & kustomisasi klien di `src/content/**` + `src/klien.css`** (dan daftarkan di `_skip_if_exists`).
3. **`copier update` harus dijalankan dari folder INDUK** dengan path tujuan. Dijalankan di dalam folder proyek → pesan menyesatkan: *"Updating is only supported in git-tracked templates."* ⚠️ `--trust` = template **menjalankan kode** (jinja + tasks) → **hanya** untuk template buatan sendiri.

### 🎯 Keputusan produk
- **Satu template Astro milik kita** (yang sudah lolos gerbang: 14,1 KB gz, 0 JS, a11y `landmark-one-main`/`region` beres, CSP terpasang) → tiap desa = **repo hasil `copier copy`**, bukan fork manual. Perbaikan template = `copier update` di tiap repo klien (**1,5 detik/proyek**, bisa dibatch).
- **Jangan jual "template cantik"** — yang dijual: *"kalau ada perbaikan keamanan/ukuran, situs Bapak ikut diperbarui"* (ini argumen retainer, bukan jualan sekali jadi).
- **Alternatif arsitektur (catat jujur):** kalau klien >30 dan isinya mirip, **monorepo 1 project Astro + content collection** lebih murah daripada 30 repo (1 deploy, 1 update). Copier menang saat tiap desa butuh **repo & domain sendiri** (akses staf, CI, DNS terpisah).
- `cookiecutter` (25k⭐) **jangan** dipakai sebagai alasan "pasti lebih matang": repo-nya **0 commit/60d** dan **tidak punya update** — pola #34/#42 (⭐ warisan) ke-… di kelas tooling.

### 🔍 Catatan query
`coolify OR dokploy OR dokku OR kamal` = kelas PaaS **sudah ada di katalog (14 Okt)** → di-skip. Query yang dipakai: **`copier`, `cookiecutter`, `degit`, `plop`, `hygen` dipanggil langsung** (`gh api repos/O/R`) — bukan search, sesuai pelajaran #40 ("kalau sudah tahu nama proyek, jangan cari").

---

## 🎞️ MotionAgent / DesignerBot — ANIMASI LOTTIE: yang paling terkenal (33k⭐) sudah beku, dan PENERUSNYA 11× LEBIH BERAT — riset **2026-12-19** (rotasi: design/UI)

> Pertanyaan nyata: klien/desainer kirim aset **After Effects** (`.json` bodymovin / `.lottie`). Berapa ongkosnya di situs desa, dan pakai player yang mana?

| Nama | URL | Fungsi | Lisensi | ⭐ | Ukuran **over wire** (diukur `npm pack` + `gzip -9`) | Status |
|---|---|---|---|---|---|---|
| **lottie-web** (`lottie_light.min.js`) | github.com/airbnb/lottie-web | Render Lottie **JSON** → SVG (tanpa expression) | ✅ MIT (`LICENSE.md`, tarball `LICENSE`) | 33.157 (subs 432) · **0 commit/60d** · push **Sep 2025** · repo **358 MB** | **168.394 B / 46.410 B gz** | 🟡 **masih dipakai** — beku tapi format stabil (#73), **pilihan default kalau klien memang punya aset AE** |
| lottie-web `lottie_svg.min.js` / `lottie.min.js` | idem | SVG penuh / semua renderer | MIT | idem | 242.630 / **62.320 gz** · 305.704 / **76.054 gz** | — |
| **@lottiefiles/dotlottie-web** | github.com/LottieFiles/dotlottie-web | Player resmi generasi baru (dotLottie = zip + state machine) | ✅ MIT (`LICENSE` dibaca) | 982 (subs 12) · **65 commit/60d** · **v0.84.0 — 15 Des 2026** | `index.js` 164.949 / **32.254 gz** **+ WASM 1.225.695 / 492.235 gz** = **≈524 KB gz** | 🚫 **untuk situs klien** — 11× lottie_light |
| @lottiefiles/dotlottie-wc | idem | Web component tipis (masih butuh WASM yang sama) | MIT | — | `dotlottie-wc.js` 85.371 / **20.632 gz** **+ WASM 492 KB gz** | 🚫 sama beratnya |
| **LottieFiles/lottie-player** | github.com/LottieFiles/lottie-player | Web component lama | MIT | 1.656 · **ARCHIVED** (push Apr 2026, rilis 2023) | — | 🚫 arsip |

### 🧪 Bukti uji nyata (VPS ini, 19 Des 2026)
- **`lottie_light` benar-benar merender & beranimasi** di Chromium headless: `file://` + `lottie.loadAnimation({renderer:'svg', autoplay:true})` → `<svg>` terbentuk, **6 node**, `currentFrame` **9 → 39 dalam 1 detik** (30 fps, sesuai `fr`). Jadi angka 46 KB gz itu **"jalan"**, bukan cuma kecil di atas kertas.
- **`dotlottie-web` 0.84.0**: inti renderer berupa **`dotlottie-player.wasm` 1.225.695 B → 492.235 B gz** (varian `webgl/` = 541.239 B gz). README-nya sendiri jujur di baris 45: *"The player's WASM engine (~500 KB compressed) **is fetched from a CDN** when the first player is constructed"* — dan `grep` di `dist/index.js` menemukan **`cdn.jsdelivr.net/npm/@lottiefiles/dotlottie-web@0.84.0/...wasm` + fallback `unpkg.com`** ⇒ default-nya **request ke CDN pihak ketiga** (motif #21/#23/#56: kode bebas + ketergantungan luar). Untuk situs klien wajib `setWasmUrl('/js/dotlottie/dotlottie-player.wasm')` + salin dua file tiap upgrade (versi harus cocok, kalau tidak `loadError`).

### 🎯 Aturan animasi Webuild (lanjutan pelajaran #104 — CSS dulu)
1. **Default situs klien: CSS/SVG (0 KB).** Efek masuk/scroll pakai `animation-timeline` (baseline) — bukan library.
2. **Lottie hanya kalau klien/desainer MEMBERI aset AE.** Pakai **`lottie_light.min.js` (46 KB gz)**, **self-host**, **`loading="lazy"`-style**: muat skrip hanya saat elemen masuk viewport (animasi hero saja, maksimal 1 per halaman).
3. **Jangan `dotlottie-*` untuk situs klien** — 524 KB gz = **lebih berat dari seluruh halaman APBDes kita (14,1 KB gz) ×37**, dan default-nya menarik WASM dari jsDelivr (PDP + tahan internet lemot). Boleh hanya untuk **studio internal / presentasi di PC**.
4. **Selalu minta `.json`/`.lottie` + file AE kalau klien mau ubah** — aset Lottie tanpa sumber = animasi yang tak bisa diedit (jebakan serah-terima).
5. Anggaran: 1 animasi Lottie = **46 KB gz** ≈ **15%** dari janji "situs <300 KB" → **tidak boleh** ditambah library motion lain di halaman yang sama.

### 🔍 Catatan query
`lottie in:name,description` → hasilnya **Android/iOS/Swift** (`lottie-android` 35,8k, `lottie-ios` 27k, `CYLTabBarController`, `china-dictatorship`, `gege-circle`) → untuk web **panggil langsung** nama paket (`airbnb/lottie-web`, `LottieFiles/dotlottie-web`). Nama file lisensi: `lottie-web` pakai **`LICENSE.md`** (menebak `LICENSE` = 404 — pelajaran #38 lagi).

## 🎙️ VoiceAgent / ContentWriter — NOTULEN RAPAT: "SIAPA BICARA KAPAN", offline, **255 MB RAM** — riset **2026-12-20** (rotasi: TTS/voice)

> Pertanyaan nyata: rekaman rapat desa/rapat klien (1 jam, HP ditaruh di meja) → bisa jadi **notulen**: transkrip + **label pembicara** + siapa paling banyak bicara? Katalog sudah punya ASR Indonesia (faster-whisper, pelajaran #49–#50) tapi **belum pernah** punya **diarisasi pembicara** (siapa bicara kapan). Dan ternyata **toolkit yang sudah terpasang di VPS untuk TTS juga punya binernya**.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Ukuran | Status |
|---|---|---|---|---|---|---|---|
| **sherpa-onnx** (`sherpa-onnx-offline-speaker-diarization`) | github.com/k2-fsa/sherpa-onnx | Toolkit offline: ASR, TTS, **diarisasi pembicara**, VAD, penanda baca, pemisah sumber suara — CPU, tanpa internet | C++ / ONNX Runtime, binary `linux-x64-shared` **27 MB** | ✅ **Apache-2.0** | **16.721** (subs 120) · **100 commit/60d** | biner 27 MB + model 7,3 MB + 39,6 MB | 🏆 **REKOMENDASI — nol instal baru** (v1.13.8 sudah ada di `/root/repos/tts-test/` untuk TTS, biner diarisasi ikut di dalamnya) |
| **pyannote/segmentation-3.0** (model) | huggingface.co/pyannote/segmentation-3.0 | Model segmentasi "siapa bicara di detik ini" (bahan diarisasi) | PyTorch → ONNX | ✅ **MIT**, **TAPI `gated: auto`** (harus login + setujui syarat dengan token HF) | 4,06 jt unduhan | ~6 MB | ⚠️ lisensi paling jelas, tapi **berkasnya berpagar akun** → butuh token di CI |
| `csukuangfj/sherpa-onnx-pyannote-segmentation-3-0` | huggingface.co/csukuangfj/... | **Konversi ONNX** model di atas (yang dipakai tes hari ini) | ONNX | ⚠️ **`license: null`** — metadata HF **kosong**, tidak ada pernyataan turunan dari MIT | — | 7,3 MB | ⚠️ **pakai untuk uji**; untuk deliverable klien ambil jalur bertoken dari repo asli (pola #114: lisensi bobot ≠ lisensi repo) |
| `3dspeaker_speech_eres2net_base_sv_zh-cn_3dspeaker_16k.onnx` | github.com/modelscope/3D-Speaker *(rilis di repo sherpa-onnx)* | Model **embedding suara** (cetak biru tiap pembicara) | ONNX | ⚠️ **kode repo = Apache-2.0**, tapi **berkas bobot di aset rilis tidak punya file lisensi** & mirror HF-nya `license: -` semua | 3.247 (push 2025-12-08) | 39,6 MB | ⚠️ **belum jelas** — catat, jangan klaim "Apache-2.0" untuk bobotnya |
| **pyannote-audio** | github.com/pyannote/pyannote-audio | Pustaka riset diarisasi (pipeline siap pakai: VAD + segmentasi + embedding) | Python / PyTorch | ✅ MIT | **10.922** (subs 80) · 16 commit/60d | repo **277 MB** | 🔸 **rujukan** — butuh torch (ratusan MB RAM) ⇒ **bukan** untuk VPS 1,9 GB |
| **whisperX** | github.com/m-bain/whisperX | Whisper + **timestamp kata** + diarisasi (gabungan transkrip & label pembicara) | Python / PyTorch | ✅ BSD-2 | **26.956** (subs 154) · **6 commit/60d** | 42 MB | ⚠️ **melambat** (6 commit) + butuh torch → PC/GPU |
| **WhisperLiveKit** | github.com/QuentinFuxa/WhisperLiveKit | ASR **streaming** + diarisasi + terjemahan, API OpenAI-compatible | Python | ✅ Apache-2.0 | **11.473** (subs 59) · **100 commit/60d** | 51 MB | 🔸 untuk **rapat langsung** (real-time) di PC, bukan VPS |
| **meetily** | github.com/Zackriya-Solutions/meetily | **Aplikasi** notulen rapat on-device (rekam → transkrip → ringkas), desktop | Rust/Tauri | ✅ MIT | **33.583** (subs 117) · **71 commit/60d** | 47 MB | 🔸 **pesaing produk** — pelajari alurnya; jangan dipasang di VPS (butuh desktop + model LLM) |
| **MOSS-Transcribe-Diarize** | github.com/OpenMOSS/MOSS-Transcribe-Diarize | **Satu model 0,9B**: transkrip panjang 50+ bahasa + label pembicara + timestamp | Python | ✅ Apache-2.0 | 2.356 (subs 6) · created 2026-05 | 263 KB (kode) | ⚠️ **berat** (0,9B ⇒ RAM ≫ VPS kita); "uji dulu" |
| **FunASR** | github.com/modelscope/FunASR | Toolkit ASR + VAD + tanda baca + diarisasi (riset Alibaba) | Python | ✅ MIT | 21.344 (subs 112) · 100 commit/60d | 126 MB | 🔸 rujukan; bobot terbaiknya Mandarin |

### 🧪 Bukti uji nyata (VPS ini, 20 Des 2026 — biner v1.13.8, CPU, tanpa GPU)

| Uji | Hasil |
|---|---|
| 4 pembicara, 56,86 dtk (`0-four-speakers-zh.wav`) | **15,198 dtk** (RTF **0,267**), MAXRSS **255.980 KB**, **10 segmen**, 4 label (`speaker_00..03`) — jumlah pembicara **benar** |
| Tanpa tahu jumlah pembicara (`--clustering.cluster-threshold=0.90`) | **17,100 dtk** (RTF 0,301) → **segmen & jumlah pembicara IDENTIK** dengan mode `num-clusters=4` ⇒ **kita tak perlu tanya "ada berapa pembicara" ke klien** |
| 9,5 menit (568,6 dtk, 10× loop) | **194,65 dtk** (RTF **0,342**), MAXRSS **289.144 KB** → **1 jam rapat ≈ 20–21 menit proses**, RAM ±0,3 GB |
| Bentuk keluaran | `0.318 -- 6.865 speaker_00` … = **timestamp mulai/selesai per giliran bicara** → bisa dihitung **durasi bicara tiap orang** ("Pak Kades 62%", "Bu Sekdes 11%") |

### 🎯 Aturan buat tim (produk "notulen desa")
1. **Diarisasi = murah & offline** (0,3 GB RAM, RTF 0,34) → boleh jalan di VPS, **tapi tidak bersamaan dengan `llama-server`** (#68: RSS 1,7× bobot) — RAM VPS cuma 1,9 GB.
2. **Kirim hasilnya sebagai "giliran bicara", bukan tuduhan:** label `Pembicara 1/2/3` **bukan** nama orang. Nama hanya diisi manusia (risiko salah tuduh di dokumen resmi — sama seperti aturan OCR #35).
3. **Jangan janji "notulen otomatis" sebelum uji audio Indonesia 2 pembicara.** Yang sudah terbukti: (a) transkripsi Indonesia (faster-whisper, #49/#50), (b) diarisasi 4 pembicara (hari ini, audio Mandarin). **Langkah gabung (transkrip × label pembicara) belum diuji** — sesi ini tidak punya **rekaman Indonesia 2 pembicara** (TTS Indonesia hanya 1 suara: `vits-piper-id_ID-news_tts`), dan menguji berkas 1 pembicara cuma mengulang #49/#50. Tulis "belum diuji", jangan mengarang angka.
4. **Model bobot = gerbang lisensi sendiri:** segmentasi asli MIT **tapi gated** (butuh token HF), mirror ONNX **tanpa metadata lisensi**, embedding 3dspeaker **tanpa file lisensi di aset rilis**. Untuk pekerjaan berbayar: ambil model bertoken dari repo asli + simpan catatan unduhannya, atau tanya vendor.
5. **Produk yang realistis sekarang:** *"Rekaman rapat Bapak kami ubah jadi berkas teks bertanda waktu + ringkasan; audio tidak pernah keluar dari server desa"* → jual sebagai **layanan per rapat**, bukan langganan aplikasi.

### 🔍 Catatan query
`speaker diarization in:name,description` **bersih** (10/10 relevan: meetily, FunASR, sherpa-onnx, WhisperLiveKit, pyannote, whisper-diarization, FluidAudio, 3D-Speaker, MOSS). Tambahan `diarization language:python stars:>200` memunculkan whisperX & uis-rnn. ⚠️ Jangan pakai `meeting notes`/`notulen` (menarik aplikasi catatan umum).

---

## 🎬 SocialAgent / MotionAgent — VIDEO PENDEK DARI FOTO (promo UMKM): **12 dtk = 40 KB**, tapi TEKSNYA yang mahal — riset **2026-12-20** (rotasi: social media)

> Pertanyaan nyata: UMKM/desa kirim **5–10 foto** (panen, produk, kegiatan) → mau jadi **video vertikal 12–24 dtk** untuk Reels/TikTok/Status WA, tanpa langganan Canva/CapCut. Katalog sudah punya angka **video nyata** (#82: 1080p = 6,7 MB/10 dtk); ini kelas yang **berbeda**: foto diam + gerak halus + teks.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **ffmpeg** (`zoompan` + `subtitles`/`drawtext`) | ffmpeg.org | Rakit slide + Ken Burns + teks + encode — **sudah terpasang** | C | ✅ LGPL/GPL (build kita `--enable-gpl`, #82) | — | 🏆 **PAKAI** — sudah di VPS, hasil terukur di bawah |
| **Remotion** | github.com/remotion-dev/remotion | Video **sebagai kode** (React) — render programatik | React / TS | 🚨 **"Remotion License"** (API: `NOASSERTION`): **gratis** untuk individu / **perusahaan ≤3 karyawan** / nirlaba; **wajib lisensi berbayar** di atas itu; **dilarang menjual/menyewakan turunan Remotion** | **80.390** (subs 215) · **100 commit/60d** · v4.0.550 (14 Des 2026) | ⚠️ **bukan open source** — boleh dipakai sekarang (kita <3 orang), **catat risiko** saat tim membesar / saat menjual "alat bikin video" |
| **video-talkcraft** | github.com/Vincentwei1021/video-talkcraft | **Agent skill** (SKILL.md + 108 "kartu animasi" + 3 lapis verifikasi): ubah Claude Code/Codex jadi studio motion untuk video voiceover, render lewat Remotion | Markdown + Remotion | 🚨 **PolyForm Noncommercial** (badge README + `LICENSE`) | **2.894** (subs **6** = rasio 482:1) · created 2026-08-22 · push 14 Des | 🚫 **tidak boleh dipakai untuk kerja klien**; **tirulah POLA-nya** (kartu animasi bernomor + verifikasi berlapis). Runtime `node_modules` **760 MB** (190 MB browser) |
| **videoshow** | github.com/h2non/videoshow | Slide foto → video (node, bungkus ffmpeg) | Node.js | ✅ MIT | 904 (subs 19) · **0 commit/60d** (push Jan 2026) | ⚠️ beku — tak perlu; ffmpeg langsung lebih jelas |
| `ffmpeg-video-slideshow-scripts` | github.com/tanersener/... | Skrip shell slide-video | Bash | ✅ MIT | 505 (subs 20) · push 2023 · repo **533 MB** | ⚠️ usang, jangan clone |
| **diaporama** | github.com/gre/diaporama | Mesin slide beranimasi | JS | ISC | 781 (subs **1**) · **ARCHIVED** (push 2018) | 🚫 arsip |

### 🧪 Angka nyata (VPS ini, 20 Des 2026; foto 1200×800 → 1080×1920, `zoompan` 12 dtk)

| Varian | Ukuran | Waktu encode | Catatan |
|---|---|---|---|
| 1080×1920, 12 dtk, crf28, **tanpa teks** | **39.922 B** (≈26 kbps) | 3,65 dtk (RSS 315 MB) | 1 menit ≈ **200 KB** — **170× lebih ringan** dari 1080p footage nyata (#82) |
| 1080×1920 + **teks libass** (crf28) | **123.015 B** | 4,73 dtk (RSS 336 MB) | **3× lebih besar**: encoder harus mempertahankan tepi huruf tajam |
| 1080×1920 + teks, **crf34** | **87.336 B** | 3,05 dtk | turun 29% — cukup untuk teks tetap terbaca |
| 720×1280 + teks | **62.511 B** | 3,05 dtk (RSS 198 MB) | **pilihan default** untuk Status WA (hemat kuota warga) |
| 24 dtk, 720×1280, 6 slide, tanpa teks | **49.718 B** (16,6 kbps) | 5,00 dtk | 1 menit ≈ **124 KB** |
| Teks **ditanam sebelum** `zoompan` | **181.563 B** | — | 🚨 **paling boros (4,5×)**: teks ikut di-zoom → bergerak terus → mahal. **Jangan** taruh teks di dalam rantai zoom |
| Verifikasi isi | OCR frame 2 dtk → `Pamekaran - Panen Raya 2026` **terbaca** | | bukti artefak, bukan klaim |

### 🎯 Aturan video pendek Webuild
1. **Jangan beli tool.** `ffmpeg` + `zoompan` + `subtitles` cukup untuk 90% kebutuhan promo UMKM/desa; hasilnya **40–120 KB per 12 dtk**.
2. **Teks: taruh SETELAH zoom** (atau lapisan statis), **jangan** sebelum `zoompan` (4,5× lebih besar), dan pilih **crf32–34** kalau teksnya sedikit.
3. **720×1280 crf28** = default ke warga (WA/TikTok menerima 720p); 1080×1920 hanya untuk unggahan utama IG/YouTube.
4. **Remotion**: boleh untuk produksi kita sendiri **selama ≤3 orang**; kalau nanti menjual "paket video otomatis" sebagai produk, **wajib lisensi berbayar** — catat di peta risiko.
5. **Skill oranye = haram:** video-talkcraft (PolyForm NC) **bagus polanya** (kartu animasi + verifikasi), **jangan salin filenya** — tulis ulang resep ffmpeg kita sendiri.

### 🔍 Catatan query
`video from photos in:name,description` = **ZONK** (scraper Facebook/IG, library iOS, repo profil). `slideshow video in:name,description+stars:>200` = jauh lebih baik (videoshow, diaporama, ffmpeg-slideshow-scripts, + proyek "agent skill" motion). Pola #40/#61 berlaku: **tools yang dicari justru tidak menyebut dirinya "slideshow"** — Remotion & video-talkcraft ditemukan dari **nama proyek**, bukan kata kunci kategori.

## 🔗 Terkait
- [[06-Tim-Agent/Team Registry]]
- [[03-Proyek/04-Virtual-Office-Visualisasi/README|Proyek 04 — Virtual Office]]

#reposcout #github #katalog

## 🎨 DesignerBot — DESIGN TOKEN dari situs nyata (designlang): CLI 1 perintah + sekali uji — riset **2026-12-21** (rotasi: design/UI + agentic AI)

> Pelengkap jalur token #87 (hulu `designlang`/Dembrandt disebut di sana). Kini diuji nyata: `npx designlang stripe.com` menarik design system situs apa pun → DTCG tokens + Tailwind + Figma variables.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **design-extract (`designlang`)** | github.com/Manavarya09/design-extract | Ekstrak design system situs: DTCG token, Tailwind config, Figma variables, brand book | JS/Node | ✅ **MIT** (dibaca file-nya) | **5.372** (subs 16) · created Apr 2026 · **100 commit/60d** · push 9 Des | 🏆 **PAKAI** — uji nyata di bawah |
| **figmagic** | github.com/mikaelvesavuori/figmagic | Figma → token + aset, aliran DevOps | TS | ✅ MIT | 861 (subs 11) · 1 commit/60d · push 18 Des | ⚠️ hidup tipis — butuh token Figma API; pakai bila sumbernya Figma, bukan situs |
| lukasoppermann/design-tokens | github.com/lukasoppermann/design-tokens | Plugin Figma → JSON Style Dictionary | TS | ✅ MIT | 1.132 · **0 commit/60d** (push Feb 2026) | ⚠️ beku; Format DTCG + Style Dictionary (#87) sudah cukup |
| **video-use** | github.com/browser-use/video-use | Edit video via coding agent (potong filler, color grade, subtitle terbakar) | Python + ffmpeg, SKILL.md | ✅ **MIT** (dibaca) | **32.587** (subs 136) · push 8 Okt · **0 commit/60d** + tanpa rilis | 🚨 **beku saat lahir** — push Oct 2026 lalu senyap; ambil SKILL.md-nya sebagai referensi, jangan pasang |

### 🧪 Uji nyata designlang v7.0.0 (VPS ini, 21 Des 2026 — situs nyata `layanan.desa.id`)
- Butuh browser: `npx designlang install-browser` unduh **Chrome Headless Shell 161 (131,6 MB)** ke `~/.cache/ms-playwright` → jalan di VPS ini (root OK, shell headless Playwright).
- `npx designlang layanan.desa.id -o dl-layanan` → **5,7 dtk**, 38 berkas: `design-tokens.json` (**DTCG valid**, `$value`/`$type`, brand #2489cc/#34495e), `figma-variables.json`, `tailwind-v4.css` + `tailwind.config.js`, `variables.css`, motion tokens (framer/gsap/waapi), `AGENT.md` + `MCP` json, brand html.
- Kualitas heuristik: menemukan 3 font self-hosted + 1 pola gaya, tapi **A11y score 0% (1 pasangan gagal)** — angka a11y-nya kasar, audit sungguhan tetap axe (#91).
- ⚠️ **README penuh banner sponsor/proxy berbayar** — abaikan; alatnya lokal, tanpa kirim data keluar.
- ⚠️ output default `-o design-extract-output`; versi npm (v7.0.0) bisa beda dari HEAD repo (100 commit/60d) → **pin versi** di produksi.

### 🎯 Aturan
1. **Riset desain situs referensi** = 1 perintah: hasil token → masuk pipeline token Webuild (#87) → CSS vars + `@theme` + kartu sosmed satu sumber.
2. **video-use: jangan pasang** (0 commit/60d sejak lahir = pola #94 satu-gelombang); tapi **polanya bernilai**: SKILL.md + folder `helpers/` + ffmpeg — arsitektur yang sama dengan skill kita sendiri. Kalau nanti hidup lagi (commit >0/60d), nilai ulang.
3. figmagic hanya bila sumber desain = file Figma (kuota MCP Figma #92 tetap berlaku).

### 🔍 Catatan query
`design+tokens+figma+in:name,description` = cukup bersih (3 hasil, semua relevan). `agentic browser` = disaring, semua butuh Chrome → PC user (#79/#119), tak ada kandidat VPS baru.


## 🧠 RepoScout/Proyek 2 — "Agen yang menguji dirinya sendiri" (hermes-agent-self-evolution) — riset **2026-12-22** (rotasi: agentic AI)

> Kelas baru: **harness evaluasi skill/prompt** — bukan untuk membangun agen, tapi untuk **membuktikan sebuah perubahan skill tidak menghilangkan pelajaran lama**. Ini menutup celah terbesar kita: 100+ pelajaran RepoScout yang dipatch tanpa uji regresi.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **hermes-agent-self-evolution** | github.com/NousResearch/hermes-agent-self-evolution | Toolkit riset RESMI Nous: evolusi skill/tool-description/system-prompt Hermes + gerbang regresi (DSPy + GEPA), audit dataset, lesson probes, paired permutation test p<0,05 | Python 3.10+ (`dspy[optuna]>=3.5,<4`) | ✅ **MIT** (dibaca: `MIT License / Copyright (c) 2026 Nous Research`) | **6.043** (subs **47**) · created 2026-03-09 · **100 commit/60d** · push **kemarin** · tanpa rilis · repo 1,9 MB | 🏆 **PAKAI (offline terbukti)** — lihat angka di bawah |
| promptfoo | github.com/promptfoo/promptfoo | Uji prompt/agent/RAG + red-team | TS/Node | ✅ MIT | 28.700 (subs 84) · push kemarin | ⚠️ repo **866 MB** — jangan clone; pakai `npx` kalau perlu |
| openai/evals | github.com/openai/evals | Framework + registry benchmark LLM | Python | ✅ MIT | 19.977 | ⚠️ umum/benchmark publik, bukan skill kita |
| future-agi/future-agi | github.com/future-agi/future-agi | Platform eval + observasi agen | Python | (belum dibaca) | 3.734 | ⚠️ platform penuh (berat), belum diuji |
| openlit | github.com/openlit/openlit | Observability OTel untuk LLM/agen | TS/Python | (belum dibaca) | 3.175 | ⚠️ kelas observability — butuh stack, belum diuji |

### 🧪 Uji nyata di VPS ini (22 Des 2026, Python 3.14.7, venv 4,3 MB → `dspy 3.5.1` terpasang tanpa error)
| Yang dijalankan | Hasil |
|---|---|
| `python -m evolution.core.dataset_builder audit examples/golden-datasets/demo-skill` | **2 train / 1 val / 6 holdout**, entropy kategori 0,8097, 0 near-duplicate, `leakage: []` |
| `python -m evolution.verification patch-union examples/patch-union/regression.json` | **exit 1**, `hold: true`, `lost: [["reply","size"]]` → dua perbaikan bagus yang digabung tetap bisa **merusak** (balasan melewati batas ukuran) |
| …`preserved.json` | **exit 0**, `hold: false`, `lost: []` |
| `python -m evolution.skills.evolve_skill --skill <skill kita> --dry-run` | **Size OK: 99.014/99.014 chars** (batas = ukuran baseline, **bukan** 15.000 mutlak) · `skill_structure` OK · **“No SKILL.probes.jsonl: 4 lesson-like passage(s) are unguarded”** |
| **Probe tanpa model** (`extractive_responder`, skill RepoScout NYATA) | kandidat **utuh** → `pass`, 4/6 calls · kandidat **lesi** (paragraf anchor dibuang) → **`regression`**, `missing ['rembg'] 2/2 samples`, 6/6 calls ✅ |
| `python -m pytest -q` (suite repo) | **1081 passed, 16 skipped, 120,3 dtk** di Python 3.14.7 — repo sehat, bukan proyek rapuh |

### 🎯 Aturan & batasan (jujur)
1. **Probe bisa jalan tanpa model** → gerbang regresi skill **gratis**; ini yang langsung kita pakai. Live GEPA (yang benar-benar *memperbaiki* skill) butuh model: `--eval-model`, `--optimizer-model`, `--api-base http://127.0.0.1:8000/v1` → cocok dengan `llama-server` lokal (#68), **belum diuji** (0,6B bukan kandidat untuk tugas menilai, lihat #68).
2. **Anchor probe ≤2.000 char dan harus substring verbatim**; `run_probes` menolak jalan tanpa `max_model_calls` (preflight budget).
3. ⚠️ **Paragraf SKILL.md kita terlalu gemuk**: paragraf yang memuat pelajaran #32–#38 = **5.940 char** dalam SATU blok → lesi satu anchor menghapus 7 pelajaran sekaligus, jadi daya uji gerbang kasar. Kalau mau probes serius: **satu pelajaran = satu paragraf** (baris kosong antar pelajaran).
4. `--apply` menimpa SKILL.md lokal, **tidak** commit/PR/deploy; default sumber tak disentuh. Untuk skill kita: jalankan di **salinan** dulu, bandingkan `skill.diff` + `metrics.json`.
5. **Data boundary**: live run mengirim isi contoh ke provider; jangan pakai transkrip klien/NIK sebagai dataset.

### 🔍 Catatan query
`llm eval in:name,description` = benchmark/framework umum (openai/evals, evalscope) — **tidak** menemukan toolkit yang mengevaluasi *skill agen*. `prompt testing in:name,description` = jailbreak pack & LangGPT (berisik). Yang tepat: **cari nama proyek** (`hermes-agent-self-evolution`) setelah tahu dari ekosistem — pola #40/#72 (ekosistem Hermes = kelas repo sendiri).

## 📤 OpsAgent/WebBuilder — "Klien kirim file besar + arsip dokumen" (copyparty) — riset **2026-12-22** (rotasi: web dev/ops)

> Masalah nyata: foto/video klien dikirim lewat WA → dikompres, pecah, hilang di chat. Butuh **satu halaman upload** di server kita dengan tautan, tanpa langganan WeTransfer/Drive.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **copyparty** (`copyparty-sfx.py`) | github.com/9001/copyparty | File server portabel: upload **resumable** (up2k), dedup, thumbnail, pencarian, share-link sementara, WebDAV/SFTP/FTP/TFTP/SMB, OPDS/RSS | **1 file Python**, nol dep wajib | ✅ **MIT** (dibaca) | **47.706** (subs 133) · created 2019 · **13 commit/60d** · **v1.20.29 (4 Des 2026)** · repo 9,9 MB · sfx **1,2 MB** | 🏆 **PAKAI** — uji nyata di bawah |
| **dufs** | github.com/sigoden/dufs | File server 1 binary Rust: upload, WebDAV, auth | Rust | ✅ Apache-2.0 | 11.349 (subs 57) · **36 commit/60d** · v0.48.0-rc2 (21 Des) · repo 1,5 MB | ⚠️ **belum diuji** — alternatif paling ringan |
| **miniserve** | github.com/svenstaro/miniserve | File server 1 binary + upload | Rust | ✅ MIT | 8.263 (subs 46) · 12 commit/60d · rilis **8 Apr 2026** | ⚠️ hidup tipis, belum diuji |
| **Erugo** | github.com/ErugoOSS/Erugo | File sharing ber-UI (Laravel+Vue): tautan, kedaluwarsa, kuota | PHP/Laravel | ✅ MIT | 1.221 (subs 12) · **100 commit/60d** · v0.5.2 (20 Des) · repo 48 MB | ⚠️ butuh PHP+DB — hanya kalau perlu UI kaya |
| **timvisee/send** | github.com/timvisee/send | Fork `mozilla/send`: enkripsi di browser, tautan sekali-unduh | Node + Redis + S3 | ✅ MPL-2.0 | 5.988 (subs 30) · **fork: true** (`parent: mozilla/send`) · 20 commit/60d | ⚠️ stack 3 layanan — bukan untuk VPS 1,9 GB |
| 🚫 **mozilla/send** | github.com/mozilla/send | (aslinya) Firefox Send | — | MPL-2.0 | **13.224** tapi **ARCHIVED** (push 2021-05-21, subs 7) | 🚫 arsip — jangan ikut tutorial lama |
| 🚫 **filebrowser/filebrowser** | github.com/filebrowser/filebrowser | File manager web 1 binary | Go | ✅ Apache-2.0 | **35.796** (subs 340) tapi **ARCHIVED** (push 31 Jul 2026) | 🚫 arsip — ⭐ besar ≠ hidup (#131 lagi) |
| 🚫 **stonith404/pingvin-share** | github.com/stonith404/pingvin-share | File sharing "ringan & cantik" | TS | ✅ BSD-2 | 4.637 tapi **ARCHIVED** (push 18 Mei 2026) | 🚫 arsip → penerus fork **smp46/pingvin-share-x** (639⭐, 57 commit/60d, v2.4.0-beta 15 Des) |
| 🚫 **transfer.zip-web** | github.com/robinkarlberg/transfer.zip-web | Transfer P2P antar browser | JS | 🚫 **AGPL-3.0** | 1.514 (subs 9) · 100 commit/60d | 🚫 lisensi — jangan untuk situs klien |
| 🚫 YouTransfer | github.com/YouTransfer/YouTransfer | Transfer file self-host | JS | Apache-2.0 | 2.017 · push **2023** | 🚫 beku |

### 🧪 Angka nyata (VPS 2 vCPU/1,9 GB, 22 Des 2026, copyparty v1.20.29)
| Uji | Hasil |
|---|---|
| Unduh `copyparty-sfx.py` (rilis terbaru) | **1.208.903 B** (1,2 MB), jalan di **Python 3.14.7** tanpa pip/dep |
| Boot → `GET /` 200 | **1,0 dtk** |
| RAM (RSS) | worker **73–74 MB** + parent 5,4 MB → **±79 MB** |
| Upload 8 MB (multipart `act=bput`, basic auth) | **HTTP 201**, **27 ms**, ~306 MB/s (loopback) |
| Round-trip 300 KB | unduh **6 ms**, **sha256 identik** (`4cf4f949fc0091…`) |
| Upload ganda file sama | dibuat file baru `uji.bin-<ts>-<rand>.bin` → **dedup TIDAK default** (pakai `--dedup`) |
| **Izin** `-v dir::r:w,admin` | anon upload **403** ✅ · anon baca **200** ✅ · admin upload **201** ✅ |
| **Izin salah** `-v dir::A` (atau tanpa argumen) | anon upload **201** 🚨 — **semua orang admin** |
| `POST act=delete` oleh anon | **HTTP 200** tapi file **tetap ada** (9 file sebelum = 9 sesudah) → **kode status bukan bukti aksi** |

### 🎯 Aturan pakai
1. **Resep intake klien**: `python3 copyparty-sfx.py -p 3923 -a admin:<pass> -v /srv/intake::r:w,admin --no-thumb` → halaman upload + tautan per folder; WebDAV untuk backup dari PC. Sintaks izin = **4 field**: `SRC:DST:PERM_UMUM:user:PERM` (bukan `r,admin:w` — itu **gagal senyap** dan jadi “semua orang boleh upload”).
2. **Jangan pernah** menjalankan tanpa `-v`/dengan `::A` di server publik — default-nya **anonim bisa menulis**.
3. **Uji izin dengan efek, bukan status**: cek `ls` folder setelah `POST` (delete anonim balas 200 tanpa menghapus).
4. Batasi ukuran & tipe di level volume (`--shr`, upload rules) + taruh di belakang TLS; share-link sementara lewat UI (belum diuji otomatis).
5. Arsip dokumen desa = **copyparty sebagai backend**, bukan filebrowser (arsip) / pingvin (arsip).

### 🔍 Catatan query
`file transfer self-hosted in:name,description` = 5/10 hasil nyambung (YouTransfer, transfer.zip, Erugo) tapi **yang terbaik tidak muncul** — `copyparty` hanya ketemu setelah **memanggil nama proyek** (#40). `p2p file sharing in:name,description` = zonk (WebRTC demo, config OpenWrt, `china-dictatorship`-style noise). ⇒ kelas ini pakai **nama proyek** (`copyparty`, `dufs`, `miniserve`, `filebrowser`, `pingvin`).

## 🖼️ WebBuilder / DesignerBot — "GAMBAR MUNCUL HALUS": blurhash / thumbhash / LQIP — riset **2026-12-23** (rotasi: design/UI)

> Masalah nyata: foto desa (galeri, profil UMKM, produk) muncul "pop" dari kotak abu-abu → terasa murah. Placeholder blur bikin kesan modern, tapi **harganya sering lebih mahal dari gambarnya**. Diuji nyata di VPS (sharp + node 26.7, foto uji **1600×1200 = 85.462 B**).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **unlazy** | github.com/johannschopplich/unlazy | Lazy-load native (`loading="lazy"`) + **placeholder BlurHash & ThumbHash** (decode di SSR/klien), dukung `<picture>`, sadar-LCP | TypeScript, **vanilla JS** (IIFE) | ✅ **MIT** (dibaca) | **891** (subs 4) · **69 commit/60d** · **v3.1.0 (3 Des 2026)** · repo 3,9 MB | ✅ **PAKAI** (kalau perlu thumbhash) — decoder `unlazy.inline-decoder.iife.js` **3.265 B / 1.832 B gz** |
| **thumbhash** | github.com/evanw/thumbhash | Algoritma placeholder **21 byte** (base64 28 char) — ada di Swift/JS/Go/PHP dll. | C/Swift + port | ✅ **MIT** | **4.251** (subs 14) · **0 commit/60d** (push Mei 2024) · repo 105 KB | ⚠️ **0 commit ≠ mati** — ini **spesifikasi** (kelas QR #73); `npm thumbhash` jalan & teruji |
| **blurhash** | github.com/woltapp/blurhash | Algoritma placeholder **28 char** (4×3) — paling banyak port-nya | C + puluhan port | ✅ **MIT** | **17.098** (subs 65) · **0 commit/60d** (push Jul 2024) · repo 12 MB | ⚠️ spesifikasi stabil — pakai paket `blurhash` di npm, jangan clone |
| **sqip** | github.com/axe312ger/sqip | LQIP berbasis **SVG** (primitive/trace), lebih artistik, pipeline gambar | TypeScript | ✅ **Unlicense** | 3.425 (subs 20) · 14 commit/60d · repo 32 MB · rilis masih **1.0.0-beta** | 🔸 belum diuji — hanya kalau mau placeholder "berbentuk" |
| 🚫 **lqip-modern** | github.com/transitive-bullshit/lqip-modern | LQIP WebP sharp | JS | 🚫 **tanpa lisensi (NULL)** | 360 · **0 commit/60d** | 🚫 lisensi tidak jelas |
| 🚫 **astro-lqip** | github.com/felixicaza/astro-lqip | Komponen Astro LQIP | TS | MIT | **31** · **0 commit/60d** | 🚫 satu orang, tak dirawat |
| 🚫 **vite-plugin-lqip** | github.com/drwpow/vite-plugin-lqip | Plugin Vite LQIP | TS | MIT | 90 · **0 commit/60d** · rilis terakhir 2024 | 🚫 beku |
| ✔️ **sharp** (LQIP 24 px) | npm `sharp` | `resize(24).webp({quality:40})` → **120 B** → data-URI inline | — | Apache-2.0 | sudah dipakai (#77) | ✅ **DEFAULT Webuild** — nol JS, nol dependensi baru |

### 🧪 Angka nyata (VPS 2 vCPU, 23 Des 2026)
| Uji | Hasil |
|---|---|
| `thumbhash` encode foto 1600×1200 (lewat thumbnail 100 px) | **21 byte → 28 char base64** (`EjkKFYILl3eedndxi0aHeCufs/NJ`), **53 ms** |
| ⚠️ ThumbHash **dirender jadi PNG** (dataURL) | **4.218 B** (PNG 3.145 B) — **35× lebih besar** dari LQIP WebP | 
| `blurhash` (4×3) | **28 char** (`LLDub%={0LIp~AxZIpWB0MNH?Hxt`), encode **31 ms**; decode → JPEG 32×24 **364 B** |
| **sharp LQIP** 24 px WebP q40 | **120 B** → base64 **160 char** (prefix data-URI +23 char), **27 ms** |
| `unlazy` — paket npm v3.1.0 | `unlazy.iife.js` **6.472 B / 2.380 gz** · `unlazy.inline-decoder.iife.js` **3.265 B / 1.832 gz** · decoder thumbhash **1.397 gz** · blurhash **1.879 gz** · png **949 gz** |
| **Titik impas** (hemat 137 char/gambar vs script 1.832 B gz) | **≈13 gambar** — 1 gambar: LQIP inline 183 B vs thumbhash 1.878 B · 20 gambar: 3.660 vs **2.752 B** · 60 gambar: 10.980 vs **4.592 B** |
| Foto yang sama di AVIF (referensi #77) | w480 **6.034 B** · w960 **16.430 B** · w1200 **24.141 B** (q50 effort2) |

### 🎯 Aturan pakai
1. **Default: LQIP WebP 24 px inline** (120 B, base64 160 char) — nol JavaScript, jalan di mana pun, cocok dengan janji "<300 KB".
2. **ThumbHash hanya untuk halaman galeri** (≥ ±13 foto): 28 char/gambar + decoder 1,8 KB gz → baru menang. Pakai `unlazy` (pin **v3.1.0**), attribute `data-thumbhash`, jangan inline PNG-nya (4,2 KB!).
3. Placeholder **bukan pengganti** `width/height` + `aspect-ratio` — gambar tetap harus punya dimensi (CLS!). Placeholder hanya "warna sebelum foto tiba".
4. Untuk hero LCP: **jangan** lazy + jangan placeholder blur — pakai `fetchpriority="high"` (aturan #77).
5. Repo algoritma (blurhash/thumbhash) **0 commit/60d itu normal**: yang dinilai keaktifan = *library* yang kita pasang (`unlazy`, 69 commit/60d), bukan spesifikasinya.

### 🔍 Catatan query
`thumbhash in:name,description` & `blurhash in:name,description` = **bersih** (langsung algoritma + port). `image placeholder blur` = sama tapi tanpa port TS; `lqip in:name,description` = bagus (sqip, lqip-loader, astro-lqip). ⚠️ Kandidat "populer" kelas ini justru beku semua (`astro-lqip` 0 commit, `vite-plugin-lqip` 0, `lqip-modern` 0 + tanpa lisensi) → **panggil nama paket lalu cek commit 60d**, jangan pilih dari ⭐.

## 🎙️ VoiceAgent / ContentWriter — REKAMAN HP BISING → NOTULEN: denoise sebelum transkripsi — riset **2026-12-23** (rotasi: TTS/voice)

> Masalah nyata: rekaman rapat desa dari HP (kipas, jalan, balita) → transkrip ngawur. **Denoiser ternyata sudah ada di biner sherpa-onnx v1.13.8 yang kita pakai** (`sherpa-onnx-offline-denoiser`) — tak perlu repo/instal baru. Diuji dengan **suara TTS Indonesia 20,4 dtk + noise pink** sintetis (bukan rekaman lapangan).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **sherpa-onnx denoiser** | github.com/k2-fsa/sherpa-onnx (tag `speech-enhancement-models`) | `--speech-denoiser-gtcrn-model` / `--speech-denoiser-dpdfnet-model` — **sudah ada di biner** v1.13.8 | C++/ONNX (1 binary) | ✅ Apache-2.0 (toolkit, #50/#51) | 16.721⭐ · 100 commit/60d | ✅ **PAKAI** — 1–5 dtk untuk 20 dtk audio |
| **gtcrn_simple.onnx** | rilis yang sama | Model denoise **535 KB**, RTF **0,064–0,076** | bobot ONNX | ⚠️ asal **MIT** (`Xiaobin-Rong/gtcrn`, 809⭐) tapi aset rilis tak bawa file lisensi; mirror HF semua `license: null` | — | ✅ **default** saat SNR ≥ ~6 dB |
| **dpdfnet2.onnx** | rilis yang sama (HF: `Ceva-IP/DPDFNet`) | Model denoise **10,2 MB**, RTF 0,22–0,23, `attenuation-limit-db=12` | bobot ONNX | ✅ **Apache-2.0** (`cardData.license`, **tidak gated**) | — | ✅ **pilih untuk noise brutal** — jaga suara tak ditekan |
| **rnnoise** | github.com/xiph/rnnoise | Denoise RNN klasik (C, 910 KB) — dipakai di banyak app | C | ✅ BSD-3-Clause | 6.010⭐ (subs 156) · **0 commit/60d** (rilis v0.2 Apr 2024) | 🔸 **belum diuji**; ffmpeg punya filter `arnndn` tapi **butuh file `.rnnn`** |
| **DeepFilterNet** | github.com/Rikorose/DeepFilterNet | Denoise deep-filtering, kualitas tinggi | Python + Rust | ✅ **MIT ATAU Apache-2.0** (file ganda, per-folder) — API `NOASSERTION` | 5.274⭐ · **1 commit/60d** · repo **179 MB** | ⚠️ berat (repo + torch), belum diuji — `sherpa-onnx` lebih ringan |
| **noisereduce** | github.com/timsainb/noisereduce | Spectral gating (Python) | Python | ✅ MIT | 1.887⭐ · **0 commit/60d** · rilis 2024 | 🚫 beku, butuh pip+numpy/scipy |
| ✔️ **ffmpeg `afftdn`** | (bawaan ffmpeg) | Denoise FFT klasik, tanpa model | — | ffmpeg GPL (alat CLI internal, #82) | — | 🔸 **menolong sedikit**, lihat angka |

### 🧪 Angka nyata (VPS 2 vCPU/1,9 GB, 23 Des 2026; audio 20,4 dtk 22.050 Hz → 16 kHz; pink noise)
| Uji | SNR ≈ | Speech | Noise floor | Korelasi ke aslinya | **Recall kata ASR** (faster-whisper base int8, 2 thread) |
|---|---|---|---|---|---|
| bersih (tanpa noise) | 21,0 dB | −24,87 | −45,89 | 1,000 | **92,1 %** |
| **noise 6 dB** | 6,12 dB | −23,36 | −29,47 | 0,858 | 81,6 % |
| → gtcrn (535 KB) | **18,60** dB | −25,93 | −44,53 | 0,965 | **81,6 %** (nol kenaikan!) |
| → dpdfnet2 (10 MB) | 14,83 dB | −25,00 | −39,83 | **0,975** | 84,2 % |
| → ffmpeg `afftdn=nf=-25:tn=1` | 6,67 dB | −25,08 | −31,75 | 0,894 *(lag −25 ms)* | 86,8 % |
| **noise 3 dB** (brutal) | 2,97 dB | −20,92 | −23,89 | 0,647 | **39,5 %** |
| → gtcrn | 13,21 dB | **−31,02** (turun 10 dB!) | −44,23 | 0,885 | 57,9 % |
| → dpdfnet2 | 10,41 dB | −24,80 | −35,22 | **0,925** | **65,8 %** |
| → afftdn | 3,44 dB | −22,58 | −26,02 | 0,697 *(lag −25 ms)* | 63,2 % |

- Waktu: gtcrn **1,57 dtk** (RTF 0,076) · dpdfnet2 **4,76 dtk** (RTF 0,232) untuk audio 20,5 dtk. `ffmpeg` **`anlmdn` CRASH** (`corrupted size vs. prev_size`, core dump) di ffmpeg n9.0.1 → **jangan pakai**.
- **`loudnorm` (EBU R128)**: `input_i` −24,12 → **−16,0 LUFS** ✅ — tapi ⚠️ **keluarannya 192 kHz** (WAV 7,87 MB vs 1,97 MB di 48 kHz) → selalu `-ar 48000` setelahnya.
- ⚠️ **Angka tetap salah walau suara bersih**: "dua ribu dua puluh tujuh" ditranskrip **"2020-7" / "2020-17"** oleh whisper-base pada audio **bersih** → angka di notulen **wajib dicek manusia** (lanjutan #35).

### 🎯 Aturan pakai
1. **Resep**: `sherpa-onnx-offline-denoiser --speech-denoiser-dpdfnet-model=dpdfnet2.onnx --speech-denoiser-dpdfnet-attenuation-limit-db=12 --input-wav=in16k.wav --output-wav=clean.wav` → lalu `ffmpeg -i clean.wav -af loudnorm=I=-16:TP=-1.5 -ar 48000 out.wav`. Resample ke **16 kHz mono** dulu.
2. **Denoise hanya kalau SNR rendah.** Di 6 dB, kenaikan recall cuma 3–5 poin; di 3 dB, 39,5 % → 65,8 %. Jangan janji "transkrip jadi sempurna".
3. **Nilai dengan TRANSKRIP (recall/CER), bukan SNR.** gtcrn menaikkan SNR 6 → 18,6 dB tapi **recall tidak naik**; di noise brutal gtcrn **menekan suara 10 dB** dan kalah dari dpdfnet2 walau SNR-nya lebih tinggi.
4. **Merekam benar > mengolah**: minta HP sedekat mungkin, hindari kipas/AC — denoise tidak mengembalikan kata yang hilang.
5. ffmpeg `afftdn` = penyelamat darurat (nol model), tapi **delay 25 ms** (harus di-align) dan efeknya kecil; `arnndn` butuh file `.rnnn` (belum diuji).

### 🔍 Catatan query
`audio denoise in:name,description` (±766⭐, riset) dan `noise reduction audio` (rnnoise 6k, noisereduce) **nyambung**; `deepfilternet` = nama proyek langsung; `loudness normalization` = repo kecil semua (<150⭐) → **loudnorm sudah bawaan ffmpeg**, tak perlu repo. Yang paling berguna justru **tidak dicari**: `ls bin/` toolkit sherpa-onnx ternyata punya **offline-denoiser, source-separation, VAD** (lanjutan pelajaran #138 "toolkit yang sudah terpasang bisa punya kemampuan kedua").


## 🧠 RepoScout / Proyek 2 — "BACA REPO UTUH BUAT AGEN": repomix (repo → 1 file) — riset **2026-12-24** (rotasi: agentic AI)

> Masalah nyata: agen perlu membaca repo klien/referensi **utuh**, tapi `git clone` repo 500 MB cuma untuk "lihat strukturnya" itu mahal — dan context window tetap terbatas. Kelas ini: **packing repo jadi satu berkas** siap tempel ke LLM. Katalog: **0 sebutan** `repomix`/`code2prompt`/`gitingest` (masih kosong).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **repomix** | github.com/yamadashy/repomix | **Repo → 1 file** (markdown/XML/JSON) untuk LLM: hitung token per file, `--compress` (Tree-sitter), `--remote`, `--mcp` (6 tool), `--skill-generate`, `--token-budget` (exit 1 di CI), Secretlint, `--watch` | TypeScript · Node 26 OK · npm `repomix` **v1.19.0** (rilis 8 Nov) | ✅ **MIT murni** (`LICENSE` dibaca, © 2024 Kazuki Yamada) | **30.090** (subs 73) · **100 commit/60d** · repo 32,7 MB · 1.724 fork | ✅ **PAKAI** — 1 perintah, sudah diuji di VPS ini |
| **code2prompt** | github.com/mufeedvh/code2prompt | Alternatif **1 binary Rust**: source tree + prompt template + hitung token | Rust | ✅ MIT | 7.799 (subs 43) · 51 commit/60d · v4.2.0 (Des 2025) | ✅ CADANGAN — belum diuji |
| **gitingest** | github.com/coderamp-labs/gitingest | Ganti `hub`→`ingest` di URL GitHub → teks siap prompt | Python | ✅ MIT | **16.401** (subs 57) · ⚠️ **0 commit/60d** — commit terakhir di `main` **16 Agu 2025** (padahal `pushed_at` 19 Des 2026) | 🚫 **jangan jadikan fondasi** (#34 lagi) |

### 🧪 Angka nyata (VPS 2 vCPU/1,9 GB, 24 Des 2026 — repomix v1.19.0)

| Uji | Hasil |
|---|---|
| Proyek mini uji (3 file bersih + 1 file berisi kunci) | **545 token** (setelah file berkunci dibuang), 2.362 char, **1,97 dtk**, MAXRSS 178 MB |
| Repo repomix sendiri (`--depth 1`, **1.482 file**) | **1.602.755 token** / 6.061.084 char / **out 6,6 MB** — 6,04 dtk, RSS 379 MB |
| ↳ `--compress` | **1.131.873 token (−29 %)** — 9,11 dtk, RSS **717 MB** (swap naik ke 2,5 GB) |
| `--remote sindresorhus/slugify` | 13 file → **15.967 token**, 1,66 dtk, RSS 177 MB (clone sementara sendiri) |
| `--token-budget 100` | **exit 1** (output tetap dibuat) — bisa dipakai sebagai gerbang CI |
| `--mcp` (stdio JSON-RPC) | **6 tool**: `pack_codebase`, `read_repomix_output`, `grep_repomix_output`, `pack_remote_repository`, `generate_skill`, `attach_packed_output` |
| `--skill-generate desa-demo` | `SKILL.md` + `references/{files.md,project-structure.md,summary.md}` = **16 KB** (format Claude Agent Skills — bisa diadaptasi) |
| Secretlint (kunci **berformat asli**: `ghp_…36`, `AKIA…`, `sk-proj-…T3BlbkFJ…`) | **file dibuang utuh** → *"1 suspicious file(s) detected and excluded"* |
| Secretlint (kunci **palsu** `sk-proj-ZZZZZZ9999…`) | **LOLOS** → keluar pesan *"✔ No suspicious files detected"* dan kunci ikut ke output |

### 🚨 4 jebakan (semua kena hari ini)

1. **Deteksi secret bergantung POLA, dan yang dibuang = seluruh file** (bukan disamarkan). Kunci yang tidak cocok pola Secretlint masuk ke output. ⇒ Secretlint = gerbang tambahan, **bukan jaminan**; sebelum kirim ke LLM tetap pakai `--include`/`--ignore` eksplisit.
2. **`.env` aman** — bahkan setelah `.gitignore` dihapus, `.env` tak ikut karena ada di `src/config/defaultIgnore.ts` (bukan dari `.gitignore`). Tapi `.env.local`/`.env.production` **tidak** ada di daftar itu → jangan andalkan.
3. **Output-nya ikut di-pack ulang** di run berikutnya (kalau tidak di-gitignore) → token membengkak 2×. Tulis output **di luar repo** atau tambahkan ke `.gitignore`/`--ignore`.
4. **`--compress` butuh RAM**: 379 → **717 MB** di repo 1.482 file (VPS 1,9 GB → swap). Di repo besar, pakai `--token-count-tree` dulu, jangan langsung `--compress`.

### 🎯 Aturan pakai

- **Rutinitas bedah repo RepoScout**: `repomix --remote O/R --include "README.md,docs/**,src/**" --token-count-tree 500 -o /tmp/x.md` → baca `total tokens` dulu, baru buka file-nya. Repo raksasa (1,6 juta token) **jangan** diumpankan ke LLM — potong dengan `--include` / `--compress`.
- **Jangan taruh output di dalam repo klien** (jebakan #3) dan **jangan pernah kirim hasil pack repo privat ke layanan luar tanpa membaca daftar file-nya**.
- Kalau butuh **MCP**: `repomix --mcp` sudah punya 6 tool — tapi Hermes kita sudah punya `browser_exec` + `gh api`; MCP ini berguna kalau agen perlu *grep di output pack* tanpa memuat semuanya.
- Untuk repo klien yang mau di-audit: pack → `grep_repomix_output` (atau `grep` biasa) → baru minta agen lain baca.

### 🔍 Catatan query
`repomix in:name,description` → langsung ketemu (30k⭐ + 7 turunan). `code2prompt` & `gitingest` juga ketemu lewat **nama proyek** (#40). Frasa umum (`repo to prompt`, `code context llm`) berisik → **jangan**. Pelajaran #34 sekali lagi: `gitingest` 16.401⭐ `pushed_at` 19 Des 2026, tapi commit terakhir di `main` = **Agu 2025** — **`pushed_at` menipu, selalu cek `commits?per_page=3`**.

## 🌐 WebBuilder — SITUS DESA 2 BAHASA (ID/EN): i18n **sudah bawaan Astro** — yang dicari justru `site:` — riset **2026-12-24** (rotasi: web dev)

> Kebutuhan nyata: desa wisata / UMKM yang mau punya versi Inggris (tamu, diaspora, pembeli luar). Katalog: **0 sebutan** `i18n`/`hreflang`/`paraglide` (baru muncul sebagai kata di deskripsi). Pertanyaan: perlu library, atau cukup bawaan Astro? **Diuji build nyata di VPS.**

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **Astro i18n (core)** | github.com/withastro/astro (`packages/astro/src/i18n/`, 8 modul) | Routing locale + helper `astro:i18n` (`getRelativeLocaleUrl`, `getAbsoluteLocaleUrl`, `getPathByLocale`), `routing.prefixDefaultLocale`, `fallback` | Astro **7.5.3** | ✅ **MIT** (file `LICENSE` dibaca; API tetap `NOASSERTION` — #67) | 64.836⭐ · 100 commit/60d · rilis **21 Des 2026** | ✅ **PAKAI** — nol library, nol JS |
| **@astrojs/sitemap** | (di monorepo astro, `packages/integrations/sitemap`) | Sitemap + **hreflang resiprokal otomatis** lewat opsi `i18n: { defaultLocale, locales }` | v3.7.8, MIT | ✅ MIT (`package.json` + repo) | — | ✅ **PAKAI** untuk hreflang (terverifikasi) |
| **next-intl** | github.com/amannn/next-intl | i18n untuk **Next.js** (App Router) | TypeScript | ✅ MIT | 4.409⭐ (subs 9) · 100 commit/60d · **v4.17.5 (23 Des 2026)** · repo 172 MB | 🔸 hanya kalau proyek Next |
| **paraglide** | github.com/generaltranslation/paraglide-js | i18n **compiler-based** (tree-shakable, klaim −70% bundle) | TypeScript | ✅ MIT | 857⭐ (subs 2) · 100 commit/60d | 🔸 `inlang/paraglide-js` → **404** (pindah org, #11) |
| **wuchale** | github.com/wuchalejs/wuchale | i18n compile-time, "zero code changes" | TypeScript | ✅ MIT | 424⭐ (subs 3) · push 21 Des | 🔸 belum diuji |
| ⚠️ **astro-i18next** | github.com/yassinedoghri/astro-i18next | Integrasi i18next untuk Astro (paling populer di kelas ini) | TypeScript | ✅ MIT | 590⭐ · **push Jul 2024** (branch `beta`) | 🚫 **BEKU** — jangan untuk proyek baru |

### 🧪 Uji nyata (VPS ini, 24 Des 2026 — Astro 7.5.3, `npm i` 185 paket 125 dtk / 152 MB)

- Config: `i18n: { defaultLocale:'id', locales:['id','en'], routing:{ prefixDefaultLocale:false } }` → **2 halaman** `/` dan `/en/`, build **783 ms** (wall 3,44 dtk, RSS 226 MB).
- Hasil: `dist/index.html` **471 B**, `dist/en/index.html` **245 B**, **0 JS** (nol hidrasi).
- Helper jalan: `getRelativeLocaleUrl('en','/')` → `/en/`; `getAbsoluteLocaleUrl('en','/')` → `https://contoh.desa.id/en/`.
- `@astrojs/sitemap` + `i18n: { defaultLocale:'id', locales:{ id:'id-ID', en:'en-US' } }` → `sitemap-0.xml` memuat untuk **kedua** URL: `<xhtml:link rel="alternate" hreflang="id-ID" …/>` dan `hreflang="en-US" …/>` (resiprokal ✅).

### 🚨 Jebakan: `site:` hilang = gagal SENYAP

- Tanpa `site:` di `astro.config`, `getAbsoluteLocaleUrl` **tidak error, tidak warning (0 warn)** — dia mengembalikan **path relatif** (`/en/`) → `<link rel="alternate" hreflang="en" href="/en/">` = **hreflang tidak valid** di mata Google.
- **Astro tidak menambahkan `<link rel="alternate">` otomatis.** Halaman `/en/` yang tidak ditulis sendiri punya **0 alternate** → hreflang harus resiprokal (kedua arah) dan absolut; di situs desa yang punya 20+ halaman ini rawan lupa → pakai **`@astrojs/sitemap`** (satu tempat) daripada tulis tangan per halaman.
- `<html lang>` juga **tidak** di-set otomatis (tetap tulis manual per locale).

### 🎯 Aturan produk

1. **Situs desa 2 bahasa = Astro bawaan + sitemap i18n.** Nol library, nol JS, tambahan ukuran cuma beberapa byte HTML.
2. Wajib set `site:` + `hreflang` resiprokal + `x-default` → **masuk checklist rilis** (kalau tidak, situs Inggris desa tak terindeks benar).
3. Struktur: `src/pages/index.astro` (id) + `src/pages/en/index.astro`; kamus teks di satu file kunci (`t = {...}`) supaya staf desa tinggal minta ubah teks.
4. Naik ke **next-intl** hanya kalau situsnya Next.js; **jangan** pakai `astro-i18next` (beku Jul 2024).

### 🔍 Catatan query
`i18n in:name,description+language:typescript` = 10 hasil pertama **didominasi framework/boilerplate** (`SaaS-Boilerplate`, `nestjs-boilerplate`, `angular-example-app`) → yang berguna hanya lewat **nama proyek** (`next-intl`, `paraglide`, `wuchale`) atau **query framework**: `i18n+astro+in:name,description` (kelas kecil, 6 hasil, langsung nyambung). `hreflang in:name,description` = **zonk** (modul PrestaShop/Magento, skill SEO). **Pelajari dulu apa yang sudah ada di produk induk** (#58) sebelum cari library.

## 📊 WebBuilder / OpsAgent — DATA DESA → TABEL & DASBOR (SQLite + Datasette) — riset **2026-12-25** (rotasi: web dev)

> Kebutuhan nyata: **transparansi APBDes** — 60–300 baris anggaran yang harus bisa difilter & diunduh staf desa/warga tanpa menambah Postgres. Katalog: **0 sebutan** `datasette` / `observable` / `evidence`. Pertanyaan: perlu server data, atau cukup statis? **Diuji nyata di VPS.**

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **Datasette** | github.com/simonw/datasette | Jelajah + publikasi data: SQLite → web UI, **JSON API**, CSV, facet, filter URL | Python 3.14, ASGI/uvicorn, SQLite 3.53.1 | ✅ **Apache-2.0** (LICENSE dibaca) | 11.854⭐ (subs 104) · 100 commit/60d · **1.0a49 (16 Des 2026)** · stable **0.65.7 rilis 8 Des 2026** | ✅ **PAKAI — panel internal staf desa** (bukan halaman publik) |
| **datasette-lite** | github.com/simonw/datasette-lite | Datasette **di browser** (Pyodide/WASM) → bisa jadi situs statis mandiri | JS + Pyodide 314.0.8 | ✅ Apache-2.0 | 426⭐ (subs 3) · push 20 Des · npm `datasette-lite` **0.1.0-alpha.3**, **18,1 MB** (45 file) | ⚠️ UJI DULU — 18 MB, alpha; halaman terpisah saja |
| **datasette-dashboards** | github.com/rclement/datasette-dashboards | Plugin dashboard (chart + layout) di atas Datasette | Python | ✅ Apache-2.0 | 178⭐ · push 21 Des | 🔸 belum diuji |
| **datasette-agent** | github.com/datasette/datasette-agent | Agen LLM untuk Datasette (tanya data → SQL) | Python | ✅ Apache-2.0 | 134⭐ (subs 1) · created Nov 2025 · push 23 Des | 🔸 belum diuji (butuh LLM) |
| ⚠️ **Observable Framework** | github.com/observablehq/framework | SSG untuk data apps / dashboard | TypeScript | ✅ ISC | 3.714⭐ (subs 28) · **0 commit/60d** (commit terakhir **15 Mei 2026**) · rilis 1.13.4 **Mar 2026** | 🚫 **BEKU** — jangan fondasi |
| **Evidence** | github.com/evidence-dev/evidence | BI-as-code (markdown + SQL → situs) | TypeScript | ✅ MIT | 7.222⭐ (subs 38) · 100 commit/60d · **npm terakhir 40.1.8 (6 Feb 2026)** · repo **322 MB** | ⚠️ uji dulu — jangan clone |

### 🧪 Uji nyata (VPS 2 vCPU/1,9 GB, 25 Des 2026 — DB APBDes sintetis 60 baris + view ringkas, 20 KB)

| Aspek | Hasil |
|---|---|
| Install | `pip install datasette` → **0.65.7**; `-U datasette==1.0a49` → venv **61 MB / 44 paket** (Python 3.14.7, `pip` hanya ada di `/root/.hermes/tools/python-3.14.7*/bin/`) |
| Boot | **0,77 s** (normal) · **0,47 s** dengan `-i` (immutable) · RSS **62 MB** (70 MB sesudah query) |
| JSON `/apbdes/apbdes.json?_size=10` | 1.825 B · **14 ms** · `Content-Type: application/json` · `Cache-Control: max-age=5` |
| Facet (`&_facet=bidang`, 60 baris) | 11.464 B · **6,7 ms** |
| CSV `?_format=csv&_size=max` | 4.778 B · **3,7 ms** |
| HTML tabel 20 baris | **55.658 B = 8.016 B gzip** · 151 ms · **baris dirender di server** (tanpa JS tetap terbaca, 1 `<table>`) |
| Aset halaman (12 `<script>` + `app.css`) | **475.637 B mentah = 108.677 B gzip** (`app.css` 44,3 KB gz · `table.js` 23,4 KB gz) → **±117 KB gzip per permukaan** |
| Gzip respons | ❌ **tidak ada** (`Content-Encoding` kosong) → wajib reverse proxy |
| Ekspor saat build | `datasette apbdes.sqlite --get "/apbdes/apbdes.json?_size=max"` → **10.137 B** (60 baris) · CSV 4.778 B |

### 🚨 Jebakan API 1.0 (semua kena hari ini)

1. **1.0 = subcommand `serve`** (`datasette serve -i db.sqlite`), walau `datasette db.sqlite` masih jalan sebagai alias.
2. **`--immutable` sekarang WAJIB argumen**: `--immutable` sendirian → `Error: Option '--immutable' requires an argument.` (rc 2). Yang benar: `-i/--immutable PATH` (path database), bukan flag.
3. **`.csv` → 404 `Invalid format: csv`** → pakai `?_format=csv`.
4. **`Accept: application/json` diabaikan** (server balas HTML 55 KB) → JSON hanya lewat ekstensi `.json`.
5. **1.0 masih ALPHA & rilis mingguan** (a47 2 Des · a48 9 Des · a49 16 Des) → **pin versi**; stable 0.65.7 tetap dirawat (8 Des 2026).
6. `datasette-lite` = **18,1 MB** (Pyodide 13,9 MB) — jauh di atas janji "halaman <300 KB" ⇒ hanya untuk halaman terpisah "jelajah data".

### 🎯 Aturan produk

1. **Datasette = alat staf desa / panel internal** (1 proses, 62 MB, `-i` read-only, SQLite) — **bukan** halaman publik situs desa (117 KB gz + butuh server).
2. **Halaman publik tetap statis**: ekspor JSON **saat build** via `--get` (10 KB untuk 60 baris) → tabel + filter 1 file di Astro (pola pelajaran #93: grafik CSS 945 B gz).
3. Kalau klien wajib punya "penjelajah data": taruh di subdomain internal ber-auth + reverse proxy (gzip), jangan di situs publik.
4. Jangan pilih **Observable Framework** (0 commit/60d); Evidence tunggu diuji (npm 10 bulan, repo 322 MB).

### 🔍 Catatan query
`datasette in:name,description` → **bersih** (10 hasil relevan). `observable framework in:name,description` → 5 dari 8 zonk (`gofr-dev/gofr`, `RagaAI-Catalyst`, `evidently`) dan `evidence analytics in:name,description` → hampir semua palsu/zombie (NameSilo, Phasmophobia hack) → **pakai nama repo/proyek** (#40/#126).

## 🗂️ ContentWriter / WebBuilder / SalesAgent — ARSIP & EKSTRAKSI KONTEN SITUS LAMA (monolith + trafilatura) — riset **2026-12-25** (rotasi: content)

> Kebutuhan nyata: (a) **bukti keadaan** situs klien sebelum migrasi/redesign, (b) **triase 885 peserta lomba** (lihat grafik/teks tanpa buka browser), (c) migrasi konten situs lama → Astro. Katalog: **0 sebutan** `monolith` / `trafilatura` / `archivebox`.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **monolith** | github.com/Y2Z/monolith | Simpan halaman (HTML + CSS + gambar + font) → **1 file HTML mandiri** atau **MHTML** | Rust · **1 binary 8,28 MB** (`monolith-cli-linux-x86_64`) | ✅ **0BSD** (LICENSE dibaca: *"Permission to use, copy, modify … with or without fee"* — tanpa atribusi) | 15.691⭐ (subs 63) · 100 commit/60d · **v2.12.0 (2 Nov 2026)** · repo 5,8 MB | ✅ **PAKAI — arsip bukti** |
| **trafilatura** | github.com/adbar/trafilatura | Ambil **teks utama + metadata** halaman → markdown/txt/JSON; crawler + CLI | Python (pip ke venv) | ✅ Apache-2.0 (LICENSE dibaca) | 7.376⭐ (subs 32) · 100 commit/60d · **v2.4.0 (23 Nov 2026)** · repo 62 MB | ✅ **PAKAI — triase/migrasi** (hasil = bahan, wajib edit manusia) |

### 🧪 Uji nyata (25 Des 2026 · `layanan.desa.id` 57.473 B · `sidoarjokab.go.id` 199.720 B)

| Aspek | layanan.desa.id | sidoarjokab.go.id |
|---|---|---|
| monolith default (`-I`) | **0,18 s** → 57.933 B (2 data-URI), RSS 10 MB | **1,33 s** → **14.701.104 B** (82 data-URI), RSS 91,8 MB = **74× bawaan** |
| monolith `-I -i -F` (tanpa gambar & font) | — | **1.026.603 B · 0,82 s · RSS 20 MB** (**14× lebih kecil**) |
| MHTML (`-m`) | **0,12 s** → 62.036 B | — |
| Isolasi | `src="http` = **0**, `href="http` = 115 (link tetap ke luar), 10 `<script>`, `<title>` utuh | (sama) |
| trafilatura `--markdown --with-metadata` | **0,33 s** · RSS 50,6 MB · 541 B | **1,23 s** · RSS 62,5 MB · 3.658 B |

- Frontmatter trafilatura lengkap: `title · url · hostname · description · sitename · date · language: id · image · fingerprint · filedate` → siap jadi frontmatter Astro.
- 🚨 **Kualitas teks mentah**: bold patah (`dimulai:**Kamis`), butir daftar kosong (`- \n  `), judul bagian ikut terbawa sebagai list → **jangan tayang tanpa edit manusia**.
- ⚠️ **Disk VPS 75 % (9,6 G)** → 885 arsip default bisa makan gigabyte; selalu `-i -F` (atau `-j`) dan cek `ls -l` sebelum menyimpan.

### 🎯 Aturan produk

1. **Sebelum menyentuh situs klien** (migrasi/redesign): `monolith -i -F -o arsip/2026-12-25-slug.html URL` = bukti bisa dibuka offline, 1 file, tanpa dependensi.
2. **Dokumen bukti/hukum** (permohonan, SK, pengumuman): simpan **MHTML** (`-m`) atau PDF (typst) — tahan dibuka bertahun-tahun.
3. **Migrasi konten**: `trafilatura -u URL --markdown --with-metadata --output-dir out/` → frontmatter siap, teks tetap harus diperiksa staf.
4. **Hanya untuk situs milik klien sendiri / bukti internal** — bukan menyalin situs orang (hak cipta).

### 🔍 Catatan query
`monolith web page in:name,description` → tepat (15,7k⭐ + 194⭐ ekstensi WASM-nya). `single-file webpage` = berisik (Obsidian export, tinyML, tugas kuliah) → nama proyek saja. `trafilatura` = langsung. Pembanding yang **belum** diuji: `KosmosisDire/obsidian-webpage-export` (1.378⭐, Markdown + PDF sekaligus), `ArchiveBox`.


## 🔗 WebBuilder / SocialAgent — TAUTAN PENDEK: QR, bio IG, broadcast WA (`desa.id/v/<kode>`) — riset **2026-12-26** (rotasi: web dev × social media)

> Kebutuhan nyata: kode pendek untuk **QR** (pelajaran #73 bilang URL 400 byte → 93 modul = 40 mm), **link di bio IG** UMKM, tautan di poster/WA. Katalog: **0 sebutan** `shlink` / `kutt` / `yourls` / `short link`.
> Diuji NYATA di VPS (2 vCPU · 1,93 GB · Node 26.7.0 · **tanpa docker, tanpa PHP, tanpa cargo**).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **Kutt** | github.com/thedevs-network/kutt | URL shortener: custom slug, expiry, statistik klik, QR (client-side `qrcode.min.js`), API v2, OIDC | Node ≥20 · **SQLite default** (bisa Postgres/MySQL) · 1 proses · repo 5,5 MB | ✅ **MIT murni** (LICENSE dibaca, tak ada klausul tambahan) | 11.255⭐ (subs **78**) · **v3.2.7 (21 Des 2026)** · 2 commit/60d (15 sejak Jun 2026, 2 kontributor aktif → **lambat tapi hidup**) | ✅ **DIPAKAI — bila butuh statistik** (uji nyata di bawah) |
| **YOURLS** | github.com/YOURLS/YOURLS | **Standar de-facto** shortener PHP, plugin banyak | PHP + **MySQL** · repo **511 MB** (vendor) | ✅ MIT (dibaca) | 12.333⭐ (subs 325) · 25 commit/60d · **v1.10.6 (30 Agu 2026)** · sejak 2012 | 🔸 CADANGAN — **QR hanya via plugin komunitas** (`seandrickson/YOURLS-QRCode-Plugin` **36⭐**); butuh PHP+MySQL (tak ada di VPS → **belum diuji**) |
| **Shlink** | github.com/getshlink/shlink | Shortener API-first (REST 88-style), custom domain, statistik, **SQLite default di Docker** | PHP (RoadRunner) · docker 93,2 MB | ✅ MIT (dibaca) | 5.498⭐ (subs 18) · 66 commit/60d · **v5.2.1 (19 Des 2026)** · branch `develop` | ⚠️ butuh **`GEOLITE_LICENSE_KEY`** (akun MaxMind) + `IS_HTTPS_ENABLED` — akun eksternal wajib; **belum diuji** |
| **chhoto-url** | github.com/SinTan1729/chhoto-url | Shortener Rust super-ringan, QR bawaan, expiry, tanpa manajemen user | Rust (Actix) · SQLite · docker `scratch` **5,8 MB** | ✅ MIT (dibaca) | 1.045⭐ (subs 7) · **100 commit/60d** · v7.11.16 (18 Des) | ⚠️ **rilis 0 aset** (docker-only) → **belum diuji** di VPS tanpa docker. Klaim README: <15 MB RAM (belum diverifikasi) |
| *(alternatif nol-service)* | — | **1 file HTML redirect** di host statis yang sudah ada | HTML | — | **371 B / 239 B gzip** | ✅ **DEFAULT Webuild untuk QR/tautan cetak** |

### 🧪 Uji nyata Kutt v3.2.7 (26 Des 2026 · `npm install --omit=dev` → migrate → `node server/server.js --production`)

| Aspek | Hasil terukur |
|---|---|
| 🚨 **Install di Node 26.7.0** | **GAGAL** native build `better-sqlite3@11.8.1`: `error: 'class v8::Object' has no member named 'GetPrototype'` (V8 API berubah, `make` exit 2) → **obat: naikkan ke `better-sqlite3@13.2.0`** (prebuild linux-x64 ada) → install **8,7 dtk**, 213 paket, `node_modules` **218 MB** |
| Migrasi | `npm run migrate` → **10 file, 0,9 dtk** · DB **106 KB** di `db/data` (**tanpa ekstensi**; `DB_FILENAME` default `db/data`) |
| Boot | `GET /` → 302 dalam **0,09 dtk** · **RSS 206 MB** (stabil 200–209 MB sesudah beban) |
| **Redirect tautan anonim** (tanpa hitungan) | **704 req/s** · p50 **1,02 ms** · p90 2,59 · p99 5,24 (500 req keep-alive) |
| **Redirect tautan BER-hitungan** (2 tulis SQLite/hit, `journal_mode=delete`) | **63 req/s** · p50 **15,61 ms** · p99 26,03 → **11× lebih lambat** |
| 🚀 **Setelah `PRAGMA journal_mode=WAL`** | **415 req/s** · p50 **1,75 ms** · p99 10,5 → **6,6×** (WAL 4,1 MB; `-shm` 32 KB) |
| Aset UI shortener | `styles.css` 53,4 KB (**9,5** gz) + `htmx.min.js` 49,2 (15,8 gz) + `qrcode.min.js` 19,9 (7,0 gz) + `main.js` 11,7 (3,2 gz) = 134 KB mentah / **35,4 KB gz** · halaman login 3.795 B · ⚠️ **tanpa gzip** (`Content-Encoding` kosong) → reverse proxy |
| Header redirect | `302`, **tanpa `Set-Cookie`** (privasi aman), body `text/plain` |
| Statistik | disimpan **teragregasi**: 1 baris per tautan (`total`, `br_chrome`, `os_android`, `countries` json, `referrers` json) — 3 hit Chrome = 1 baris `total:3` |

### 🚨 Jebakan yang kena hari ini

1. **Auth JWT = COOKIE `token`**, bukan header. `passport.js`: `jwtFromRequest: req => req.cookies?.token` → **`Authorization: Bearer <jwt>` diabaikan SENYAP** → request dianggap anonim → `400 "Only users can use this field."` (pesan menyesatkan, seolah kita bukan user). Yang benar: `-H "Cookie: token=<jwt>"` atau **API key** (`POST /api/v2/auth/apikey` → header `X-API-Key`).
2. **Nama field slug = `customurl`** (bukan `custom`). Field salah **tidak error** → `201` tapi alamat **acak** (`gysZF9`), slug hilang tanpa peringatan. Validasi: 1–64 char, tolak kata terlarang (`login`, `404`, …).
3. **Tautan anonim tak pernah dihitung**: `if (link.user_id && !isBot)`. Mode publik (`DISALLOW_ANONYMOUS_LINKS=false`) = **statistik selalu 0** — jadi statistik = fitur "akun", bukan fitur shortener.
4. **`isbot` 5.1.19**: `curl/8.5` = bot ✅, `WhatsApp/2.23.20.0 A` (fetcher preview) = bot ✅, **tapi in-app browser WhatsApp/IG/FB (UA Chrome + token app) = MANUSIA** ✅ → hitungan dari WA tetap masuk. (Pelajaran #83 terulang bentuknya: curl bukan pengguna.)
5. **Alamat mati → `302` ke `/404`** (bukan HTTP 404 langsung). Pemeriksa tautan & monitor melihat **302 = sehat**; `curl -L` baru dapat 404 setelah 1 hop. Huruf salah (`/ykux4l`) juga ke `/404` → **kode case-sensitive**.
6. **Kode acak default 6 char campur huruf besar** (`YkUX4L`) → untuk tautan yang diketik/QR desa set **`LINK_CUSTOM_ALPHABET=abcdefghkmnpqrstuvwxyz23456789`** → terverifikasi jadi `27ftf9`, `zsnyy6`, `t36urt`.
7. `securekey` = JWT default dev; **produksi wajib set `JWT_SECRET`** (env.js: `str({ devDefault: "securekey" })`).

### 🎯 Aturan produk

1. **Untuk situs desa statis: tautan pendek = 1 file HTML 371 B (239 B gz)** di host yang sudah ada (`<meta http-equiv="refresh" content="0;url=…">` + `rel=canonical` + `robots noindex`) → **nol service, nol database, nol data pribadi**. Ini default Webuild untuk QR/kartu nama/poster.
2. **Kalau klien benar-benar minta "berapa yang klik"** → Kutt 1 proses + SQLite: **set WAL**, batasi 1 tautan per kunjungan (jangan dipakai untuk 885 situs), reverse proxy untuk gzip. RSS **206 MB** → di VPS 1,9 GB ini harus dihitung (sisa RAM ±300 MB) — layanan pertama yang mati saat memori sempit.
3. **Jangan pasang Shlink** kalau tak mau daftar MaxMind (`GEOLITE_LICENSE_KEY` wajib) — dan jangan YOURLS kalau butuh QR (plugin 36⭐).
4. Kode pendek untuk QR: pakai **huruf kecil semua + 5–6 char** (QR alfanumerik lebih kecil), dan **jangan** taruh NIK/nomor di URL (pelajaran #73).
5. Jangan panggil API Kutt dengan Bearer; dokumentasikan **cookie `token` / `X-API-Key`** di snippet kita.

### 🔍 Catatan query
`url shortener in:name,description+stars:>1000+pushed:>2025-06-01` → **bersih & tepat** (8 hasil, semua relevan: YOURLS, Kutt, Shlink, zws, Cloudflare worker, short-url, awesome-list, chhoto-url). `short link self-hosted in:name,description` → 10 hasil **kecil semua** (≤171⭐) → buang. `shlink`/`kutt` langsung ke nama repo (tapi `kutt` menyeret `kutty`, `kuttl`, `kutta`) → **pakai `owner/repo`**.


## 📸 WebBuilder / DesignerBot — UNGGAH FOTO DARI HP: kompresi + potong DI BROWSER, tanpa library — riset **2026-12-27** (rotasi: web dev × design/UI)

> Kebutuhan nyata: **staf desa memotret kegiatan/produk dengan HP lalu mengunggah ke CMS** (foto 1–4 MB). Katalog: **0 sebutan** `browser-image-compression`, `compressorjs`, `cropperjs`, `cropper`, `react-image-crop`. Sudah ada: `sharp` (encode saat build, #77/#78), Squoosh (alat manual, 0 commit/60d), placeholder LQIP (#147).
> Diuji NYATA di Chromium headless VPS (2 vCPU · 1,93 GB · Node 26.7.0 · npm 11.19.0). Foto uji: `kopi-0.jpg` 3.954.506 B (**ternyata PNG** — magic `89 50`), `pasar-0.jpg` 1.257.469 B (1920×1280, detail tinggi), `kerupuk-0.jpg` 942.018 B (1920×2560).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **browser-image-compression** | github.com/Donaldcwl/browser-image-compression | Kompresi gambar di browser: `maxSizeMB`, `maxWidthOrHeight`, Web Worker, `onProgress`, `preserveExif`, `exifOrientation` | Vanilla JS (ESM/UMD) · **esm 56.841 B / gzip 20.452** · repo 15 MB | ✅ **MIT** (LICENSE dibaca: © 2019 Donald Chan) | 1.724⭐ (subs **9**) · **0 commit/60d** · rilis terakhir **v2.0.2 (Mar 2023)** · push Mar 2024 | 🔸 **CADANGAN** — hanya bila butuh jaminan `maxSizeMB`. 20,5 KB gz = **6,7% anggaran 300 KB** → muat di **halaman admin**, jangan halaman publik; `useWebWorker:false` / `libURL` lokal |
| **miniscript kita** | `/root/repos/imgup-test/miniscript.mjs` | `createImageBitmap → OffscreenCanvas → convertToBlob(webp)` + resize max sisi; opsional loop q untuk target ukuran | Vanilla JS, **742 B / gzip 450** | milik kita | **450 B gz = 45× lebih kecil** dari library | ✅ **DEFAULT Webuild** untuk unggah foto CMS (uji nyata di bawah) |
| **Cropper.js** | github.com/fengyuanchen/cropperjs | UI potong/crop + zoom/rotate (v2 = **Web Components**) | ESM · `cropper.min.js` 50.904 B / **gzip 15.032** · **tanpa file CSS** (shadow DOM) · repo 17 MB | ✅ **MIT** (LICENSE dibaca: © 2015–present Chen Fengyuan) | 13.932⭐ (subs 165) · 4 commit/60d · **v2.3.1 (16 Okt 2026)** | 🔸 **CADANGAN** — API v2 **putus** dari v1 (`getCroppedCanvas` → `sel.$toCanvas`); set area dengan `$change()` eksplisit; uji visual di PC user |
| react-image-crop | github.com/dominictobias/react-image-crop | Crop responsif untuk React | React/TS | ✅ ISC (`LICENSE.md`) | 4.108⭐ (subs 25) · **12 commit/60d** · v12.0.1 (22 Des 2026) | 🔸 hanya bila komponennya React (kita Astro → hindari) |
| JavaScript-Load-Image | github.com/blueimp/JavaScript-Load-Image | Load/scale/rotate + EXIF orientation | Vanilla JS | ✅ MIT (`LICENSE.txt`) | 4.452⭐ (subs 155) · **0 commit/60d sejak 2021** | 🚫 **TUGASNYA SUDAH PINDAH KE PLATFORM** (`createImageBitmap` memutar EXIF sendiri) — pelajaran #58 |
| Squish (addyosmani) | github.com/addyosmani/squish | App batch kompresi di browser (AVIF/JPEG XL/PNG/WebP via jSquash WASM) | React + Vite + WASM | ✅ MIT (LICENSE dibaca) | 1.050⭐ (subs 5) · **0 commit/60d** (Jan 2025) · repo 135 KB | 🔸 alat internal; AVIF = `@jsquash/avif` unpacked **8,36 MB** → berat |

### 🧪 Uji nyata (27 Des 2026 · Chromium headless 1280×577 · file lokal via `python3 -m http.server`)

| Jalur | Opsi | Keluaran | Waktu |
|---|---|---|---|
| browser-image-compression | `maxSizeMB:0.3, maxWidthOrHeight:1600` | kopi(PNG)→ **241.386 B JPEG 1371×779** · pasar→ 249.086 B **822×1236** · kerupuk→ 297.600 B | 362 / 366 / 322 ms (worker) · **202 ms main** |
| sama | `maxSizeMB:0.15, maxWidthOrHeight:1200, fileType:'image/webp'` | kopi → **115.168 B** webp 1028×583 | 558 ms |
| **miniscript 450 B gz** | max **1600**, webp **q0.8** | kopi 277.538 · kerupuk **207.872** (1200×1600) · pasar **623.268** | 367 / 291 / 396 ms |
| sama | max **1200**, **q0.75** | kopi 159.900 · kerupuk 109.094 · pasar 346.710 | 183–229 ms |
| sama | + loop turun q sampai ≤250 KB | kopi 218.200 (458 ms) · pasar **336.376 setelah 1.907 ms — mentok di q0.3** | — |

Sweep `pasar-0` (webp): 1200·q0.8 **394.682** · q0.7 329.460 · q0.6 306.132 · q0.5 281.154 · **960·q0.75 221.002** · 960·q0.6 195.190.

### 🚨 Jebakan yang kena hari ini

1. **AVIF di canvas = PNG SENYAP.** `cv.convertToBlob({type:'image/avif', quality:0.5})` Chromium 145 → **`type: "image/png"`, 219.612 B**, tanpa exception → selalu cek `out.type`. AVIF tetap **di build (`sharp`)**; di browser = WASM 8,36 MB.
2. **Target ukuran jangan lewat kualitas.** `pasar` mentok 336 KB di q0.3 setelah 1,9 dtk; yang menang **dimensi** (library turun ke 822×1236). → pakai lebar tetap (hero 1200 / thumb 480, #77).
3. **`useWebWorker:true` (default) meng-`importScripts(libURL)` — defaultnya jsDelivr** (`…browser-image-compression@2.0.2/dist/browser-image-compression.js`). Blokir `*jsdelivr*` (cache off) **dan** `libURL` salah → tetap **ok 297.600 B** = **fallback senyap ke main thread** → bukan blocker, tapi bukan "nol dependensi luar" (CSP ketat butuh `worker-src blob:`).
4. **Worker tidak lebih cepat** di VPS ini: 362 vs 202 ms (kopi); 322/292/273 vs 202–263 (kerupuk).
5. **EXIF orientation sudah native**: `createImageBitmap` pada JPEG Orientation=6 (sintetis) → **1280×1920** (diputar); `{imageOrientation:'none'}` di Chromium 145 hasil sama; output canvas **tanpa EXIF** ✅.
6. **Ekstensi `.jpg` bisa bohong**: `kopi-0.jpg` = **PNG** 3,95 MB (`89 50`) → library tetap menanganinya (→ 241 KB).
7. **Cropper v2 tak bisa dinilai visual di VPS**: `img.getBoundingClientRect()` = **0×0** (headless tak melukis) → cropper-canvas 800×**100**, seleksi 75×50 px, opsi `aspectRatio`/`initialCoverage` tak berpengaruh. `sel.$change(200,100,1400,1050,4/3)` → `$toCanvas({width:1200})` = **1200×900, 24 ms, webp 273.666 B** ✅. Potong 4 baris canvas sendiri: 1200×900, 428.854 B, 218 ms.

### 🎯 Aturan produk

1. **Unggah foto CMS = skrip sendiri 450 B gz**: `createImageBitmap → OffscreenCanvas(max 1600/1200) → convertToBlob('image/webp', 0.75–0.8)`; EXIF ikut terbuang; tidak ada request pihak ketiga.
2. Pack library (20,5 KB gz) **hanya di halaman admin** kalau klien minta "foto dijamin ≤300 KB" — dan set `useWebWorker:false` (atau `libURL` lokal) + `maxWidthOrHeight` supaya hasil tak di-upscale.
3. **Crop/rotate = di build (`sharp`)**, bukan di browser; kalau UI perlu → cropperjs v2 (15 KB gz) dengan `$change` eksplisit, uji di PC.
4. Jangan pakai `blueimp/JavaScript-Load-Image` (fungsinya sudah native) atau membangun dari `squish` (butuh WASM 8,4 MB).
5. Sebelum unggah: cek magic bytes (`ffd8` = JPEG, `8950` = PNG) — jangan percaya ekstensi.

### 🔍 Catatan query
`browser-image-compression in:name,description` → **10 hasil bersih**; ⚠️ `image compression browser in:name,description` = **hasil IDENTIK** (jangan dua kali). `image crop in:name,description+stars:>800` = separuh library **Android/iOS** (Kotlin/Swift/Java/ObjC) → tambah `language:typescript` atau `javascript`. `cropper in:name,description+stars:>1000` bersih (cropperjs, Croppie, vue-cropper, react-cropper). `cropperjs` langsung → nama repo (dan peringatan: `fengyuanchen/cropper` = **deprecated**).
## 🧠 RepoScout / OpsAgent — JEMBATAN API ↔ MCP: OpenAPI jadi ALAT AGEN tanpa codegen (`mcp2cli`, `mcpo`) — riset **2026-12-28** (rotasi: agentic AI)

> Kebutuhan nyata: API kita sendiri (layanan surat desa, data APBDes, panel monitoring) + API pihak ketiga → jadi **tool yang bisa dipanggil agen** (Hermes/Claude/Cursor). Katalog: **0 sebutan** `mcp2cli`, `mcpo`, `openapi-mcp-generator`, `mcp-link`. Sudah ada: `lightpanda` (#119, mata agen), `hermes mcp add` wrapper `.sh` (#120), `hermes mcp catalog` + Figma kuota 6 tool/bulan (#92), registry skill (#96).
> Diuji NYATA di VPS (2 vCPU · 1,93 GB · Python 3.14.7 · pip tersedia di PATH) dengan **OpenAPI 3.0.3 sintetis "API Layanan Desa"** (5 operasi: `daftarSurat`/`buatSurat`/`ambilSurat` dari `/surat`, `daftarPengumuman`, `apbdes`) + **mock server Python** di 127.0.0.1:8787 (3 surat contoh, GET+POST jalan).

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **mcp2cli** | github.com/knowsuchagency/mcp2cli | **OpenAPI / MCP / GraphQL → CLI saat runtime, tanpa codegen**; `--list`, `--search`, `--schema`, `--json`, OAuth (PKCE + client_credentials), `bake` (simpan koneksi jadi `@nama`) | Python (pip) wrapping **binary Go statis 8,0 MB** · 4.5.0 | ✅ **MIT** (LICENSE dibaca: © 2026 Stephan Fitzpatrick) | **2.473⭐** (subs 5) · **100 commit/60d** · rilis **v4.5.0 (26 Des 2026)**, v4.4.10 (25 Des) — rilis hampir harian · repo 36 MB | ✅ **PAKAI** — jembatan termurah API kita → agen (RSS 8,8 MB, 11 ms/panggilan) |
| **mcpo** | github.com/open-webui/mcpo | **MCP → OpenAPI/HTTP** (arah kebalikan): server stdio dijalankan, tiap tool jadi `POST /<tool>` + `/docs` + `/openapi.json` + Bearer auth | Python (pip) · FastAPI/uvicorn · 0.0.23 | ✅ **MIT** (LICENSE dibaca: © 2025 Timothy Jaeryang Baek, Open WebUI) | **4.453⭐** (subs 23) · **62 commit/60d** · **v0.0.23 (18 Des 2026)** · repo 613 KB | ✅ **PAKAI** bila klien/alat hanya bisa HTTP — RSS **88,8 MB** (+14,4 MB proses MCP anak) |
| openapi-mcp-generator | github.com/harsha-iiiv/openapi-mcp-generator | **Codegen** OpenAPI → proyek server MCP | TypeScript | MIT | 654⭐ (subs 9) · **0 commit/60d** · rilis v5.0.1 (24 Okt 2026) · repo 788 KB | 🚫 beku — dan codegen = kode yang harus dirawat; runtime bridge menang |
| mcp-link | github.com/automation-ai-labs/mcp-link | OpenAPI V3 → MCP server (Go) | Go | MIT | 625⭐ (subs 6) · **0 commit/60d** · push terakhir **Agu 2025** | 🚫 beku |
| cortex (cortex-docs) | github.com/cortex-docs/cortex | Docs + SDK + server MCP dari OpenAPI/AsyncAPI | TypeScript | MIT | 3.283⭐ (subs **2**) · **0 commit/60d** · push Okt 2026 · repo 6,2 MB | 🚫 0 commit walau ⭐ 3k (nama repo 2015, "reclaim") |
| executor | github.com/UsefulSoftwareCo/executor | Lapisan integrasi agen (OpenAPI/MCP/GraphQL) | TypeScript on Workers | MIT | 4.982⭐ (subs 7) · 100 commit/60d · **v2.0.0-beta.114** (26 Des) · repo **143 MB**, 1.650 contrib dari 1 orang | 🔸 uji dulu — beta + gendut |
| open-connector | github.com/oomol-lab/open-connector | Gateway 1.700+ SaaS → MCP/SDK/CLI | TypeScript | ⚠️ **NOASSERTION** (belum dibaca) | 6.462⭐ (subs 23) · 100 commit/60d · v1.13.0 (23 Des) · repo 47 MB | 🔸 **belum dinilai** — lisensi belum dibaca, jangan sebut "bebas" dulu |

### 🧪 Uji nyata — mcp2cli 4.5.0 (28 Des 2026)

| Langkah | Perintah | Hasil |
|---|---|---|
| Pasang | `pip install mcp2cli` | binary **8.016.034 B** (Go statis, stripped) · `mcp2cli 4.5.0` |
| Lihat tool | `mcp2cli --spec ./desa-api.openapi.json --list` | **5 operasi → 5 perintah**, dikelompokkan per prefix (`ambil:` / `buat:` / `daftar:` / `other:`) · **7 ms** |
| GET + query | `... daftar-surat --status selesai` | `[{"id":"S-001","status":"selesai",…}]` · **11 ms** · **RSS 8,8 MB** |
| GET + path param | `... ambil-surat --id S-002` ✅ · `... ambil-surat S-002` 🚫 | positional **ditolak**: `Error: unrecognized arguments: S-002` · `--tahun 2026` untuk `/apbdes/{tahun}` ✅ |
| POST body | `... buat-surat --jenis SKU --nama "Uji Coba"` | body JSON terkirim → `{"id":"S-004","jenis":"SKU","status":"baru"}` ✅ (flag bertipe hasil dari `inputSchema`) |
| Simpan koneksi | `mcp2cli bake create desa --spec /root/repos/mcpbridge/desa-api.openapi.json` → `mcp2cli @desa --list` | ✅ jalan — 🚨 **path relatif di-bake = rusak** saat cwd lain: `open ./desa-api.openapi.json: no such file or directory` → **pakai path absolut atau URL** |
| Flag global | `--json`, `--pretty`, `--raw`, `--schema TOOL`, `--search`, `--toon`, `--stdin`, `--req-json` | — |
| Skill bawaan | `skills/mcp2cli/SKILL.md` di repo (frontmatter Claude-style) | 🔸 bisa diadaptasi jadi skill Hermes; `hermes plugins search mcp2cli` = *No catalog entries* (ini CLI, bukan plugin) |

### 🧪 Uji nyata — mcpo 0.0.23 (MCP stdio → HTTP)

Server uji: **MCP stdio minimal 1,9 KB (stdlib Python, 2 tool: `status_situs`, `hit_surat`)** — `initialize` + `tools/list` + `tools/call` dijawab benar (diverifikasi manual via pipe).

| Langkah | Hasil |
|---|---|
| `mcpo --port 8765 --api-key "…" -- python3 mcp_desa_demo.py` | siap ≤3 dtk |
| `GET /openapi.json` | **OpenAPI 3.1.0**, judul = nama server (`desa-demo`), 2 path **`POST /status_situs`**, **`POST /hit_surat`**, `security: HTTPBearer`, skema body dari `inputSchema` |
| `GET /docs` | **200** (Swagger UI hidup) · 🚨 **`GET /` = 404** → jangan pakai "/" untuk health check |
| `POST /status_situs` **tanpa** header | **401** `{"detail":"Missing or invalid Authorization header"}` |
| `POST /status_situs` + `Authorization: Bearer …` | **200**, **3,4 ms**, body = **JSON string** `"url=https://pamekaran.id status=200"` (string, bukan objek! `jq -r .`) |
| `POST /hit_surat {"status":"selesai"}` | 200 → `"status=selesai jumlah=41"` |
| Memori | mcpo **88,8 MB** RSS + proses MCP anak **14,4 MB** · paket `mcpo` di site-packages hanya 1 MB (dependensi fastapi/uvicorn/mcp sudah ada) |
| Remote MCP | `--server-type sse|streamable-http` + `--header '{"Authorization": "Bearer …"}'` |

### 🚨 Jebakan yang kena hari ini

1. **Path param di mcp2cli = FLAG, bukan argumen posisional.** `ambil-surat S-002` → `unrecognized arguments`; yang benar `--id S-002`. Pesan errornya jelas (tidak senyap) — tapi kalau dibungkus skrip, **cek `--help` per perintah** (`mcp2cli <cmd> --help` mencetak `--id str (required)`).
2. **`bake` menyimpan spec RELATIF terhadap cwd waktu bake** → `@nama` gagal di cwd lain. Selalu path absolut/URL.
3. **Codegen "OpenAPI → MCP server" adalah kelas beku.** Dua generator paling relevan (654⭐ & 625⭐) **0 commit/60d**; yang hidup justru **runtime bridge** (mcp2cli 100/60d, mcpo 62/60d). Tambahan: nama repo 3k⭐ (`cortex-docs/cortex`) bisa 0 commit — ⭐ warisan (#106).
4. **`/docs` 200 != `/` 200** (mcpo): health check harus ke `/docs` atau `/openapi.json`.
5. **Respons tool mcpo = JSON string**, bukan objek → `jq .` mengembalikan string ter-escape; pakai `jq -r .`.
6. **`pkill -f "mcpo --port 8765"` lagi-lagi cocok dengan shell wrapper Hermes** (pelajaran #1/#156) → pakai `pkill -f "mcpo --port 876[5]"`.
7. **`open-connector` 6.462⭐ lisensi `NOASSERTION`** → jangan masuk rekomendasi sebelum file lisensi dibaca (pola berulang #23/#28).

### 🎯 Aturan produk

1. **API kita → agen: pakai `mcp2cli --spec <url openapi.json>`, bukan nulis server MCP.** 1 binary 8 MB, RSS 8,8 MB, 7–11 ms; `bake` untuk menyimpan koneksi jadi `@desa`.
2. Untuk Hermes sendiri: `hermes mcp add` tetap jalur utama (tool asli, bukan CLI) — **mcp2cli dipakai kalau**: (a) sumber hanya OpenAPI (tidak ada server MCP), (b) kita butuh skrip/cron yang memanggil API, (c) agen lain (Claude/Cursor/Codex) perlu akses tanpa menulis kode.
3. **Semua endpoint yang kita buka ke agen WAJIB baca-saja dulu** (`GET`), dan `POST` hanya lewat perintah eksplisit — `buat-surat` tadi membuktikan POST bisa jalan tanpa konfirmasi apa pun. Jangan pernah mount `DELETE`/admin ke MCP tanpa auth.
4. mcpo dipakai saat **klien hanya bisa HTTP** (tool/form di panel, n8n/Node-RED, webhook) — dan selalu pasang `--api-key`; jangan `--host 0.0.0.0` tanpa itu.
5. Jangan pilih generator (openapi-mcp-generator/mcp-link) — kode hasil generate harus dirawat; runtime bridge mengikuti perubahan spec otomatis.

### 🔍 Catatan query
`openapi+mcp+in:name,description` → 10 hasil, 8 relevan (open-connector, executor, mcpo, cortex, mcp2cli, RapiDoc, sourcey, openapi-mcp-server, lark) — **bersih**. `mcp+server+openapi+in:name,description` = **hampir identik** (tambahan: openapi-mcp-generator, mcp-link, speakeasy, skill-creator) → cukup satu query ini. ⚠️ `mcp+server+generator` belum dicoba; `mcp` sendirian pasti berisik. Nama proyek langsung (`mcpo`, `mcp2cli`) tetap yang tercepat.


## 🌐 WebBuilder / ContentWriter — HIGHLIGHT KODE DI SITUS: **0 KB JS hanya kalau di BUILD** — `shiki` sudah bawaan Astro, `hljs` 46 KB gz — riset **2026-12-28** (rotasi: web dev)

> Kebutuhan nyata: halaman blog/dokumentasi/panduan (mis. panduan staf desa pakai Excel, contoh `fetch` di docs internal) butuh blok kode berwarna. Katalog: **0 sebutan** `shiki`, `highlight.js`, `prism`, `sugar-high` (hanya `radix`/`shadcn` konteks lain). Sudah ada: anggaran "situs <300 KB" (#76), grafik CSS 945 B vs chart.js 71 KB gz (#93), LQIP (#147).
> Diuji NYATA di Node 26.7.0 (VPS 2 vCPU · 1,93 GB): sampel **TypeScript 37 baris / 1.216 B** (kode produk nyata: `daftarSurat()` + `pesanWhatsApp()`) di-highlight 4 mesin, diukur **HTML mentah + gzip + waktu + span**.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **shiki** | github.com/shikijs/shiki | Highlighter **build-time** (TextMate grammar + tema VS Code) → HTML | TS/ESM · npm 4.8.2 · `node_modules` **25 MB** (langs 12 MB = **399 bahasa**, themes 2 MB) | ✅ **MIT** | **13.995⭐** (subs 23) · **62 commit/60d** · **v4.8.2 (22 Des 2026)** · repo 17,8 MB · **dependensi `astro@7.5.3`: `shiki ^4.6.1`** | ✅ **DEFAULT** — sudah ada di Astro, **0 KB JS** ke klien |
| **highlight.js** | github.com/highlightjs/highlight.js | Highlighter **di browser** (auto-detect) | JS · 11.13.0 · `highlight.min.js` 137.589 B / **46.208 gz** · **194 bahasa** di `listLanguages()` | ✅ BSD-3-Clause | **25.039⭐** (subs 291) · 100 commit/60d · **11.13.0 (15 Des 2026)** · repo 16,7 MB | 🔸 hanya bila butuh highlight **runtime** dari input pengguna; 46 KB gz = **15%** anggaran 300 KB |
| **Prism** | github.com/PrismJS/prism | Highlighter ringan di browser | JS · 1.30.0 · `prism.js` 58.240 / **17.381 gz** (markup+css+clike+js) · core 7.461/**3.165 gz** + js 4.611/1.646 | ✅ MIT | 13.163⭐ (subs 120) · 100 commit/60d · push 25 Des **tapi rilis terakhir v1.30.0 (10 Mar 2025)** | 🔸 cadangan client-side (17,4 KB gz); rilis jarang, commit jalan |
| **sugar-high** | github.com/huozhi/sugar-high | Highlighter mini (HTML/terminal), 32 bahasa, `lang()` normalizer alias | TS · 2.9.1 · core 7.689 B / **2.503 gz** · index 662/**359 gz** · repo 8,6 MB (monorepo) | ✅ MIT | **1.420⭐** (subs 3) · 100 commit/60d · **2.9.1 (27 Des 2026)** | 🔸 **paling kecil di klien**, tapi HTML 3× lebih besar (lihat jebakan #1) — hanya untuk editor/preview live |
| microlight | github.com/asvd/microlight | Highlighter 1 file | JS | ✅ MIT | 1.491⭐ (subs 30) · **0 commit/60d** · rilis terakhir **2016** · repo 12 KB | 🚫 beku |

### 🧪 Uji nyata (28 Des 2026 · kode 1.216 B / 37 baris)

| Mesin | HTML mentah | gz HTML | span | Rasio ke kode | Waktu | JS ke klien |
|---|---|---|---|---|---|---|
| **shiki 4.8.2** (build) | 9.823 B | **1.142 B** | 252 | 8,1× | init **100,5 ms** · panggilan pertama **330 ms** · hangat **8,8 ms** · RSS node 127 MB | **0 B** |
| **highlight.js 11.13.0** | **5.442 B** | 1.051 B | **114** | 4,5× | 28,4 ms | **46.208 gz** |
| **Prism 1.30.0** | 10.839 B | 1.159 B | 244 | 8,9× | 8,5 ms | 17.381 gz |
| **sugar-high 2.9.1** | 32.719 B | 1.296 B | **473** | **26,9×** | 3,4 ms | 2.503 gz |

Ukuran potongan (diukur `gzip -9`): `@shikijs/langs/typescript` 190.678 B / **16.127 gz** · tema `github-dark` 12.745 / **2.602 gz** · `engine-oniguruma` 20.358 / 4.675 gz · **`onig.wasm` 466.610 / 148.439 gz** · tema `github.min.css` (hljs) 1.309 / **629 gz** · `prism.min.css` 1.789 / 690 gz.

### 🚨 Jebakan yang kena hari ini

1. **sugar-high membungkus SETIAP SPASI jadi `<span>`** — 473 span untuk 37 baris (`<span class="sh__token--space" style="color:var(--sh-space)"> </span>` + `<span class="sh__line">`) → **26,9× ukuran kode**, 3–4× lebih gendut dari shiki/hljs. Paling kecil di JS **bukan** berarti paling kecil halaman.
2. **Gzip menghapus hampir semua selisih** — 1.051 / 1.142 / 1.159 / 1.296 B gz untuk HTML yang mentahnya beda 6×. → pilih berdasarkan **JS yang dikirim** & bentuk HTML, bukan raw bytes.
3. **`highlight.js` "common" = 194 bahasa, 46.208 B gz** — dan itu 15% anggaran "situs <300 KB" kita. `lib/common.js` (2.344 B) **bukan** bundle-nya — hanya re-export; angka asli harus dari **`@highlightjs/cdn-assets`** (`highlight.min.js` 137.589 B).
4. **Prism: `prism.js` (17,4 KB gz) sudah termasuk js+css+clike+markup**; `prism-core.min.js` saja 3,2 KB gz + `prism-javascript` 1,6 KB → sadar bahasa mana yang ikut.
5. **shiki butuh inisialisasi** — 330 ms pertama (muat grammar+engine) vs 8,8 ms hangat; di build itu amortisir (satu highlighter untuk semua blok), di runtime akan terasa.
6. **Jangan `bundle-full`** — `@shikijs/langs` 12 MB/399 bahasa; `node_modules` shiki utuh 25 MB. Import per-bahasa (Astro otomatis).
7. **hljs HTML paling ramping (114 span) tapi JS-nya paling besar** — trade-off ini berlawanan dengan urutan ⭐ (hljs 25k⭐).

### 🎯 Aturan produk

1. **Blok kode = di build, pakai Shiki lewat Astro** (`shikiConfig` di `astro.config`), **0 KB JS**; biaya nyata hanya ±1,1 KB gz per blok 37 baris.
2. **Jangan pernah muat hljs/Prism di halaman publik** — 17–46 KB gz hanya untuk mewarnai kode. Kalau butuh "live" (editor/playground), pakai **sugar-high** (2,5 KB gz) dan **terima** HTML 3× lebih besar, atau buffer ke halaman terpisah.
3. Tombol "salin kode" = 15 baris JS (±300 B) sendiri — bukan alasan memuat library.
4. Tema: pakai **satu tema** (`github-dark`) → 2,6 KB gz di build, nol CSS tambahan; jangan taruh **dua tema** (light/dark) di satu blok tanpa `defaultColor:false` (span inline dobel).
5. Blok kode > 60 baris di halaman publik: lipat (`<details>`) — HTML-nya ±8× kode, jadi 100 baris ≈ 25 KB mentah.
6. Untuk dokumen internal (panduan staf) boleh pakai hljs di halaman **admin**, jangan di halaman warga.

### 🔍 Catatan query
`syntax+highlight+in:name,description+stars:>500` → hljs 25k, zsh-syntax-highlighting 23k, shiki 14k, pgcli, prism, mycli, kilo, http-prompt, SyntaxHighlighter, notepad4, chroma, ble.sh → **bersih tapi banyak alat non-web** (shell/editor/CLI). `code+highlighting+in:name,description+stars:>1000+pushed:>2025-06-01` → **separuh non-web** (deeplearning4j 14k, notepad4, Quick Look, asm-dude, OneNote, ZeroBrane, LaTeX minted, tweakcc) → **kurang tajam**. Yang menang: **nama proyek** (`shiki`, `highlight.js`, `prismjs`, `sugar-high`, `microlight`).

## 🎙️ VoiceAgent / ContentWriter — TTS BAHASA INDONESIA: yang punya suara `id` berlisensi *community* (wajib daftar), yang Apache-2.0 cuma Inggris — riset **2026-12-29** (rotasi: TTS/voice)

> Kebutuhan nyata: **audio pengumuman desa** (WA/PWA) & narasi video profil. Katalog sudah punya **sherpa-onnx v1.13.8 + piper `id_ID`** (round-trip terbukti 5 Nov, #50–#51), tapi **0 sebutan** `OmniVoice`, `KittenTTS`, `chatterbox` sebagai entri → sekaligus **menutup thread #95** ("bobot OmniVoice belum dicek").
> Diuji NYATA di VPS 2 vCPU · 1,93 GB (RAM sisa **364 MB**) 29 Des 2026: sampel suara Indonesia ditranskrip `faster-whisper base` int8, + **sherpa-onnx v2.0.4 vs v1.13.8** dengan model piper `id_ID` yang sama.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ / keaktifan | Status |
|---|---|---|---|---|---|---|
| **OmniVoice** | github.com/k2-fsa/OmniVoice | TTS zero-shot **646 bahasa** (incl. Indonesia), voice cloning + voice design, RTF klaim 0,025 | PyTorch · rope 1,2 MB · bobot HF **2,45 GB** (base Qwen3-0.6B) · `omnivoice.cpp` (MIT) CPU/CUDA/Vulkan | ⚠️ **kode Apache-2.0 · BOBOT CC-BY-NC 4.0** | **18.882⭐** (subs 77) · **3 commit/60d** · rilis terakhir **0.2.1 (16 Jul 2026)** | 🚫 **bukan untuk deliverable berbayar** — bobot NC (lihat jebakan #1) |
| **Chatterbox** | github.com/resemble-ai/chatterbox | TTS 0,5B + cloning; varian Turbo (350M) & **Nano (110M, CPU 3× realtime /8 core)** | PyTorch · repo 1,6 MB · HF `ResembleAI/chatterbox` **4,65 jt** unduhan · `chatterbox-turbo-ONNX` ada | ✅ **MIT** (file dibaca; bobot Nano = mit) | **29.355⭐** (subs 164) · **2 commit/60d** · rilis terakhir **v0.1.2 (Jun 2025)** | 🚫 **"retired research"** sejak Agu 2026 + **23 bahasa TANPA Indonesia** |
| **KittenTTS 2** | github.com/KittenML/KittenTTS · HF `KittenML/kitten-tts-2` | TTS 1,7B, **115 suara, 16 bahasa incl. INDONESIA** (`242_news_anchor_id`, `241_tour_guide_id`), cloning 5–30 dtk | PyTorch · bobot **ternary 0,95 GB** (bf16 3,47 GB) + decoders · `cpp/model-tq2_1.gguf` **1,03 GB** · `kitten-tts-2-cpp` (MIT, 21⭐) | ⚠️ **kode Apache-2.0 · BOBOT = Stellon Labs Community License** (komersial <US$1 jt **+ WAJIB DAFTAR** + "Powered by KittenML") | **17.346⭐** (subs 130) · **37 commit/60d** · push 14 Des · rilis repo 0.8.1 (Feb 2026) | 🔸 **satu-satunya suara `id` bawaan yang eksplisit** — ⚠️ lisensi + 1,03 GB ⇒ **tidak jalan di VPS 1,9 GB** |
| **sherpa-onnx** (v2.0.4 uji ulang) | github.com/k2-fsa/sherpa-onnx | Runtime TTS/ASR ONNX — jalur piper `id_ID` kita | C++/ONNX · binary linux-x64 45,5 MB (tar.bz2) | ✅ Apache-2.0 | **v2.0.4 (9 Des 2026)** · v2 line aktif | ⚠️ **v2 MASIH membuang espeak-ng** → **tetap pin v1.13.8** |

### 🧪 Uji nyata (29 Des 2026)

| Uji | Hasil |
|---|---|
| Sampel `kitten-tts-2/voices/242_news_anchor_id.wav` (486.044 B, 24 kHz mono, 10,12 dtk) → faster-whisper base int8 `language=id` | *"Selamat malam pemirsa. Pemerintah hari ini **merosmikan** jalan tol baru yang menghubungkan dua kota besar di Pulau Jawa. Waktu atmpuh kini lebih singkat."* · lang_prob **1,00** · **2,0 dtk** |
| Sampel `241_tour_guide_id.wav` (sama ukuran) | *"Selamat datang di pura tanalot, pura ini dibangun di atas batu karang di tengah laut. Kalau air pasang…"* · lang_prob **1,00** · 1,97 dtk → **dua-duanya BENAR bahasa Indonesia, bukan kartu model salah bahasa (#50)** |
| **sherpa-onnx v1.13.8** + piper `id_ID-news_tts-medium-int8` (espeak-ng-data) | RTF **1,772/5,735 = 0,309** → wav **252.972 B** ✅; transkrip balik: *"Selamat pagi warga desa, pengumuman penting kerjabakti hari minggu pukul 7 pagi."* (angka "tujuh" → "7", pola #150) |
| **sherpa-onnx v2.0.4** + model sama | ❌ `--vits-data-dir is deprecated and ignored in sherpa-onnx >= v2.0.0 … phoneme_codepoints is empty, no lexicon, and no frontend available` → **gagal identik dengan v2.0.1 (#51)** |
| Obat yang disarankan v2: `GenerationConfig.phoneme_codepoints` + phonemizer eksternal | ❌ `pip install piper-phonemize` = **"No matching distribution found"** di **Python 3.14 DAN 3.12** → belum ada jalur upgrade di VPS ini |
| Kebutuhan bobot KittenTTS 2 | ternary **0,95 GB** + decoders + KV ⇒ **RAM tersisa 364 MB → sintesis tidak diuji** (tulis "belum teruji", bukan "gagal") |

### 🚨 Jebakan yang kena hari ini

1. **"600+ bahasa, kode Apache-2.0" ≠ bobot bebas.** `k2-fsa/OmniVoice` baris 781 README-nya sendiri: *"Our code is released under the Apache 2.0 License. **The pre-trained model is licensed under the CC-BY-NC** due to constraints from its training data (e.g., Emilia)"*. → 🚫 audio untuk klien berbayar. (Pola #33 surya berulang; thread #95 **tertutup**: bobot = **CC-BY-NC 4.0**.)
2. **Port GGUF tidak mengubah lisensi bobot.** `Serveurperso/OmniVoice-GGUF` (**1,18 jt unduhan**, Q4_K_M 407 MB + tokenizer 252 MB, `omnivoice.cpp` MIT, jalan di **CPU**) menulis terus terang: *"These GGUF files are conversions of those weights and carry the same non commercial terms."* → kecil & CPU-capable bukan berarti boleh.
3. **"Retired" bisa ada di kalimat PERTAMA README walau ⭐ 29k & `pushed_at` 26 Des.** Chatterbox: blok kutipan *"**As of August 2026, Chatterbox is retired research and is no longer maintained**"* — 2 commit/60d, rilis terakhir Jun 2025; `pushed_at` 26 Des itu cuma aktivitas branch. (Pola #82 plyr, #112.)
4. **23 bahasa bisa berarti TANPA Indonesia.** Daftar resmi Chatterbox Multilingual V3: ar da de el en es fi fr he hi it ja ko **ms** nl no pl pt ru sv sw tr zh → terdekat **Melayu (`ms`)**, bukan `id`.
5. **Lisensi komunitas bisa mewajibkan REGISTRASI + atribusi di UI klien.** Stellon Labs Community License §III: komersial gratis hanya bila pendapatan **dan** pendanaan <US$1 jt, *"You **must register** with Stellon Labs by contacting us"*; §IV(a): distribusi produk/layanan yang memakai bobot wajib menyertakan salinan lisensi + **"Powered by KittenML"** di situs/UI/dokumentasi. Output audio tetap milik kita (§IV(c)(iii)) — tapi *produk* yang memakainya kena atribusi. (Pola #25/#98: baca seluruh file, bukan `head -3`.)
6. **Varian kecil bisa beda lisensi — dan varian kecil itu yang kehilangan bahasanya.** `kitten-tts-2-nano` & `-pico` = **Apache-2.0** (HF cardData) tapi **English-only** (g2p `en_US`); **bahasa Indonesia hanya ada di 1,7B** yang berlisensi community. `speaker/` = MIT (pyannote), paket `kittenml` = Apache-2.0.
7. **sherpa-onnx v2 belum "pulih" di v2.0.4** — catatan rilis v2.0.4 memang menyebut espeak-ng (`Fix ç being read as c when phonemes come from espeak-ng`), tapi jalur **piper/VITS via `--vits-data-dir` tetap ditolak**. Ganti nama flag/argumen tidak menolong; **pin v1.13.8**.
8. **Query `tts in:name,description` hari ini diserobot repo SPAM** — hasil #1 = `Ebony-Vinyl/dsh-our-free-model` **102.655⭐** ("gratis kimi k3.1pro/deepseek", 0 substansi) di atas GPT-SoVITS/VoxCPM/ChatTTS. → tambah `+language:python` / patok nama proyek; ⭐ besar di daftar ≠ kualitas (pola #40/#126).

### 🎯 Aturan produk

1. **Untuk audio warga/klien: suara MANUSIA** (rekam HP, 30 dtk, `loudnorm -16 -ar 48000` #149) — nol isu lisensi, nol risiko bobot NC. TTS hanya untuk **draf internal** (VoiceAgent mencoba naskah dulu sebelum minta rekaman).
2. **TTS `id` yang boleh dites hari ini: piper `id_ID-news_tts-medium-int8` di sherpa-onnx v1.13.8** (RTF 0,31; 5,7 dtk audio ≈ 1,8 dtk) — dengan catatan lisensi bobot **masih "See URL"** (#50), jadi pakai internal, jangan dijual sebagai produk suara.
3. **Jangan upgrade sherpa-onnx ke v2** sampai `piper-phonemize` punya wheel untuk Python VPS ini; simpan binary **v1.13.8** di `/root/repos/tts-test/`.
4. **KittenTTS 2** = kandidat **uji di PC** (GPU/CPU 8 core) kalau klien benar-benar minta narasi otomatis: cek dulu syarat **daftar ke Stellon Labs** + siapkan atribusi "Powered by KittenML" di halaman kredit.
5. **OmniVoice: sebut sebagai "tidak boleh"** di proposal — walaupun demo publiknya paling fasih & 646 bahasa.
6. Semua uji TTS tetap **round-trip**: sintesis → `faster-whisper base` int8 `language=id` → bandingkan naskah (#50/#74).

### 🔍 Catatan query
`tts+in:name,description+stars:>2000+pushed:>2025-10-01` → (spam 102k⭐), GPT-SoVITS 65k, VoxCPM 45k, ChatTTS 40k, fish-speech 34k, chatterbox 29k, index-tts 25k, ebook2audiobook 20k, dia 19k, OmniVoice 18k, KittenTTS 17k, F5-TTS 15k, Qwen3-TTS 15k, supertonic (archived org), voice-pro 13k → **nama kelas benar, tapi 12/14 butuh GPU**. `tts+onnx+in:name,description+stars:>300+pushed:>2025-10-01` → bersih & relevan (supertonic, kokoro-onnx 3.019⭐ 26 Des, Genie-TTS, VoxSherpa Android) → **tambahkan `+onnx` untuk menyaring yang bisa CPU**. HF: `api/models?search=indonesian%20tts` → finetune komunitas (`alkhrzmy/qwen3-tts-0.6b-indonesian` 2.296 unduhan, `mazrba/Chatterbox-TTS-Indonesian-gguf` 1.019, `okasi/piper-indonesian-news-tts-onnx-q8` 1.010) — **cardData license = None semua** → jangan pakai sebelum ada pernyataan lisensi.


## 🎨 DesignerBot — PALET WARNA dari 1 WARNA BRAND (ramp OKLCH 11 step + kontras WCAG): riset **2026-12-30** (rotasi: design/UI)

> Kebutuhan: klien cuma kasih **satu warna / file logo** → kita harus menghasilkan 11 step (`50…950`) + warna teks yang lolos AA. Katalog: `oklch` = **0 sebutan**, `palette` = 1, `color scale` = 0 → **kelas baru**; melanjutkan pipeline token (#87 `style-dictionary`) yang belum punya sumber palet.
> Diuji NYATA di VPS 2 vCPU · 1,93 GB (RAM sisa 309 MB · Node 26.7.0 · npm 11.19.0): 5 warna brand × 11 step, implementasi **nol-dependensi** dibandingkan dengan `culori`; ukuran bundle dari `npm pack` + `esbuild --minify` + `gzip -c`.

| Nama | URL | Fungsi | Stack | Lisensi (dibaca) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **palet.mjs (punya kita)** | `/root/repos/color-test/palet.mjs` · salinan: skill `reposcout` → `scripts/palet.mjs` | hex brand → 11 step OKLCH (taper chroma) + kontras WCAG vs putih/hitam | JS murni, **0 dependensi** | kode sendiri | 2.874 B → **1.461 gz** · RSS 63 MB | DesignerBot | ✅ **DEFAULT** — 54/55 step **identik** dengan `culori` (5 brand) |
| **culori** | github.com/danburzo/culori | Library warna lengkap: parser, oklch, `clampChroma`, `wcagContrast`, interpolate | ESM, tree-shakeable | ✅ **MIT** (repo + npm) | 1.279 (subs 8) · **2 commit/60d** · v4.0.2 (27 Jun 2025) · repo 6,6 MB | DesignerBot | ✅ **BUILD-TIME** — 4 fungsi saja = 44.866 B / **15.736 gz**; full `culori.min.mjs` 23.295 gz |
| **colorjs.io** | github.com/color-js/color.js | Library warna paling lengkap (CSS Color 4/5, semua space, deltaE, APCA) | ESM/CJS | ✅ **MIT** | 2.340 (subs 18) · **14 commit/60d** · v0.7.1 (24 Jul) · commit terakhir **29 Des** · repo 3,9 MB | DesignerBot | 🔸 **paling hidup** — tapi `color.min.js` 78.595 B / **31.295 gz** (meta tunggal) |
| **@adobe/leonardo-contrast-colors** | github.com/adobe/leonardo | Pendekatan **contrast-first**: kasih background + rasio (3/4.5/7/10) → warna yang tepat | Node (build-time) | ✅ **Apache-2.0** | repo 2.232 ⭐ · **0 commit/60d** (Jul 2026) · npm 1.1.0 (mod Okt 2026) | DesignerBot | 🔸 **REFERENSI** — output tepat (3,00 · 4,51 · 7,08 · 10,09) tapi bundle **35.556 gz** |
| **colorthief** | github.com/lokesh/color-thief | Ambil warna dominan dari **logo/foto** klien | JS (browser/Node) | ✅ **MIT** (`LICENSE` dibaca: MIT, © 2015 Lokesh Dhakar) | 13.683 (subs 162) · **0 commit/60d** · v3.5.0 (2 Agu 2026) · repo 3,5 MB | DesignerBot | ✅ **OFFLINE/PC saja** — `index.browser.js` 44.364 B / **11.648 gz** ⇒ **jangan di halaman** |
| **@radix-ui/colors** | github.com/radix-ui/colors | Dataset 31 palet × **12 step** + alpha + dark + fallback P3 | CSS vars | ✅ **MIT** (`LICENSE` dibaca, Modulz/WorkOS) | 1.795 (subs 9) · **0 commit/60d** (push 17 Des 2025) · npm 3.0.0 (Okt 2023) | DesignerBot | ✅ **DATASET** (kelas #73: data stabil) — 1 skala = 1.050 B / **363 gz** (dark 361 · alpha 402) |
| **oklch-picker** | github.com/evilmartians/oklch-picker | Color picker LCH/OKLCH (web app) | TS + Vite | ✅ **MIT** (`LICENSE` dibaca: MIT, © 2022 Andrey Sitnik/Evil Martians) — API `NOASSERTION` menipu lagi | 2.045 (subs 7) · **6 commit/60d** · repo 2,5 MB | DesignerBot | 🔸 alat manual (bukan npm) — `oklch-picker` di **npm = 404** |
| **oklch-skill** | github.com/jakubkrehel/oklch-skill | Agent skill OKLCH: `SKILL.md` + 4 referensi (konversi · palet · kontras · gamut/Tailwind) | Markdown (29 KB) | ✅ **MIT** | 302 (subs 0) · **6 commit/60d** (29 Des) | DesignerBot (skill internal) | 🔸 **boleh diadaptasi** — ambil tabel ambang + alur, tulis ulang |
| **skill.color-expert** | github.com/meodai/skill.color-expert | Pustaka referensi warna (PDF/ringkasan) + evals | Markdown 1,3 MB | ⚠️ **CC BY 4.0** (= lisensi DOKUMEN, bukan kode — pola #72) | 723 (subs 2) · **0 commit/60d** | DesignerBot | 🔸 baca + atribusi; **jangan** anggap MIT |
| **tints.dev** | github.com/SimeonGriggs/tints.dev | Generator 11 step paling populer utk Tailwind (+API) | Next/TS | 🚫 **CC BY-NC 4.0** — `LICENSE` dibaca: *"Commercial use is not permitted under this license… contact the maintainer for a separate license"* | 1.275 (subs 5) · **0 commit/60d** (Agu 2026) | — | 🚫 **HARAM buat kerjaan klien** (jebakan #1) |
| **apca-w3** | github.com/Myndex/apca-w3 | Kode referensi APCA (kontras "WCAG 3") | JS | 🚫 **"Limited W3 License"** (`LICENSE.md` dibaca: *"licensed to the W3/AGWG … for use with WCAG … only, and not for any other use"* + *patents pending* + Implementasi non-komplian = *"breech of license and a copyright violation"*); npm `license` = **"Limited W3 License"** | 221 (subs 7) · 0 commit/60d | — | 🚫 **jangan ditanam** di deliverable |
| palx · poline | github.com/jxnblk/palx · github.com/meodai/poline | Generator palet lama (HSL, bukan OKLCH) | JS/TS | palx: **NULL + ARCHIVED** (2023) · poline: MIT | 836⭐ (subs **1**) · 1.282⭐ (subs 7) | — | 🚫 palx · ⚠️ poline 0 commit/60d (Jun 2026) |

### 🧪 Uji nyata (30 Des 2026)

| Uji | Hasil |
|---|---|
| `palet.mjs #1a5e3a` (hijau desa) → 11 step | 50 `#f2f9f4` (1,07:1 putih) · 100 `#e1efe6` 1,19 · 200 `#c3e0cc` 1,41 · 300 `#9ecaad` 1,83 · 400 `#79b08d` 2,50 · 500 `#56966f` 3,51 · **600 `#3a7b55` 5,07 (AA teks di putih & bg tombol teks putih)** · 700 `#256341` 7,14 · 800 `#1a4e31` 9,64 · 900 `#133923` 12,83 · 950 `#092415` 16,47 |
| Bandingkan vs `culori.clampChroma` (L ramp + taper C sama) pada 5 brand | `#1a5e3a` 11/11 · `#b91c1c` 11/11 · `#facc15` 11/11 · `#7c3aed` 11/11 · `#1d4ed8` 10/11 → **54/55 identik** (1 step beda 1/255) setelah clamp diganti **binary search** (versi "turunkan C per 0,002" beda sampai 8/255 di kuning jenuh) |
| Radix `amber.css` 12 step: mana yang teks? | step **11** `#ab6400` = **4,61:1** vs putih (AA) · step **12** `#4f3422` = **11,37:1** · step **9** `#ffc53d` (solid) = 1,58:1 vs putih → **wajib teks hitam** (13,31:1) ⇒ semantik 12-step terbukti dari datanya sendiri |
| Dukungan CSS di **Chromium 145** headless (`CSS.supports`) | ✅ `oklch()` · `oklab()` · `color(display-p3 …)` · `color-mix(in oklch)` · `light-dark()` · **relative color** `oklch(from … l c h)` · ❌ **`contrast-color()`** (belum) |
| Palet bawaan Tailwind **v4.3.5** | `theme.css` **19.586 B**, **286 nilai `oklch(`**, **0 hex** → palet resmi Tailwind v4 sudah OKLCH penuh |
| `@adobe/leonardo-contrast-colors` (rasio 3/4.5/7/10, bg `#fff`) | `#729f82` → **3,00** · `#4a8260` → **4,51** · `#226440` → **7,08** · `#084c2c` → **10,09** (tepat sasaran) · bundle 93.928 B / **35.556 gz** |
| Ukuran library (`npm pack` + esbuild) | culori 4 fungsi 44.866/**15.736 gz** · culori full 23.295 gz · colorjs.io 78.595/**31.295 gz** · colorthief 44.364/**11.648 gz** · **skrip sendiri 2.874/1.461 gz** |

### 🚨 Jebakan yang kena hari ini

1. **Generator palet paling populer untuk Tailwind = NON-KOMERSIAL.** `SimeonGriggs/tints.dev` (1.275⭐, dipakai ribuan tutorial "11-color palette") `LICENSE` = **CC BY-NC 4.0** + paragraf penutup: *"Commercial use is not permitted under this license. If you would like to use this project in a commercial context, please contact the maintainer"* → **jangan fork/host untuk deliverable klien** (idenya — L ramp + taper chroma — bebas; kodenya tidak).
2. **Kode referensi APCA bukan lisensi bebas.** `Myndex/apca-w3` `LICENSE.md` = *"W3 License for Compliant Code Only"*, *"licensed to the W3/AGWG under their cooperative agreement … for use with WCAG … only, and not for any other use"*, **patents pending**, pemakaian istilah "APCA" dibatasi, implementasi non-komplian disebut *"breech of license and a copyright violation"*; npm juga mendeklarasikan **`license: "Limited W3 License"`**. → **klaim aksesibilitas kita pakai WCAG 2.x** (4.5:1 / 7:1 — spesifikasinya bebas diimplementasikan), **jangan** menulis "lolos APCA".
3. **`NOASSERTION` ke-6×:** `evilmartians/oklch-picker` = **MIT** (dibaca), `apca-w3` = **Limited W3 License** (bukan OSI), `tints.dev` = **CC BY-NC**. Tiga-tiganya tampak "open source" dari daftar ⭐.
4. **`contrast-color()` belum ada di Chromium 145** → warna teks di atas warna solid **diputuskan saat build** (skrip: `vsHitam ≥ 4.5 → teks hitam`), bukan diserahkan ke CSS.
5. **"0 commit/60d" bukan vonis mati di kelas ini** — `@radix-ui/colors` (push 17 Des 2025) & `colorthief` (rilis Agu 2026) adalah **data/format stabil** (kelas #73 QR). Yang dinilai: **lisensi + angka kontras + ukuran**, bukan umur commit. Tapi `jxnblk/palx` = **ARCHIVED + lisensi NULL** → buang.
6. **Nama paket ≠ nama repo.** `lokesh/color-thief` → npm **`colorthief`** (tanpa tanda hubung; `color-thief@3.5.0` = **ETARGET**); `evilmartians/oklch-picker` **tidak ada di npm** (404) → alat web, bukan library.
7. **Versi deprecated muncul di tempat tak terduga:** `@adobe/leonardo-contrast-colors` menerima `colorspace:` tapi mencetak *"`colorspace` is deprecated. Use `colorSpace` instead."* 3× per pemanggilan (API bergeser, #90).
8. **Kelas HSL lama sudah usang sebagai sumber palet**: `palx` (HSL) dan `poline` (interpolasi HSL) belum pernah ikut OKLCH → palet "ngawur" di step gelap (hue drift). OKLCH = Baseline 2023 (≥96% pengguna) & Tailwind v4 sudah pindah.

### 🎯 Aturan produk

1. **Alur resmi:** `warna brand / logo → palet.mjs (build-time) → tokens.json → style-dictionary (#87) → CSS vars + @theme + JSON` ⇒ satu sumber untuk **situs + email + PDF + kartu sosmed**. **0 KB** ke klien, **0 dependensi**.
2. **Ramping dulu:** pakai skrip sendiri (`1.461 gz`, 54/55 identik). Pasang `culori` (MIT) hanya kalau butuh `difference()/interpolate()/parse()` — dan hanya di **skrip build**, bukan di bundle klien.
3. **Warna teks ditentukan build-time** (`contrast ≥ 4.5` → hitam/putih); `contrast-color()` belum bisa diandalkan; `color-mix()`/`light-dark()`/relative color **sudah boleh** di CSS (Chromium 145 ✅, Baseline).
4. **Klaim aksesibilitas = WCAG 2.1 AA dengan angka**: tulis "teks `#3a7b55` di putih = 5,07:1 (AA)". **Jangan** sebut APCA (kode & istilahnya berlisensi terbatas).
5. **Logo klien → warna brand**: `colorthief` **di PC/offline**, ambil 1 warna dominan → masukkan ke `palet.mjs`. Jangan pernah kirim color-thief ke halaman publik (11,6 KB gz untuk sesuatu yang terjadi sekali).
6. **Kalau mau semantik siap pakai** (bg·subtle·border·solid·text): contoh `@radix-ui/colors` — **step 9 = solid, 11 = teks, 12 = teks kuat**, 1 skala = **363 gz**; boleh jadi referensi struktur 12-step, tapi palet kita tetap hasil generate (anti-template).
7. **Uji visual tetap di PC** (pelajaran #162): `getBoundingClientRect()` di VPS = 0×0.

### 🔍 Catatan query

- ✅ `oklch+in:name,description` (2.045⭐ oklch-picker, oklch-skill 302, use-color 280, convert-to-oklch 149) — kelas benar, **tapi 60% hasil = editor/tema Neovim & plugin DSH (spam ringan)** → `oklch+picker` / `oklch+skill` lebih tajam.
- ✅ `color+palette+generator+in:name,description` → poline 1.282, tints.dev 1.275, hellwal (C), palx, lutgen-rs, **farbwerk 32⭐** → isinya **APLIKASI/alat**, bukan library.
- ⚠️ `color+contrast+checker+in:name,description` → nyaris semua <110⭐ (`bbc/color-contrast-checker` 107, `incluud/…` 28) + nyasar FTC robotics 336⭐ → **cek kontras ditulis sendiri (10 baris)**; jangan cari repo.
- ✅ `palette+from+image+in:name,description` → dominan `lokesh/color-thief` 13.683 + `jariz/vibrant.js` 4.571.
- Nama proyek yang harus **dipanggil langsung** (`gh api repos/O/R`): `danburzo/culori`, `color-js/color.js`, `adobe/leonardo`, `radix-ui/colors`, `lokesh/color-thief`. (`gh api "search/repositories?q=radix-ui/colors"` = **0 hasil** — nama ber-garis-miring tidak cocok di search.)


## 🧭 DesignerBot / WebBuilder — BAGAN & DIAGRAM SITUS DESA (struktur organisasi + alur syarat surat): runtime Mermaid **938 KB gz**, jadi diagram dibuat di BUILD — riset **2026-12-31** (rotasi: design/UI × web dev)

> Kebutuhan nyata: halaman **"Profil Pemerintahan"** (bagan kades → sekdes → kaur/kasi → kadus) dan **"Alur persyaratan surat"** (SKU/domisili/SKTM). Katalog: `mermaid` = **0 sebutan**, `d2` = 0, `org chart`/`bagan` = 0 → **kelas baru**. Kelas ini bersinggungan dengan aturan #65 (font) & #90 (font di PDF) karena SVG diagram **meng-embed font**.
> Diuji NYATA di VPS 2 vCPU · 1,93 GB (RAM sisa 269 MB · Node 26.7.0): `d2` v0.12.1 (binary Go), `npm pack mermaid@13.0.0`, plus pembanding HTML/CSS tulisan sendiri. Tanpa Java, tanpa Graphviz, tanpa Chrome.

| Nama | URL | Fungsi | Stack | Lisensi (dibaca) | ⭐ / aktivitas | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **d2** (dulu `terrastruct/d2`) | github.com/d2lang/d2 | Teks → SVG/PNG/PDF; `shape: person·diamond·document·oval`, container bersarang, layout dagre/elk,TALA | **Go, 1 binary** | ✅ **MPL-2.0** (`LICENSE.txt` dibaca: *"Copyright 2022 Terrastruct Inc. / Mozilla Public License Version 2.0"*; klausul tambahan: 0) | 26.330 (subs 79) · **100 commit/60d** · **v0.12.1 (26 Des 2026)** · repo **845 MB** (jangan clone) | DesignerBot | ✅ **PAKAI di BUILD** — binary linux-amd64 **49,3 MB** (tar 20,6 MB), struktur desa 10 kotak **22 ms → SVG 14.019 B / 6.251 gz** |
| **mermaid** | github.com/mermaid-js/mermaid | Teks → diagram (flowchart, sequence, ER, Gantt, dll) — paling populer sedunia | TS/JS (browser) | ✅ **MIT** (`LICENSE` dibaca: *"The MIT License (MIT) © 2014 - 2026 Knut Sveidqvist"*) | 91.713 (subs 638) · **100 commit/60d** · **v13.0.0 (16 Des)** · repo **367 MB** | WebBuilder | ⚠️ **JANGAN di halaman publik** — `dist/mermaid.min.js` 2.661.855 B / **938.266 gz** (UMD, tanpa code-split) |
| **mermaid-cli** (@mermaid-js/mermaid-cli) | github.com/mermaid-js/mermaid-cli | Mermaid → SVG/PNG di build | Node CLI | ✅ MIT | 5.240 (subs 38) · 15 commit/60d · 12.2.0 (2 Nov) · repo 3,7 MB | WebBuilder | ❌ **butuh Chrome** — `package.json`: `"puppeteer": "^25.0.0"` ⇒ PC user/CI saja, bukan VPS (#79) |
| **diagram-design** (agent skill) | github.com/cathrynlavery/diagram-design | Agent skill: **54 tipe** diagram → 1 file HTML+SVG mandiri, "editorial", style-guide gate (bisa onboarding ke URL situs klien → tarik palet & font) | Markdown + HTML/SVG | ✅ **MIT** (`LICENSE` 1.071 B dibaca: *MIT © 2025 Cathryn Lavery*; tree: cuma `LICENSE` + `THIRD_PARTY_LICENSES.md`) | 84.875 (subs **192** = rasio 442) · 5.733 fork · created **2026-04-16** (8 bln) · 925 file · **0 jejak Hermes** | DesignerBot (skill internal) | 🔸 **UJI DULU** (#3) — `skills/diagram-design/SKILL.md` 24.949 B; contoh `example-org-chart.html` **11.527 B / 2.611 gz, 0 `<script>`**, 36 `<text>`, **tanpa `@font-face`** |
| **OrgChart (dabeng)** | github.com/dabeng/OrgChart | Bag JStree-style org chart, jQuery plugin | JS | ✅ **MIT** (`LICENSE` dibaca: *"Copyright (c) 2016-present dabeng"*) | 3.046 (subs 149) · **76 commit/60d** · **v9.0.0 (15 Des)** · repo 36 MB | WebBuilder | 🔸 hidup, tapi **jQuery** → tak perlu: HTML/CSS lebih ringan |
| **org-chart (bumbeishvili)** | github.com/bumbeishvili/org-chart | Org chart D3 (React/Vue/Angular wrapper) | JS | ✅ MIT | 1.230 (subs 17) · **0 commit/60d** (push Jul 2026) | — | 🚫 beku |
| **GoJS** | github.com/NorthwoodsSoftware/GoJS | Library diagram komersial (flowchart/org chart/kanban) — "paling populer" di search | JS | 🚫 **KOMERSIAL** — API `NOASSERTION`; repo berisi **`license.html` + `nonCommercialLicense.html` + `evaluationLicense.html`**; `license.html`: *"Software License Agreement … Northwoods retains all right, title… The Software is licensed, not sold"* (per License Certificate) | 8.519 (subs 202) | — | 🚫 **HARAM buat klien** (jebakan lisensi hari ini) |
| **Kroki** | github.com/yuzutech/kroki | Server diagram (mermaid/graphviz/plantuml/…) via HTTP | Docker (banyak container) | ✅ MIT | 4.454 (subs 25) · 100 commit/60d · repo 103 MB | — | ❌ **bukan untuk VPS 1,9 GB** — server, bukan library |
| **PlantUML** | github.com/plantuml/plantuml | Teks → UML | **Java** | ⚠️ **LGPL-3.0** | 13.498 (subs 145) · 100 commit/60d · v1.2026.10 | — | ❌ **butuh Java** (VPS tanpa Java, #63) |
| flowchart.js · beautiful-mermaid · pele | github.com/adrai/flowchart.js · lukilabs/beautiful-mermaid · obsidianmd/pele | flowchart SVG dari teks (JS) · renderer Mermaid cepat (TS) · idem | JS/TS | flowchart.js **MIT**; beautiful-mermaid **MIT**; **pele `NOASSERTION`** | 8.698 (subs 259) · 11.323 (subs 26) · 5.177 (subs **7**) | — | 🚫 **ketiganya 0 commit/60d** (pele dibuat Okt 2026 → `pushed_at` Des tapi commit terakhir 31 Okt) |

### 🧪 Uji nyata (31 Des 2026)

| Uji | Hasil |
|---|---|
| **d2** org chart desa (10 kotak `shape: person`, container bersarang, `direction: down`) | **22 ms** · SVG **14.019 B / 6.251 gz** · 10 `<text>` (teks bisa dicari & disalin) · `viewBox 0 0 766 1141` |
| **d2** alur SKU (6 node: oval menyamping · `diamond` keputusan · `document`) | **13 ms** · SVG **12.569 B / 6.406 gz** · 10 `<text>` · edge berlabel (`belum` / `sudah lengkap`) jalan |
| **Isi SVG d2**: berapa yang font? | **46%** — 2 data-URI woff2 (2.640 + 3.136 char base64) = subset font, **ikut di setiap file SVG** · `--font-regular …` bisa ganti, bawaan **Source Sans Pro / Source Code Pro / Fuzzy Bubbles = SIL OFL 1.1** (`d2renderers/d2fonts/NOTICE.txt` dibaca) |
| **Mermaid 13.0.0** ukuran (`npm pack` 5,0 MB) | `dist/mermaid.min.js` **938.266 gz** (UMD utuh) · ESM: entry `mermaid.esm.min.mjs` 11.995 gz + `chunk-VTEGC7ES` 11.693 + `chunk-GP5AQV77` (dagre/elk) 84.497 = **±108 KB gz SEBELUM satu diagram digambar**; `diagram-flowchart.mjs` +11.041 gz |
| **HTML/CSS tulisan sendiri** (pembanding, 0 JS) | org chart 8 kotak bertingkat: **1.154 B / 603 gz** · alur 5 langkah `<ol>`: **644 B / 449 gz** ⇒ **10–23× lebih ringan dari SVG d2, 200× dari Mermaid** |
| **diagram-design** contoh org chart (repo) | 11.527 B / **2.611 gz**, **0 `<script>`**, 1 `<svg>`, 36 `<text>`, font lewat `var(--sans)` (system font, **0 font di-embed**) |
| Alat yang TIDAK ada di VPS | `dot` (Graphviz) ✗ · `java` (PlantUML) ✗ · Chrome (mermaid-cli) ✗ |

### 🚨 Jebakan yang kena hari ini

1. **Mermaid ("standar diagram di web") = 938 KB gz utuh, dan ESM pun ±108 KB gz sebelum diagram pertama.** Angka ini **3× janji "halaman <300 KB"** (pelajaran #76/#93). Code-splitting v13 hanya menunda; core + chunk dagre/elk tetap diunduh. ⇒ **di situs klien: gambar di build, bukan di browser** (kelas #58: kemampuan yang bisa dipindah ke build harus dipindah).
2. **Jalur "build" Mermaid butuh Chrome** (`mermaid-cli` → `puppeteer ^25`) ⇒ di VPS ini **mustahil** (pola #79). Yang jalan tanpa browser: **d2 (binary Go 49 MB)**.
3. **SVG diagram membawa fontnya sendiri — 46% ukuran file.** d2 men-*subset* font lalu menaruh base64 **di tiap file**: 5 diagram = 5× ±5,8 KB font (tak bisa di-cache browser karena inline data-URI). ⇒ **jangan** pernah beri `--font-regular` font **FFL/Fontshare** (larangan *subsetting*, #65); bawaan d2 (OFL) aman; kalau pakai font brand, pakai **OFL** (#90).
4. **"Library diagram paling populer" = KOMERSIAL.** `NorthwoodsSoftware/GoJS` 8.519⭐, API `NOASSERTION`, repo-nya berisi `nonCommercialLicense.html` + `evaluationLicense.html` + `license.html` (*"licensed, not sold"*, per *License Certificate*) → muncul di pencarian `org chart` & `flowchart` di posisi atas. Deteksi: **`gh api repos/O/R/contents/ | grep -i licen`** — nama file lisensinya sendiri sudah membuka jebakan.
5. **Repo agent-skill bisa 84,9k⭐ dalam 8 bulan** (`diagram-design`, subs **192**, rasio **442:1**) → jangan kirim ke klien sebagai "standar"; ambil **pola** (54 tipe + style-guide gate + "static-by-default", 0 script). Bonus: **0 jejak Hermes** = ambil ide, tulis ulang.
6. **Repo diagram = raksasa.** `d2lang/d2` **845 MB**, `mermaid` **367 MB**, `plantuml` 1,6 GB → **jangan clone**, ambil rilis/binary (`#42`). Dan `d2` **pindah org**: `terrastruct/d2` → **`d2lang/d2`** (endpoint lama redirect, #11).
7. **Nama `d2` bisa menipu search** — cari `d2 in:name,description` = berisik; panggil langsung `gh api repos/d2lang/d2`. Query kelas ini yang bersih: `flowchart+in:name,description+stars:>1000`, `org+chart+in:name,description+stars:>300`, `diagram+as+code+in:name,description`, `mermaid+in:name,description+stars:>5000`.
8. **`pushed_at` menipu ke-… `pele`**: dibuat 5 Okt 2026, push **31 Okt**, tapi `pushed_at` terbaca Des → **0 commit/60d**; 5.177⭐ dengan **subs 7**. Cek commit default branch (#34/#94), bukan push.

### 🎯 Aturan produk

1. **Bagan struktur organisasi desa & alur syarat surat = HTML/CSS** (`<ul>`/`<ol>` + grid, **1,2 KB / 603 gz, 0 JS**): bisa dibaca Google, screen reader, dan warga di HP; teks bisa di-*Ctrl-F*; nol dependensi. Pakai grid bertingkat + `@media(max-width:560px)` — jangan `<table>`.
2. **Diagram teknis yang benar-benar butuh gambar** (arsitektur, sequence, state) → **d2 di build** → SVG disimpan di repo (`/src/diagrams/*.d2` → `*.svg`), `aria-label` + `<title>`, satu kali `viewBox` + CSS `svg{max-width:100%;height:auto}`. **Jangan** kirim `mermaid.min.js` ke halaman warga.
3. **Font diagram:** biarkan bawaan d2 (OFL). Kalau wajib font brand → hanya font **OFL** (`--font-regular/--font-bold`), jangan Fontshare/FFL (#65). Untuk banyak diagram, sadari tiap SVG menanggung subset font sendiri (±5,8 KB).
4. **Tim (DesignerBot):** `diagram-design` = referensi **pola** (54 tipe, style-guide gate, "static-by-default") — boleh diadaptasi (MIT) jadi skill internal; **jangan** dipasang sebagai plugin Claude di produksi kita (0 jejak Hermes; belum diuji di sini).
5. **Jangan** sarankan: GoJS (komersial), Kroki (server multi-container), PlantUML (Java), `mermaid-cli` (Chrome) — semuanya di VPS ini / untuk klien = tidak layak.
6. **Uji visual tetap di PC** (#162): `getBoundingClientRect()` = 0×0 di VPS → lebar 360 px belum diuji hari ini; yang terbukti cuma ukuran + isi teks SVG.

### 🔍 Catatan query

- ✅ `mermaid+in:name,description+stars:>5000` → mermaid 91.713, **diagram-design 84.875**, drawio-skill 11.541, beautiful-mermaid 11.323, live-editor 6.974, mermaid-cli 5.240, pele 5.177 — **3 dari 7 = repo "agent skill" baru** (gelombang skill, #115) → saring dengan cek commit/umur.
- ✅ `org+chart+in:name,description+stars:>300` → GoJS 8.519 (komersial), dabeng 3.046 (hidup), bumbeishvili 1.230 (beku), jOrgChart 998 (jQuery, beku) — **lengkap dalam 1 query** (#124).
- ✅ `flowchart+in:name,description+stars:>1000` → mermaid, drawnix 15.215, flowy 12.160, flowchart.js 8.698, GoJS, js2flowchart 7.097, flowchart-fun 3.414, Svelvet 2.775 → banyak **whiteboard/editor**, bukan komponen.
- ✅ `diagram+as+code+in:name,description` → mingrammer/diagrams 42.874 (arsitektur cloud, Python+Graphviz), oxdraw 2.369 (Rust), awslabs/diagram-as-code 1.602, openflowkit 1.076 → **khusus arsitektur cloud**, bukan org chart desa.
- ⚠️ `graphviz+in:name,description+stars:>500` → repo Graphviz sendiri sudah **pindah ke GitLab** (`ellson/MOTHBALLED-graphviz` 1.290⭐ = *mothballed* di GitHub) → jangan simpul "Graphviz mati" dari GitHub (#75).
- ⚠️ Cek cepat yang menjawab "butuh Chrome?": `gh api repos/O/R/contents/package.json | base64 -d | grep puppeteer` (mermaid-cli ✔️) — dan "butuh Java?": `which java`.


---

## 🔔 OpsAgent / NewsWatch — PANTAU PERUBAHAN HALAMAN (`change detection`): "mata tambahan" untuk agen (riset 2027-01-01 — rotasi: agentic AI/ops)

> Kelas baru di katalog: **0 sebutan** `changedetection` / `urlwatch` / `change detection`. Kebutuhan nyata: NewsWatch & RepoScout memantau portal tiap hari dengan **agen penuh** (mahal, bisa terlewat 12 hari — lihat catatan RPP PSTE); pemantau halaman = jalan murah & deterministik untuk "ada yang berubah di URL ini?".
> Diuji nyata di VPS 2 vCPU · 1,93 GB (RAM sisa 307 MB) · tanpa docker · pip venv.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **changedetection.io** | github.com/dgtlmoon/changedetection.io | Pemantau halaman: snapshot + diff, jadwal, notifikasi (Apprise: ntfy/discord/email), **Browser Steps** (butuh Playwright), REST API + UI web | Python/Flask + SQLite-ish datastore | ✅ **Apache-2.0** (`LICENSE` 11.382 B dibaca) | **36.792** (subs 114) · 100 commit/60d · v0.71.5 (22 Des 2026) · repo **176 MB** | OpsAgent / NewsWatch | ✅ **PAKAI untuk situs statis** (mode batch/cron) — venv **813 MB**, RSS 85 MB |
| **urlwatch** | github.com/thp/urlwatch | CLI: pantau halaman/bagian halaman (css/xpath/grep), diff unified, notif email/telegram/webhook | Python CLI + YAML | ✅ **BSD-3-Clause** (`COPYING` 1.408 B) — API bilang `NOASSERTION` (pola #85) | **3.156** (subs 69) · 27 commit/60d · v2.30 · repo **1,4 MB** | OpsAgent | ✅ **PAKAI untuk cron ringan** — venv 57 MB, RSS 47 MB, 0,37 dtk/run |
| firecrawl-observer | github.com/firecrawl/firecrawl-observer | "monitor web + analisis AI" | Next.js + Convex | 🚫 **tanpa file `LICENSE`** di tree (= all rights reserved) | 574 · 0 commit/60d | — | 🚫 butuh akun Convex + **Firecrawl API key** + API key AI (motif #56) |
| awesome-website-change-monitoring | github.com/edgi-govdata-archiving/awesome-website-change-monitoring | Daftar tool pemantau | — | lisensi dokumen | 517 | — | 📖 bacaan, bukan alat |
| nezha | github.com/nezhahq/nezha | Monitoring **server/uptime** (Go, ringan) | Go | — | 10.474 | OpsAgent | ⚠️ **beda kelas**: cek "server hidup", bukan "isi halaman berubah" |
| Huginn | (sudah di katalog) | agen pemantau serba-bisa | Ruby | MIT | 50.650 | OpsAgent | sudah dicatat; image **1.307 MB** (#99) |

### 🧪 Uji nyata (1 Jan 2027 — VPS 2 vCPU · 1,93 GB)

| Uji | Hasil |
|---|---|
| `pip install changedetection.io` 0.71.5 (`--no-cache-dir`) | **2 mnt 0 dtk** · venv **813 MB** · **181 paket** (Flask 3.1.3, flask-socketio, selenium 4.54, apprise 2.4.0, pytest…) |
| Mode batch: `changedetection.py -d data -C -p 5001 -b -u URL -u0 '{"processor":"text_json_diff"}'` | **5,12 dtk** · **RSS 68,7 MB** · datastore **20 KB** (`watch.json`, snapshot `.html.br` **199 B**, `history.txt`) |
| fetch `http://127.0.0.1:8899/…` pertama | 🚨 **DITOLAK**: *"Fetch blocked: … resolves to a private/reserved IP address"* → butuh `ALLOW_IANA_RESTRICTED_ADDRESSES=true` (SSRF guard bawaan) |
| recheck `-r all -b` setelah halaman diubah (`Realisasi 51% → 55%`) | **4,91 dtk** · **RSS 85,4 MB** · history 2 entri · **diff terbaca** (`51%` → `55%`) · dua snapshot `.html.br` 199 B |
| Halaman ber-JS (Browser Steps / screenshot) | ❌ **tidak bisa** — tanpa Playwright; hanya `selenium` **tanpa Chromium** → butuh Chrome (PC, #79) |
| Notifikasi | lewat **Apprise 2.4.0** (plugin `apprise/plugins/ntfy.py` **ada**) → ntfy/discord/email/webhook; **belum diuji kirim** |
| urlwatch 2.30 — run pertama | **0,37 dtk** · **RSS 47,7 MB** · "01. NEW" · `cache.db` **8.192 B** |
| urlwatch — run ke-2 tanpa perubahan | senyap, exit 0 |
| urlwatch — `Realisasi 42% → 48%` | CHANGED + **diff unified** 5 baris (konteks ikut) |
| urlwatch — **hanya** counter berubah `1.234 → 1.250` (filter `css: "#apbdes"`) | 🚨 **FALSE POSITIVE** (CHANGED) |
| … + `- grepi: "Pengunjung hari ini"` | counter berubah **senyap** ✅ · perubahan angka APBDes tetap dilaporkan ✅ |
| `- exclude: "…"` sebagai filter | ❌ `ValueError: Unknown filter kind: exclude` → laporan `01. ERROR: …`, **exit code 0** |
| `--test-filter 1` | mencetak hasil filter tanpa menyimpan cache — cara termurah cek filter setelah edit |
| Daftar filter sah (dari `filters.py`) | `css` · `xpath` · `grep` · `grepi` · `strip` · `striplines` · `element-by-id/-class/-style/-tag` · `re.sub` · `re.findall` · `sort` · `remove-duplicate-lines` · `reverse` · `shellpipe` · `ocr` · `jq` · `pdf2text` · `ical2text` |
| Alat lain di kelas ini | **tidak ada docker** di VPS (#130) → jalur resmi changedetection.io (`docker run`) tak bisa; **pip venv** jalan |

### 🚨 Jebakan yang kena hari ini

1. **⭐ 36,8k tidak berarti ringan.** changedetection.io = **181 paket / 813 MB venv** untuk memantau 1 halaman; urlwatch = **57 MB / 47 MB RSS** untuk hal yang sama. Dua alat ini beda kebutuhan: **UI + API + banyak URL + browser steps** vs **cron + YAML + diff ke stdout**.
2. **SSRF guard bawaan** menolak `127.0.0.1`/IP privat (*"Set ALLOW_IANA_RESTRICTED_ADDRESSES=true"*) → bagus untuk produksi (agen tidak bisa dipakai memindai jaringan internal), tapi **membuat uji lokal gagal**; env var hanya untuk uji.
3. **Pemantau halaman situs desa = berisik.** Penghitung pengunjung, "diperbarui tanggal", jam, iklan → semuanya CHANGED (terbukti: `1.234 → 1.250` = false positive). ⇒ sempitkan dengan `css:`/`xpath:` ke blok penting, lalu **buang baris noise** dengan `grepi` (atau filter ignore di changedetection.io — **belum diuji** di sini).
4. **Filter salah nama = ERROR tapi exit code 0** → cron/CI **tidak** akan tahu ada yang rusak. Setiap kali edit `urls.yaml`, jalankan `--test-filter N`.
5. **`NOASSERTION` ke-… lagi:** urlwatch `COPYING` = **BSD-3-Clause** (bukan tanpa lisensi) — pelajaran #85 tetap berlaku.
6. **firecrawl-observer** = contoh motif #56: repo kelihatan "monitor open source", tapi **tanpa LICENSE**, 0 commit/60d, dan intinya di **Convex + Firecrawl API berbayar**.
7. `nezhahq/nezha` (10,5k⭐) muncul di query `website change monitoring` padahal **uptime server** — **beda kelas** (pelajaran #30: pakai istilah teknis).

### 🎯 Aturan produk

1. **Pemantauan rutin tim (NewsWatch/RepoScout): `urlwatch` di cron.** Satu YAML per kelompok sumber; `filter: css:` → `grepi:` buang baris noise; simpan `cache.db` **di luar repo**; stdout → kirim ke **ntfy** (atau `--test-reporter`).
2. **Butuh UI + banyak URL + notifikasi beragam → changedetection.io** lewat **pip venv** (VPS tanpa docker), mode `-b` bisa dijadikan cron sekali-jalan; hitung **813 MB disk + 85 MB RAM**. Jangan clone repo (176 MB).
3. **Jangan janjikan "pantau halaman situs klien" untuk halaman ber-JS** (butuh Chrome) dan jangan pasang bot berkala ke situs pihak lain tanpa izin — frekuensi ≥ 1 jam, hormati robots.
4. **Selalu uji filter**: `--test-filter N` (urlwatch) / cek diff manual — noise dari counter akan membuat laporan " perubahan" tiap hari dan membuat tim berhenti membacanya.
5. **Murahnya**: 0,37 dtk + 47 MB untuk 1 URL via urlwatch ≪ satu run agen penuh → untuk "ada perubahan?" pakai ini dulu, agen hanya dipanggil **kalau memang berubah**.

### 🔍 Catatan query

- ✅ `changedetection+in:name,description` → **bersih, top-1 langsung benar** (36.792⭐); sisanya **change detection penginderaan jauh** (MATLAB/PyTorch/satelit) → **nama proyek menang** (#40).
- ✅ `urlwatch+in:name,description` → 3.156⭐ + fork kecil (docker-urlwatch, urlwatch-ui) — bersih.
- ⚠️ `website+change+monitoring+in:name,description+stars:>300` → changedetection.io, cf-workers-status-page (status page), firecrawl-observer, awesome-list, lalu **Skystone FTC** (kata "change" acak) → perlu saring tangan.
- ⚠️ `page+diff+in:name,description+stars:>300` → visual-explainer (skill agen), page-monitor (**PhantomJS**, 2.088⭐ legacy), ydiff/diffnav (pager diff) → **zonk**.
- ⚠️ `self-hosted+website+monitoring+…` → nezha (uptime), PriceGhost (harga), Monitorr (PHP lama) → beda kelas.

---

## 🌗 DesignerBot / WebBuilder — MODE GELAP SITUS KLIEN: CSS 0 JS, atau script 232 B untuk tombol manual (riset 2027-01-01 — rotasi: design/UI)

> Kelas baru di katalog: **0 sebutan** `next-themes` / `color-scheme` / `prefers-color-scheme`. Pertimbangan: situs desa banyak dibuka di HP lama → dukungan harus dicek per versi, bukan "modern browser".

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **`light-dark()` + `color-scheme`** | (CSS standar, tanpa repo) | Warna otomatis ikut setelan sistem, **0 JS** | CSS | standar W3C | — | DesignerBot | ✅ **DEFAULT** — Chrome 123 · Firefox 120 · Safari 17.5 (BCD) |
| **`<meta name="color-scheme" content="light dark">`** | (HTML standar) | Kanvas + scrollbar + kontrol form ikut gelap **sebelum CSS datang** | HTML | standar | — | DesignerBot | ✅ **WAJIB** — dukungan sejak Chrome 81/Safari 13 |
| next-themes | github.com/pacocoursey/next-themes | dark mode Next.js + localStorage + system | TypeScript/React | ✅ MIT (file **`license.md`** huruf kecil → `LICENSE` 404, #38) | 6.363 (subs 18) · **0 commit/60d** · v0.4.6 (Mar 2025) · `dist/index.js` 3.997 B / **1.826 gz** | WebBuilder | 🔸 **hanya Next.js**, beku → bukan fondasi |
| theme-change | github.com/saadeghi/theme-change | toggle tema via CSS var + localStorage | JS (vanilla) | ✅ MIT | 1.718 (subs 4) · **0 commit/60d** · v3.0.4 · `index.js` 4.094 B / **1.430 gz** | WebBuilder | 🔸 cadangan; beku — **tak kita butuh** |
| dark-mode-switch | github.com/coliff/dark-mode-switch | toggle Bootstrap-style | HTML/CSS/JS | ✅ MIT | 559 · 2 commit/60d · rilis terakhir **2019** | DesignerBot | 🔸 contoh mini |
| theme-toggles | github.com/AlfieJones/theme-toggles | ikon toggle animasi | TS | 🚫 **NULL** (tanpa file lisensi) | 839 · repo 28,7 MB | — | 🚫 |

### 🧪 Uji nyata (1 Jan 2027 — Chromium headless 145 via `browser_exec`)

| Uji | Hasil |
|---|---|
| **BCD** (`@mdn/browser-compat-data`, npm) | `light-dark()`: **chrome 123 · firefox 120 · safari 17.5 · ios 17.5**; `color-scheme`: chrome 81 · firefox 96 · safari 13 |
| `CSS.supports('color','light-dark(#fff,#000)')` / `('color-scheme','light dark')` | `true` / `true` |
| Halaman 1 file (1.822 B) dengan `color-scheme: light dark` + `--bg: light-dark(#fff,#121316)`; **0 script** | emulasi `prefers-color-scheme: dark` → `body` bg **rgb(18,19,22)**, color **rgb(232,234,240)** · light → **rgb(255,255,255)** ✅ **0 JS** |
| Halaman **hanya `<meta name="color-scheme">`** (255 B, tanpa CSS warna) | `body` color **rgb(0,0,0)** (light) ↔ **rgb(255,255,255)** (dark); body bg tetap `rgba(0,0,0,0)` (kanvas UA yang gelap) → **tanah gelap sebelum CSS** |
| Script anti-FOUC `localStorage → data-theme` di `<head>` | **112 B** · versi lengkap (localStorage **atau** `matchMedia`) **232 B** |
| Tailwind v4.3.5 **default** (`dark:` tanpa kustomisasi) | `dark:` = `@media (prefers-color-scheme: dark)` → **0 JS**, tapi **tak bisa** ditimpa tombol |
| Tailwind v4.3.5 + `@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *))` | selector jadi `.dark\:bg-neutral-900:where([data-theme=dark], [data-theme=dark] *)` · `out.css` **5.170 B / 1.677 gz** · kompilasi **72 ms** · 🚨 **`@media prefers-color-scheme` HILANG** dari output |
| Halaman Tailwind + script 232 B: sistem dark, localStorage kosong | `data-theme=dark` · bg **oklch(0.205 0 none)** · color **oklch(0.97 0 none)** ✅ |
| Klik tombol → light; reload | pilihan **bertahan** (localStorage) ✅ · sistem dark + `data-theme=light` → tetap terang (manual menang) ✅ |
| Tombol + `aria`: penanda | **belum dipasang** di uji (catatan untuk DesignerBot: `aria-pressed` + label) |

### 🚨 Jebakan yang kena hari ini

1. **`light-dark()` masih "baru": Chrome 123 (Mar 2024) · iOS 17.5.** HP/warung/WebView yang belum update → deklarasi `light-dark(...)` **invalid** (warna jatuh ke initial/inherit) → **lapisan dasar harus `@media (prefers-color-scheme)` + `color-scheme`** (Chrome 81 / Safari 13), `light-dark()` hanya penyederhana. (Perilaku peramban lama = **belum diuji di perangkat**, berdasar BCD.)
2. **Tailwind v4 `dark:` default = media query**; begitu dipakai `@custom-variant … [data-theme]`, **media query hilang total** → setelan sistem tidak lagi dihormati kecuali script mengisi `data-theme` dari `matchMedia`. Pilih **satu sumber kebenaran**: script 232 B (localStorage → matchMedia), bukan dua-duanya.
3. **Library "paling populer" beku.** next-themes **6.363⭐ tapi 0 commit/60d** (rilis Mar 2025) + Next.js-only; theme-change 1.718⭐ 0/60d. Kelas "komponen UI stabil" (#73) — tapi di sini **tidak perlu library sama sekali** (0 → 232 B).
4. **Nama file lisensi** `license.md` (huruf kecil) → menebak `LICENSE` = 404 (#38); `theme-toggles` **tanpa file lisensi** → jangan.
5. **Artefak harness (lagi):** uji pertama "sistem dark" tetap terang karena **localStorage masih menyimpan `light`** dari load sebelumnya (origin `file://` persist) → **kosongkan localStorage** sebelum menguji setelan sistem (#74).
6. Body bg `rgba(0,0,0,0)` + `bodyColor` berubah = **kanvas UA** yang gelap, bukan CSS kita — jangan simpul "meta sudah mewarnai latar" (yang berubah: teks + kanvas default + widget form).

### 🎯 Aturan produk

1. **Default situs klien: tanpa library.** `color-scheme: light dark` + `@media (prefers-color-scheme: dark){ :root{ --bg/--fg/--card } }` → **0 JS**, jalan di Chrome 81+/Safari 13+.
2. **Tombol manual (opsional, untuk situs yang memang punya 2 tema):** `<script>` **232 B** di `<head>` **sebelum CSS** → `data-theme = localStorage['tema'] ?? (matchMedia('(prefers-color-scheme:dark)') ? 'dark':'light')`; tombol `<button aria-pressed>`; simpan pilihan. Kontras dicek di **dua tema** (WCAG 4,5:1) — warna teks & tombol, bukan cuma latar.
3. **Tailwind v4**: kalau ada tombol → `@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *))` **wajib** + script tadi. Kalau tanpa tombol → biarkan default (media).
4. **`<meta name="color-scheme" content="light dark">` di setiap layout** — menghilangkan kilatan putih & membuat scrollbar/form gelap.
5. **Jangan pasang** next-themes / theme-change / theme-toggles (beku, Next-only, atau tanpa lisensi).
6. **Uji dengan emulasi per nilai** (`Emulation.setEmulatedMedia` → `prefers-color-scheme: dark|light`) **dan** reset localStorage tiap skenario.

### 🔍 Catatan query

- ✅ `dark+mode+in:name,description+stars:800+pushed:>2025-06-01` → 9/10 = **template dashboard admin** (Tabler 42k, nebular, Adminator, admin-one-vue) — bertentangan dengan prinsip anti-template kita → **nama proyek** (`next-themes`, `theme-change`) lebih tajam.
- ✅ `theme+toggle+in:name,description+stars:>500` → theme-change 1.718, theme-toggles 839 (NULL), dark-mode-switch 559 — bersih, kecil semua.
- ⚠️ `color+scheme+in:name,description` → **tema terminal/vim** (iTerm2-Color-Schemes 27k, solarized, gruvbox) → untuk kelas ini pakai istilah **`color-scheme`** saja tidak cukup; tulis `color-scheme+css+in:name,description`.

---

## 📊 WebBuilder / ContentWriter — **DATA EXCEL DARI PERANGKAT DESA → HALAMAN TABEL**: 315 KB gz vs 15,6 KB gz, dan angka `1.006.250` yang bikin library sort salah — riset **2027-01-02** (rotasi: web dev)

> Kelas baru: katalog punya `.xlsx` **tulis** (XlsxWriter/openpyxl, 7 Nov) & OCR scan, tapi **belum ada** jalur **baca**: sekretaris desa kirim `APBDes-2027.xlsx` / daftar UMKM `.xlsx`, dan isinya harus tampil di situs. Grep `sheetjs|exceljs|read-excel-file|list.js|gridjs|tablesort` di katalog = **0**. Diuji nyata di VPS 2 vCPU/1,93 GB (Node 26.7.0 · npm 11.19 · **tanpa pip**): file contoh 60 baris APBDes (judul merge `A1:F1`, 2 sheet, angka format `id-ID`) → diparse 3 library, lalu tabelnya diuji di Chromium headless 145.

| Nama | URL | Fungsi | Stack | Lisensi | ⭐ | Pemilik | Status |
|---|---|---|---|---|---|---|---|
| **`read-excel-file`** | github.com/catamphetamine/read-excel-file | Baca `.xlsx` → array/JSON; ada build **browser** + `node` | JS (deps: `fflate`, `saxen`, `unzipper-esm`, `worker-f`) | ✅ **MIT** (`LICENSE`) | 331 (subs 5) · **62 commit/60d** · npm **9.3.35** (31 Des 2026) · `node_modules` 5,5 MB · `npm audit` **0** | WebBuilder + ContentWriter | ✅ **PAKAI** — satu-satunya yang ringan: bundle **51.812 B / 15.564 gz**; parse 60 baris **≈100 ms**, RSS 68 MB, total **= TOTAL 120.487.500** ✅ |
| **xlsx (SheetJS CE)** | github.com/SheetJS/sheetjs | Baca/tulis semua format spreadsheet (xls/xlsb/ods/csv) | JS | ✅ **Apache-2.0** (`LICENSE`) | 36.336 (subs 590) · **0 commit/60d** (push 18 Apr 2024) · repo **103 MB** · npm **0.18.5** | — | 🚫 **JANGAN via npm** — npm beku di 0.18.5, **2 advisory OSV** (prototype pollution + ReDoS, `npm audit` high), repo pindah ke **git.sheetjs.com** + rilis di **cdn.sheetjs.com (0.20.3)**. Bundle: full **314.933 gz** (> janji 300 KB), core 140.722, mini 78.579 |
| exceljs | github.com/exceljs/exceljs | Workbook Excel lengkap (style, chart, formula) | JS | ✅ **MIT** (`LICENSE`) | 15.540 (subs 180) · **0 commit/60d** · rilis terakhir **v4.4.0 Okt 2023** · repo 21,8 MB | — | 🚫 **jangan untuk upload warga** — browser **256.376 gz**; `npm audit` → dep `unzipper` **Zip Slip (high)** + `uuid` moderate. Server-side OK kalau cuma file sendiri |
| **tablesort** | github.com/tristen/tablesort | Sort kolom tabel native JS (+ plugin `number`/`dotsep`/`date`) | JS | ✅ **MIT** (file **`LICENCE`** — `LICENSE` 404, #38) | 1.142 (subs 29) · **48 commit/60d** · rilis **v5.9.0 29 Des** (npm 5.8.0) | WebBuilder | 🔸 **hanya dengan `data-sort` + plugin `number`** — core 3.185 B / **1.410 gz**; tanpa itu **SALAH** untuk rupiah (lihat uji) |
| list.js | github.com/javve/list.js | Cari/sort/filter tabel (search box) | JS | ✅ MIT | 11.185 (subs 213) · **0 commit/60d** · rilis **v2.3.1 Jan 2021** · dist **19.487 B / 6.523 gz** | WebBuilder | 🔸 beku — **belum diuji fungsi** hari ini; kalah dari skrip native |
| gridjs | github.com/grid-js/gridjs | Tabel interaktif (paging, sort, search) | TS | ✅ MIT | 4.691 (subs 34) · **0 commit/60d** · rilis 6.2.0 Mar 2024 · repo 26 MB | — | 🔸 beku → bukan fondasi |
| **Skrip native (punya kita)** | (tanpa repo) | Filter `input` + sort klik header + normalisasi `1.234.567` → `Number` | JS 737 B | milik sendiri | **416 gz** · 0 dependensi | WebBuilder | ✅ **DEFAULT** — terbukti benar naik & turun |

### 🧪 Uji nyata — 60 baris APBDes (Chromium headless 145 + Node 26.7.0)

| Uji | Hasil |
|---|---|
| Parse 60 baris (judul merge, 2 sheet, angka `id-ID`) | **ketiganya benar**: 60 baris, jumlah **120.487.500 = baris TOTAL** ✅ · waktu **xlsx 159–166 ms** · **read-excel-file 91–107 ms** · **exceljs 81 ms** · RSS **68 / 84 / 87 MB** |
| `read-excel-file` **v9** API | 🚨 default export kini **array semua sheet** `[{sheet, data}]` → kode gaya v8 (`rows[5]`) dapat **0 baris tanpa error** (kejadian hari ini) |
| `.xls` lama | `read-excel-file` menolak dengan pesan jelas **`XLS_FILE_NOT_SUPPORTED`** → minta staff "Save As .xlsx"; **belum diuji** `.xls` di library lain |
| xlsx sheet → **JSON** (build) | **7.423 B / 900 gz** untuk 60 baris (≈15 B/baris gz) · 64 ms |
| Tabel 60 baris di HTML | **8.164–8.766 B / 1.554 gz** (baris dirender server → terbaca Google & tanpa JS) |
| **Baca `.xlsx` di BROWSER** (`read-excel-file` bundle + `fetch` blob) | ✅ 2 sheet, 60 baris, jumlah benar, **134 ms** — tapi ongkosnya **15.564 gz JS + file 9.449 B** (zip nyaris tak bisa digzip) |
| **Native** sort `Jumlah` (klik `th`) | naik: **527.500 → 832.500 → … → 1.075.000** ✅ · turun: **5.306.250 → … → 318.750** ✅ (titik ribuan `1.234.567` dinormalisasi ke Number) |
| **Native** filter | `"nomor 5"` → **11 baris** (5, 50–59) ✅ · `"posyandu"` → 0 |
| tablesort **+ `dotsep`** (404 B/312 gz) | 🚫 **SALAH**: 1.006.250 < 527.500 — `dotsep` membandingkan **per segmen gaya versi** (`parseInt("1")` vs `parseInt("527")`) |
| tablesort **+ `number`** (509 B/373 gz), tanpa `data-sort` | 🚫 **SALAH**: `parseFloat("1.006.250")` = **1.006** → pertama 1.006.250, terakhir 940.000 |
| tablesort **+ `number` + `data-sort`** angka mentah | ✅ benar: pertama **318.750**, terakhir **5.306.250** — tapi markup +**2.256 B** raw (**+382 gz**) untuk 120 sel + 2 file JS |
| tablesort **+ `data-sort` tanpa plugin** | 🚫 sortir **teks** (`"1006250" < "940000"`) → plugin tetap wajib |

### 🚨 Jebakan yang kena hari ini

1. **`npm i xlsx` = paket beku + 2 advisory.** Repo GitHub `SheetJS/sheetjs` (36.336⭐) **0 commit/60d** & README-nya sendiri bilang pindah ke `git.sheetjs.com`; npm cuma sampai **0.18.5**; OSV: *Prototype Pollution* (GHSA-4r6h-8v6p-xvw6) + *ReDoS* (GHSA-5pgg-2g8v-p4x9) — **tidak ada versi perbaikan di npm**. Rilis baru (**0.20.3**) hanya di `cdn.sheetjs.com` → pola "repo ⭐ besar, tapi jalur distribusi resmi pindah" (#11/#42).
2. **`npm audit` sebagai gerbang ketiga** (setelah commit & lisensi): `exceljs` → dep `unzipper` **Zip Slip** (arbitrary file write) + `uuid` moderate; `xlsx` 2 high; `read-excel-file` **0**. Parsing file **kiriman orang lain** = permukaan serangan → jangan pakai pustaka ber-Zip-Slip.
3. **Versi mayor bisa mengubah bentuk hasil — senyap.** `read-excel-file` v9 mengembalikan **semua sheet** sebagai array objek; kode v8 (`readXlsxFile(path)` → baris) memberi `rows=0`, `sum=0` **tanpa melempar error** (mirip #51). Selalu cetak `rows.length` + total pembanding.
4. **Angka Indonesia merusak dua library sort sekaligus.** `1.006.250` = titik ribuan: `parseFloat` membaca **1,006**; plugin `dotsep` membacanya **versi 1.006.250 → 1 < 527**. Tidak ada dari keduanya yang "otomatis benar" untuk rupiah — **native + normalisasi** atau `data-sort`.
5. **Kelas "komponen tabel" masih beku semua**: list.js (rilis 2021), gridjs (rilis 2024) → 0 commit/60d; tablesort hidup justru karena kecil & fokus (48 commit/60d, rilis 29 Des).
6. **`xlsx in:name,description` berisik** (excelize Go 21k, ONLYOFFICE, ClosedXML, vue-office) — untuk JS pakai **nama proyek**; `table sort filter javascript` = **zonk total** (`.config` OpenWrt, repo 83⭐) (#17/#22). `read-excel-file` sebagai **kata kunci** tidak memunculkan repo targetnya (331⭐) → **panggil `gh api repos/O/R` langsung** (#40).

### 🎯 Aturan produk

1. **Default: konversi `.xlsx` → JSON di BUILD** (`node build-json.js`; tanpa pip di VPS) → JSON 900 gz untuk 60 baris → halaman **tetap HTML statis**, baris dirender server (SEO + 0 JS). Simpan `.xlsx` master di arsip, bukan di repo situs.
2. **Jangan taruh parser xlsx di halaman publik.** Kalau memang perlu (halaman admin internal, unggah mandiri): **`read-excel-file` bundle (15,6 KB gz)** — bukan `xlsx` (315 KB gz / mini 78,6 KB) dan bukan exceljs (256 KB + Zip Slip). Ingat file `.xlsx` sendiri ±9 KB tak terkompresi.
3. **Tabel ≤200 baris: skrip native 416 gz** (filter + sort + normalisasi titik ribuan). Library hanya kalau butuh paging/kolom dinamis/ekspor — dan kalau pakai `tablesort`: **plugin `number` + `data-sort` angka mentah di setiap sel angka** (terbukti), jangan `dotsep`.
4. **Validasi hasil parse = jumlah**. Tampilkan/cocokkan **baris TOTAL** dari file (120.487.500) dengan hasil hitung kita sebelum halaman dipublikasikan; kalau beda → tanya desa (jangan diam-diam).
5. **Format `.xls` lama ditolak** (`XLS_FILE_NOT_SUPPORTED`) → tulis di panduan: "kirim `.xlsx`, kalau dari Excel 2003: Save As → Excel Workbook".
6. **Jangan simpan NIK/rekening** dari sel bebas: kolom yang tidak kita tampilkan sebaiknya **tidak ikut** ke `data.json` (pilih kolom eksplisit, bukan semicolon seluruh sheet).
7. `openpyxl` **tidak tersedia** di venv profil ini (tak ada `pip`) → jalur Python butuh venv sendiri; **Node sudah terpasang** (26.7.0) → pakai Node untuk build.

### 🔍 Catatan query

- ✅ **nama proyek**: `sheetjs`, `exceljs`, `list.js`, `gridjs`, `tablesort` (peringkat 1 tepat) · ✅ `read-excel-file` sebagai **query** ✗ → `gh api repos/catamphetamine/read-excel-file`.
- ⚠️ `xlsx+in:name,description` → Go/PHP/C#/office suite, library JS tidak muncul di 8 teratas.
- 🚫 `table+sort+filter+javascript+in:name,description` → `.config` OpenWrt, repo 83⭐ (zonk).

> 🇮🇩 Terjemahan Bahasa Indonesia dari [README.md](README.md). Bila ada perbedaan, versi asli (Inggris) yang berlaku.

<div align="center">

## Baru: Caveman Code. Gratis.

**21% lebih murah dari Codex per task selesai di Terminal-Bench 4.** Model yang sama di kedua sisi.

<table>
<tr>
<td align="center"><h3>21% lebih murah</h3>dari Codex<br><sub>Terminal-Bench 4, per task selesai, GPT-6.1 Sol: $1.21 vs $1.52, 90 dari 192 run selesai di keduanya</sub></td>
<td align="center"><h3>Setara</h3>dengan Claude Code dalam batas noise<br><sub>Terminal-Bench 4, Opus 5.5: 97 dari 180 run selesai vs 83 dari 177; $5.19 vs $6.04 per task selesai, interval 95% 0.70x sampai 1.02x</sub></td>
</tr>
</table>

<sub>Build yang diukur, pengaturan benchmark menyala, bukan aplikasi yang dirilis: aplikasi mengirim harness yang sama dengan tiga pengaturan khusus benchmark dimatikan. Model yang sama di kedua sisi: GPT-6.1 Sol melawan Codex, Opus 5.5 melawan Claude Code. Run kami sendiri, November 2026, dengan harga daftar. <a href="https://caveman.so/code#benchmarks">Cara kami mengukur</a></sub>

Semua coding agent dalam satu jendela. Gratis di subscription dan key yang sudah kamu punya.

**[Download Caveman Code untuk Mac](https://caveman.so/download) · [Baca post peluncuran](https://caveman.so/news/introducing-caveman-code)**

---

<img src="docs/assets/caveman-logo-banner.png" alt="Caveman" width="720">

# kenapa token banyak kalau sedikit cukup

**Caveman bikin agent AI-mu bilang lebih sedikit dan baca lebih sedikit. Kode tetap persis. Otak tetap encer.**

<a href="https://github.com/JuliusBrussee/caveman/stargazers"><img src="https://img.shields.io/github/stars/JuliusBrussee/caveman?style=flat-square&color=F0A63C&label=stars" alt="GitHub stars"></a>
<a href="https://www.npmjs.com/package/@caveman-ai/cli"><img src="https://img.shields.io/npm/dm/@caveman-ai/cli?style=flat-square&color=F0A63C&label=cli%20downloads" alt="npm downloads"></a>
<a href="./INSTALL.md"><img src="https://img.shields.io/badge/works_with-30%2B_agents-orange?style=flat-square" alt="30+ agents"></a>
<a href="#license"><img src="https://img.shields.io/badge/license-Apache--2.0-green?style=flat-square" alt="License"></a>

<table>
<tr>
<td align="center" width="25%"><h3>42.9% lebih murah</h3>sesi Claude Code utuh<br><sub><a href="#read-less-429-cheaper-sessions">32 task coding &amp; ops</a>, Sonnet 5.5, 32 dari 32 lulus, 0 cache bust</sub></td>
<td align="center" width="25%"><h3>0.46×</h3>biaya Opus di xhigh, dengan Auto<br><sub><a href="#auto-046x-the-cost-of-opus-at-xhigh-interim">85 task coding</a>, interim, selisih skor ±7 poin, belum tuntas</sub></td>
<td align="center" width="25%"><h3>397 → 76</h3>token untuk satu run test<br><sub><a href="#blocks-code-mode-script-written-once">Blocks</a> vs <code>| tail -20</code></sub></td>
<td align="center" width="25%"><h3>1.4 sampai 2.4× lebih murah</h3>dengan output bergaya caveman<br><sub><a href="https://arxiv.org/abs/2606.24083">Adobe Research</a>, delapan model</sub></td>
</tr>
</table>

Dikutip oleh **[Adobe Research](https://arxiv.org/abs/2606.24083)** · Diuji A/B oleh **[JetBrains](https://blog.jetbrains.com/ai/2026/07/speak-to-ai-agents-like-cavemen-tosave-tokens/)** · Dibuat ulang untuk Elasticsearch di **[Elasticsearch Labs](https://www.elastic.co/search-labs/blog/elastic-caveman-ai-token-reduction)**<br>
**#1** di [Hacker News](https://news.ycombinator.com/item?id=47647455) · **#1** di GitHub Trending · *"Mustahil ini benar-benar jalan."* [ThePrimeagen](https://www.youtube.com/watch?v=L29q2LRiMRc)

**[Install](#install) · [Baru di 5.0](#new-in-50-read-less-reads-your-question) · [Enam batu](#six-rocks-one-install) · [Bukti](#proof) · [Say less](#say-less-the-caveman-voice) · [Read less](#read-less-429-cheaper-sessions) · [Auto](#auto-046x-the-cost-of-opus-at-xhigh-interim) · [Blocks](#blocks-code-mode-script-written-once) · [Perintah](#commands) · [Caveman Cloud](#caveman-cloud)**


</div>

---

<table>
<tr>
<th width="50%">Agent biasa · 63 token</th>
<th width="50%"><img src="docs/assets/dancing-rock.svg" width="18" height="18" alt=""> Caveman agent · 20 token</th>
</tr>
<tr>
<td valign="top">

> Komponen React-mu re-render kemungkinan besar karena kamu membuat referensi objek baru pada setiap siklus render. Saat kamu mengirim inline object sebagai prop, perbandingan shallow React melihatnya sebagai objek berbeda setiap kali, yang memicu re-render. Saya sarankan pakai useMemo untuk memoize objeknya.

</td>
<td valign="top">

> Objek ref baru tiap render, jadi React re-render. Bungkus prop-nya di `useMemo`.

</td>
</tr>
</table>

**Perbaikan sama. 63 token jadi 20. Otak tetap encer.**

Pilih senjatamu:

| Skill | Jawaban sama | Token |
|---|---|---:|
| `/caveman` | Objek ref baru tiap render, jadi React re-render. Bungkus prop-nya di `useMemo`. | 20 |
| `/ultracave` | Inline object prop, ref baru, re-render. `useMemo`. | 14 |
| `/megacave` | 新參照致重繪。`useMemo`。 | 13 |

<sub>Jumlah token: tiktoken o200k.</sub>

## Install

```bash
npx @caveman-ai/cli@latest
```

Satu perintah. Mac, Linux, Windows. Caveman menemukan agent dan login kamu, lalu menunjukkan apa saja yang dia ubah. Tekan Enter. Selesai. Butuh Node.js 22.13+.

Setelah itu, `claude` biasa tetap ter-caveman. Begitu juga Codex, Gemini CLI, OpenCode, dan [30+ lainnya](./INSTALL.md). Semuanya berjalan di mesinmu, dengan key dan login Claude Pro/Max kamu. Satu batu. Cukup.

<sub>Sudah punya caveman sebelum 4.0? Tulis <code>@latest</code>, kalau tidak salinan lama di mesinmu yang menang. Sudah pernah setup? <code>caveman setup</code> membuka lagi layarnya. Cuma mau jawaban lebih pendek? <a href="#say-less-the-caveman-voice">Ambil skill-nya saja</a>.</sub>

## Enam batu, satu install

Caveman terdiri dari enam bagian. Semuanya aktif setelah install. Masing-masing punya switch sendiri. Baru di 5.0: Read less membaca pertanyaanmu, dan menjalankan semua penghematan yang cache-safe secara default.

| Batu | Apa fungsinya | Terukur |
|---|---|---|
| **[Say less](#say-less-the-caveman-voice)** | Agent menjawab singkat. Kode tetap persis | 3% lebih pendek dari "Answer concisely." (ultracave 35%), n=10 |
| **[Read less](#read-less-429-cheaper-sessions)** | Log, kode, diff, JSON, CSV, docs, dan output test menyusut sebelum model membacanya. `trim-2` hanya menyimpan baris yang dibutuhkan pertanyaanmu, memberi anotasi apa yang terlipat, dan melipat output tool lama saat hitungan cache menguntungkan | Sesi **42.9%** lebih murah, token input **16.3%** lebih sedikit, cache write **57.2%** lebih sedikit (32 task, Sonnet 5.5, 32 dari 32 lulus) |
| **[Auto](#auto-046x-the-cost-of-opus-at-xhigh-interim)** · baru | Memilih model dan effort untuk setiap pertanyaan | 0.46× biaya Opus di xhigh dalam run interim (85 task); selisih kualitas belum tuntas |
| **[Blocks](#blocks-code-mode-script-written-once)** · baru | Code mode: agent menyimpan script yang dia tulis dan menjalankannya lagi | **397 → 76** token untuk satu run test |
| **[Waste fixes](#smaller-rocks)** | Menemukan ke mana tokenmu pergi dan memperbaikinya. Baru: menjaga prompt cache tetap hangat saat kamu jeda | Belum diukur |
| **[Browse](#smaller-rocks)** | Halaman web kembali terkompresi | Halaman penuh 14.9% lebih kecil dari Playwright; 121 vs 15,704 token dengan satu query, pada satu tabel 200 baris |

`caveman status` menunjukkan apa yang aktif. `caveman off browse` mematikan satu batu. Hanya Auto yang butuh akun, dan itu gratis. [Catatan rilis 5.1.0](https://github.com/JuliusBrussee/caveman/releases/tag/v5.1.0) · [Yang baru di 5.0](./docs/blog/caveman-5.md)

## Bukti

Lab di luar dulu. Punya kami menyertai setiap batu di bawah. Tidak ada angka yang dibulatkan ke atas. Baris merah tetap merah.

| Siapa | Setup | Hasil |
|---|---|---|
| **[Adobe Research](https://arxiv.org/abs/2606.24083)**, paper CAVEWOMAN (mengutip repo ini) | Output bergaya caveman, delapan model, lima dataset | **Biaya turun 1.4 sampai 2.4× per model, hingga 3×** |
| **[Elastic](https://www.elastic.co/search-labs/blog/elastic-caveman-ai-token-reduction)**, Elasticsearch Labs | Mode caveman dibuat ulang untuk Elasticsearch, delapan skenario MCP live | **Token respons 63.6% lebih sedikit.** *"Tanpa kehilangan informasi."* |
| **[JetBrains](https://blog.jetbrains.com/ai/2026/07/speak-to-ai-agents-like-cavemen-tosave-tokens/)** | 86 task coding nyata, A/B berpasangan | **Tidak ada penurunan kualitas yang terukur** (p = 0.82). Token output 8.5% lebih sedikit |

Dua temuan membentuk caveman. Adobe: mencaveman-kan prompt *milikmu* membuat jawaban lebih buruk, jadi caveman tidak pernah menyentuh promptmu. JetBrains: sesi agent sebagian besar berisi kode dan panggilan tool, dan suara ini membiarkannya. Jadi caveman menumbuhkan batu-batu yang menyusutkan apa yang agent *baca* dan apa yang dia *jalankan*.

## Say less: suara caveman

**Sebuah suara, bukan tata bahasa yang rusak. Setiap balikan mengikuti struktur yang sama.**

| Aturan | Artinya |
|---|---|
| **Jawab dulu** | `[thing] [action] [reason]. [next step].` Tanpa sapaan, tanpa "let me", tanpa rekap |
| **Satu ide per kalimat** | Berbasis [ASD-STE100](https://www.asd-ste100.org/), bahasa Inggris terkendali dari manual perawatan pesawat: maksimal 20 kata, kalimat aktif, satu istilah untuk satu hal |
| **Makna tidak pernah hilang** | Artikel boleh hilang. *not*, *never*, *no*, *only* tidak pernah hilang. Angka dan satuan tetap persis |
| **Payload verbatim** | Kode, perintah, path, dan pesan error tidak disentuh, karakter demi karakter |
| **Tanpa teater** | Tidak ada "me think". Tidak ada obrolan di antara panggilan tool. Kalau frasa caveman tidak lebih pendek, gaya biasa yang menang |
| **Tahu kapan berhenti** | Peringatan keamanan, aksi yang tidak bisa dibatalkan, dan pengguna yang bingung mendapat kalimat lengkap. Lalu grunt berlanjut |
| **Promptmu tetap milikmu** | Tidak pernah ditulis ulang. [Riset bilang itu malah backfire](#proof) |

Contoh run, n=10, bukan klaim. Sepuluh pertanyaan developer di claude-opus-5-5:

| Instruksi | Token output |
|---|---:|
| Tanpa instruksi | 6,983 |
| `Answer concisely.` | 4,334 |
| `/caveman` | 4,119 |
| `/ultracave` | **2,693** |

"Be concise" adalah baseline yang sebenarnya; model baru sudah mengetahuinya. Di atasnya, `/caveman` memotong 3% lagi di median dan `/ultracave` 35% lagi. Diukur dengan aturan versi 3.1.0, belum dijalankan ulang. Aturan ini memakan sekitar 1,160 token input, dan kalau kamu bayar per request (GitHub Copilot), jawaban lebih pendek tidak menghemat apa pun. [Harness](./evals/README.md) · [Setiap kasus di mana caveman kalah](./docs/HONEST-NUMBERS.md)

<!-- BENCHMARK-TABLE-START -->
<!-- BENCHMARK-TABLE-END -->

**Cuma mau batu ini?** Skill-nya saja, tanpa proxy:

```bash
npx skills add JuliusBrussee/caveman -g
```

<a href="https://skills.sh/JuliusBrussee/caveman"><img src="https://skills.sh/b/JuliusBrussee/caveman" alt="skills.sh"></a>

Ketik `/caveman` (`$caveman` di Codex) kalau tidak mulai dengan sendirinya. Bilang `stop caveman` untuk kembali.

<details>
<summary><strong>Cara masuk lainnya</strong>: Claude app dan ponsel, plugin Claude Code, Gemini, semua agent sekaligus, Windows, uninstall</summary>

<br>

Claude di web, aplikasi ponsel, atau Cowork? Tidak ada terminal. Tambahkan caveman ke akun Claude kamu sekali saja, di Customize > Plugins: [langkahnya](./INSTALL.md#claude-apps-claudeai-desktop-mobile-cowork). Belum diuji end to end.

```bash
# Claude Code plugin, auto-starts every interactive session, subagents too
claude plugin marketplace add JuliusBrussee/caveman && claude plugin install caveman@caveman

# Gemini CLI
gemini extensions install https://github.com/JuliusBrussee/caveman

# Every agent on your machine at once, plus the Claude Code statusline badge (skills need Node.js 18+, the runtime 22.13+)
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.sh | bash
```

Sudah di dalam Claude Code? Batu yang sama, bentuk slash. Ketik ini di tempat kamu bicara dengan Claude:

```text
/plugin marketplace add JuliusBrussee/caveman
/plugin install caveman@caveman
```

Windows, PowerShell 5.1+:

```powershell
irm https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.ps1 | iex
```

Di npm 12 atau lebih baru, npm versi baru memblokir install via git. One-liner di atas menanganinya sendiri sejak v3.2.0. One-liner lama yang terkunci di v3.1.0 atau lebih lama tetap gagal di sana: pakai salah satu di atas, atau ini:
`npx --allow-git=root -y github:JuliusBrussee/caveman#v5.1.0`

Berubah pikiran: `npx -y github:JuliusBrussee/caveman -- --uninstall` (di npm 12+, tambahkan juga `--allow-git=root`)

Hanya mengambil skill-nya? `npx skills remove JuliusBrussee/caveman -g` mengeluarkannya lagi.

Install gagal? Buka agent kamu di repo ini dan bilang *"Baca INSTALL.md, install caveman untuk saya."* Agent memperbaiki otaknya sendiri.

</details>

<a id="read-less-332-fewer-input-tokens"></a>
## Read less: sesi 42.9% lebih murah

**Suara ini menyusutkan apa yang agent katakan. Ini menyusutkan apa yang dia baca. Jawaban sama: 32 dari 32 lulus.** Claude Code dibungkus (`claude-sonnet-5-5`, `benchmark_counterfactual`, langsung vs Caveman `trim-2`, 0 cache bust).

| Beban kerja (task) | Lulus | Token input sesi (Direct → Caveman) | Biaya sesi (Direct → Caveman) | Biaya hemat | Recovery |
|---|---:|---:|---:|---:|---:|
| Membaca & edit kode: Go, Python, Rust, SQL (9) | 9/9 | 661,774 → 503,985 | $0.4041 → $0.2654 | **34.3%** | 0 |
| UI, infra, docs & loop multi-file (9) | 9/9 | 883,565 → 739,048 | $0.5287 → $0.3199 | **39.5%** | 0 |
| Log, test, JSON, CSV, YAML & CodeMode (8) | 8/8 | 469,678 → 393,342 | $0.3708 → $0.1826 | **50.7%** | 0 |
| Ops, legal, keuangan, support & data science (5) | 5/5 | 388,098 → 366,647 | $0.3374 → $0.1593 | **52.8%** | 3 |
| Kontrol fail-closed: review full-file (1) | 1/1 | 43,993 → 43,998 | $0.0205 → $0.0210 | -2.5% | 0 |
| **Seluruh 32 task** | **32/32** | **2,447,108 → 2,047,020 (-16.3%)** | **$1.6615 → $0.9482** | **42.9%** | **3** |

Kenapa biaya turun 42.9% padahal total token input turun 16.3% (bootstrap CI 95%: 5.1% sampai 26.6%): system prompt dan tools tetap hangat di prompt cache Anthropic di kedua sisi (harga baca 0.1×), sementara output tool yang baru membayar harga cache-write 1.25×. Menyusutkan output tool **85.7%** di jalur (`307,140 → 43,972` token `o200k_base` di offline proxy gate, `inferred`) memotong token cache-write provider **57.2%** (`497,432 → 212,966`).

Bagian jujurnya: benchmark terkendali (`n=1` per task di Sonnet 5.5), bukan tagihan produksi. Kontrol fail-closed full-file review (`-2.5%` biaya) dan seluruh 3 panggilan recovery `caveman_retrieve` (0 di seluruh 27 task coding; 1 legal, 2 keuangan, yang menambah token input pada dua task itu sambil tetap menurunkan biaya) tetap masuk total. Log berisik, boilerplate, dan docs besar menghemat lebih banyak daripada kode tulisan tangan yang pendek dan padat. Milikmu akan berbeda-beda. [Laporan lengkap 32 task](./benchmarks/trim2-bench/results/claude-REPORT.md) · [Offline wire gate](./benchmarks/trim2-bench/results/offline-REPORT.md) · [Reproduksi](./benchmarks/trim2-bench/README.md)

### Baru di 5.0: Read less membaca pertanyaanmu

Batu lama membaca format: mereka melipat yang berulang. 5.0 menambah batu yang membaca pertanyaanmu dan seluruh history-mu. Semuanya aktif secara default, semuanya dihitung terhadap prompt cachemu.

| Baru di 5.0 | Apa fungsinya |
|---|---|
| **[trim-2](./docs/technical/trim-2.md)** | Model lokal 3.6 MB di dalam caveman membaca pertanyaanmu dan hanya menyimpan baris dari setiap hasil tool yang menjawabnya. Byte sama, urutan sama, dan ringkasan terverifikasi pada run yang terlipat (`0 errors/warnings`, rentang simbol terlipat, heading) sehingga agent menjawab langsung alih-alih membaca ulang. Kode, UI, SQL, HCL, dan diff menjaga target edit tetap utuh dan dilewatkan verbatim saat trimming tidak jelas lebih kecil. Bilang "continue" atau minta review full-file, dan semuanya disimpan utuh |
| **Output lama terlipat** | Agent mengirim ulang setiap hasil tool lama pada setiap giliran. Yang lama menyusut menjadi header, error, dan baris terbaiknya, hanya saat hitungan cache bilang menulis ulang lebih murah daripada mengirim ulang |
| **Yang berulang terlipat** | Baris yang sudah dimiliki agent, kata demi kata, dari hasil tool sebelumnya menjadi satu baris referensi |
| **Daftar tool menyusut** | Deskripsi tool dipersingkat, satu urutan yang stabil, tool MCP dimuat hanya saat dibutuhkan |
| **Trik provider** | Claude dengan API key: tools dan system prompt di-cache selama satu jam, thinking lama dibersihkan. Claude dan GPT: effort lebih rendah pada giliran "continue". Gemini: thinking rendah pada giliran tool-loop biasa |

Batu lama sekarang juga jalan di Bedrock; trim-2 belum ada di sana atau di Vertex. Responses API dari OpenAI lewat WebSocket mendapat batu lama dan trim-2. Caveman menjalankan batu lama berdampingan dengan trim-2 dan mengirim potongan yang lebih kecil. Setiap potongan disimpan di diskmu lebih dulu. Matikan salah satunya di `~/.caveman/caveman.yaml`: `trim_level: off`, `epoch_compact: off`, atau `savings_profile: standard` untuk trik daftar tool dan provider. [Setiap lapisan dan switch-nya](./docs/technical/proxy-and-providers.md#compress-mode-in-50)

<sub>[Cara kerja trim-2](./docs/technical/trim-2.md) · [Benchmark 32 task](./benchmarks/trim2-bench/results/claude-REPORT.md) · [Post peluncuran](./docs/blog/caveman-5.md)</sub>

Setiap versi asli tetap ada di diskmu. Agent bisa menariknya kembali kapan saja.

## Auto: 0.46x biaya Opus di xhigh (interim)

**Model baru di picker agent kamu. Pilih Auto dan caveman yang memilih model serta effort untuk setiap pertanyaan. Pertanyaan berat, otak besar. Pertanyaan mudah, batu dihemat.**

| Setup | Task selesai | Biaya per percobaan | Waktu median |
|---|---:|---:|---:|
| Opus 5.5, effort xhigh, setiap pertanyaan | 44.3% | $7.83 | 35.2 menit |
| **Auto**, hanya model Claude | **43.7%** | **$3.59** | **15.9 menit** |
| **Auto**, plus OpenAI dan model terbuka | 42.9% | $3.47 | 16.7 menit |

Auto memakan biaya 0.46× dari Opus 5.5 di xhigh. Artinya 54% dihemat, dalam waktu kurang dari setengahnya. 85 task coding nyata dari SWE-Interact dan SWE-Together, satu percobaan masing-masing. Bagian jujurnya: run baru selesai separuh, selisih skor 0.5 poin terlalu kecil untuk dibedakan di ukuran ini (±7), dan sebagian besar penghematan berasal dari Auto yang menurunkan effort pada pertanyaan mudah. Sudah di Opus medium? Siap-siap angkanya lebih kecil; belum diukur. [Tabel lengkap dan batasannya](./docs/AUTO-BENCHMARK.md)

```bash
caveman login                  # free account. Auto shows up in the model picker
caveman providers add openai   # optional: give Auto more models, on your own key
```

Bekerja di Claude Code, OpenCode, dan Codex dengan login ChatGPT, dengan API key, Claude Pro/Max, atau ChatGPT. Model lain yang kamu pilih berjalan sebagaimana dipilih. Belum login: tanpa Auto, tidak ada yang dikirim. [Apa yang Auto kirim](#privacy)

## Blocks: code mode, script ditulis sekali

**skills.sh untuk code mode.** Code mode adalah agent menulis sebuah script alih-alih melakukan panggilan tool satu demi satu ([Cloudflare](https://blog.cloudflare.com/code-mode/), [Anthropic](https://www.anthropic.com/engineering/code-execution-with-mcp)). Masalahnya: agent menulis script yang sama setiap sesi, membuangnya, lalu menulisnya lagi. Blocks menyimpannya di repomu, memeriksanya di setiap pull request, lalu mengembalikannya kepadamu.

| Input | Mentah | Yang agent ketik sekarang | Block |
|---|---:|---:|---:|
| `go test -v ./...`, 326 test | 10,561 | 397 · `\| tail -20` | **76** · `test-summary` |
| JSON GitHub REST API, 14.3 MB | 2,745,352 | **34** · heredoc buatan mereka sendiri | 287 · `json-peek` |
| File Go 366 baris | 3,111 | **250** · `grep -n` | 489 · `grep-defs` |

Token yang agent baca kembali. Dalam satu minggu, agent di satu mesin menulis script yang sama [394 kali](https://github.com/caveman-ai/blocks#one-script-written-394-times-in-a-week). [Purdue](https://arxiv.org/abs/2609.30725) mengukur kebiasaan itu hingga 9.57% dari biaya task. Heredoc dan grep polos menang di dua baris; baris-barisnya tetap ditampilkan. [Metode](https://github.com/caveman-ai/blocks#blocks-against-what-agents-type-now)

Sudah termasuk dalam caveman. Delapan block siap pakai: `json-peek` · `jsonl-stats` · `test-summary` · `first-error` · `wait-for` · `grep-defs` · `http-json` · `replace-in-file`. Saat agent mulai mengetik script yang sudah dicakup sebuah block, dia mendapat satu baris: pakai block-nya. Tidak pernah menolak atau menulis ulang sebuah perintah.

```bash
caveman-blocks scan    # what your agents retyped this month. Script text never leaves your machine
caveman-blocks init    # rules and block index into this repo's AGENTS.md
```

Pre-release (v0.1.0-rc.5). Hanya Python, belum ada sandbox. Repo sendiri, bintang sendiri: **[caveman-ai/blocks](https://github.com/caveman-ai/blocks)**

## Batu-batu lebih kecil

| Batu | Apa fungsinya | Terukur |
|---|---|---|
| `caveman learn` | Menyusun peringkat ke mana tokenmu pergi, dari history agent yang sudah ada di disk. `caveman learn implement` menerapkan perbaikan satu diff demi satu diff, hanya dengan persetujuanmu | Belum |
| Warm cache · baru | Kamu pergi dan provider melupakan sesimu, jadi pertanyaan berikutnya membayar harga penuh. Caveman menjaga prompt cache Anthropic tetap hangat selama kamu jeda, hanya kalau history sendirmu bilang kamu kembali tepat waktu. Setiap warm tercatat di `caveman stats` | Belum |
| `caveman browse <url>` | Halaman web terkompresi untuk agent | **121 token alih-alih 15,704** untuk snapshot Playwright dari satu tabel 200 baris. Form kecil menyusut 2.3×. [Bench](./browse/BENCHMARK.md) |
| `/caveman-compress <file>` | Menyusutkan file memori seperti `CLAUDE.md`, menyimpan backup | **4,138 token alih-alih 6,198** di lima file, 22.8% sampai 49.1% masing-masing, setiap heading, code block, dan path tetap utuh. [Bench](./skills/caveman-compress/README.md#benchmarks) |
| Middleware | Penyusutan yang sama di dalam panggilan Vercel AI SDK, LangChain, OpenAI, atau Anthropic yang sudah kamu buat. [TypeScript](./packages/middleware/typescript/README.md) · [Python](./packages/middleware/python/README.md) · [Semua framework](https://docs.caveman.so/caveman/middleware) · [Satu container untuk tim](docs/technical/deploy.md) | Belum |

<p align="center">
  <img src="docs/assets/learn-report.png" alt="Caveman Learn report: a summary and savings cards on the left; the biggest places tokens go, with one fix opened, and a chart of how full sessions get on the right" width="900">
</p>

## Perintah

Di terminal kamu:

```bash
caveman claude                # start an agent on caveman: codex · gemini · opencode · aider · kilo · qwen · hermes · openclaw · pi
caveman status                # what is on, which agents it reaches, one next step
caveman on browse             # switch one rock on or off: output · input · waste-fixes · routing · scripts · browse
caveman login                 # free account, turns on Auto
caveman learn                 # where your tokens go
caveman trial -- claude       # A/B a real session on your own work
caveman shrink -- pnpm test   # compress noisy command output
caveman convert --dry-run     # pixel mode: skills the model reads as images
caveman stats                 # your token history
caveman doctor                # one problem per line, with its fix
```

Di agent kamu:

| Perintah | Apa fungsinya |
|---|---|
| `/caveman` · `/ultracave` · `/megacave` | Suaranya, gerundianya, 文言文-nya. `/caveman status` menunjukkan mode, `/caveman off` menghentikannya |
| `/caveman-commit` | Conventional Commit satu baris |
| `/caveman-review` | Satu temuan per baris: `L42: 🔴 null deref. Guard it.` |
| `/caveman-compress <file>` | Menyusutkan file memori dan membackup originalnya |
| `/caveman-stats` | Penggunaan token nyata untuk sesi Claude Code ini |
| `/caveman-help` | Semua mode dan perintah dalam satu layar |
| `cavecrew` | Subagent yang mencari, mengedit, dan mereview kode, lalu melapor kembali dengan gaya caveman |
| `investigate-first` · `lean-build` · `surgical-patch` · `safe-refactor` · `migration` · `verify-and-stop` | Pola kerja yang menulis lebih sedikit kode. Agentmu memakainya saat sebuah task cocok |
| `caveman-setup` · `caveman-discover` · `caveman-learn` · `caveman-manage` · `caveman-optimize` · `caveman-explore` · `caveman-evidence-review` | Mengendalikan proxy dari dalam agentmu |

## Caveman Cloud

**Semua di atas untuk coding agent yang kamu pakai. Caveman Cloud untuk agent yang kamu bangun.**

Kamu merilis sebuah agent. Setiap run memakan uang. Baguskah dia? Murahkah dia? Perubahan mana yang membuatnya lebih buruk? Cloud yang menjawab.

| Yang Cloud lakukan | Yang kamu dapat |
|---|---|
| **Observability** | Setiap run dilacak ke pekerjaannya dan biayanya. Mengatur dirinya sendiri dari repomu, key kamu, serta log atau OpenTelemetry yang sudah kamu punya |
| **Evals** | Memberi nilai seberapa bagus jawabannya, pada task milikmu sendiri, dari traffic nyatamu |
| **Proof** | Setiap angka menyatakan apakah dia measured, inferred, atau verified. Sebuah penghematan dihitung hanya setelah traffic nyata menunjukkannya |

<p align="center">
<a href="https://app.caveman.so/signup"><b>Daftar gratis</b></a> &nbsp;·&nbsp; <a href="https://caveman.so/demo">Coba demo</a> &nbsp;·&nbsp; <a href="https://cal.com/caveman/chat">Jadwalkan call</a> &nbsp;·&nbsp; <a href="https://docs.caveman.so">Docs</a>
</p>

## Di alam liar

<a href="https://www.youtube.com/watch?v=L29q2LRiMRc"><img src="https://img.youtube.com/vi/L29q2LRiMRc/hqdefault.jpg" alt="ThePrimeagen reacts to Caveman: No way this actually works" width="340" align="right"></a>

**ThePrimeagen**: *"Mustahil ini benar-benar jalan."* [Tonton](https://www.youtube.com/watch?v=L29q2LRiMRc)

**Adobe Research**: [CAVEWOMAN](https://arxiv.org/abs/2606.24083), arXiv, Juni 2026

**JetBrains**: *"Menyenangkan, dan tidak memakan kualitas yang terukur."* [Baca](https://blog.jetbrains.com/ai/2026/07/speak-to-ai-agents-like-cavemen-tosave-tokens/)

**Elastic**: [elastic-caveman](https://www.elastic.co/search-labs/blog/elastic-caveman-ai-token-reduction) di Elasticsearch Labs, April 2026

**Hacker News**: [#1, 904 poin](https://news.ycombinator.com/item?id=47647455)

**GitHub Trending** #1 keseluruhan, Juli 2026 · **[Trendshift](https://trendshift.io/repositories/25391)** repo #1 hari itu, April 2026 · **[Product Hunt](https://www.producthunt.com/products/caveman)** #8 hari itu

Dimulai sebagai lelucon di April 2026. Kini sudah melampaui 100,000 bintang. Leluconnya menjadi serius. Suaranya tidak.

<br clear="right">

[![Star History Chart](./docs/assets/star-history.png)](https://star-history.com/#JuliusBrussee/caveman&Date)

## Privasi

- **Skill** berjalan di mesinmu dan tidak mengirim apa pun. Satu pengecualian: `/caveman-compress` mengirim file yang kamu kompres ke model provider yang kamu konfigurasikan.
- **CLI** mengirim statistik penggunaan secara default: perintah yang dijalankan, jumlah token, perintah caveman-blocks dan jumlah pemakaiannya, ID install acak, OS, dan IP. Tidak pernah promptmu, kodemu, path file, atau script yang kamu tulis. Satu orang merawat ini secara gratis, dan statistik itu menunjukkan apa yang perlu dibangun berikutnya. Matikan untuk selamanya, termasuk Blocks: `caveman telemetry off` atau `DO_NOT_TRACK=1`.
- **Auto**, hanya setelah kamu login dan memilihnya: setiap pertanyaan mengirim ke Caveman Cloud pertanyaan terakhirmu (dengan apa pun yang dilampirkan agentmu, seperti CLAUDE.md, memory, atau file yang di-@), pertanyaan sebelumnya, dan akhir balikan terakhir agent, ditambah nama tool tiap request, effort, beberapa header agent, dan jumlah token dari request sebelumnya. Di paket Free, Caveman bisa menyimpannya untuk memperbaiki routing. `caveman off routing` menghentikannya.
- **Ke mana request pergi:** dari mesinmu ke provider-mu, atau ke provider lain yang kamu tambahkan dengan `caveman providers add`, dengan key milikmu sendiri. Hanya request yang diarahkan ke model Caveman Cloud yang melewati Caveman Cloud, utuh (system prompt, hasil tool, kode), dengan key tersimpan proyek Caveman kamu, ditagihkan ke proyek itu. `caveman providers cloud off` menghentikannya.

Daftar lengkapnya, dan cara menghapus telemetry yang sudah terkirim: [SECURITY.md](./SECURITY.md).

## Ucapan terima kasih

Caveman dibangun dengan berterima kasih di atas karya open-source yang murah hati:

- **[pxpipe](https://github.com/teamchong/pxpipe)** (kontributor `claude-image-proxy`, MIT) — pipeline rendering imagenya menginspirasi port Go kami di `engine/pixel/`.
- **[Qwen Code](https://github.com/QwenLM/qwen-code)** (Google LLC & Qwen, Apache-2.0) — untuk matcher permission/server MCP dan normalisasi nama tool yang diadaptasi di `@caveman-ai/cli`.
- **[chromedp](https://github.com/chromedp/chromedp)** (Kenneth Shaw, MIT) — yang menggerakkan `browse/`.
- **[Spleen](https://github.com/fcambus/spleen)** (Frederic Cambus, BSD-2-Clause), **[GNU Unifont](https://unifoundry.com/unifont/)** (OFL-1.1 / GPLv2 dengan pengecualian font-embedding), **[Geist](https://vercel.com/font)** (Vercel & basement.studio, OFL-1.1), **`@clack/prompts`**, dan **[ASD-STE100](https://www.asd-ste100.org/)**.

Notices pihak ketiga yang lengkap dan teks lisensi ada di [`NOTICE`](./NOTICE) dan [`LICENSING.md`](./LICENSING.md).

## Lisensi

[Apache-2.0](./LICENSE), seluruh repo. Bacalah, fork-lah, rilislah, host-lah. Gratis seperti mamut di padang terbuka. Rilis lama dan notices pihak ketiga: [LICENSING.md](./LICENSING.md) dan [NOTICE](./NOTICE). "Caveman" dan logo batu adalah merek dagang Julius Brussee.

## Sitasi

```bibtex
@software{brussee2026caveman,
  author = {Brussee, Julius},
  title  = {Caveman: why many token when few do trick},
  year   = {2026},
  url    = {https://github.com/JuliusBrussee/caveman}
}
```

---

<div align="center">

🪨 **Caveman menghemat token kamu. Star biayanya nol. Barter yang adil.**

<sub>
<a href="./docs/README.md">Docs</a> ·
<a href="./INSTALL.md">Matriks install</a> ·
<a href="./docs/HONEST-NUMBERS.md">Angka yang jujur</a> ·
<a href="./CONTRIBUTING.md">Berkontribusi</a> ·
<a href="https://app.caveman.so/signup">Caveman Cloud</a> ·
<a href="https://github.com/JuliusBrussee/caveman/issues">Issues</a>
</sub>

</div>

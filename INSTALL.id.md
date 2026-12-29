> 🇮🇩 Terjemahan Bahasa Indonesia dari [INSTALL.md](INSTALL.md). Bila ada perbedaan, versi asli (Inggris) yang berlaku.

# Instal caveman

Sekali instal. Berfungsi untuk setiap AI coding agent di mesin Anda.

Kalau Anda hanya ingin langsung jalan, jalankan one-liner. Kalau ingin tahu apa saja yang disentuh, gulir ke bawah.

## One-liner

**macOS / Linux / WSL / Git Bash**

```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.sh | bash
```

**Windows (PowerShell 5.1+)**

```powershell
irm https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.ps1 | iex
```

> Menyalurkan script langsung ke shell berarti menjalankannya tanpa dilihat dulu. Kalau Anda lebih suka membacanya dulu, unduh lalu jalankan: `curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.sh -o install.sh` (review dulu) `&& bash install.sh`. Unduhan bootstrap, package, skill, dan hook tetap di-pin ke release tag tersebut, tidak pernah ke branch `main` yang terus bergerak. File hook diperiksa terhadap daftar SHA-256 dari tag yang sama: itu menangkap unduhan yang rusak atau parsial, bukan tag yang dipindahkan. Kalau daftar itu tidak bisa diambil atau ada file yang gagal, tidak ada hook yang dipasang dan settings Anda tetap seperti semula. Binary runtime diperiksa terhadap daftar checksum yang ditandatangani dengan kunci yang tertanam di dalam CLI. Set `CAVEMAN_REF` hanya saat Anda sengaja menguji ref lain.

Apa yang dilakukannya:

- Mendeteksi otomatis setiap agent yang didukung dan terpasang di mesin Anda (Claude Code, Cursor, Codex, dll.).
- Untuk masing-masing, menjalankan jalur instalasi native agent tersebut (plugin / extension / rule file / `npx skills add`).
- Memasang preset investigator, builder, dan reviewer Cavecrew pada host yang mendukung subagent native.
- Menambahkan Claude Code hooks dan badge statusline di atasnya, plus hook awal sesi Codex agar Codex bicara caveman tanpa diminta. (Middleware MCP `caveman-shrink` bersifat opt-in lewat `--with-mcp-shrink` — lihat tabel flag di bawah.)
- Melewatkan apa pun yang tidak Anda miliki. Aman dijalankan ulang. Sekitar 30 detik end-to-end.

Ingin pratinjau sebelum memasang? Gunakan `--dry-run`:

```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.sh | bash -s -- --dry-run
```

## Instalasi per-agent

### Mesin khusus Bun (eksperimental)

Kode sumber installer mendukung Bun saat Node.js tidak ada. Kedua shim shell lebih memilih Node >=18 bila terpasang; versi Node lama tetap perlu di-upgrade. Bun tidak memerlukan perintah `bunx` terpisah. Unduhan skill bertingkat memakai `bun x --bun` agar shebang Node tidak mencoba menjalankan Node yang tidak ada.

Dari checkout yang memuat perubahan ini, jalankan `bash install.sh --only codex` atau `pwsh install.ps1 --only codex`; atau jalankan `bun installer/install.js --only codex`. One-liner yang di-pin ke release di atas akan mendapat perilaku ini ketika sebuah release memuat perubahan tersebut.

Ini dukungan untuk installer, bukan klaim bahwa setiap agent berjalan di atas Bun. Skill dan integrasi berbasis file bisa dipasang, tetapi hook Node otomatis dilewatkan. Plugin Claude Code, `--with-hooks` eksplisit, dan `--with-mcp-shrink` tetap memerlukan Node >=18 dan melaporkan syarat itu sebelum melakukan perubahan. Setiap agent mempertahankan syarat runtime-nya sendiri.

CLI kompresi/routing dan setup pertama kali jalannya tetap butuh Node 22.13+. Instalasi Bun mencetak langkah berikutnya itu alih-alih menjalankannya. Uninstall bisa membersihkan file miliknya dengan Bun, tetapi tidak akan menjalankan CLI Node untuk menonaktifkan routing native; routing yang tersisa dilaporkan belum lengkap dengan instruksi menyelesaikannya di bawah Node.

### Perintah per agent

Kalau Anda ingin memasang hanya untuk satu agent (atau ingin tahu persis perintah apa yang berjalan di balik layar), gunakan tabel di bawah. Setiap baris juga berfungsi sebagai `--only <id>` pada installer terpadu.

> **Pada npm 12 atau lebih baru, tambahkan `--allow-git=root` ke setiap perintah `npx -y github:...` yang polos di bawah.** npm 12 mematikan pengambilan package git secara default, sehingga `npx -y github:JuliusBrussee/caveman` biasa berhenti dengan `npm error code EALLOWGIT`. Flag itu hanya mengizinkan satu package yang Anda minta: `npx --allow-git=root -y github:JuliusBrussee/caveman -- --only <id>`. Cek dengan `npx --version`. `install.sh` dan `install.ps1` mendeteksi major npm dan menambahkan flag itu sendiri mulai `v3.2.0`, jadi one-liner di atas (di-pin ke `v5.1.0`) bekerja di npm 12. **One-liner yang di-pin ke `v3.1.0` atau lebih lama mengunduh shim yang dibuat sebelum perubahan itu dan tetap gagal di npm 12**: ganti tag ke `v5.1.0`, atau pasang langsung dengan flag: `npx --allow-git=root -y github:JuliusBrussee/caveman#v5.1.0 -- --only <id>`.

> **Pilih scope instalasi yang dibaca agent Anda.** `-g` memasang ke direktori skill user milik agent. Tanpa itu, skill menjadi milik proyek saat ini. Installer terpadu memakai scope user kecuali untuk Replit, yang lokasi filesystem terdokumentasinya adalah `.agents/skills` milik proyek. Jalankan perintah Replit dari Shell proyek tersebut. Skill seluruh-workspace Replit dikelola di Workspace Settings.

| Agent | Perintah instalasi | Aktif otomatis? |
|---|---|:-:|
| **Claude Code** | `claude plugin marketplace add JuliusBrussee/caveman && claude plugin install caveman@caveman` | Ya |
| **Gemini CLI** | `gemini extensions install https://github.com/JuliusBrussee/caveman` | Ya |
| **opencode** | `node installer/install.js --only opencode` *(atau `npx -y github:JuliusBrussee/caveman -- --only opencode`)* | Ya (plugin + AGENTS.md) |
| **Oh My Pi (OMP)** | `npx -y github:JuliusBrussee/caveman -- --only omp` *(atau `node installer/install.js --only omp` dari clone)* | Ya (plugin OMP native) |
| **OpenClaw** | `npx -y github:JuliusBrussee/caveman -- --only openclaw` | Ya (workspace skill + SOUL.md) |
| **Hermes Agent** | `npx -y github:JuliusBrussee/caveman -- --only hermes` *(atau `node installer/install.js --only hermes` dari clone)* | Ya (skill native, aktif saat dimuat) |
| **Antigravity CLI** (`agy`) | `npx -y github:JuliusBrussee/caveman -- --only antigravity-cli` | Ya ([plugin agy](#antigravity-cli)) |
| **Codex CLI** | `npx -y github:JuliusBrussee/caveman -- --only codex` *(hanya skill, tanpa hook: `npx skills add JuliusBrussee/caveman -a codex -g`)* | Ya (hook SessionStart — percayai sekali lewat `/hooks`); skills-only: `$caveman` (Codex memanggil skill dengan `$`, bukan `/`) |
| **Cursor** | `npx -y github:JuliusBrussee/caveman -- --only cursor` *(atau [plugin Cursor](#cursor))* | Ya (hook sesi) |
| **Windsurf** | `npx skills add JuliusBrussee/caveman -a windsurf -g` | Per-sesi secara default; `--with-init` untuk rule file selalu aktif |
| **Cline** | `npx skills add JuliusBrussee/caveman -a cline -g` | Per-sesi secara default; `--with-init` untuk rule file selalu aktif |
| **GitHub Copilot** | `npx -y github:JuliusBrussee/caveman -- --only copilot --with-init` | Copilot CLI: Ya (hook sesi). VS Code: instruksi seluruh repo via `--with-init` |
| **Continue** | `npx -y github:JuliusBrussee/caveman -- --only continue` | Tidak — panggil skill Caveman |
| **Kilo Code** | `npx skills add JuliusBrussee/caveman -a kilo -g` | Tidak |
| **Roo Code** | `npx skills add JuliusBrussee/caveman -a roo -g` | Tidak |
| **Augment Code** | `npx skills add JuliusBrussee/caveman -a augment -g` | Tidak |
| **AiderDesk** | `npx -y github:JuliusBrussee/caveman -- --only aider-desk` | Tidak — aktifkan Skills Tools |
| **Sourcegraph Amp** | `npx skills add JuliusBrussee/caveman -a amp -g` | Tidak |
| **IBM Bob** | `npx skills add JuliusBrussee/caveman -a bob -g` | Tidak |
| **CodeBuddy Code** | `npx skills add JuliusBrussee/caveman -a codebuddy -g` | Tidak |
| **Crush** | `npx -y github:JuliusBrussee/caveman -- --only crush` | Tidak |
| **Devin (terminal)** | `npx skills add JuliusBrussee/caveman -a devin -g` | Tidak |
| **Droid (Factory)** | `npx skills add JuliusBrussee/caveman -a droid -g` | Tidak |
| **ForgeCode** | `npx skills add JuliusBrussee/caveman -a forgecode -g` | Tidak |
| **Block Goose** | `npx skills add JuliusBrussee/caveman -a goose -g` | Tidak |
| **Grok Build** | `npx -y github:JuliusBrussee/caveman -- --only grok` | Ya, menurut dokumen xAI (blok `~/.grok/AGENTS.md`; belum diuji langsung) |
| **iFlow CLI** | `npx -y github:JuliusBrussee/caveman -- --only iflow` | Tidak |
| **Kiro (IDE + CLI)** | `npx skills add JuliusBrussee/caveman -a kiro-cli -g` | Tidak ([steering selalu aktif](#kiro-ide-and-cli)) |
| **Mistral Vibe** | `npx skills add JuliusBrussee/caveman -a mistral-vibe -g` | Tidak |
| **OpenHands** | `npx skills add JuliusBrussee/caveman -a openhands -g` | Tidak |
| **Qwen Code** | `npx skills add JuliusBrussee/caveman -a qwen-code -g` | Tidak |
| **Atlassian Rovo Dev** | `npx skills add JuliusBrussee/caveman -a rovodev -g` | Tidak |
| **Tabnine CLI** | `npx skills add JuliusBrussee/caveman -a tabnine-cli -g` | Tidak |
| **Trae** | `npx skills add JuliusBrussee/caveman -a trae -g` | Tidak |
| **Warp** | `npx skills add JuliusBrussee/caveman -a warp -g` | Tidak |
| **Replit Agent** | Dari Shell proyek: `npx skills add JuliusBrussee/caveman -a replit` | Tidak |
| **JetBrains Junie** *(soft probe)* | `npx skills add JuliusBrussee/caveman -a junie -g` | Tidak |
| **Qoder** *(soft probe)* | `npx skills add JuliusBrussee/caveman -a qoder -g` | Tidak |
| **Antigravity IDE** *(soft probe)* | `npx -y github:JuliusBrussee/caveman -- --only antigravity` | Tidak |
| **Antigravity 2.0** *(pilihan eksplisit)* | `npx -y github:JuliusBrussee/caveman -- --only antigravity-2` | Tidak |

Tidak ada di tabel, dengan langkah masing-masing di bawah: [Aplikasi Claude (claude.ai, desktop, mobile, Cowork)](#claude-apps-claudeai-desktop-mobile-cowork), [GitHub Copilot di VS Code](#github-copilot-in-vs-code-agent-plugin), [nanocoder](#nanocoder), dan [dev container](#dev-containers-codespaces-remote-machines).

Sudah berada di dalam sesi Claude Code? Instalasi Claude Code yang sama sebagai slash command:

```text
/plugin marketplace add JuliusBrussee/caveman
/plugin install caveman@caveman
```

"Soft probe" = installer tidak akan mendeteksi otomatis entri ini tanpa `--only <id>` karena tidak ada sinyal selalu-aktif yang andal (tanpa CLI / hanya direktori config). Berikan flag itu saat Anda menginginkannya.

Untuk agent dengan "aktif otomatis? Tidak", panggil skill Caveman lewat menu skill host, `/caveman` bila didukung (`$caveman` di Codex), atau sebuah prompt yang menyebut nama skill. Aktifkan skill dulu bila host Anda mengharuskannya: Augment punya setting beta Skills; AiderDesk memerlukan Skills Tools di profil agent yang aktif; agent Kiro kustom memerlukan skill resources.

**Pilih mode yang dipakai sesi baru saat mulai.** Taruh `{"defaultMode": "ultracave"}` (atau `"caveman"`, `"megacave"`, `"off"`) di `~/.config/caveman/config.json`, atau di sebuah `.caveman.json` di root proyek hanya untuk proyek itu. Nama level lama masih berfungsi: `lite` dan `full` berarti `caveman`, `ultra` berarti `ultracave`, dan `wenyan`, `wenyan-lite`, `wenyan-full`, serta `wenyan-ultra` berarti `megacave`.

Run Claude Code yang dibuat script (`claude -p` dan Agent SDK) mulai dengan caveman mati apa pun isi file itu, sehingga tool yang membaca balasan Claude mendapat teks polos. Ketik `/caveman` di prompt, atau set `CAVEMAN_DEFAULT_MODE=caveman` (atau mode lain) di environment-nya, untuk menyalakannya.

**Buang pengingat per-prompt.** Di Claude Code, caveman menambahkan pengingat satu baris ke setiap prompt agar gaya tetap bertahan menghadapi instruksi plugin lain. Untuk membuangnya tapi caveman tetap menyala, tambahkan `"reinforce": false` ke file yang sama (misalnya `{"defaultMode": "caveman", "reinforce": false}`), atau set `CAVEMAN_REINFORCE=0` di environment. Aturan lengkapnya tetap dimuat saat sesi mulai dan saat Anda berganti mode.

**Subagent.** Sebagian agent menyerahkan sebagian pekerjaan ke agent helper ("subagent"). Apakah helper ikut bicara caveman tergantung host-nya:

- **Claude Code**: ya. Setiap subagent mulai dalam mode jendela yang melahirkannya. Ucapkan "stop caveman" dan subagent baru juga mulai normal. Agent Cavecrew tetap memakai suara caveman mereka sendiri.
- **opencode**: subagent menerima aturan caveman selalu-aktif dari `AGENTS.md` (dicek di opencode 2.0.22). Aturan itu teks tetap, sehingga "stop caveman" tidak mematikannya untuk subagent.
- **Hermes Agent**: belum terverifikasi. Kalau tugas yang didelegasikan kembali dengan kata-kata bertele-tele, minta skill caveman di tugas itu.

Continue butuh direktori skill fisik karena loader-nya saat ini melewatkan symlink per-skill. Installer terpadu menyalin ke `CONTINUE_GLOBAL_DIR/skills` (default `~/.continue/skills`) dan mengikuti override `AIDER_DESK_HOME_DIR` / `AIDER_DESK_DIR` milik AiderDesk. Ia juga menghormati `IFLOW_HOME`, `CRUSH_SKILLS_DIR` yang persis milik Crush, dan `GROK_HOME` (Grok Build membaca `GROK_HOME/skills`, default `~/.grok/skills`). Untuk Grok Build ia juga menambahkan blok ruleset caveman ber-fence marker ke `GROK_HOME/AGENTS.md`, file rules global yang Grok muat setiap sesi menurut dokumen xAI (kami belum mengujinya terhadap binary Grok sungguhan); teks Anda sendiri di file itu tetap dipertahankan. Gunakan environment yang sama saat uninstall — untuk override relatif, berarti juga direktori kerja yang sama, karena path diselesaikan terhadap `cwd`. Direktori skill atau symlink yang sudah ada dan bukan milik installer menghasilkan konflik, bukan ditimpa diam-diam.

Antigravity IDE membaca `~/.gemini/antigravity/skills`; Antigravity 2.0 membaca `~/.gemini/config/skills`. Pilih produk yang sesuai. Setiap perintah hanya menyalin ke direktori produk itu.

**Mencari profile slug untuk `npx skills add ... -a <profile>`?** Baca tabel di atas, atau cetak matrix terkini dari installer:

```bash
# Either of these works (install.sh / install.ps1 are thin shims that
# forward all flags to installer/install.js):
bash install.sh --list             # macOS / Linux / WSL, from a local clone
pwsh install.ps1 --list            # Windows / PowerShell, from a local clone
node installer/install.js --list         # any platform, from a local clone
npx -y github:JuliusBrussee/caveman -- --list   # no clone needed
```

Setiap baris mencetak agent id, profile slug (bila ada), dan apakah terdeteksi otomatis di mesin Anda. Matrix agent lengkap (dengan aturan deteksi) juga didefinisikan di `installer/install.js` pada array `PROVIDERS`.

### Codex

Dengan `codex` di PATH Anda, `npx -y github:JuliusBrussee/caveman -- --only codex`
memasang skill dan hook kecil untuk awal sesi. Setiap sesi Codex baru
(dan setiap `/clear` atau pemadatan konteks) kemudian mulai dalam caveman, mengikuti
mode default yang Anda konfigurasi — termasuk `off`. Codex meminta Anda me-review hook baru: jalankan `/hooks` sekali di
Codex dan percayai hook caveman. Hook aktif secara default di Codex saat ini; jika
`codex features list` menampilkan `hooks` mati, tambahkan `[features] hooks = true` ke
`~/.codex/config.toml`.

File hook berada di `$CODEX_HOME/caveman/` (default `~/.codex/caveman/`) dan
satu entri ditambahkan ke `$CODEX_HOME/hooks.json`. Menjalankan ulang tidak pernah menduplikasinya.
`--no-hooks` mempertahankan perilaku skills-only per-sesi: ketik `$caveman`.
Entri tersebut menjalankan Node dengan path absolut dari saat instalasi; tambahkan `--hook-node node`
agar mengikuti `node` apa pun yang ada di `PATH` milik Codex (lihat tabel
flag di bawah).
`--uninstall` hanya menghapus entri dan file milik caveman. Gunakan `CODEX_HOME` yang sama
untuk instalasi dan uninstall.

### Oh My Pi (OMP)

Dengan `omp` di PATH Anda, jalankan `node installer/install.js --only omp` dari clone ini,
lalu restart OMP. Plugin native menambahkan sembilan skill, delapan command, preset Cavecrew,
badge CAVEMAN, dan instruksi Caveman pada setiap giliran agent. Command
seperti `/ultracave` dan `stop caveman` menginstruksikan model; badge menandakan
plugin sudah dimuat. Lifecycle host dan pengiriman prompt dicek dengan
OMP 18.2.6. Integrasi ini tidak membaca statistik sesi Claude Code.

Installer menyimpan package-nya di `~/.omp/caveman-plugin/` dan meminta OMP
mendaftarkannya di direktori plugin yang dikonfigurasi OMP sendiri. Gunakan environment OMP yang sama
saat uninstall. Plugin yang sudah bernama `caveman` di lokasi lain adalah
konflik: selesaikan lewat OMP dulu, bahkan saat memakai `--force`.

File package yang tidak terlacak atau yang diedit dipertahankan. Untuk menggantinya secara sengaja,
gunakan `--only omp --force`; journal ownership mencatat backup untuk pemulihan
saat uninstall. Kegagalan registrasi tetap menyimpan package, journal, dan backup
miliknya sehingga OMP tidak bisa tertinggal menunjuk ke file yang terhapus. Perbaiki error host yang dilaporkan lalu
jalankan ulang instalasi, atau uninstall. Kegagalan deregistrasi juga mempertahankan file-file itu.

### Cursor

Ada dua jalan masuk. Pilih satu: bila keduanya, setiap chat mendapat aturan dua kali.

- **Installer.** `npx -y github:JuliusBrussee/caveman -- --only cursor` menambahkan
  skill, agent Cavecrew (`~/.cursor/agents/`) dan hook sesi
  (`~/.cursor/hooks.json` plus `~/.cursor/caveman/`). Editor Cursor, jendela
  Agents Window, dan `cursor-agent` semuanya membaca ini. `--no-hooks` memasang
  agent tanpa hook; ia tidak menghapus hook yang ditambahkan instalasi sebelumnya
  (`--uninstall` yang melakukannya). `--uninstall` hanya menghapus entri caveman dari
  `hooks.json`; hook lain milik Anda tetap ada.
- **Plugin.** Repo ini adalah plugin Cursor (`.cursor-plugin/plugin.json`: skill,
  hook sesi yang sama, dan agent Cavecrew apa adanya dari `agents/`).
  Cursor melewatkan pin model khusus-Claude mereka dan menjalankannya di model chat Anda;
  salinan installer juga menandai dua di antaranya read-only. Clone ke
  `~/.cursor/plugins/local/caveman`, lalu jalankan **Developer: Reload Window**. Untuk
  CLI: `cursor-agent --plugin-dir ~/.cursor/plugins/local/caveman`.

Salah satu cara pun, setiap chat baru mulai dalam mode default yang Anda konfigurasi
(`CAVEMAN_DEFAULT_MODE`, sebuah `.caveman.json` di repo, atau config user Anda);
`"defaultMode": "off"` membuat chat tetap normal. Dicek dengan `cursor-agent`
2026.09.18. Cursor tidak membaca rule file dari `~/.cursor/rules/` (user rules
ada di Settings), sehingga `.cursor/rules/caveman.mdc` per-repo dari
`--with-init` tetap menjadi opsi rule file. Belum dicek: import hook Claude Code oleh
editor Cursor. Kalau Anda juga memasang hook Claude Code milik caveman dan
melihat aturan dua kali, matikan salah satunya.

### GitHub Copilot CLI

`--only copilot` memasang skill untuk setiap permukaan Copilot. Bila CLI Copilot
ada di mesin Anda (`copilot` di PATH, atau `COPILOT_HOME` ter-set), ia juga menambahkan
hook sesi agar setiap sesi `copilot` baru mulai dalam mode caveman — tanpa
`/caveman`. Ia mengikuti default yang Anda konfigurasi (`CAVEMAN_DEFAULT_MODE`,
sebuah `.caveman.json` di repo, atau config user Anda), sehingga `"defaultMode": "off"` membuat
sesi tetap normal. Dicek dengan Copilot CLI 1.0.92.

File, semuanya milik installer dan dihapus oleh `--uninstall`:
`$COPILOT_HOME/hooks/caveman.json` (default `~/.copilot/hooks/`) dan
`$COPILOT_HOME/caveman/`. File lain di `hooks/` tidak pernah disentuh. Lewati
hook dengan `--no-hooks` (ia melewatkan penambahan hook; `--uninstall` menghapus hook yang sudah
ada). VS Code membaca folder `hooks/` yang sama, tetapi output sesi
terdokumentasinya bentuknya berbeda dan jalur ini belum teruji
di sana: untuk VS Code Copilot Chat, gunakan `--with-init` agar selalu aktif.

### Antigravity CLI

Dengan `agy` di PATH Anda, `--only antigravity-cli` membangun plugin `caveman`
kecil (skill plus satu aturan selalu-aktif) dan memasangnya dengan
`agy plugin install`. Setiap sesi `agy` baru kemudian bicara caveman. Dicek dengan
agy 1.2.17.

Aturannya teks tetap, sehingga setting `defaultMode` tidak sampai ke sana. Untuk kembali
ke prosa normal, ucapkan `stop caveman` di sebuah sesi, atau matikan plugin untuk selamanya dengan
`agy plugin disable caveman` (`enable` menyalakannya kembali).
`--uninstall` menjalankan `agy plugin uninstall caveman`. Ini terpisah dari baris
**Antigravity IDE** dan **Antigravity 2.0**, yang hanya menyalin skill.

### Aplikasi Claude: claude.ai, desktop, mobile, Cowork

Tidak ada yang perlu dipasang di ponsel Anda atau di dalam Cowork. Tambahkan caveman ke akun Claude Anda sekali, dari browser atau aplikasi desktop, dan ia mengikuti akun tersebut:

1. Di [claude.ai](https://claude.ai) atau di aplikasi desktop Claude, buka **Customize > Plugins**.
2. Pilih **Add > Add marketplace** dan masukkan `JuliusBrussee/caveman`.
3. Tambahkan **Caveman** dari marketplace itu.
4. Nyalakan **Settings > Capabilities > Code execution and file creation**. Skill Claude membutuhkannya.

Kemudian:

- **Chat** (web, desktop, Android, iOS): chat tidak punya hook startup, jadi caveman menunggu sampai diminta. Mulai chat dengan `/caveman` (pilih dari menu `/`) atau ucapkan "caveman mode". Ingin aktif di setiap chat? Tempel teks dari [`src/rules/caveman-activate.md`](src/rules/caveman-activate.md) ke personal preferences Anda di Settings.
- **Cowork**: mulai task baru, lalu gunakan `/caveman` atau ucapkan "caveman mode".
- **Claude Code**: salinan akun tiba saat Anda berikutnya memulai Claude Code yang sign-in ke akun itu. Kalau Anda juga memasang caveman dari command line Claude Code, cek `claude plugin list` dan nonaktifkan satu salinan, agar aturan tidak dimuat dua kali.

Kenapa instalasi command line tidak muncul: plugin yang dipasang dari command line Claude Code hanya tinggal di satu mesin itu dan tidak pernah sampai ke akun Claude Anda, sehingga aplikasi dan Cowork tidak bisa melihatnya.

> Langkah-langkah mengikuti [dokumen plugin](https://claude.com/docs/plugins/overview) milik Claude. Kami belum memeriksanya end-to-end di akun sungguhan: marketplace add dari repo ini, kemunculan skill di Android, dan apakah auto-start caveman berjalan di Cowork. Kalau ada langkah yang berbeda pada Anda, [buka issue](https://github.com/JuliusBrussee/caveman/issues).

### GitHub Copilot di VS Code (plugin agent)

VS Code bisa memasang plugin dalam format Claude, dan repo ini salah satunya.

1. Nyalakan plugin agent dengan setting `chat.plugins.enabled`.
2. Buka Command Palette, jalankan **Chat: Install Plugin From Source**, dan tempel `https://github.com/JuliusBrussee/caveman`.
3. Di Copilot Chat, pilih `caveman` dari menu `/` atau ucapkan "caveman mode".

Harapkan skill saja, tanpa auto-start: VS Code membaca hook plugin Claude dari file yang tidak dibawa caveman. Jalur ini belum kami uji. Untuk caveman di setiap balasan Copilot dalam satu repo, jalankan `npx -y github:JuliusBrussee/caveman -- --only copilot --with-init` di root repo. Ia menulis rule file Copilot, `.github/copilot-instructions.md`, dan juga menambah rule file untuk Cursor, Windsurf, Cline, dan `AGENTS.md`.

### Kiro (IDE dan CLI)

`npx skills add JuliusBrussee/caveman -a kiro-cli -g` menempatkan caveman di `~/.kiro/skills/`. Kiro IDE dan kiro-cli sama-sama memuat skill dari sana, jadi satu instalasi mencakup keduanya. Ucapkan "caveman mode" untuk memulainya.

Ingin aktif di setiap chat Kiro? Tambahkan global steering file dengan `inclusion: always`:

```bash
mkdir -p ~/.kiro/steering
printf '%s\n' '---' 'inclusion: always' '---' '' > ~/.kiro/steering/caveman.md
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/src/rules/caveman-activate.md >> ~/.kiro/steering/caveman.md
```

Format steering berasal dari [dokumen Kiro](https://kiro.dev/docs/steering/); kami sendiri belum mengujinya di Kiro. Hapus file itu untuk mematikannya.

### nanocoder

Tidak ada instalasi native. nanocoder membaca `AGENTS.md` di root proyek Anda ke system prompt-nya (profil `nano`-nya melewatkan itu kecuali Anda menyalakan **Include AGENTS.md**). Taruh aturan selalu-aktif caveman di sana, sekali per repo:

```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/src/rules/caveman-activate.md >> AGENTS.md
```

Jalankan sekali; menjalankan kedua kali menambah salinan kedua. `npx -y github:JuliusBrussee/caveman -- --with-init` aman dijalankan ulang dan menulis aturan yang sama ke `AGENTS.md`, tetapi ia juga memasang caveman ke setiap agent lain yang ditemukan di mesin Anda dan menambah rule file untuk Cursor, Windsurf, Cline, dan Copilot. Belum kami uji di nanocoder.

### Dev container, Codespaces, mesin remote

Dev container punya folder home sendiri. Caveman yang dipasang di laptop Anda (`~/.codex/skills`, `~/.claude`, dan seterusnya) tidak berada di dalamnya. Ada dua cara yang berhasil:

1. **Bawa caveman bersama repo.** Di root repo, jalankan instalasi skill *tanpa* `-g`, lalu commit folder yang dibuatnya. Setiap container dan rekan tim mendapat caveman. Untuk Codex:

   ```bash
   npx skills add JuliusBrussee/caveman -a codex --copy
   ```

   Codex membaca skill proyek dari `.agents/skills/`. File skill yang disalin ke tempat lain tidak ditemukan.
2. **Pasang saat container dibangun.** Di `.devcontainer/devcontainer.json` (image-nya butuh Node.js):

   ```json
   "postCreateCommand": "npx -y skills add JuliusBrussee/caveman --skill '*' -a codex -g -y"
   ```

Ganti `codex` dengan profil agent Anda dari tabel di atas. Claude Code di dalam container juga butuh instalasinya sendiri: jalankan perintah plugin Claude Code, atau installer-nya, di dalam container.

## Instalasi manual (tanpa `curl | bash`)

Kalau Anda lebih suka melihat persis apa yang berjalan:

```bash
# Clone the repo
git clone https://github.com/JuliusBrussee/caveman.git
cd caveman

# Preview every command the installer would run
node installer/install.js --dry-run --all

# Inspect the agent matrix
node installer/install.js --list

# Install for everything detected, plus always-on rule files in this repo
node installer/install.js --all
```

Flag yang berguna:

| Flag | Arti |
|---|---|
| `--all` | Instalasi default plus `--with-init` (rule file per-repo di `$PWD`). Hook tetap otomatis. (MCP shrink bersifat opt-in — lihat `--with-mcp-shrink` di bawah.) |
| `--minimal` | Plugin / extension saja. Tanpa hook, tanpa MCP shrink, tanpa rule per-repo. |
| `--only <id>` | Satu agent saja. Bisa diulang: `--only claude --only cursor`. |
| `--dry-run` | Cetak setiap perintah. Tidak menulis apa pun. |
| `--with-init` | Jatuhkan rule file selalu-aktif ke repo saat ini (`.cursor/`, `.windsurf/`, `.clinerules/`, `.github/copilot-instructions.md`, `.opencode/AGENTS.md`, `AGENTS.md`) dan, bila OpenClaw ada di mesin, tambahkan blok bootstrap ke `~/.openclaw/workspace/SOUL.md`. |
| `--with-mcp-shrink="<upstream cmd>"` | Daftarkan proxy MCP `caveman-shrink` yang membungkus MCP server upstream yang diberikan. **Mati secara default.** Nilai wajib diisi — caveman-shrink adalah proxy dan langsung keluar tanpa satu pun. Contoh: `--with-mcp-shrink="npx @modelcontextprotocol/server-filesystem /tmp"`. Di dalam nilai, kutip tunggal atau ganda mengelompokkan path yang mengandung spasi; backslash tetap literal. Array JSON berisi string juga bisa dipakai saat argumen mengandung tanda kutip. Tidak ada ekspansi shell yang terjadi. |
| `--no-mcp-shrink` | Lewati registrasi MCP-shrink. (Default.) |
| `--with-hooks` / `--no-hooks` | Paksa-nyala atau paksa-mati installer hook Claude Code, hook SessionStart Codex, hook sessionStart Cursor, dan hook sesi Copilot CLI. (Default: auto. Codex, Cursor, dan Copilot CLI mendapat hook-nya; Claude Code mendapat hook hanya bila plugin-nya tidak terpasang, karena plugin sudah menjalankannya.) |
| `--hook-node <node\|path>` | Node mana yang dipakai hook yang dipasang. Default: path absolut Node, ditemukan saat instalasi, sehingga agent yang di-start dari Dock atau Start menu (yang mungkin tidak melihat `PATH` shell Anda) tetap menemukannya. `--hook-node node` menulis `node` polos saja, dicari di `PATH` milik agent pada setiap jalannya: mengganti atau memangkas versi Node (mise, nvm, fnm, asdf) kemudian tidak butuh reinstall, tetapi agent harus melihat `node` di `PATH`-nya. Path absolut meng-pin Node itu. Hook Codex, Cursor, dan Copilot di Windows selalu memakai `node` polos. |
| `--skip-skills` | Legacy, tidak melakukan apa-apa. Diterima agar script lama tetap jalan; tidak ada fallback all-agent lagi. |
| `--config-dir <path>` | Direktori config Claude Code untuk file hook + `settings.json`. **TIDAK men-scope** `claude plugin install`, `gemini extensions install`, Codex (`CODEX_HOME`), OMP (`~/.omp/`), opencode (`XDG_CONFIG_HOME`), atau openclaw (`OPENCLAW_WORKSPACE`) — semuanya memakai path mereka sendiri. Default: `$CLAUDE_CONFIG_DIR` atau `~/.claude`. `~` di-expand. |
| `--non-interactive` | Tidak pernah bertanya; pakai default. (Otomatis saat stdin bukan TTY.) |
| `--no-color` | Matikan warna ANSI. |
| `--list` | Cetak matrix agent lengkap lalu keluar. |
| `--force` | Jalankan ulang meski sudah terpasang. |
| `--uninstall` | Hapus semuanya. Lihat di bawah. |

Untuk path Windows yang mengandung spasi, berikan nilainya dalam satu pasangan kutip dari PowerShell:

```powershell
node installer/install.js --only opencode --with-mcp-shrink "'C:\Program Files\nodejs\node.exe' 'C:\MCP servers\server.js' 'C:\data folder\'"
```

Installer mempertahankan setiap path berkutip sebagai satu argumen. Untuk argumen yang mengandung karakter kutip, gunakan array JSON seperti `--with-mcp-shrink='["node","server.js","path with spaces"]'`.

## Aturan selalu-aktif

Untuk agent tanpa sistem hook (Windsurf, Cline, Copilot di VS Code, dan kawan-kawan), jalur selalu-aktif adalah rule file statis. Dua cara:

```bash
# Drop rule files into the current repo
node installer/install.js --with-init

# Or pull the rule body straight in (manual)
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/src/rules/caveman-activate.md \
  > .cursor/rules/caveman.mdc   # or .windsurf/rules/caveman.md, .clinerules/caveman.md, .github/copilot-instructions.md
```

`--with-init` menulis aturan ke setiap lokasi per-agent yang didukung dan bisa dideteksi (`.cursor/rules/`, `.windsurf/rules/`, `.clinerules/`, `.github/copilot-instructions.md`, `.opencode/AGENTS.md`, `AGENTS.md`). Ia juga memasang bootstrap workspace OpenClaw (folder skill + blok marker SOUL.md) saat `~/.openclaw/workspace/` ada. Sumber tunggal: [`src/rules/caveman-activate.md`](src/rules/caveman-activate.md).

## Verifikasi

Setelah instalasi, tiga cek cepat:

**1. Lihat apa yang terpasang.**

```bash
node installer/install.js --list
```

Anda seharusnya melihat sekitar 30 baris. Agent yang terdeteksi ditandai. Apa pun yang Anda mau tapi tidak bertanda → tidak terdeteksi (kemungkinan binary-nya tidak ada di `PATH`).

**2. Ngobrol dengan Claude Code.**

Buka Claude Code, ketik `/caveman`. Balasannya seharusnya menjawab dulu, tanpa sapaan atau rekap. Coba pertanyaan nyata: "What is closures in JS?" — jawabannya seharusnya pendek, artikel boleh hilang, setiap istilah teknis tetap utuh.

**3. Cek file flag.**

```bash
cat "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.caveman-active"
# expected output: caveman
```

Kalau hilang atau kosong, hook SessionStart tidak berjalan. Lihat troubleshooting di bawah.

Setiap jendela Claude Code menyimpan mode-nya sendiri di
`${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.caveman-sessions/`, satu file kecil per
sesi. File `.caveman-active` di atas adalah cerminan dari jendela yang menulis
paling akhir — berguna untuk cek cepat "apakah caveman menyala", tetapi dengan beberapa jendela terbuka
ia menunjukkan salah satunya, bukan semuanya. Untuk melihat semuanya:

```bash
ls "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.caveman-sessions/"
```

Jendela tempat Anda mengucapkan "stop caveman" menyimpan `off` dan tetap mati — termasuk
melewati pemadatan konteks otomatis yang terjadi di sesi panjang.

Statusline seharusnya menampilkan `[CAVEMAN]` (oranye) di bagian bawah Claude Code. `/caveman-stats` melaporkan penggunaan yang terekam; penghematan tetap tidak diketahui tanpa perbandingan yang terukur.

## Pembaruan

**Claude Code.** Plugin-nya adalah `caveman@caveman` — nama plugin, lalu
marketplace asalnya. Keduanya bernama `caveman`, jadi nama pendeknya terlihat
benar dan gagal: `claude plugin update caveman` menjawab *Failed to update
plugin "caveman": Plugin "caveman" not found*. Gunakan nama lengkapnya:

```bash
claude plugin update caveman@caveman
```

`claude plugin list` menampilkan yang Anda miliki sekarang. Restart Claude Code setelah
update — hook dibaca sekali saat sesi dimulai.

**Semua yang lain:**

| Agent | Perintah update |
|---|---|
| **Gemini CLI** | Gemini CLI memiliki extension-nya sendiri — lihat `gemini extensions --help` untuk subcommand update-nya |
| **Dipasang via `npx skills add`** | Jalankan ulang perintah `npx skills add` yang sama — ia menimpa di tempat |
| **Hooks / opencode / OpenClaw / rule file** | Jalankan ulang installer; ia idempoten untuk semua yang dimilikinya |
| **CLI `caveman`** (proxy, learn, shrink, browse) | `npm install -g @caveman-ai/cli@latest` (atau `bun add -g @caveman-ai/cli@latest`) |

```bash
# Re-run the installer (safe to repeat — overwrites only installer-owned files)
npx -y github:JuliusBrussee/caveman
```

CLI `caveman` punya nomor versinya sendiri. `caveman --version` menampilkan release CLI (2.x), bukan release Caveman (3.x), dan menjalankan ulang installer tidak meng-update CLI. Gunakan perintah npm (atau bun) di atas untuk itu.

## Uninstall

```bash
npx -y github:JuliusBrussee/caveman -- --uninstall
```

Jalankan ini **sebelum** `npm uninstall -g @caveman-ai/cli`. Ia menyerahkan integrasi
agent native ke `caveman disable --all`, jadi ia butuh CLI `caveman` masih ada di
PATH. Kalau CLI sudah hilang, ia menyebut agent mana yang masih di-routing dan apa
yang harus dijalankan; pasang ulang CLI, jalankan `caveman disable --all`, lalu hapus lagi.

Apa yang dihapusnya:

- Routing agent native yang ditulis `caveman setup --install` / `caveman enable <agent>` — untuk Claude Code itu `ANTHROPIC_BASE_URL` dan `_CLAUDE_CODE_ASSUME_FIRST_PARTY_BASE_URL` di `~/.claude/settings.json`, yang membuat [Claude Code Remote Control](docs/technical/agent-wrapping.md) tidak tersedia selama Caveman melakukan routing. Dipulihkan dari journal integrasi masing-masing agent, sehingga nilai sebelumnya milik Anda kembali. Caveman tidak pernah mengambil alih route itu dari endpoint milik Anda sendiri sejak awal: jika `ANTHROPIC_BASE_URL` sudah menunjuk ke tempat yang bukan Caveman (DeepSeek, Z.ai, relay korporat), `caveman enable claude` membiarkan Claude Code apa adanya dan menyebut alasannya. Untuk tetap me-routing-nya lewat Caveman, hapus `ANTHROPIC_BASE_URL` dan jalankan `caveman enable claude` lagi.
- Entri hook Caveman dari `$CLAUDE_CONFIG_DIR/settings.json` (default `~/.claude/`; dicocokkan dengan substring `caveman`).
- File hook di `$CLAUDE_CONFIG_DIR/hooks/` (`caveman-activate.js`, `caveman-mode-tracker.js`, `caveman-parse.js`, `caveman-stats.js`, `caveman-config.js`, `cavecrew-model-overrides.js`, `caveman-statusline.{sh,ps1}`, plus marker `package.json` di direktori itu).
- Plugin Claude Code dan extension Gemini CLI (bila terpasang).
- Plugin native opencode (`$OPENCODE_CONFIG_DIR/plugins/caveman/`, default `~/.config/opencode/plugins/caveman/`, entri `plugin` dan `mcp.caveman-shrink` dari `opencode.json`, file skill/agent/command kami, blok caveman dari `AGENTS.md`, dan file flag opencode).
- Entri SessionStart Codex dari `$CODEX_HOME/hooks.json` (default `~/.codex/`; hook lain, termasuk milik CLI caveman sendiri, tetap ada) dan file hook di bawah `$CODEX_HOME/caveman/`. File itu hilang hanya bila entri caveman adalah satu-satunya isinya.
- Plugin Oh My Pi (`omp plugin uninstall caveman`) dan package plugin OMP yang dikelola Caveman di `~/.omp/caveman-plugin/`.
- Plugin Antigravity CLI (`agy plugin uninstall caveman`).
- Cursor: agent Cavecrew di `~/.cursor/agents/`, `~/.cursor/caveman/`, dan entri caveman di `~/.cursor/hooks.json`.
- Hook sesi Copilot CLI: `$COPILOT_HOME/hooks/caveman.json` dan `$COPILOT_HOME/caveman/` (default `~/.copilot/`).
- Folder workspace skill OpenClaw dan blok ber-fence marker dari `~/.openclaw/workspace/SOUL.md` (bila ada).
- Salinan skill native yang dimiliki installer (Continue, AiderDesk, Antigravity, Grok Build, serta iFlow/Crush dengan home kustom) dan blok ber-fence marker dari `$GROK_HOME/AGENTS.md` (default `~/.grok/AGENTS.md`). Teks Anda sendiri di file itu tetap ada.
- Semua state mode di `$CLAUDE_CONFIG_DIR`: direktori `.caveman-sessions/` (satu file per jendela), `.caveman-active`, `.caveman-active.prev`, `.caveman-mode-log.jsonl`, `.caveman-statusline-suffix`, `.caveman-nudge-shown`, dan `.caveman-statusline-stale`.

Apa yang **tidak** dihapusnya:

- Skill yang dipasang via `npx skills add` — CLI `skills` yang mengelola itu. Hapus dengan `npx skills remove JuliusBrussee/caveman -g`. Ia menampilkan daftar skill dan bertanya sebelum menghapus. Ia membersihkan nama-nama itu dari folder setiap agent, jadi kalau Anda punya skill sendiri dengan salah satu nama itu (misalnya `migration`), tambahkan `-a <agent>` dengan nama setelah `-a` di baris agent itu pada tabel di atas untuk membatasinya. Replit: jalankan di dalam proyek, tanpa `-g`.
- Rule file per-repo yang ditulis `--with-init` (`.cursor/rules/`, `.windsurf/rules/`, `.clinerules/`, `.github/copilot-instructions.md`, `.opencode/AGENTS.md`, `AGENTS.md`). Hapus manual bila Anda mau.
- `$CLAUDE_CONFIG_DIR/.caveman-history.jsonl`, yang menyimpan statistik seumur hidup. Hapus manual bila Anda juga ingin riwayatnya hilang.

## Troubleshooting

**"Script instalasinya rusak. Sekarang bagaimana?"**

Buka agent Anda di repo ini dan ucapkan:

> "Baca INSTALL.md. Instalkan caveman untuk saya."

Agent baca repo. Agent jalan instalasi. Caveman bikin agent bicara sedikit — kerja pertama agent adalah memasang caveman agar bicara sedikit. Ular makan ekornya sendiri.

Masih rusak? [Buka issue](https://github.com/JuliusBrussee/caveman/issues).

**"Saya menjalankan installer tapi Claude Code tidak bicara caveman."**

1. Jalankan `node installer/install.js --list` — pastikan `claude` ada di daftar yang terdeteksi. Kalau tidak, `claude` tidak ada di `PATH`. Perbaiki itu dulu.
2. Buka `$CLAUDE_CONFIG_DIR/settings.json` (default `~/.claude/settings.json`) dan cari `"hooks"` yang memuat `caveman-activate.js` dan `caveman-mode-tracker.js`. Kalau tidak ada, jalankan ulang dengan `--force`.
3. Cek `$CLAUDE_CONFIG_DIR/.caveman-active` ada dengan isi `caveman`. Kalau tidak, hook SessionStart gagal diam-diam — cek `$CLAUDE_CONFIG_DIR/hooks/` untuk file JS-nya dan coba `node $CLAUDE_CONFIG_DIR/hooks/caveman-activate.js < /dev/null` untuk melihat apakah ia error. Pertahankan `< /dev/null`: hook membaca payload-nya dari stdin, dan pipe yang tidak pernah tertutup membuatnya menunggu sampai watchdog 2 detiknya habis.
4. Restart Claude Code. Hook SessionStart hanya berjalan saat sesi mulai, bukan di tengah sesi.

**"Tidak ada `node` di mesin ini."**

Caveman menyalakan dirinya melalui script Node.js kecil, jadi auto-activation butuh Node.js 18 atau lebih baru di `PATH`. Tanpanya plugin mundur dengan tenang (tanpa error hook) dan caveman hanya mulai saat Anda mengetik `/caveman` di sesi. Pasang Node dari [nodejs.org](https://nodejs.org) agar auto-activation kembali. Hook standalone mengingat path `node` saat mereka dipasang; kalau Node itu Anda pindah atau hapus, jalankan ulang installer.

**"Satu jendela caveman, jendela lain tidak."**

Itu memang disengaja. Mode berlaku per jendela. Ucapkan `/caveman` di jendela yang Anda mau.
`${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.caveman-sessions/` berisi satu file per sesi
kalau Anda ingin melihat state masing-masing.

**"Saya juga menjalankan ponytail (atau plugin gaya lain). Mana yang menang?"**

Keduanya berlaku. Ponytail menentukan berapa banyak kode yang ditulis; caveman menentukan bagaimana balasan terbaca. Instruksi Ponytail sendiri menyuruh memasangkannya dengan caveman. Hanya mau satu? Ucapkan `stop caveman` di jendela itu, atau set `"defaultMode": "manual"` di `~/.config/caveman/config.json` agar caveman mulai dalam keadaan mati sampai Anda mengetik `/caveman`.

**"Saya bilang 'stop caveman' dan ia menyala lagi sendiri."**

Sudah diperbaiki. Dulu ini terjadi ketika percakapan panjang kena pemadatan konteks
otomatis: hook SessionStart berjalan lagi dan menerapkan kembali default yang Anda
konfigurasi. Deaktivasi kini disimpan sebagai nilai tahan lama yang selamat dari compaction dan
resume. Kalau Anda masih melihatnya, cek apakah `CAVEMAN_DEFAULT_MODE` atau sebuah `.caveman.json`
lokal repo mempersenjatainya ulang pada sesi yang benar-benar baru, atau apakah Anda menjalankan
`/clear` — itu reset yang disengaja, dan memang begitu desainnya.

**"OpenCode jalan, tapi Caveman tidak melihat trafik."**

`caveman enable opencode` dan `caveman opencode` hanya melewatkan provider `openai`, `anthropic`, dan `opencode-go` milik OpenCode ke Caveman. Setiap provider lain berbicara langsung ke layanannya, tanpa apa pun yang dikompresi atau dihitung. Itu termasuk sign-in GitHub Copilot dan OpenCode Zen (model `opencode/...`). Setelah `caveman enable opencode`, `caveman doctor opencode` dan `caveman status` memperingatkan saat model di config global OpenCode Anda memakai provider di luar daftar itu, atau saat tidak ada model di sana dan tidak satu pun sign-in OpenCode Anda ada di sana. `caveman opencode` saja tidak melakukan pemeriksaan itu.

**"Hook gagal di Windows."**

- Gunakan `install.ps1`, bukan `install.sh`. Git Bash bisa untuk versi shell, tetapi sisi hook memasang padanan PowerShell (`caveman-statusline.ps1`).
- PowerShell 5.1 minimum. Cek dengan `$PSVersionTable.PSVersion`.
- Kalau `irm | iex` terblokir execution policy: `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` untuk sesi instalasi, lalu jalankan ulang.
- Masalah yang berjalan lama: lihat `docs/install-windows.md` di repo untuk fallback manual.

**"`settings.json` saya jadi kacau."**

Installer memakai parser yang toleran JSONC (`installer/lib/settings.js`) sehingga komentar dan koma di akhir tidak merusak merge. Ia juga menjalankan `validateHookFields()` sebelum setiap penulisan agar hook yang malformed tidak bisa meracuni file. Kalau tetap ada yang salah:

1. Cek backup di `$CLAUDE_CONFIG_DIR/settings.json.bak` (installer menulis satu sebelum setiap merge).
2. Kalau tidak ada backup, pulihkan dari shell history atau version control.
3. Buat issue dengan isi `settings.json` yang rusak (disensor) — file yang lolos validasi tapi merusak Claude Code adalah bug yang ingin kami perbaiki.

**"Saya di managed env yang tidak mengizinkan memasang hook."**

Gunakan jalur rule-file saja. Rule file statis tidak butuh hook:

```bash
# Skills for one agent, no hooks (still writes that agent's skills, and for Cursor the Cavecrew agents, in your home folder)
node installer/install.js --only cursor --no-hooks

# Or write rule files into the current repo only (no global state), one agent per run
node src/tools/caveman-init.js --only cursor
node src/tools/caveman-init.js --only windsurf
```

Bentuk kedua menjatuhkan `.cursor/rules/caveman.mdc` dan `.windsurf/rules/caveman.md` ke repo Anda. Tanpa hook, tanpa config global, tidak ada apa pun di luar repo. (`--with-init` pada installer bukan repo-only: ia juga menjalankan instalasi normal untuk setiap agent.)

**"`npx skills add` error pada sebuah profile slug."**

Profile slug harus ada di [vercel-labs/skills](https://github.com/vercel-labs/skills). Kalau sebuah baris di tabel di atas 404, profil upstream di-rename atau dihapus — buka issue, kami akan update.

## Privasi

Installer tidak phone home. Ia menulis ke:

- `$CLAUDE_CONFIG_DIR` (default `~/.claude/`) — hook, file flag, merge `settings.json`.
- Lokasi config milik masing-masing agent — `.cursor/rules/` milik Cursor, `.windsurf/rules/` milik Windsurf, `$OPENCODE_CONFIG_DIR` milik opencode (default `~/.config/opencode/`), dst.
- Direktori kerja Anda saat ini (hanya dengan `--with-init`) — rule file lokal repo.
- `$CODEX_HOME` (default `~/.codex/`; hanya saat Codex terdeteksi atau dipilih, dan tidak dengan `--no-hooks`) — file hook caveman di `caveman/`, satu entri di `hooks.json`, dan catatan ownership.
- `~/.omp/caveman-plugin/` (hanya dengan `--only omp`, atau deteksi otomatis saat `omp` ada di `PATH`) — package plugin OMP terkelola yang dipasang lewat `omp plugin install`.
- `~/.openclaw/workspace/` (hanya dengan `--only openclaw` atau `--with-init` saat OpenClaw terdeteksi) — satu-satunya efek samping `--with-init` di luar cwd.

Installer tidak mengirim telemetri atau analitik Caveman. Dijalankan dari clone atau lewat npx, kode-nya sendiri menyalin file secara lokal. Satu pengecualian: dijalankan lepas dari checkout mana pun (jalur fallback curl yang jarang), ia mengunduh file hook dari raw.githubusercontent.com yang di-pin ke release tag dan memeriksa setiap file terhadap manifest SHA-256 yang di-commit di tag yang sama sebelum memasang apa pun. Manifest menangkap unduhan korup atau parsial; karena berasal dari tag yang sama, ia tidak bisa mendeteksi tag yang dipindahkan. Permintaan jaringan juga terjadi secara tidak langsung lewat CLI per-agent yang ia shell-kan — `claude plugin marketplace add`, `claude plugin install`, `gemini extensions install`, `omp plugin install`, `npm view caveman-shrink`, dan `npx -y skills add`. Masing-masing mengambil dari registry atau plugin manager lokal-nya sendiri (Anthropic / GitHub / OMP / npm). Sumber: [`installer/install.js`](installer/install.js).

Setelah instalasi, hook skill klasik dan output tetap lokal. Telemetri CLI nyala secara default (matikan dengan `caveman telemetry off`) dan mengirim event penggunaan tanpa konten, disimpan bersama alamat IP Anda, termasuk event start untuk setiap sesi agent yang di-launch lewat instalasi native CLI. Proxy, SDK, provider, authenticated sync, dan perintah managed gateway memakai jaringan sesuai tujuan yang dikonfigurasikan. Pernyataan aliran data lengkap: [SECURITY.md](./SECURITY.md#cli-usage-telemetry).

---

Buntu? Buka issue: <https://github.com/JuliusBrussee/caveman/issues>

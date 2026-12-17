🌐 **Bahasa:** [English](README.md) · **Bahasa Indonesia**

# Rakha Studio OS (`v2.0.1`)

Sistem kerja global ringan untuk Antigravity yang memberantas kerja dua kali (*rework*), hasil bergaya "AI slop," kebiasaan salah waktu saat `/compact`, serta rasa takut *"chat baru pasti lupa konteks"* — dirancang untuk **studio kreatif** (website, brand kit, 3D, motion/video, PDF, media sosial) maupun **aplikasi software multi-platform** (Web, Desktop, Mobile Native, Plugin/MCP).

---

## 1. Gambaran Besar & Masalah yang Diselesaikan

Dari audit ratusan turn produksi nyata, hampir semua pemborosan token dan frustrasi terjadi karena **5 masalah struktur**:
1. **Pajak Rombak (*Rework Tax*):** AI langsung ngoding aplikasi utuh atau render video panjang sebelum selera, batasan hal yang dilarang, dan kecocokan alatnya dikunci.
2. **Salah Waktu Compact (*Over-Compact* vs Zona Berat):** Menjalankan `/compact` (*peringkas riwayat chat*) terlalu cepat di bawah `250K` token membuang detail mentah secara sia-sia; sebaliknya membiarkan chat menumpuk sampai `350K–500K+` bikin setiap pesan lambat dan kena penalti *cache miss* (AI gagal memakai memori sementara dan terpaksa membaca ulang semuanya dari nol).
3. **Mitos Fork ("Takut Chat Baru 0 Konteks"):** Menyalin cabang (*fork*) dari thread yang sudah gemuk untuk proyek lain membuat bagian `# User Requests` (daftar pesan lama) makin membengkak dan menjepit ruang ringkasan konteks baru. Padahal **yang menjaga AI tetap konsisten adalah file aturan & catatan di folder (*disk*), bukan riwayat fork.**
4. **Campur Aduk Ruang Kerja:** Pekerjaan Web UI, perbaikan OS, porting aplikasi iPhone, sampai pemakaian plugin MCP dicampur jadi satu chat panjang.
5. **Spam Pesan Super Pendek (*Micro-Turns*):** Mengirim 3–4 revisi satu kalimat secara terpisah saat konteks sudah `>= 250K` memaksa AI membaca ulang ratusan ribu token berkali-kali.

**Rakha Studio OS membereskan kelimanya otomatis** hanya dengan aturan global `< 3,8 KB`, *hook* (skrip otomatis sistem) super cepat `< 30 ms`, skill sesuai kebutuhan (*progressive disclosure* — baru dibaca AI saat dibutuhkan sehingga hemat token), dan pembuat ruang chat baru **1 Klik**.

```mermaid
flowchart TD
    U["Prompt User / Ide Baru"] --> BA{"Proyek Baru atau Rombak Besar?"}
    BA -- "Ya" --> S1["brief-architect: Matriks Referensi + Cek Alat + Label Ruang"]
    BA -- "Tidak (Revisi Terarah)" --> EXEC["Kerjakan Langsung di Ruang Aktif"]
    S1 --> MEM["Siapkan AGENTS.md + PROJECT_STATE.md di Disk"]
    MEM --> SB["sandbox-first-review: Preview Terisolasi + Slider Angka"]
    SB --> EXEC
    EXEC --> HOOK["PreInvocation Hook: Cek Angka Token Asli + Micro-Turn"]
    HOOK -- "Konteks < 70% & Stack Sama" --> EXEC
    HOOK -- "Konteks >= 70% (350K+)" --> CMP["Simpan ke PROJECT_STATE.md -> Guided /compact"]
    EXEC -- "Pindah Platform / Fase / Sub-Sistem" --> HS["handoff-spec + spawn-handoff.mjs (Auto-Spawn 1-Klik)"]
    HS --> NEW["Chat Baru Langsung Jalan Membawa AGENTS.md + PROJECT_STATE.md"]
```

---

## 2. Anatomi Lengkap Semua File & Beban Tokennya

```text
rakha-studio-os/
├── plugin.json                        # Identitas plugin Antigravity (v2.0.1)
├── hooks.json                         # Pemicu otomatis (SessionStart & PreInvocation)
├── package.json                       # Metadata & perintah npm test / check
├── LICENSE                            # Lisensi terbuka MIT
├── README.md                          # Panduan lengkap Bahasa Inggris (0 token ke AI)
├── README.id.md                       # Panduan lengkap Bahasa Indonesia (0 token ke AI)
├── rules/
│   └── AGENTS.md                      # Aturan global yang selalu aktif (~3,8 KB)
├── skills/
│   ├── brief-architect/SKILL.md       # SOP kunci brief, anti-jiplak, cek tool & label roadmap
│   ├── sandbox-first-review/SKILL.md  # SOP bikin preview terisolasi + slider angka
│   └── handoff-spec/SKILL.md          # SOP sync memori + paket brief 5 bagian + Auto-Spawn
├── scripts/
│   ├── studio-hooks.mjs               # Skrip Node pembaca token asli & detektor state file
│   └── spawn-handoff.mjs              # CLI pembuat chat baru lewat API internal Antigravity
├── templates/
│   ├── AGENTS.template.md             # Template AGENTS.md siap salin ke proyek baru (0 token)
│   └── PROJECT_STATE.template.md      # Template buku memori PROJECT_STATE.md (0 token)
└── tests/
    └── test-studio-hooks.mjs          # 10 pengujian otomatis untuk memastikan hook 100% aman
```

| File | Kapan Dibaca oleh AI? | Beban Token ke Chat | Fungsi Utama |
| :--- | :--- | :--- | :--- |
| `plugin.json` | Saat Antigravity menyala | Metadata sistem | Mendaftarkan nama plugin, versi `2.0.0`, dan saran prompt |
| `rules/AGENTS.md` | Setiap kali chat berjalan | Kecil & tetap (`~3,8 KB`) | Gaya komunikasi ID, anti-AI-slop, batas compaction, batas pisah ruang |
| `skills/*/SKILL.md` | **Hanya** saat tugasnya cocok | **0 token** sampai dipicu | SOP detail per tahap (baru dibuka saat diperlukan saja) |
| `hooks.json` + `studio-hooks.mjs` | Jalan di balik layar (`< 30 ms`) | **0 token** saat kondisi normal | Baca angka token asli di `transcript.jsonl`, cek file memori, beri alarm di `>= 350K` |
| `scripts/spawn-handoff.mjs` | Dijalankan saat pindah ruang chat | **0 token** | Bikin chat baru di proyek yang sama + langsung kirim brief Turn 1 |
| `README*.md`, `templates/`, `tests/` | Tidak pernah disuntikkan ke chat | **0 token** | Panduan manusia, template proyek baru, dan tes otomatis |

---

## 3. Alur Kerja Lengkap dari Nol Sampai Selesai (5 Fase)

```mermaid
flowchart LR
    P1["1. Kunci Brief (brief-architect)"] --> P2["2. Sandbox + Slider (sandbox-first-review)"]
    P2 --> P3["3. Eksekusi & QA Batch (Ruang Sama)"]
    P3 --> P4["4. Sync Disk + Guided /compact (>=350K)"]
    P4 --> P5["5. Pindah Cabang (Auto-Spawn 1-Klik)"]
```

1. **Fase 1 — Kunci Brief (`brief-architect`):** Kalau proyek masih baru atau mau rombak besar, AI berhenti dulu sebelum menulis kode massal. AI membongkar referensi pakai **Matriks Ambil-vs-Haram** (ambil prinsip kerjanya, haram jiplak 1:1 atau bocorkan nama referensi), mengunci daftar hal yang dilarang (**Anti-List**), mengecek apakah alat yang dipilih memang kuat menghasilkan kualitas studio (*Toolchain Reality Check*), bertanya maksimal 3–5 pilihan bernomor, lalu membuat `AGENTS.md` dan `PROJECT_STATE.md` di folder proyek.
2. **Fase 2 — Sandbox + Slider Dulu (`sandbox-first-review`):** Untuk efek visual, animasi, loader, shader, atau komponen baru, AI bikin preview terisolasi lengkap dengan slider pengatur angka (kecepatan, opacity, intensitas) sampai seleramu cocok, baru dipindah ke kode utama.
3. **Fase 3 — Produksi & Revisi Batch (`Ruang yang Sama`):** Selama masih di platform dan alur uji yang sama (misal kasih 15 feedback UI web atau fix bug audio di app JS yang sama) dan konteks `< 350K`, semuanya tetap aman di 1 chat yang sama.
4. **Fase 4 — Catat ke Disk & Compact Terarah (`>= 350K`):** Begitu hook memberi sinyal konteks menyentuh `70%` (`>= 350K`), AI menyelesaikan bagian itu, menyimpan angka/keputusan ke `PROJECT_STATE.md`, lalu memandu `/compact`.
5. **Fase 5 — Auto-Spawn Chat Baru 1-Klik (`handoff-spec`):** Saat kamu berpindah ke platform lain (mis. Web -> Desktop `.exe` -> iOS `.ipa`), pindah fase (Riset -> Koding), atau mulai proyek turunan baru (Web -> IG Story / PDF), AI mengupdate `PROJECT_STATE.md`, memastikan Git rapi, lalu langsung menyalakan chat baru yang sudah terisi brief lengkap Turn 1.

---

## 4. Pola "1 Rumah, Banyak Ruang" (Kenapa Chat Baru Tidak Pernah 0 Konteks)

Bayangkan proyek besarmu seperti **1 Rumah, Banyak Ruang** (ruang tamu, dapur, studio 3D, bengkel iOS).

* **Kenapa Fork Berulang Bikin Memori Menciut?** Dalam rantai chat yang di-fork berulang kali, bagian `# User Requests` (riwayat pesan lama) terus menumpuk dan memakan porsi ruang ringkasan hingga bagian ringkasan penting menciut ke ~`33%`. Di sisi lain, saat diuji, fork tetap harus membaca file desain asli di harddisk untuk tahu kode warna, font, dan komponen persisnya.
* **4 Lapis Pelindung agar Chat Baru Langsung "Nyambung 100%":**
  1. **`AGENTS.md` di Root Folder Proyek (`~2 KB`):** Otomatis dibaca Antigravity di **detik pertama Turn 1** setiap chat baru di folder itu — langsung mengunci aturan brand, pemetaan folder (mana aktif, mana aset mentah, mana arsip lama), dan larangan sentuh file tertentu.
  2. **Trik Pointer `@PROJECT_STATE.md`:** Di dalam `AGENTS.md`, kita tidak menempel status proyek mentah-mentah, melainkan menunjuk `@PROJECT_STATE.md`. Kenapa? Supaya saat AI memperbarui `PROJECT_STATE.md` di tengah proyek, *cache* instruksi awal tidak rusak! Selain itu, *hook* `SessionStart` kami otomatis mendeteksi `PROJECT_STATE.md` atau `*_PROJECT_HUB.md` jika belum tercantum di `AGENTS.md`.
  3. **Brief 5-Bagian + Kontrak Data:** `handoff-spec` selalu menyertakan path aset pasti, angka preset terkunci, kontrak JSON/skema bersama, dan target verifikasi QA.
  4. **Jalur Cadangan *Transcript* Induk + `@conversation:`:** `spawn-handoff.mjs` otomatis menempelkan `conversationId` dan path `transcript.jsonl` chat lama di kaki brief — jika suatu saat ada detail kalimat lama yang dibutuhkan, AI chat baru tinggal membacanya sesuai kebutuhan tanpa memikul beban ratusan ribu token.

---

## 5. Matriks Keputusan: "Tetap di Chat Ini vs Pisah ke Chat Baru"

Kamu tidak perlu lagi mengira-ngira mana pekerjaan kecil dan mana yang harus dipisah:

| Permintaan / Pekerjaan | Keputusan Ruang | Alasan Sederhana |
| :--- | :---: | :--- |
| Perbaiki bug, revisi UI/UX batch bernomor, ubah teks/layout, tambah tombol di **platform & bahasa kode yang sama** (`< 350K`) | **✅ Tetap di Chat Ini** | Mengedit folder kode yang sama dan dicek lewat alur uji yang sama. |
| **1. Pindah Platform / Tech Stack** (mis. Web Preview JS -> Desktop `.exe` Electron/Tauri -> iPhone `.ipa` Swift -> Cloud Sync -> MCP/Plugin) | **🚀 Pisah Ruang (Auto-Spawn)** | Beda bahasa, beda alat build, dan beda error — kalau dicampur bikin AI bingung & boros konteks. |
| **2. Pindah Fase Besar** (Riset & Blueprint -> Bangun Inti -> Packaging Rilis; atau Web -> IG Story / Portfolio PDF) | **🚀 Pisah Ruang (Auto-Spawn)** | Sampah hasil riset/scraping awal tidak perlu membebani ruang koding bersih. |
| **3. Tambah Sub-Sistem Besar Baru / Lompat `Tahap N -> N+1`** | **🚀 Pisah Ruang (Auto-Spawn)** | Memastikan error dari modul sebelumnya tidak memenuhi kepala AI saat membangun modul baru. |
| **4. Urusan Support di Luar Koding / Memakai Tool yang Sudah Jadi** (mis. troubleshooting install di HP, atau mengedit video betulan pakai MCP yang baru dibuat) | **🚀 Pisah Ruang / `/btw`** | Memisahkan ruang "pembuat alat" dengan ruang "pemakai alat". |

**Pelabelan Otomatis di Roadmap:** Mulai v2.0.0, setiap kali AI memberi rencana bertahap (*Step 1/2/3* atau *Tahap 1/2/3*), AI **wajib** memberi label **`✅ Kerjakan di chat ini`** atau **`🚀 Pisah ke chat baru (1-Klik Auto-Spawn)`** di setiap langkahnya.

---

## 6. Patokan Objektif Konteks & `/compact` (Zero Tebak-Tebakan)

Data membuktikan jumlah giliran chat (*turn*) itu bias: chat berat berisi analisis gambar/storyboard bisa menembus `500K` hanya dalam `5` pesan, sedangkan chat ringan baru `150K` setelah `20` pesan. Dan faktanya, **auto-compact (`~500K`) dan manual `/compact` memakai mesin ringkasan yang sama persis** — artinya compact terlalu cepat (`< 250K`) cuma membuang konteks segar, tapi membiarkan chat duduk di `350K–490K` membuat kuota cepat habis (apalagi saat mode Orchestrator berganti model yang memicu baca ulang penuh).

| Posisi Cincin Konteks / Alarm Hook | Kondisi | Tindakan Terbaik |
| :--- | :--- | :--- |
| **`< 50%` (`< 250K` token)** | Proyek / ruang yang sama | **Dilarang manual `/compact`.** Biarkan 100% detail asli tetap utuh. |
| **`50% – 70%` (`250K – 350K`)** | Proyek yang sama | **Kerja santai lanjut terus.** Auto-compact tetap berjaga di belakang layar. |
| **`>= 70%` (`>= 350K`)** atau cincin mendekati peringatan `80%` | Proyek sama, 1 *milestone* selesai | **Hook tampilkan angka token asli:** simpan keputusan/angka penting ke `PROJECT_STATE.md`, lalu jalankan `/compact` (ringkas & berhenti) **atau** **`/compact Pertahankan X dan Y, lalu lanjut kerjakan Z`** (ringkas terarah + langsung jalan 1 turn). |
| **`>= 30%` (`>= 150K`)** atau 1 fase besar tuntas | **Pindah ruang / proyek baru** | **Jangan fork & jangan cuma compact.** Sync memori ke disk lalu **Auto-Spawn 1 Klik** ke ruang baru. |
| **Kapan saja** | Tanya cepat / klarifikasi sampingan | Ketik **`/btw <pertanyaan>`** — dijawab di panel samping dengan **0 tambahan turn** ke chat utama. |

> **Cara Cek Angka Live di Layar Kamu:** Klik ikon **lingkaran progres (Context Usage Ring)** tepat di sebelah tombol **Send** kapan saja untuk melihat `%` terpakai dan jumlah token persisnya secara langsung (otomatis berubah warna peringatan di `80%`).

---

## 7. Bedah Teknis: Cara Kerja Hook & Auto-Spawn di Balik Layar

### Cara Kerja `scripts/studio-hooks.mjs`
Di Antigravity, *hook* adalah skrip otomatis yang dipanggil sebelum sesi dimulai (`SessionStart`) dan sebelum model berpikir (`PreInvocation`):
1. **Filter Subagent Ketat (Langkah Pertama):** Langsung keluar diam (`{}`) jika `rootConversationId !== conversationId` atau baris pertama `transcriptPath` bertipe sistem (`SYSTEM`/`SYSTEM_SDK`/`SYSTEM_MESSAGE`). Artinya agen pembantu seperti `/plan`, `/boost`, `research`, dan `browser` **tidak pernah terganggu**.
2. **Deteksi Memori Proyek Otomatis (`SessionStart`):** Memindai folder workspace untuk file `PROJECT_STATE.md` atau file apa pun berakhiran `_PROJECT_HUB.md`. Jika folder tersebut belum punya `AGENTS.md` yang menyebut nama file itu, AI langsung diingatkan di Turn 1 untuk membacanya duluan.
3. **Telemetri Token Objektif (`PreInvocation`):**
   - Hanya berjalan di awal giliran user (`invocationNum === 0`), bukan berulang tiap kali AI memanggil tool.
   - Membaca angka asli `input_tokens + cache_read_tokens` dari `PLANNER_RESPONSE` terbaru di `transcript.jsonl`.
   - Menyimpan status pengingat per batas di `<artifactDirectoryPath>/scratch/.rakha_studio_os_state.json` (**auto-reset** setiap kali ada `CHECKPOINT` compact baru!).
   - **Di bawah `350K`: diam total (`{}`).** Hanya muncul sekali di ambang `>= 350K` (`70%`) dan `>= 430K` (`86%`).
4. **Pengingat Halus *Micro-Turn* (`>= 250K`, 0 Token Model):** Membaca isi asli di dalam tag `<USER_REQUEST>...</USER_REQUEST>` (mengabaikan metadata XML Antigravity serta balasan singkat valid seperti `"gas"`, `"ok"`, `"lanjut"`, `"1A 2B"`, maupun perintah `/compact`). Jika terdeteksi 2+ pesan revisi kecil berturut-turut saat `>= 250K`, muncul kotak tip UI ramah dengan `systemMessage: ""` (**0 token beban ke AI**).
5. **Anti-Macet (*Fail-Open*):** Semua proses dibungkus pengaman error — jika ada file kosong atau format aneh, skrip selalu keluar normal (`exit 0`, `{}`) dan tidak pernah menghentikan chat kamu.

### Cara Kerja `scripts/spawn-handoff.mjs`
Memanggil layanan lokal `ConversationService/CreateConversation` milik Antigravity lewat Connect HTTP+JSON:
- Otomatis mengambil alamat server (`ANTIGRAVITY_LS_ADDRESS`), token sesi (`ANTIGRAVITY_CSRF_TOKEN`), ID proyek (`ANTIGRAVITY_PROJECT_ID`, bisa ditimpa lewat `--project-id <id>`), dan ID chat asal (`ANTIGRAVITY_CONVERSATION_ID`).
- Default memakai **`gemini-4-neon-xhigh`** dan punya **cadangan otomatis ke `"pro"`** (tidak pernah diam-diam turun ke `flash`) kalau sewaktu-waktu ID model spesifik ditolak.
- Otomatis menempelkan catatan **Parent Conversation Fallback** ke `transcript.jsonl` chat asal di path user masing-masing (`os.homedir()`), lalu mencetak tautan siap klik `[Buka Chat Baru](conversation://<id>)` lengkap dengan info `projectIdSource`.

---

## 8. Cara Pasang, Kustomisasi & Uji Otomatis

### Pasang Global di Antigravity

**Windows (PowerShell):**
```powershell
git clone https://github.com/khallure/rakha-studio-os.git "$env:USERPROFILE\.gemini\config\plugins\rakha-studio-os"
```

**macOS / Linux:**
```bash
git clone https://github.com/khallure/rakha-studio-os.git "$HOME/.gemini/config/plugins/rakha-studio-os"
```

### Update Versi Terbaru
```bash
git -C ~/.gemini/config/plugins/rakha-studio-os pull
```

### Pakai Template Memori di Proyek yang Sudah Berjalan
Salin 2 template ini ke root folder proyek kamu:
- `templates/AGENTS.template.md` -> `<folder-proyek>/AGENTS.md`
- `templates/PROJECT_STATE.template.md` -> `<folder-proyek>/PROJECT_STATE.md`

*(Untuk proyek baru yang dimulai saat plugin ini sudah aktif, `brief-architect` otomatis membuatkan kedua file ini begitu konsep proyek kamu disetujui.)*

### Menjalankan 10 Uji Otomatis (Verifikasi Lokal)
```bash
cd ~/.gemini/config/plugins/rakha-studio-os
npm run check
npm test
```

---

## 9. 5 Rumus Prompting Anti-Boros (Siap Copas Lintas Bidang)

### Rumus 1 — Kickoff Proyek Baru (`/plan` + `/grill-me` + Matriks Referensi)
```text
/plan /grill-me gw mau bikin [JENIS KARYA & PLATFORM] untuk [TUJUAN & TARGET].

Referensi & Batasan:
- Referensi: [LINK / GAMBAR / VIDEO]
  - Ambil mekaniknya saja: [mis. arsitektur panel / pacing]
  - Wajib beda/diubah: [mis. warna, UI, nama, jangan jiplak]
- Anti-List (HARAM ada): [mis. font monospace/serif, card gelap neon, kalimat AI kaku]
- Bahasa: chat pakai Indo santai, isi produk pakai [EN / ID / EN+ID].
- Batasan teknis/target: [mis. aset statis < 25MB / HP 9:16 max 30s]

Sebelum build penuh:
1. Cek dulu toolchain paling pas buat kualitas studio (jangan asal pilih).
2. Tandai setiap tahapan dengan [Tetap di chat ini] vs [Pisah ruang Auto-Spawn].
3. Ajukan max 3-5 pertanyaan kunci bernomor (+ rekomendasi default) biar gw jawab sekali jalan.
```

### Rumus 2 — Eksplorasi Visual / Fitur Baru (*Sandbox + Slider First*)
```text
gw pengen eksplor [EFEK / KOMPONEN / MOTION] dengan vibe [DESKRIPSI / REFERENSI].

Aturan main:
- Jangan sentuh project/repo utama dulu. Buatin preview terisolasi lokal dulu.
- Kasih panel kontrol kecil + slider sementara (opacity / intensitas / speed / varian) biar gw bisa geser sampai nemu angka pas.
- Cek visual hasilnya sendiri dulu sebelum lu kasih ke gw.
```

### Rumus 3 — Batch Feedback Bernomor + Screenshot (Anti Micro-Turn)
```text
Hasil preview: [PATH / LINK]

Revisi batch (kerjakan semua sekaligus):
1. [Bagian A]: [ubah jadi X / lihat Screenshot 1]
2. [Bagian B]: [ganti Y / lihat Screenshot 2]
3. [Yang sudah cocok — PERTAHANKAN]: [bagian C jangan diubah]
4. Cek ulang hasil akhirnya (0 error) lalu kasih screenshot terbarunya.
```

### Rumus 4 — Diagnosa Akar Masalah Sebelum Rombak (Anti Trial-and-Error)
```text
Hasil [NAMA OUTPUT] masih kerasa [MASALAH: kaku / amatir / penuh clutter / bug berulang].

Jangan rombak membabi-buta dulu. Lakukan 2 hal ini:
1. Bedah kenapa hasilnya terasa begitu (diagnosa akar masalah teknis/desainnya).
2. Riset apakah ada tool, teknik, skill, atau arsitektur yang jauh lebih tepat sebelum eksekusi ulang.
Kasih analisis & opsi singkat dulu, nanti gw pilih.
```

### Rumus 5 — Kunci State & Auto-Spawn Ruang Baru (1 Klik)
```text
Kita kunci dulu fase ini:
1. Sinkronkan keputusan, angka preset, path file, dan status terakhir ke `AGENTS.md` + `PROJECT_STATE.md`.
2. Jika repo pakai Git, commit & push dulu perubahan yang sudah beres.
3. Buatkan ruang chat baru (1-Klik Auto-Spawn) untuk lanjut ke [NAMA RUANG BERIKUTNYA] beserta brief 5-bagian lengkapnya.
```

---

## 10. Tanya Jawab & Pemecahan Masalah (FAQ)

* **Kenapa saat menjalankan `spawn-handoff.mjs` muncul error koneksi ke `localhost` / `Port not allowed`?**
  Sandbox keamanan terminal terkadang memblokir akses HTTP ke `localhost`. Tinggal izinkan sekali untuk perintah spawn tersebut berjalan di luar sandbox sesuai panduan skill bawaan `conversations`.
* **Apakah chat barunya otomatis pindah terbuka di tab layar saya?**
  API Antigravity langsung membuat chat baru di proyek yang sama dan **langsung menjalankan pesan Turn 1 di latar belakang**, lalu UI menampilkan link klik **`[Buka Chat Baru](conversation://<id>)`** supaya kamu tinggal klik 1 kali untuk masuk tanpa memotong tab aktifmu secara paksa.
* **Kenapa pengingat hook tidak muncul saat memakai subagent (`/plan` atau riset)?**
  Memang sengaja disaring agar subagent tidak terganggu alarm telemetri konteks milik chat utama.
* **Bagaimana kalau folder proyek saya tidak memakai Git?**
  Pastikan hanya **1 ruang chat yang mengedit folder/file yang sama pada satu waktu** agar perubahan tidak saling menimpa.
* **Aturan 5 detik biar hasil Auto-Spawn selalu rapi di dalam folder Project sidebar:**
  Sebelum mengirim pesan pertama proyek baru, bikin dulu foldernya lalu tautkan lewat tombol **`Projects (+)`** di sidebar Antigravity (atau pakai flag `--project-id <id>` di `spawn-handoff.mjs` kalau folder Project-nya baru saja dibuat belakangan), dan jangan hapus Project di sidebar selama chat masih di dalamnya karena `projectId` chat lokal bersifat permanen.

### Lisensi
Dirilis di bawah **[Lisensi MIT](LICENSE)** — Copyright (c) 2026 Rakha Achmad.

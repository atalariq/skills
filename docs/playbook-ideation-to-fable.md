# Playbook: Dari Ide ke Fable Prompt

Panduan pakai 7 skill (`ideation`, `grilling`, `steelman`, `pre-mortem`, `decide`, `fable-prompt`, `ask-fable`) buat siapa aja — gak perlu ngerti istilah teknis dulu.

## Peta besar

```
Ide mentah
   |
[ideation]     -> ini masalah nyata, worth dikerjain?
   |
[grilling]     -> desain-nya udah jelas semua atau masih bolong?
   |
[steelman/pre-mortem]  -> (opsional, cuma kalau taruhannya besar)
   |
[fable-prompt] -> siap dieksekusi
```

Kamu gak harus hafal urutan ini. Ketik aja `ask-fable`, dia yang nanya kamu lagi di tahap mana.

## Kapan pakai yang mana

| Skill | Kamu pakai kalau... | Hasilnya |
|---|---|---|
| `ideation` | Punya ide tapi belum yakin ini masalah beneran atau cuma pengen bikin sesuatu | Verdict: build / pivot / skip |
| `grilling` | Ide udah oke, tapi masih banyak "nanti aja dipikir belakangan" | Semua keputusan besar udah eksplisit, gak ada yang nggantung |
| `decide` | Bingung milih antara 2-3 opsi konkret (misal: platform A vs B) | 1 pilihan + alasan |
| `steelman` | Mau tau argumen terkuat yang menentang rencanamu, sebelum nyesel belakangan | Verdict: rencana tahan uji atau ada lubang nyata |
| `pre-mortem` | Rencana taruhannya besar (uang, waktu, reputasi) dan kamu mau tau cara gagalnya duluan | Daftar risiko + mitigasi konkret |
| `fable-prompt` | Semua di atas udah kelar, tinggal eksekusi pakai Fable 5 | Prompt siap paste ke Claude Code |

**Aturan simpel:** kalau taruhannya kecil (project pribadi, low-risk), langsung dari `grilling` ke `fable-prompt` — skip `steelman`/`pre-mortem`. Kalau taruhannya besar (kompetisi, keputusan bisnis, sesuatu yang mahal buat dibatalin), jangan skip.

---

## Worked example: Newsletter automation

Kasus ini dipilih karena low-stakes dan gampang diikuti — cocok buat lihat alur lengkapnya tanpa keribetan teknis.

### Tahap 1 — `ideation`

**Kamu ketik:**
> "ideation — aku mau bikin newsletter mingguan soal AI buat audience Indonesia, worth gak?"

**Skill nanya balik (1 pertanyaan):**
> "Tujuan kamu apa — belajar, bangun portfolio, atau emang mau audience-nya gede?"

**Kamu jawab:** "Belajar sambil bangun portfolio, siapa tau kepake orang juga."

**Skill riset (pakai web search, bukan nebak):** cek newsletter AI berbahasa Indonesia yang udah ada, seberapa ramai, apa yang mereka gak cover.

**Output:**
> Verdict: **Build.** Ada beberapa newsletter AI Indonesia tapi kebanyakan cuma translate berita luar tanpa konteks lokal. Gap: newsletter yang jelasin dari basic (buat orang awam) sampai advanced, bukan cuma headline dump.

### Tahap 2 — `grilling`

**Kamu ketik:**
> "grilling — lanjut dari ideation tadi, mau nentuin desainnya"

**Skill nanya satu-satu, kasih rekomendasi tiap pertanyaan:**

> "Berapa sering terbit? Rekomendasi saya: mingguan — cukup sering buat relevan, gak terlalu berat buat konsisten dijalanin. Setuju atau ada pertimbangan lain?"

Kamu jawab, lanjut ke pertanyaan berikutnya — sumber berita, tone bahasa, siapa yang nulis (kamu manual atau otomatis), platform distribusi (email? Telegram?). Selesai kalau semua keputusan itu udah eksplisit dan kamu bisa jelasin rencana lengkapnya tanpa "eh nanti dipikirin lagi."

**Output:** ringkasan keputusan — misal: mingguan, sumber dari 10 RSS/blog terkurasi, tone santai tanpa buzzword, proses semi-otomatis (draft otomatis, kamu edit manual), distribusi via email.

### Tahap 3 — Cek: butuh `steelman`/`pre-mortem`?

Ini project pribadi, gagal pun cuma rugi waktu, bukan uang atau reputasi besar. **Skip.** Langsung ke tahap eksekusi.

*(Kalau ini project taruhannya besar — misal Gemastik — di sinilah kamu jalanin `pre-mortem` buat nemu risiko sebelum submit, atau `steelman` buat mastiin ide kamu tahan uji pas ditanya juri.)*

### Tahap 4 — `fable-prompt`

**Kamu ketik:**
> "fable-prompt — translate hasil grilling tadi"

**Skill nanya balik cuma kalau ada yang bolong** (goal terlalu vague, constraint gak jelas). Kalau lengkap, langsung assemble:

```
Goal: Bangun draft newsletter mingguan otomatis soal AI untuk
audience Indonesia, dari 10 sumber RSS terkurasi.

Constraints:
- Terbit mingguan, bukan harian
- Tone santai, tanpa buzzword ("revolutionary", "game-changing")
- Proses semi-otomatis: draft otomatis, editing final tetap manual
- Distribusi via email

Feedback signal:
- Draft mencakup minimal 5 headline dengan ringkasan 2 kalimat
- Tidak ada klaim tanpa sumber yang jelas
- Bahasa dicek: nol buzzword dari daftar terlarang

Stop condition: draft mingguan siap direview manusia, dengan
draft baru tersedia tiap Senin pagi. Max 3 iterasi revisi
otomatis per edisi.
```

**Ini yang kamu paste ke Claude Code / Fable.** Selesai.

---

## Kesalahan umum (biar gak kejebak)

| Kesalahan | Kenapa salah | Fix |
|---|---|---|
| Langsung `fable-prompt` tanpa `ideation`/`grilling` | Prompt jadi rapi tapi ngerjain hal yang belum tentu perlu dikerjain | Selalu validasi masalahnya nyata dulu |
| Jalanin `steelman`+`pre-mortem` buat semua project, termasuk yang kecil | Buang waktu, overengineering proses | Cuma buat yang high-stakes |
| Skip `grilling`, langsung asumsi desain udah jelas | `fable-prompt` bakal ngarang constraint yang sebenarnya belum kamu putuskan | `fable-prompt` seharusnya nolak ngarang — kalau dia malah ngarang, itu bug, laporin |
| Nanya `decide` padahal belum ada opsi konkret | `decide` cuma buat milih dari opsi yang udah ada, bukan brainstorm opsi baru | Pakai `ideation` dulu buat munculin opsi |

## Cheat sheet — 1 baris tiap skill

```
ideation      -> "ideation — [ide kamu], worth gak?"
grilling      -> "grilling — [plan kamu]" atau "grilling — lanjut dari ideation tadi"
decide        -> "decide — [opsi A] vs [opsi B]"
steelman      -> "steelman — [rencana/keputusan kamu]"
pre-mortem    -> "pre-mortem — [rencana kamu]"
fable-prompt  -> "fable-prompt — translate hasil grilling/steelman tadi"
ask-fable     -> "ask-fable" (kalau gak yakin mulai dari mana)
```

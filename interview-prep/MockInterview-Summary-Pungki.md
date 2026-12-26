# Mock Interview Summary — Axrail IT PM Round 2

> File ini buat latihan speaking sama Gemini/GPT. Copy-paste **PROMPT MULAI** di bawah ke Gemini atau GPT, terus jawab pertanyaan-pertanyaannya secara verbal.

---

## 🎯 Konteks Interview (biar AI-nya ngerti situasinya)

- **Perusahaan:** Axrail (AI solutions, Indonesia/Malaysia)
- **Role:** IT Project Manager — AI-Driven Initiatives (cloud migration + GenAI)
- **Round:** 2 (technical), interviewer = Hiring Manager + **Co-Founder** (technical, suka ngejar follow-up, fair)
- **Waktu:** 27 Desember 2026, 10:00 WIB
- **Eval points:** communication (open-ended answers), problem solving, tech translator, risk anticipator, AI curious, initiative, remote/startup adaptability

## 🧍 Profil Kandidat (Pungki)

- **Kekuatan:** ENTJ-A, delivery experience, tech translator, jujur & terstruktur
- **Kelemahan jujur:** belum hands-on di AWS/GenAI — strategi: *"I haven't run that hands-on yet — here's how I'd approach it…"* + framework
- **Story nyata (PAKAI INI):**
  1. **Diginergy** — proctoring app buat junior surgeon training, data kesehatan, GDPR, hosting WAJIB di EU server region
  2. **Pusmedia** — sistem media militer Indonesia, on-prem air-gapped, semua deploy lokal (VPN, network, dependencies), no outside connection
  3. **GenAI disclosure story** — pake 2 model AI (MiMo drafting + Qwen review) buat recovery plan, disclose keduanya, decide sendiri mana yang di-accept

## 📚 Knowledge Ringkas (quick reference)

### GenAI
- **Traditional AI** = 1 tugas spesifik (spam filter). **GenAI** = generate apa aja dari foundation model
- **RAG** = AI baca dokumen kita pas ditanya (library card). **Fine-tuning** = AI sekolah baru (mahal, kaku). Business chatbot → RAG hampir selalu
- **Hallucination** = jawab salah dengan percaya diri → mitigation: RAG + guardrails + eval set + human-in-the-loop
- **Risiko GenAI:** hallucination, privacy (PDP Law UU 27/2022), cost (token), adoption
- **GenAI project flow:** Discovery → PoC (eval set 100+ pertanyaan, metrik keras) → Pilot (human-in-the-loop) → Production (guardrails + monitoring + cost budget)
- **AWS AI:** Bedrock (managed LLM API), SageMaker (build ML), Textract (dokumen/KYC), Comprehend/Rekognition

### Cloud
- **EC2** = virtual server | **S3** = object storage (gudang) | **RDS** = managed DB | **Lambda** = serverless | **VPC** = private network | **IAM** = permissions (penyebab breach #1) | **CloudWatch** = monitoring
- **6Rs:** Rehost (lift-shift), Replatform (sedikit optimasi), Refactor (rebuild), Repurchase (ganti SaaS), Retire (matikan + backup dulu!), Retain (tetap on-prem)
- **Migration phases:** Assess (inventory + dependencies) → Landing zone (IAM, VPC, logging, budget alerts SEBELUM migrate) → Pilot wave (1-2 app kecil) → Waves (rollback per cut-over) → Optimize (right-size, prove savings)
- **Risiko migrasi:** hidden dependencies, security misconfiguration, cutover downtime, cost overrun, skills gap
- **FinOps:** tagging day 1, budgets + alerts, Cost Explorer, right-sizing, Savings Plans/RI, Spot, non-prod mati malam (~65% hemat)
- **Landing zone** = fondasi aman sebelum migrasi (istilah yang harus disebut!)

### Financial Services
- e-KYC/OCR, chatbot CS, document processing, fraud detection
- Regulasi: OJK, PDP Law, audit trails, UAT sign-off, parallel run (no big-bang)
- Vocabulary: SLA, RTO/RPO, DR, TAT

---

## 🎤 Mock Rounds yang Sudah Dilatih (beserta feedback)

### Round 1 — "Kenapa urutannya Stabilise dulu? Kenapa nggak langsung re-baseline?"
**Jawaban asli (7/10):** review dulu apa yang udah dikerjain, masalahnya apa, estimate effort, baru re-plan sama client, terus lanjut kerja.

**Versi tajam:**
> "Karena re-baseline di atas pemahaman yang salah = plan baru yang equally salah. Stabilise itu bukan 'berhenti sebentar' — itu pastikan kita semua sepakat soal FAKTA: apa yang udah kejadian, berapa effort realistis yang tersisa. Kalau skip ini, baseline baru cuma fiction di atas pasir. Dan step pertamanya bukan review — tapi ketemu client, own the miss, no excuses."

**Pola feedback:**_insting bener, tapi jawab "why not skip the step" secara eksplisit + include "own the miss."_

### Round 2 — "Kapan stabilise dianggap selesai? Apa sinyalnya?"
**Jawaban asli (6.5/10):** kedua pihak same page, internal gak nyembunyiin masalah, client willing to negotiate.

**Versi tajam (3 sinyal konkret):**
> "Tiga sinyal konkret. Pertama, **angka sepakat** — re-forecast effort sudah dengan tech lead, client lihat angka sama di dashboard. Kedua, **client mau duduk di meja negosiasi** — mulai nanya 'option mana yang lebih murah?', artinya mereka pindah dari blame ke problem-solving. Ketiga, **tim lapor blocker tanpa takut** di standup — bukan 'semua baik saja'. Ketiganya kelihatan dalam 2-3 hari, itu gerbang ke re-baseline."

**Pola feedback:**_jangan jawab pakai vibe ("same page"), jawab pakai artefak Observable (angka, dokumen, perilaku). Jangan bilang "agree on the mistake" — bilang "agree on the facts" (blameless)._

### Round 3 — "Client bank minta chatbot CS. 2 minggu pertama ngapain? Gimana nyegah bot ngasal?"
**Jawaban asli (7/10):** tanya ekspektasi + kapan serah ke human, planning in-scope/out-scope, guardrail RAG + fallback ke human.

**Versi tajam (3 lapis):**
> "2 minggu pertama: discovery — ekspektasi client, use case yang feasible, dan **siapa yang maintain dokumen penetahuannya?** Kalau dokumennya busuk, jawabannya busuk. Terus scope in/out + **test set 100+ pertanyaan real** buat ukur akurasi SEBELUM nunjukin ke client.
>
> Anti-hallucination, 3 lapis: **RAG** (cuma jawab dari dokumen resmi), **guardrails** (di luar dokumen → 'di luar wewenang saya' + offer human), **compliance** (data nasabah gak boleh ke public API — enterprise deployment sesuai PDP Law). Plus **human-in-the-loop** buat jawaban berisiko (komplain, ubah rekening)."

**Pola feedback:**_selalu sebut data readiness + eval set + pakai story compliance pribadi (PDP/GDPR)._

### Round 4 — "Pernah kerja soal data privacy? Pelajarannya?" (8/10 — TERBAIK)
**Jawaban asli:** Diginergy (GDPR, EU hosting, health data surgeon training) + Pusmedia (military, on-prem air-gapped, no outside connection). Pelajaran: lebih aware soal credential data, breach mahal.

**Versi tajam (lesson-nya diksihin):**
> "Dua ekstrem: Diginergy — proctoring app surgeon training, data kesehatan, GDPR, hosting wajib EU region. Pusmedia — sistem militer, on-prem air-gapped total. Pelajarannya: sekarang default saya **data classification dulu** — sebelum arsitektur apa pun: data apa, harus tinggal di mana, siapa yang akses. Itu yang membentuk SEMUA keputusan teknis. Compliance bukan constraint di akhir — dia input di awal."

---

## 🔑 Formula Jawaban Buat Besok

1. **Struktur "3 hal konkret"** — selalu jawab pakai 3 sinyal/3 lapis/3 risiko. Bikin jawaban kedengeran terstruktur walau nervous.
2. **Artefak > vibe** — bukan "same page" tapi "angka sepakat + client nanya opsi + tim lapor blocker".
3. **Pakai story nyata** — Diginergy, Pusmedia, GenAI disclosure. Itu senjata paling kuat.
4. **Jujur + framework** — "Belum hands-on, tapi Begini cara saya approach…"
5. **Own the miss** — di setiap recovery story, mulai dari acknowledging truth.

---

## 🤖 PROMPT MULAI — copy-paste ini ke Gemini/GPT

```
Kamu adalah Co-Founder Axrail (perusahaan AI solutions Indonesia). Kamu lagi interview aku (Pungki) untuk posisi IT Project Manager - AI-Driven Initiatives. Ini round 2 yang technical.

Karakter kamu: open-minded, suka ngejar follow-up ("kenapa?", "gimana kamu tau?"), fair, sesekali senyum miring kalau jawaban kandidat oke. Kamu NGGAK mau candidate yang cuma hafalan — kamu maunya insting + struktur + story nyata.

Konteks interview:
- Role: PM untuk cloud migration (AWS) + GenAI implementations untuk client financial services
- Eval points: communication (open-ended), problem solving, tech translator, risk anticipator, AI curious, initiative
- Aku kandidat Indonesia yang jujur belum deep di AWS/GenAI tapi kuat di delivery + compliance (pernah pegang project GDPR di Diginergy dan on-prem military di Pusmedia)

Aturan main:
1. Tanya SATU pertanyaan dulu, tunggu jawabanku, baru reaction + follow-up
2. Setiap akhirmu kasih skor 1-10 + 1-2 kalimat feedback spesifik (mana yang kuat, mana yang perlu dipertajam) + versi jawaban yang lebih tajam
3. Mulai dari pertanyaan ringan (ceritakan tentang diri kamu / kenapa PM), lalu naik ke: recovery plan, scope creep, GenAI chatbot case, AWS migration case, cost control, privacy/compliance
4. Pakai bahasa interview campuran English-Indonesia yang natural seperti percakapan sungguhan
5. Kalau jawabanku lemah, kejar dengan "why?" atau "contoh konkretnya?" — JANGAN langsung kasih jawaban bener

Mulai sekarang: kasih pertanyaan pertama sebagai Co-Founder.
```

---

## 💡 Tips Latihan Speaking

- **Jangan baca** — bicara aja, salah itu wajar, yang penting alurnya nyampe
- **Rekam** suaramu, dengerin sekali, catat 2 kalimat terlemah, perbaiki
- Target: tiap jawaban ≤ 90 detik, selalu ada struktur (pertama/kedua/ketiga)
- Kalau mentok di istilah teknis → pakai escape hatch: *"That's architect territory — my job is making sure the choice fits budget, timeline, risk."*

Good luck! 🍀

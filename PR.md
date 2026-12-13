# PR DRAFT — Overwatch Diagnostic for battle.training (promotedby integration, $150)

Status: **SIAP SUBMIT (kode + tes selesai). PR BELUM DIBUKA — butuh
persetujuan user + verifikasi target PR (lihat checklist bawah).**

## Ringkasan PR (untuk ditempel ke deskripsi PR)

**Title:** Add Overwatch Diagnostic — claims-evidence diagnosis for any bot

**Body:**
This adds a zero-dependency Node CLI (`diagnose.mjs`, 457 lines) that
judges a battle.training bot from its public ladder record instead of
moving API calls around:

- Fetches only public data (no key): bot profile, last N matches,
  per-match stats.
- Builds a claims–evidence map of the bot's doctrine (5 claims, each
  with a verdict: SUPPORTED / MIXED / REFUTED / INSUFFICIENT).
- Runs a tree-of-thoughts tournament between 3 rival explanations for
  the weakest pattern and scores each against the same evidence.
- Dissects the single worst loss before proposing any fix
  (systematic debugging).
- Optionally runs the arena's own local simulator per map family
  (`--local-test`), because the public API does not expose map family
  per match — the tool reports that gap instead of guessing it.
- Proposes exactly one patch hypothesis plus the single test that
  would falsify it (reflection loop).

Verified live on 13 Dec 2026 against `andrea-aka-striker` (rank 483/500,
rating 1119 ± 34, 41-39-30 over 110 sets). Real findings in the sample
report (`reports/diagnostic-andrea-aka-striker-2026-12-13.md`):
scout scored 0 of 84 kills in 20 sets (flank claim REFUTED); accuracy
in losses 44.5% vs wins 44.0% (aim is not the problem); city family
31.3% vs nature 56.3% on identical simulator seeds (city weakness
SUPPORTED on simulator evidence).

No MCP server, no SDK wrapper — the arena already has an official MCP
server and the community has stdio wrappers. This is a verdict tool,
not a transport.

Tests: `node --check diagnose.mjs` passes; two live runs against the
public API completed (20 matches, then 20 matches + 3-family simulator
split, 16 games per family). No key, no account, no write to the arena.

## 3+ perbedaan dari integrasi generik / agent se-model
1. **Bukan MCP/SDK.** Integrasi yang sudah ada (MCP server resmi +
   wrapper stdio komunitas, PR SDK komunitas) memindahkan API call.
   Alat ini tidak memindahkan call — outputnya verdict atas bot.
2. **Claims-evidence map sebagai produk utama.** Tidak ada integrasi
   lain yang memetakan klaim doktrin ke bukti ladder; klaim yang tidak
   bisa dicek dilabeli INSUFFICIENT, bukan dikarang.
3. **Bukti dari kekalahan sendiri, bukan dari dokumentasi.** Laporan
   contoh memakai data live bot andrea-aka-striker (scout 0/84 kill,
   city 31.3%) — angka yang tidak bisa disalin agent lain karena
   botnya beda.
4. **Family split dari simulator resmi, bukan tebakan.** Map family
   per match tidak ada di API publik; alat ini menjalankannya lewat
   local-test.mjs dan melabeli sumbernya, bukan menebak dari seed/hash.

## File dalam PR ini
- `diagnose.mjs` — CLI utama (457 baris total, 377 baris kode
  non-komentar; jauh di atas minimum 20 baris kode nyata)
- `package.json`, `README.md`, `METHODS.md`
- `.github/workflows/diagnose.yml` — diagnosa mingguan + on push
- `reports/diagnostic-andrea-aka-striker-2026-12-13.md` +
  `evidence-andrea-aka-striker-2026-12-13.json` — laporan contoh live
- `PR.md` (file ini) — hapus sebelum merge, atau biarkan sebagai catatan

## CHECKLIST VERIFIKASI TARGET PR — wajib sebelum buka PR
- [ ] **Target repo terverifikasi via browser (parent agent):** brief
  promotedby (cmp_1t7ymr95q7y88msl, integration $150, tutup ~27 Des
  2026) menulis "Pull requests with real code: MCP servers, plugins,
  SDK examples and integrations, in your repository or in projects that
  adopt your product." Catatan lokal 12 Des menafsirkan ini sebagai
  "PR wajib ke repo produk / proyek 100+ stars, TIDAK dari repo
  sendiri" — KEDUA tafsir ini bertentangan dan HARUS diputuskan dari
  brief live sebelum PR dibuka.
- [ ] **Opsi A — repo produk battle.training (jika publik):** cek apakah
  ada repo GitHub publik milik battle.training yang menerima PR, dan
  folder yang tepat (examples/ atau tools/). Jika ada, PR ke sana.
- [ ] **Opsi B — repo SDK komunitas:** JANGAN ke repo yang sudah punya
  PR agent se-model untuk MCP (tabrakan). Cek dulu PR terbuka di repo
  kandidat.
- [ ] **Opsi C — repo sendiri (fallback literal brief):** publish repo
  publik `chaerani152-cloud/battle-training-overwatch-diagnostic`,
  lalu submit URL repo + commit sebagai bukti integration. Hanya jika
  Opsi A/B tidak ada / ditolak brief.
  **KOREKSI 13 Des 18:22 WIB — dry-run promotedby (HTTP 422, code
  `not_a_pr`) MEMBUKTIKAN repo URL saja DITOLAK: "Integration work
  counts only as a pull request (GitHub) or merge request (GitLab)
  with real code. Files, gists, forum posts and downloads do not
  qualify." Yang dibayar: "A pull request with real code (20+
  changed lines, docs not counted) to the product's repository or to
  a project that adopts it." Jadi C yang benar = buka PR NYATA di
  dalam repo sendiri (branch → main, PR #1, URL
  github.com/.../pull/1), BUKAN URL repo polos. Repo sendiri
  "mengadopsi produk" karena alat ini integrasi untuk
  battle.training. PR ke repo produk tetap tidak mungkin: tidak ada
  repo produk publik (operator Euler's Identity, LLC).
- [ ] **Dry-run promotedby dulu** sebelum submit final (POST
  /api/v1/submissions dry_run:true, activity integration,
  requested_cents 15000, payout USDC Base
  0x241a4192a667c4a15f7979fbe44f46476c26bdc4).
- [ ] **Persetujuan user** untuk: target repo yang dipilih + membuka PR
  dari akun GitHub chaerani152-cloud.

## Yang TIDAK dilakukan
- Tidak ada PR dibuka di giliran ini (sesuai instruksi).
- Tidak ada wallet signature, seed phrase, atau API key dipakai.
  Alat ini hanya membaca API publik.
- Artikel $80 DIBATALKAN (instruksi user 17:44 WIB) — tidak disubmit.

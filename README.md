# Token Radar

Cek saldo dompet EVM (Ethereum, BSC, Base) dan Solana, deteksi token scam/dust,
dan tanya AI — gratis, read-only, tanpa koneksi dompet, tanpa API key.

## Cara pakai

Buka `index.html` di browser (bisa langsung dari file, atau lewat hosting statis apa pun),
tempel alamat dompet `0x…` (EVM) atau alamat Solana (base58, 32–44 karakter),
klik **Cek Dompet**. Aplikasi mendeteksi jenis alamat otomatis dari formatnya.
Tidak ada build step, tidak ada server.

## Yang ditampilkan

1. **Saldo per chain** — native + token ERC-20 di Ethereum, BSC, dan Base, dengan nilai
   USD kalau ada harga pasar (CoinGecko). Dompet kosong ditampilkan sebagai 0 / "tidak ada token".
   **Solana**: saldo SOL (lamports → SOL, 9 desimal) + token SPL dari kedua program token
   (SPL Token dan Token-2022), dengan nilai USD kalau ada harga pasar. Total Solana masuk
   ke total estimasi dan ke ringkasan yang dikirim ke AI chat.
2. **Deteksi scam/dust** — token yang nama/simbolnya mengandung kata pancingan
   ("claim", alamat situs seperti `.net`/`.com`/`.xyz`, "reward", "airdrop", dll.)
   ditandai **SCAM / DUST** dengan peringatan "Jangan diklik / jangan kunjungi",
   dan **tidak pernah** dirender sebagai link.
3. **Cek airdrop** — aplikasi ini *tidak* mengklaim bisa memastikan kelayakan airdrop.
   Yang ditampilkan hanya tautan ke portal resmi (checkdrop.xyz, earndrop.io) dengan
   catatan bahwa kelayakan harus dicek di sana.
4. **Tanya AI (bahasa Indonesia)** — memakai Pollinations AI gratis (tanpa kunci).
   Kalau Pollinations tidak terjangkau / batas gratisnya tercapai, jawaban otomatis
   memakai ringkasan bawaan dari data dompet — dan label di UI berubah jujur
   antara "AI live" dan "Ringkasan bawaan".

## Sumber data (semua publik & gratis, dipanggil dari browser pengguna)

| Kebutuhan | Endpoint |
|---|---|
| Token + saldo native Ethereum | Blockscout `eth.blockscout.com/api` (tanpa key) |
| Token + saldo native BSC | RPC publik `bsc-dataseed.binance.org` langsung (Blockscout BSC mati — selalu 404 "default backend", terverifikasi 30 Nov 2026): eth_getBalance + balanceOf untuk token kurasi: MDOM, USDT, BUSD, CAKE, WBNB, USDC, BTCB, ETH |
| Token + saldo native Base | Blockscout `base.blockscout.com/api`, fallback RPC publik `mainnet.base.org` (token kurasi: WETH, USDC, DAI, cbETH) |
| Harga | CoinGecko public API tanpa key (`simple/price` + `simple/token_price`) |
| Harga SOL | CoinGecko `simple/price?ids=…solana` (bagian dari panggilan harga native yang sama) |
| Saldo SOL | RPC Solana `getBalance` — `api.mainnet-beta.solana.com`, fallback `solana.publicnode.com`, masing-masing dicoba ulang 3x (backoff) |
| Token SPL | RPC Solana `getTokenAccountsByOwner` (program SPL Token + Token-2022, `encoding: jsonParsed`), lalu metadata per mint dari CoinGecko `coins/solana/contract/<mint>` (nama + simbol) dan harga batch `simple/token_price/solana` |
| AI chat | Pollinations `text.pollinations.ai` (tanpa key, batas ~1 balasan/45 detik per IP) |

**Solana: batas laju (rate limit) dan fallback.** RPC publik Solana membatasi laju —
mainnet-beta mengembalikan HTTP 429 kalau dipanggil beruntun. Karena itu semua
panggilan Solana dibuat **sekuensial dengan jeda** (bukan paralel): `getBalance`,
lalu `getTokenAccountsByOwner` per program, lalu metadata per mint, lalu satu
panggilan harga batch. Setiap panggilan RPC yang gagal/429 dicoba ulang sampai
3x dengan backoff (700ms, 1.500ms) sebelum pindah ke RPC berikut, dan daftar RPC
untuk `getBalance` ada dua: `api.mainnet-beta.solana.com`,
`solana.publicnode.com`. **v2 (1 Des 2026):** `ssc-dao.genesysgo.net` dihapus
(mati total — timeout 15 dtk); `getTokenAccountsByOwner` hanya memakai
`api.mainnet-beta.solana.com` (publicnode memblokir method itu, HTTP 403) dengan
timeout 8 dtk supaya gagal-cepat — v1 menggantung >90 dtk karena RPC mati
dicoba 15 dtk × 3 × 2 putaran × 2 program. Tidak ada fallback data SPL gratis
yang berfungsi (diuji 1 Des: SolanaFM 502, Solscan diblokir Cloudflare,
dRPC/ExtrNode/Step tidak terjangkau), jadi kalau mainnet-beta membatasi laju
dari jaringan pengunjung, peringatan SPL masih bisa muncul. Kalau satu program token gagal, dicoba ulang sekali
setelah jeda sebelum dinyatakan gagal. Kalau semua RPC gagal, aplikasi
menampilkan pesan jujur "RPC Solana sedang sibuk, coba lagi sebentar" — bukan
saldo 0 palsu. Token SPL
yang mint-nya tidak ada di CoinGecko ditampilkan sebagai mint singkat (4 karakter
awal + … + 4 akhir) tanpa nilai USD. Jupiter tidak dipakai (tidak terjangkau dari
lingkungan pengujian ini).

Catatan jujur: Blockscout BSC mati total (selalu 404) sehingga BSC langsung memakai
RPC kurasi — token di luar daftar kurasi tidak akan terlihat di BSC. Blockscout Base
kadang diblokir Cloudflare — di situlah fallback RPC bekerja. CoinGecko tidak punya
harga untuk token kecil (mis. MDOM) — token seperti itu ditampilkan tanpa nilai USD.

## Privasi

Read-only by design: tidak ada tombol koneksi dompet, tidak ada kolom seed phrase,
tidak ada yang dikirim kecuali alamat dompet ke API publik di atas. Tidak ada
pelacakan, tidak ada data yang disimpan di server (tidak ada server).

## Verifikasi lokal (30 Nov 2026)

Diuji dengan server lokal + stock Chrome for Testing + Playwright. Dompet
`0xe8c0840acc6e4f4627a28cac8071c27262f7202a` menampilkan 20 MDOM + 0,000503 BNB
di BSC, 5 MDOM + ~0,000076 ETH di Ethereum, dan token `claim rewards on
mantracoin.net` ditandai SCAM (bukan link). Tiga dompet lain dimuat tanpa error.
Pollinations terverifikasi live lewat curl (balasan bahasa Indonesia yang masuk akal),
dengan batas 1 balasan/45 detik per IP.

### Solana (30 Nov 2026)

- Tiga dompet Solana terverifikasi **langsung dari endpoint publik** (Node/curl,
  bentuk request persis seperti yang dikirim aplikasi): `3ktqTNhRx5LBF2MxsiGao25hiiXFf3dx9TkP2dA6FZiu`,
  `Hbf5TN6VCyeRskFazKCctVTwXAFAqFa3ENybVssWn3C7`, dan
  `E9bfaCQ6J8mz5TY6nnMTDAcrP3eWui9SVc7G4AQggFPR` — ketiganya **kosong di chain**
  (0 SOL, 0 token SPL di kedua program), jadi tampilan kosong di aplikasi adalah
  hasil yang benar, bukan kegagalan. Harga SOL saat pengecekan: $71,41 (CoinGecko).
- **Batas lingkungan pengujian:** Chrome di VM ini tidak bisa menjangkau internet
  publik (proxy tunnel gagal untuk semua build Chrome), jadi pengecekan live di
  browser memakai intersepsi request (Playwright route) dengan payload berbentuk
  sama seperti aslinya — bukan data live. Panggilan live yang sebenarnya
  diverifikasi dari Node/curl di atas.
- **Tampilan SPL diverifikasi lewat intersepsi** (bukan live, karena ketiga dompet
  yang diketahui kosong): satu akun USDC asli (12,5 USDC, harga CoinGecko $0,99961)
  + satu token bernama scam ("Claim Rewards on solana-free.xyz") — keduanya tampil
  benar: USDC dengan nilai USD, token scam ditandai SCAM / DUST dengan peringatan
  "Jangan diklik" dan 0 link. Total contoh: $48,30 (0,5 SOL + USDC + token scam).
- Regresi EVM di browser (payload intersepsi bentuk v1): `0xe8c0…202a` tetap
  menampilkan 5 MDOM di Ethereum, 20 MDOM di BSC, dan token scam ditandai.
  Data live-nya juga dicek ulang dari endpoint asli dan masih cocok.
- 0 console error, tidak ada overflow horizontal di lebar 390px, dan jawaban
  AI bawaan (fallback) untuk pertanyaan Solana sudah benar — label jujur
  "Ringkasan bawaan" saat Pollinations tidak terjangkau.

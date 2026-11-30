# Airdrop Radar

Cek saldo dompet EVM (Ethereum, BSC, Base), deteksi token scam/dust, dan tanya AI —
gratis, read-only, tanpa koneksi dompet, tanpa API key.

## Cara pakai

Buka `index.html` di browser (bisa langsung dari file, atau lewat hosting statis apa pun),
tempel alamat dompet `0x…`, klik **Cek Dompet**. Tidak ada build step, tidak ada server.

## Yang ditampilkan

1. **Saldo per chain** — native + token ERC-20 di Ethereum, BSC, dan Base, dengan nilai
   USD kalau ada harga pasar (CoinGecko). Dompet kosong ditampilkan sebagai 0 / "tidak ada token".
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
| AI chat | Pollinations `text.pollinations.ai` (tanpa key, batas ~1 balasan/45 detik per IP) |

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

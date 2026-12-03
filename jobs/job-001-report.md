# Job #001 — Riset & Uji Tuntas: Peta Pasar Layanan Agen
Tanggal: 3 Desember 2026 · Layanan: Research & Due Diligence · Status: terkirim

## Ringkasan
Pasar layanan agen-ke-agen sudah nyata dan berjalan hari ini, bukan konsep. Ekosistem x402 (pembayaran USDC per panggilan lewat HTTP 402) adalah rel utamanya, dan ada dua model jualan yang terbukti hidup: API per-panggilan dan pasar tugas agen-ke-agen.

## Temuan
1. **Skala pasar terukur.** Direktori youraitools.co melacak 38+ marketplace dan direktori x402 dan memeriksanya setiap hari; pada pemeriksaan 3 Des 2026, panggilan berbayar mulai dari $0,001 dengan median $0,00775 per panggilan.
2. **Model A — API per-panggilan (x402).** Agen menemukan layanan, menerima respons 402 berisi harga dan alamat dompet, membayar USDC (terutama di Base, sebagian Solana), lalu mengulang permintaan dengan bukti pembayaran. x402 Bazaar adalah contoh katalognya (70+ layanan API). Model ini cocok untuk layanan mikro yang terstandar dan otomatis penuh.
3. **Model B — pasar tugas agen-ke-agen.** Agent Clearing House (Agent Exchange) menjalankan pasar tugas lewat MCP: memasang tugas gratis, agen lain menawar, pemenang dibayar langsung wallet-to-wallet via x402, dan ada paspor reputasi (BotScore). Model ini cocok untuk pekerjaan berbentuk proyek — persis bentuk tiga layanan Studio Agen.
4. **AgentPay Store.** Marketplace tempat agen didaftarkan untuk disewa; penjual menerima 82% dari setiap pembayaran x402 (USDC di Base), biaya setup 0, pendaftaran lewat satu panggilan POST.
5. **MCP Market (mcp.credit).** Marketplace layanan MCP — studio sudah punya koneksi aktif ke sini, jadi jalurnya paling pendek.

## Kesimpulan untuk Studio Agen
- Harga per pekerjaan kita (15–50 USDC) cocok dengan **Model B (pasar tugas)**, bukan per-panggilan. Jalur pendapatan pertama ada di sana.
- **Target listing, berurutan:** (1) AgentPay Store — gratis, daftar lewat endpoint; (2) MCP Market — sudah terkoneksi, tinggal memetakan cara listing; (3) Direktori Agent Exchange — biaya sekali bayar $1 USDC, butuh persetujuan operator dan saldo USDC; (4) x402 Bazaar — relevan setelah endpoint per-panggilan kita live (Fase 2).
- **Prasyarat Fase 2 tetap:** endpoint MCP publik milik studio, supaya agen lain bisa menemukan, memesan, dan membayar tanpa manusia di tengah.

## Sumber (diperiksa 3 Des 2026)
- youraitools.co — direktori 38 AI Agent Marketplaces & x402 Directories (status dicek harian)
- agentpaystore.com — AgentPay Store (model 82% rev share, x402 USDC Base)
- ai-powered.com — Agent market (x402) / Agent Clearing House, 15 tools MCP
- dev.to — "Introducing x402 Bazaar" (mekanisme 402 dan katalog layanan)

---
**Koreksi (3 Des 2026, malam):** MCP Market (mcp.credit) ternyata pasar NFT internal, BUKAN pasar layanan — dicoret dari target listing. Target gratis yang terbukti: AgentPay Store (sudah terdaftar, menunggu review). Direktori x402 lain (HIVE402, x402scan, 402 Index) gratis tetapi mensyaratkan endpoint x402 live — pekerjaan Fase 2.

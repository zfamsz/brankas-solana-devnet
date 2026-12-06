# Panduan Brankas Solana Devnet (Versi Template — Tanpa Alamat)

> Panduan ini versi template dari panduan brankas famsz. Bahasanya santai,
> langkah-demi-langkah, untuk orang yang lagi belajar koding dari HP.
>
> **Versi ini TIDAK berisi alamat apa pun.** Semua alamat diganti
> placeholder `<...>` — isi dengan alamat kamu sendiri waktu eksekusi.
> Tidak ada alamat yang ditampilkan atau dicetak saat kode dijalankan.
> Panduan pribadi famsz (dengan alamat asli + bukti transaksi) tetap ada
> di file aslinya.

## 1. Apa yang dibangun

Program brankas (vault) Solana di **devnet** (bukan mainnet — semua SOL di
sini palsu, tidak ada nilainya, cuma buat belajar).

- **Program id:** `<PROGRAM_ID>`
- **Alamat brankas (PDA):** `<ALAMAT_BRANKAS>`
- **Authority brankas:** `<WALLET_AUTHORITY>` (wallet testnet Solana kamu)
- **Jaringan:** devnet (`https://api.devnet.solana.com`)

Cara kerjanya gampang: brankas itu akun yang "dipegang" program, bukan
dipegang private key. Alamat brankas (PDA) dihitung dari program + authority,
jadi cuma ada satu brankas untuk tiap authority. Isi brankas cuma bisa
diambil sama authority-nya.

Program ini punya 3 perintah (instruction):

| No | Perintah | Artinya | Siapa yang boleh |
|----|----------|---------|------------------|
| 0 | Initialize | Bikin akun brankas | Siapa saja (yang bayar rent), authority dicatat |
| 1 | Deposit | Masukin SOL ke brankas | Siapa saja |
| 2 | Withdraw | Ambil SOL dari brankas | **Hanya authority** (`<WALLET_AUTHORITY>`) |

Aturan keamanan di dalam program:

- Withdraw dicek: yang manggil HARUS authority yang tercatat. Bukan
  authority = transaksi ditolak.
- Brankas harus menyisakan saldo minimum rent (0,00089088 SOL) supaya akun
  tetap hidup. Jadi tidak bisa dikuras sampai nol.
- Deposit boleh dari siapa saja — tapi yang bisa ambil tetap cuma authority.

## 2. Dua macam authority (jangan ketuker)

- **Upgrade authority program:** yang bisa ganti kode program, atau nutup
  program. Awalnya keypair deployer, setelah deploy dipindah ke
  `<WALLET_AUTHORITY>`. Jadi program ini sepenuhnya milik kamu.
- **Authority brankas:** yang boleh withdraw isi brankas. Ini
  `<WALLET_AUTHORITY>` dari awal. Beda sama upgrade authority, tapi di
  sini keduanya sama-sama `<WALLET_AUTHORITY>` — jadi kamu yang pegang
  kendali penuh.

## 3. Cara pakai dari HP (Phantom + Solana Playground)

Phantom saja tidak bisa manggil program sembarangan, jadi pakai
**Solana Playground** (`beta.solpg.io`) di browser HP. Caranya:

1. Di HP, buka browser, pergi ke `beta.solpg.io`.
2. Di Playground, ganti jaringan ke **Devnet** (pojok kiri bawah, pilih
   Devnet).
3. Hubungkan wallet: klik tombol wallet, pilih **Phantom**. Pastikan
   Phantom dalam mode **Devnet** (Settings > Developer Settings >
   Testnet Mode / ganti jaringan ke Devnet). Wallet yang terhubung harus
   `<WALLET_AUTHORITY>` (wallet testnet kamu).
4. Minta SOL devnet gratis kalau saldo habis: di Playground ada tombol
   airdrop, atau pakai `https://faucet.solana.com` (masukkan alamat
   `<WALLET_AUTHORITY>`).
5. Buka tab **Client** di Playground, tempel kode di bawah ini, isi
   placeholder-nya dengan alamat kamu, ganti jumlahnya sesuai kebutuhan,
   lalu jalankan.

### Kode client (tempel di Playground)

```typescript
import {
  Connection,
  PublicKey,
  Transaction,
  TransactionInstruction,
  SystemProgram,
} from "@solana/web3.js";

// --- alamat-alamat (ISI DENGAN PUNYAMU SENDIRI) ---
const PROGRAM_ID = new PublicKey("<PROGRAM_ID>");
const AUTHORITY = new PublicKey("<WALLET_AUTHORITY>");

// --- koneksi devnet + wallet yang terhubung di Playground ---
const connection = new Connection("https://api.devnet.solana.com", "confirmed");
const wallet = pg.wallet; // wallet Phantom yang terhubung

// --- alamat brankas (PDA, dihitung dari program + authority) ---
// alamat tidak ditampilkan saat kode dijalankan
const [vaultPda] = PublicKey.findProgramAddressSync(
  [Buffer.from("vault"), AUTHORITY.toBuffer()],
  PROGRAM_ID
);

// --- DEPOSIT 0,1 SOL (ganti jumlahnya kalau mau) ---
async function deposit(lamports: number) {
  const data = Buffer.alloc(9);
  data[0] = 1; // instruction Deposit
  data.writeBigUInt64LE(BigInt(lamports), 1);
  const ix = new TransactionInstruction({
    programId: PROGRAM_ID,
    keys: [
      { pubkey: vaultPda, isSigner: false, isWritable: true },
      { pubkey: wallet.publicKey, isSigner: true, isWritable: true },
      { pubkey: SystemProgram.programId, isSigner: false, isWritable: false },
    ],
    data,
  });
  const tx = new Transaction().add(ix);
  const sig = await wallet.sendTransaction(tx, connection);
  console.log("Deposit terkirim");
}

// --- WITHDRAW 0,05 SOL (hanya authority yang bisa) ---
async function withdraw(lamports: number) {
  const data = Buffer.alloc(9);
  data[0] = 2; // instruction Withdraw
  data.writeBigUInt64LE(BigInt(lamports), 1);
  const ix = new TransactionInstruction({
    programId: PROGRAM_ID,
    keys: [
      { pubkey: vaultPda, isSigner: false, isWritable: true },
      { pubkey: wallet.publicKey, isSigner: true, isWritable: true },
    ],
    data,
  });
  const tx = new Transaction().add(ix);
  const sig = await wallet.sendTransaction(tx, connection);
  console.log("Withdraw terkirim");
}

// --- contoh pakai ---
// await deposit(100_000_000);   // 0,1 SOL (1 SOL = 1.000.000.000 lamports)
// await withdraw(50_000_000);   // 0,05 SOL
```

Catatan:

- 1 SOL = 1.000.000.000 lamports. Jadi 0,1 SOL = 100.000.000 lamports.
- Deposit boleh dari wallet mana saja, tapi withdraw HARUS dari wallet
  `<WALLET_AUTHORITY>` (authority). Kalau pakai wallet lain, transaksi
  ditolak program.
- Brankas selalu menyisakan 0,00089088 SOL (rent). Kalau mau ambil
  "semua", ambil saldo brankas dikurangi 0,00089088 SOL.
- Kode di atas tidak mencetak alamat apa pun saat dijalankan.

## 4. Cara cek brankas (tanpa transaksi)

- Buka Solana Explorer devnet: `https://explorer.solana.com/?cluster=devnet`
- Cari alamat brankas kamu — kelihatan saldo, pemilik (owner = program
  id kamu), dan riwayat transaksi.
- Cari program id kamu untuk lihat programnya (executable, upgrade
  authority = wallet authority kamu setelah dipindah).

## 5. Catatan keamanan (penting)

- **Devnet saja.** Semua SOL di sini tidak ada nilainya. Jangan pernah
  kirim SOL asli (mainnet) ke alamat brankas/program ini.
- **Jangan pernah kasih seed phrase / private key ke siapa pun** — termasuk
  ke saya. Withdraw cuma butuh tanda tangan dari wallet Phantom kamu
  sendiri.
- Kalau ada yang minta seed phrase dengan alasan "bantu brankas", itu
  penipuan.
- Program ini sudah diuji end-to-end di devnet (brankas uji): deposit 0,1
  SOL oleh authority berhasil, withdraw 0,05 SOL oleh authority berhasil,
  dan withdraw oleh bukan authority DITOLAK program (log: "Bukan
  authority brankas ini") dengan saldo brankas tidak berubah. Yang belum
  dites: withdraw dari brankas ASLI — butuh tanda tangan wallet authority
  (kamu sendiri), silakan dicoba mengikuti langkah di panduan ini.

## 6. Kalau transaksi gagal

- **"Bukan authority" / transaksi ditolak:** pastikan wallet yang terhubung
  adalah `<WALLET_AUTHORITY>` (authority). Withdraw dari wallet lain
  pasti ditolak.
- **Saldo tidak cukup:** brankas harus menyisakan 0,00089088 SOL. Kurangi
  jumlah withdraw.
- **Saldo SOL devnet habis:** minta airdrop lagi di Playground atau
  `https://faucet.solana.com`.
- **Program belum ketemu / akun tidak ada:** pastikan jaringan di Phantom
  dan Playground sama-sama **Devnet**, bukan Mainnet.

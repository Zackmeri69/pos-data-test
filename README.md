# Deploy Netlify — Sistem Laporan Pos Malaysia

Folder ini siap untuk dihoskan. Kandungan:

```
netlify-deploy/
├── index.html      ← aplikasi (salinan fail utama, dengan config.js disambung)
├── config.js       ← isi config Firebase anda di sini
├── netlify.toml    ← tetapan deploy
└── README.md
```

## 1. Sediakan Firebase (untuk simpanan rekod Auto-Save + log masuk e-mel)

1. Buka <https://console.firebase.google.com> → **Add project** (nama bebas).
2. **Build → Authentication → Sign-in method** → aktifkan **Email/Password**
   (bukan Anonymous).
3. **Build → Firestore Database → Create database** (pilih lokasi, mod production).
4. **Project settings (⚙) → Your apps → Web app (`</>`)** → salin objek `firebaseConfig`.
5. Buka `config.js` dan tampal nilai tersebut (ganti semua `ISI_...`).
   Kedua-dua format diterima:
   - `window.POS_FIREBASE_CONFIG = { … };` (disyorkan), atau
   - tampalan mentah `const firebaseConfig = { … };` — `index.html` mempunyai
     jambatan kecil yang menyalinnya ke `window.POS_FIREBASE_CONFIG`.
6. Selepas deploy, buka laman dan klik **"Daftar akaun baharu"** untuk mencipta
   akaun pertama. Untuk menambah staf lain: sama ada mereka daftar sendiri, atau
   anda tambah di **Authentication → Users → Add user**.
7. Jika guna domain sendiri (bukan `*.netlify.app`), tambah domain itu di
   **Authentication → Settings → Authorized domains**.

### Peraturan keselamatan Firestore (wajib)

Di **Firestore → Rules**, guna peraturan ini supaya setiap pengguna hanya boleh
membaca/menulis rekod sendiri:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/users/{userId}/pos_reports/{docId} {
      allow read, write: if request.auth != null
                         && request.auth.uid == userId;
    }
    match /artifacts/{appId}/config/access_code {
      allow read: if true;   // dibaca juga oleh pengguna tanpa log masuk
      allow write: if request.auth != null
                   && request.auth.token.email == 'zackmeri69@gmail.com';
    }
    match /artifacts/{appId}/config/lists {
      allow read: if true;   // semua pelayar menerima senarai terkini
      allow write: if request.auth != null;   // pengguna yang log masuk (dengan kod akses)
    }
  }
}
```

## 2. Deploy

**Cara paling pantas (drag & drop)**

1. Buka <https://app.netlify.com/drop>.
2. Seret folder `netlify-deploy` ke halaman itu.
3. Dapat URL seperti `https://nama-rawak.netlify.app` — siap.

**Cara Git**

1. Commit folder ini ke repo GitHub.
2. Netlify → **Add new site → Import from Git**.
3. Build command: *(kosongkan)*, Publish directory: `netlify-deploy`.

## 3. Semak selepas deploy

- **Nama Cawangan / Hub** diisi lalai **DC SEMENYIH** semasa aplikasi dibuka (dan selepas **Set Semula**). Ia masih boleh ditukar melalui dropdown atau ditaip secara manual.
- Halaman akan memaparkan **borang "Log Masuk"**. Daftar akaun, kemudian log masuk.
- Jika anda memilih **"Teruskan tanpa log masuk"**, butang **Log Masuk** akan
  kekal kelihatan di kanan atas header untuk membuka semula borang log masuk
  pada bila-bila masa (panel senarai tidak boleh dibuka dalam mod ini).
- Selepas log masuk, lencana di bahagian "Pratonton Laporan" mesti menunjukkan
  **"Auto-Save Aktif"**, dan e-mel anda muncul di kanan atas header (dengan
  butang **Log Keluar**).
- Isi data, tukar tarikh → rekod sepatutnya muncul dalam jadual "Rekod Data
  Tarikh Sebelum".
- Log masuk dengan akaun yang sama pada telefon/komputer lain → rekod yang sama
  akan muncul (disegerak secara langsung).

### Mod Sabtu/Ahad (automatik)

Jika **TARIKH LAPORAN** jatuh pada hari **Sabtu atau Ahad**, aplikasi bertukar
secara automatik:

- **OUTSCAN PPL** = jumlah kehadiran PPL + jumlah **OUTSOURCE/INSOURCE PSM**
  (dicampur).
- Medan **OUTSOURCE/INSOURCE PSM** dipaparkan sebagai **0** kerana jumlahnya
  sudah dipindahkan (pecahan melplus tidak dipaparkan).
- **SIP NORMAL** kekal sama jumlahnya (PSM hanya berpindah ke OUTSCAN PPL).
- **Backlog MelPlus / HighRisk / Bulky**: peraturan biasa kekal, dengan
  **tambahan** — status yang mengandungi `Arrival` turut dikira **jika Tracking
  Remark mengandungi `4352`** (syarat produk/berat setiap backlog masih terpakai).
- **Backlog PosLaju TIDAK dikira pada Sabtu/Ahad** (medan dipaparkan `0`).
  Baris PosLaju pada hujung minggu dikira sebagai **HOLIDAY CLOSE** (lihat di
  bawah), jadi jumlah dalam SIP NORMAL kekal sama.
- **HOLIDAY CLOSE** dikira automatik pada Sabtu/Ahad sahaja: Tracking Remark
  mengandungi `4352`, **Product Type (Report)** mengandungi `laju`, dan
  **Process Status** mengandungi salah satu daripada `Arrival`,
  `force_inbounded`, `assigned_for_console_handover`, `container_unloaded`.
  Nilai auto ini dibuang apabila tarikh ditukar ke hari biasa (nilai yang
  ditaip manual dikekalkan).
- **Togol kecil di sebelah label OUTSCAN PPL** menunjukkan mod semasa:
  `Auto: ON (Sabtu/Ahad)` / `Auto: OFF` (ikut tarikh) atau `Manual: ON` /
  `Manual: OFF` (dipaksa). Satu klik menukar **auto → manual (lawan nilai
  auto)**, klik seterusnya kembali ke **auto**. Menukar TARIKH LAPORAN sentiasa
  mengembalikan togol kepada mod automatik.

Tukar tarikh kembali ke hari biasa → paparan dan kiraan kembali normal
(OUTSCAN PPL hanya PPL, PSM kembali `N (M melplus)`).

### Latar belakang desktop

Imej **POS MALAYSIA — DAILY REPORT** dibenamkan dalam `index.html` sebagai
base64 dan dipaparkan sebagai latar belakang halaman **pada desktop sahaja**
(`@media (min-width: 1024px)`), dengan opacity **0.50**.

- Logo dibina semula sebagai **SVG** (teks + ring + chevron), dipaparkan pada
  kanvas **2048 × 1152 px** (16:9) dan disimpan sebagai JPEG kualiti 90 (~99 KB).
  Ia kekal tajam pada sebarang saiz skrin kerana bentuk asalnya vektor.
- Pada telefon/tablet kecil, latar kekal kelabu biasa supaya kandungan mudah
  dibaca.

### Ambang berat PosLaju / Bulky

- **Backlog PosLaju**: `container_unloaded` / `force_inbounded` + produk `laju`
  (bukan `mail`) + Item Weight **< 8.0**.
- **Backlog Bulky**: `container_unloaded` / `force_inbounded` /
  `assigned_for_console_handover` + Item Weight **≥ 8.0**.
- Tiada pertindihan: baris 8.0 kg ke atas tidak lagi dikira PosLaju.

### Kotak "Pecahan Process Status" — view / hide

Selepas import Excel, kotak pecahan dipaparkan dalam keadaan **tertutup**
(lebih kurang **20% tinggi** kandungan). Butang neon hijau **VIEW** di penjuru
atas kanan membuka semua baris (butang bertukar kepada **HIDE**), dan butang
**HIDE** menutup semula ke 20%. Setiap import baharu bermula semula dalam
keadaan tertutup.

### Kehadiran PPL — 4 nama tetap

Kehadiran PPL dikira menggunakan **empat nama tetap** ini sahaja (tidak berubah
walaupun nama ditambah/dipadam dalam panel Senarai Nama PPL):

1. `Zamree Bin Ab Rahman`
2. `Razak Bin Dabal`
3. `Suhaimi Bin Mahadi MAHADI`
4. `Muhammad Syakirin Bin Zaharuddin`

- Hadir = nama penuh itu ditemui dalam lajur **Tracking Remark** (tidak
  sensitif huruf besar/kecil dan tanda baca).
- Paparan: `hadir/4`, contoh `3/4`; nama yang tiada disenaraikan di bawah
  "PPL tidak hadir".
- Panel **Senarai Nama PPL** hanya mempengaruhi kiraan **OUTSCAN PPL**.

## 4. Panel "Senarai Nama PSM" & "Senarai Nama PPL"

> **Penting:** ketiga-tiga panel hanya boleh dibuka selepas **log masuk**.
> Jika aplikasi digunakan dalam mod sesi (tanpa akaun), klik pada panel akan
> memaparkan mesej "Sila log masuk terlebih dahulu…" dan panel kekal tertutup.
> Semua panel juga ditutup secara automatik apabila pengguna log keluar.

Di dalam kotak OUTSCAN PPL ada **tiga panel**:

| Panel | Lokasi | Kegunaan |
|---|---|---|
| **Senarai Nama PPL** (6 nama: zamree, suhaimi, azaman, razak, raffie, syakirin) | Atas, bawah butang Import Excel | Menentukan kiraan **OUTSCAN PPL** sahaja (kehadiran guna 4 nama tetap) |
| **Senarai Kod Agent** (9 kod PC…/PW…) | Bawah medan **Kehadiran Agent (EP/FLEX/OO)** | Menentukan kiraan **Outsource Agent** dan **Kehadiran Agent** |
| **Senarai Nama PSM** (26 nama) | Bawah medan **OUTSOURCE/INSOURCE PSM** | Menentukan kiraan **OUTSOURCE/INSOURCE PSM** |

- **Klik header panel** untuk buka/tutup.
- Masukkan **kod akses `DCS2026`** untuk membuka editor (nama boleh
  **ditambah** dan **dipadam**).
- Setiap perubahan memerlukan pengesahan: menekan **Tambah** atau **×** akan
  memunculkan popup yang memaparkan **nama yang dipilih** dan meminta
  **kod akses sekali lagi**. Kod salah → perubahan dibatalkan dan mesej ralat
  dipaparkan; **Batal** / kekunci Escape menutup popup tanpa perubahan.
- **Pulihkan senarai asal** untuk kembali kepada senarai lalai;
  **Kunci semula** untuk menutup editor.
- Pada panel **Kod Agent**, nama pemilik kod dipaparkan dalam kurungan selepas
  kod (contoh `PW20051636 (MUHAMAD SHAHEREEN ALIFF BIN SAKRONI)`). Nama ini
  **diambil secara automatik daripada lajur Tracking Remark** semasa import
  Excel dan **hanya untuk rujukan paparan** — kiraan Outsource Agent /
  Kehadiran Agent tetap berdasarkan **kod**. Nama disimpan dalam
  `pos_agent_code_names` (cache) **dan di Firestore**
  (`config/lists` → medan `agentNames`), jadi nama kekal selepas aplikasi
  ditutup dan **kelihatan pada semua pelayar/peranti** tanpa perlu import
  Excel semula. Kod baharu yang ditambah melalui panel juga disegerakkan
  bersama senarai kod.
- Senarai disimpan dalam **Firestore** (`artifacts/{POS_APP_ID}/config/lists`)
  dan **disegerakkan ke semua peranti** — perubahan yang dibuat oleh mana-mana
  pengguna yang log masuk (dengan kod akses) akan muncul pada peranti lain
  secara langsung melalui `onSnapshot`, termasuk pada peranti yang membuka
  aplikasi tanpa log masuk. `localStorage` (`pos_psm_names_v1`,
  `pos_ppl_names_v1`, `pos_agent_codes_v1`) hanya menjadi cache/sandaran luar
  talian. Jika fail Excel sudah dimuatkan, kiraan PPL/PSM/Agent dikemas kini
  secara automatik selepas senarai berubah.
- **Lupa kod?** Butang *"Lupa kod? Hantar permintaan reset kepada Admin"*
  membuka **popup permintaan reset WhatsApp** yang memaparkan nombor admin
  **+60 14-522 1245**, dengan butang **Hantar melalui WhatsApp** (membuka
  `wa.me/60145221245` dengan mesej siap termasuk nama panel, tarikh dan URL
  aplikasi) serta **Salin nombor WhatsApp**. Kod akses tidak boleh direset
  sendiri dalam aplikasi oleh pengguna biasa — hanya admin
  (zackmeri69@gmail.com) boleh menukarnya melalui butang **Admin**.
- **Butang Admin** (hanya kelihatan apabila log masuk sebagai
  **zackmeri69@gmail.com**) membuka popup *Tetapan Admin* untuk menukar kod
  akses yang digunakan oleh **ketiga-tiga panel** sekaligus.
  - Kod disimpan di Firestore dalam dokumen
    `artifacts/{POS_APP_ID}/config/access_code` dan **disegerakkan ke semua
    peranti** — termasuk peranti yang membuka aplikasi **tanpa log masuk**
    (dokumen dibaca sebaik sahaja aplikasi dimuatkan; peraturan Firestore
    membenarkan bacaan awam untuk dokumen ini). `localStorage`
    (`pos_access_code_v1`) hanya menjadi cache/sandaran luar talian.
  - Selepas kod ditukar, semua panel dikunci semula pada setiap peranti.
  - Jika Firestore tidak tersedia, kod disimpan pada peranti itu sahaja dan
    popup akan memberitahu pengguna.
  - Untuk menukar kod lalai (apabila Firestore kosong), ubah
    `ACCESS_CODE_DEFAULT` dalam index.html.
- Nota keselamatan: kod ialah semakan di pihak pelayar sahaja (kod kelihatan
  dalam fail HTML). Ia menghalang edit tidak sengaja, bukan pengguna berniat
  jahat.

## Nota penting

- **Log masuk e-mel = rekod dikongsi antara peranti.** Semua rekod disimpan di
  bawah UID akaun e-mel anda, jadi telefon, komputer dan tablet yang log masuk
  dengan akaun sama akan nampak rekod yang sama.
- Rekod ditulis ke Firestore di bawah laluan
  `artifacts/{POS_APP_ID}/users/{uid}/pos_reports/{tarikh}` — jadi satu rekod
  untuk setiap tarikh, per akaun.
- Butang **"Teruskan tanpa log masuk"** pada borang log masuk membolehkan
  penggunaan tanpa simpanan (mod sesi) — berguna jika Firebase belum siap.
- Aplikasi ini menyimpan data di Firestore, bukan di server Netlify. Netlify
  hanya menghoskan fail statik — tiada kos fungsi untuk simpanan.
- **AI (Gemini) belum aktif.** `apiKey` dibiarkan kosong, jadi butang
  "Jana Laporan" menggunakan templat asas. Untuk mengaktifkan AI tanpa
  mendedahkan kunci, perlu Netlify Function sebagai proksi (beritahu saya jika
  mahu saya sediakan).
- Tailwind dimuat melalui CDN (amaran "production" di konsol) — berfungsi,
  tetapi boleh dikompil untuk versi lebih ringan jika perlu.

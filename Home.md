# 🧙 Legacy of the Ancients – Dokumentasi Lengkap

---

## 1. 📖 Ringkasan Umum

**Legacy of the Ancients** adalah game RPG 2D yang dibangun menggunakan **RPG Maker MZ**. Game ini menampilkan dunia fantasi penuh bahaya, teka-teki, dan pertempuran, di mana pemain mengambil peran sebagai **Kaelen**, seorang pemuda miskin yang berjuang merebut kembali **warisan leluhurnya** dari monster yang menguasai reruntuhan kuno.

Game ini menggabungkan:

* **Eksplorasi dungeon**
* **Pertarungan turn-based**
* **Puzzle berbasis map dan event**
* **Narasi karakter emosional dan progresif**

---

## 2. 🌍 Cerita dan Dunia Game

### ✨ Latar Cerita

Kerajaan **Valderia** pernah menjadi pusat kejayaan dunia, sampai kekuatan kuno dilepaskan dan mengubah sebagian besar wilayah menjadi tanah terkutuk penuh monster. Reruntuhan kerajaan kini dikuasai oleh **Draezen**, raja kegelapan.

Kamu berperan sebagai **Kaelen**, seorang anak desa pesisir yang kehilangan keluarganya akibat serangan monster. Dalam perjalanannya, Kaelen bertemu dua karakter penting:

* **Elara**, penyihir penjaga cahaya yang hilang ingatannya
* **Regasena**, bayangan masa lalu yang harus menghadapi dirinya sendiri

Kaelen harus mengumpulkan **tiga segel kuno** untuk membuka gerbang ke **Istana Raja Monster**, lalu mengalahkan Draezen demi menyelamatkan Valderia dan menebus masa lalunya.

---

## 3. 🎯 Quest dan Subquest

### 🧭 Struktur Umum Quest

| No | Lokasi                         | Nama Quest        | Tujuan                                                 |
| -- | ------------------------------ | ----------------- | ------------------------------------------------------ |
| 1  | Telaga Sunyi                   | Ujian Jiwa        | Kalahkan Goblin Pemimpin                               |
| 2  | Tambang Batu Terkutuk          | Segel Batu        | Pecahkan puzzle rel, kalahkan **Zharok**               |
| 3  | Fatamorgana Kastil Pasir       | Segel Cermin      | Navigasi ilusi & pecahkan cermin, kalahkan **Feyra**   |
| 4  | Lembah Kabut Sunyi             | Segel Kabut       | Navigasi kabut, kalahkan **Vorgram** yang tak terlihat |
| 5  | Puncak Amarah – Istana Monster | Pertarungan Akhir | Hadapi **Dragon** & kalahkan **Draezen**               |

### 💡 Subquest Tersembunyi

Beberapa subquest dapat diaktifkan melalui:

* NPC tersembunyi
* Item legendaris
* Trigger event rahasia seperti **CommonEvents.json**

---

## 4. 👥 Karakter dan Aktor

### 🧍‍♂️ Kaelen (Pemeran Utama)
![image](https://github.com/user-attachments/assets/f5f7cd27-4de4-4e73-9fad-68267c78e094)

* **Class**: Swordsman → Knight → Hero
* **Deskripsi**: Pemuda biasa yang mengalami transformasi emosional dan kekuatan sepanjang perjalanan.
* **Perkembangan**: Mulai dari tidak percaya diri, hingga menjadi pahlawan Valderia.

### 🌟 Elara (Cahaya yang Terlupakan)
![image](https://github.com/user-attachments/assets/1bc8e37a-9bd1-4b5e-b3b9-f2c4a9536d31)

* **Class**: Sorcerer
* **Deskripsi**: Penjaga cahaya yang kehilangan memori, lambat laun mengingat perannya sebagai penyegel Draezen.
* **Skill Khusus**: Magic elemental seperti **Spin Crash** dan **Light Beam**.

### 🗡 Regasena (Bayangan Lama)
![image](https://github.com/user-attachments/assets/fe7f8ac5-3108-4971-a2da-d2299608b7fb)

* **Class**: Knight
* **Deskripsi**: Prajurit tua yang dihantui masa lalunya, harus menghadapi “dirinya sendiri” dalam bentuk bayangan roh.
* **Skill Khas**: Battle Cry, Shield Wall

---

## 5. 🏹 Class dan Role

| Class         | Ciri Khas                                                       |
| ------------- | --------------------------------------------------------------- |
| **Knight**    | HP tinggi, skill bertahan, cocok jadi tank utama.               |
| **Swordsman** | Seimbang antara attack & defense. Skill single-target cepat.    |
| **Sorcerer**  | Magic AOE (Area of Effect), serangan ke banyak musuh sekaligus. |

---

## 6. ⚔️ Skill

| Nama Skill        | Deskripsi                                           |
| ----------------- | --------------------------------------------------- |
| **Protect**       | Memberikan perisai pelindung (shield) pada rekan.   |
| **Falcon Thrust** | Tusukan cepat ke satu target musuh.                 |
| **Battle Cry**    | Meningkatkan ATK semua anggota party.               |
| **Double Thrust** | Serangan dua kali dalam satu giliran.               |
| **First Aid**     | Menyembuhkan sebagian HP karakter.                  |
| **Dual Attack**   | Serang dua musuh sekaligus.                         |
| **Spin Crash**    | Serangan sihir berputar ke semua musuh (AOE magic). |

---

## 7. 🎒 Item

| Item              | Fungsi                                                 |
| ----------------- | ------------------------------------------------------ |
| Healing Potion    | Menyembuhkan HP                                        |
| Mana Potion       | Mengisi MP                                             |
| Fire Bomb         | Item serang AOE ke musuh                               |
| Strength Elixir   | Menambah kekuatan sementara                            |
| Ultimate Recovery | Menyembuhkan semua status abnormal                     |
| Crystal Amulet    | Item kunci untuk membuka area tertentu                 |
| Ancient Scroll    | Item rahasia, membuka event khusus atau kemampuan baru |

---

## 8. 🗡 Senjata dan Armor

### 🔪 Senjata

* **Short Sword** – default
* **Greatsword** – untuk Knight
* **Bow** – untuk serangan jarak jauh
* **Staff** – untuk Sorcerer
* **Dagger** – cepat tapi lemah

### 🛡 Armor

* **Leather Armor**
* **Chainmail**
* **Mage Robe**
* **Sacred Cloak** – armor langka

---

## 9. 👹 Enemies dan Troops

### Musuh Individu

* **Zharok** – batu hidup di tambang
* **Feyra** – penyihir pasir
* **Vorgram** – entitas bayangan tak terlihat
* **Dragon** – sub-boss akhir
* **Draezen** – Raja Monster, final boss

### Troops (Kelompok Musuh)

* Feyra + Illusionist
* Draezen + Dragon
* Zharok + Goblin Guard
* Regasena (bayangan) + Shadow Minion

---

## 10. 🔄 Status (States)

| Status            | Efek                                           |
| ----------------- | ---------------------------------------------- |
| **Protect**       | Buff pertahanan                                |
| **Confusion**     | Karakter menyerang teman sendiri               |
| **Normal Attack** | Status default saat tidak terkena efek apa pun |
| **Poison**        | Kehilangan HP per giliran                      |
| **Stun**          | Tidak bisa bergerak selama 1 giliran           |

---

## 11. ✨ Animasi

Jenis animasi dalam game:

* **Serangan skill** (efek tusukan, ledakan, kilat)
* **Efek magic** (aura, kilau, pancaran cahaya)
* **Status efek** (ikon di atas kepala)
* **Gerakan karakter** (jalan, lompat, mati)

---

## 12. 🗺 Map dan Dunia

### 📍 Map Utama

| Nama Map           | Fungsi                                              |
| ------------------ | --------------------------------------------------- |
| **Desa Valen**     | Titik awal permainan Kaelen                         |
| **Tambang Batu**   | Lokasi Zharok & puzzle rel                          |
| **Kastil Pasir**   | Wilayah sihir dan fatamorgana milik Feyra           |
| **Lembah Kabut**   | Lokasi Vorgram dan labirin suara                    |
| **Istana Monster** | Dungeon terakhir; pertempuran final melawan Draezen |

---

## 13. ⚙️ Event & Mekanisme

* **Trigger Quest**: Dialog dengan NPC → memicu subquest.
* **Cutscene**: Gerakan otomatis karakter dan dialog cerita.
* **Teleport**: Pindah map antar area dengan tile tertentu.
* **Puzzle**: Atur rel tambang, pencerminan ilusi.
* **Battle Trigger**: Menyentuh tile atau berbicara → memulai pertarungan.

---

## 14. 🔗 Link Download & Cara Main

### 📦 Link Game

📥 [Download Legacy of the Ancients](https://drive.google.com/file/d/1wlofpIG74H9ljrV_bPOgzZuhczLRprJL/view?usp=drive_link)

### 🎮 Cara Memainkan Game

#### ✅ Dengan RPG Maker MZ (Trial)

1. Download trial RPG Maker MZ:
   🔗 [rpgmakerweb.com/free-trials](https://www.rpgmakerweb.com/free-trials)

2. Install di komputer kamu.

3. Ekstrak file `.zip` game.

4. Buka **RPG Maker MZ → Open Project** → pilih folder game.

5. Klik tombol **▶️ Playtest** untuk memainkan.

#### ✅ Jika Sudah Dalam Format Deploy (.exe)

1. Ekstrak `.zip`.

2. Jalankan `Game.exe`.

3. Mainkan langsung tanpa RPG Maker MZ.
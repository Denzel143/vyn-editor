# Panduan Lua untuk Aplikasi VynWatch

Program Apps dan Games yang diunduh dijalankan di firmware ESP32 menggunakan Lua 5.4. Ini Lua yang dibatasi agar sesuai dengan VynWatch, bukan akses Lua penuh ke perangkat. Seluruh akses perangkat melewati Device API berlapis (lihat [Arsitektur tiga lapisan dan Device API](#arsitektur-tiga-lapisan-dan-device-api)). Program dapat menggambar pada layar LCD berwarna (koordinat piksel atau posisi relatif), menampilkan animasi loading bawaan sistem (`loading`), membaca input perangkat, membaca sensor gerak, baterai, suhu chip, dan waktu, mengontrol LED RGB, membaca tingkat suara dan gelombang mentah mikrofon (`mic`), mengubah audio menjadi teks offline (`speech`), mengakses internet lewat ponsel (`net`, permintaan HTTP asinkron), meminta pengguna mengetik teks lewat keyboard virtual, mengeluarkan bunyi buzzer, menyimpan state sementara maupun data persisten per aplikasi/game di NVS, dan menangani callback input.

## Membuat paket aplikasi/game

Simpan setiap aplikasi atau game dalam satu folder paket dengan tiga file wajib di tingkat root:

```text
game-tap-snake/
|-- record.json
|-- thumbnail.hex
`-- main.lua
```

Isi identitas di `record.json` dengan ID unik (maksimum 24 karakter; huruf, angka, `_` dan `-`), nama, status `type` (`app` atau `game`), versi, dan deskripsi. Field `thumbnail` harus berisi isi `thumbnail.hex`, sedangkan field `code` harus berisi source `main.lua` yang sama. Creator menerima perbedaan line ending Windows/Unix dan newline di akhir file. Dengan demikian record tetap kompatibel dengan format katalog RTDB:

```json
{
  "id": "game_tap_snake_01",
  "name": "Tap Snake",
  "type": "game",
  "version": "1.0.0",
  "thumbnail": "00000000000000001FF81FF818181818181818181FF81FF80000000000000000",
  "icon": "0000FFE0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001111111111111111111111111111111111111111111111111111111111111111000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  "description": "Mini-game skor untuk VynWatch.",
  "code": "permissions({})\n\nfunction draw()\n  screen.text(4, 18, app.name)\nend"
}
```

`record.json` juga wajib berisi `icon` ([ikon berwarna](#ikon-berwarna-aplikasi-dan-game)). `thumbnail.hex` adalah tepat 64 digit hex (16×16, 1-bit, MSB-first), yaitu siluet ikon. `main.lua` berisi source Lua 5.4 maksimal 64 KiB UTF-8; diawali `permissions({...})` dan mendefinisikan `draw()` atau laman `nav.page`. Saat mengedit program atau thumbnail, perbarui juga field `code` atau `thumbnail` di `record.json`. Lihat [kriteria paket](#kriteria-paket-wajib-sejak-firmware-25000).

Buat arsip ZIP dari **isi folder** tersebut sehingga ketiga file berada di root ZIP, bukan terbungkus satu folder tambahan. Nama ZIP dapat menggunakan ID, misalnya `game_tap_snake_01.zip`. Di [app-store-admin.html](./app-store-admin.html), pilih ZIP tersebut; halaman akan memparse `record.json`, `thumbnail.hex`, dan `main.lua`, lalu mengisi kolom ID, nama, tipe, versi, deskripsi, thumbnail, dan program. Periksa atau edit kolom yang terisi, kemudian gunakan satu tombol **Unggah ke Firebase RTDB** untuk mengirim record ke `/apps/{id}`.

RTDB menyimpan record JSON dengan source di `code`; ia tidak menyimpan file ZIP biner. Creator memparse ZIP di browser dan mengunggah record hasil parse agar aplikasi Native yang sudah ada tetap dapat membaca katalog. ZIP tetap dapat disimpan atau dibagikan terpisah sebagai arsip proyek.

## Kriteria paket (wajib sejak firmware 25.0.0)

Paket yang tidak memenuhi **semua** kriteria berikut diblokir: ditolak saat instal, dan aplikasi lama yang sudah terpasang tidak dijalankan sampai developer mengirim pembaruan. Data aplikasi tidak dihapus. Tidak ada mode kompatibilitas.

1. `record.json` punya field `icon` berisi ikon berwarna (320 digit hex).
2. Pernyataan pertama `main.lua` adalah `permissions({...})`, juga bila tidak butuh izin (`permissions({})`).
3. Semua data yang diakses sudah dideklarasikan.
4. Tidak ada baris `--@icon` atau `--@permission` di komentar kepala.

## Ikon berwarna (aplikasi dan game)

Ikon berukuran 16×16 piksel dengan palet 16 warna, disimpan **hanya** di field `icon` pada `record.json`, bukan di `main.lua`:

```json
"icon": "<320 digit hex>"
```

| Bagian | Panjang | Isi |
| --- | --- | --- |
| Palet | 64 digit | 16 entri × 4 digit RGB565. Entri 0 selalu transparan |
| Piksel | 256 digit | 1 digit per piksel (indeks palet 0-F), kiri ke kanan, atas ke bawah |

Minimal satu piksel tidak transparan. Warna RGB565: `((r >> 3) << 11) | ((g >> 2) << 5) | (b >> 3)`. Cara termudah: gambar dengan kuas piksel di [app-store-admin.html](./app-store-admin.html); field `icon` dan `thumbnail` (siluet, tetap 64 digit) terisi otomatis.

Memindahkan aplikasi lama: muat ZIP atau record lama di creator (ikon lama otomatis masuk ke kuas), hapus baris `--@icon` dan `--@permission`, tambahkan `permissions({...})`, naikkan versi, lalu unggah.

### Pengiriman ikon (untuk pengembang Native)

Jam menerima ikon lewat salah satu jalur ini. Tanpa ikon, instalasi diblokir.

- Katalog: kolom ke-8 (dipisah TAB) berisi `record.icon`.
- Header unduhan: kolom ke-7 opsional, `id, name, type, version, thumbnail, panjang, icon`. Bila ada, ini yang dipakai.
- Upload BLE: sesudah `A|B` dijawab OK dan sebelum `A|E`, kirim `A|I|<id>|0|<160 hex pertama>` lalu `A|I|<id>|1|<160 hex terakhir>`. Tunggu jawaban OK tiap potong. Paket tidak sah dijawab `ERR|format` pada `E`.

## Izin aplikasi (deklarasi wajib)

Izin dideklarasikan dengan fungsi `permissions` sebagai **pernyataan pertama** program (hanya komentar biasa yang boleh di atasnya):

```lua
permissions({
  mic      = "Merekam suara untuk pesan",
  speech   = "Mengubah rekaman menjadi teks",
  internet = "Mengirim pesan ke server",
})
```

| Izin | Wajib bila kode memakai |
| --- | --- |
| `mic` | `mic.level`, `mic.start`, `mic.read`, `vyn.request("audio.level")` |
| `speech` | `speech.transcribe` |
| `internet` | `net.request`, `net.get`, `net.post`, `net.put`, `net.patch`, `net.delete`, `net.head` |

Fungsi bantu (`mic.pack`, `mic.unpack`, `mic.state`, `speech.ascii`, `net.urlencode`, `net.base64`, `net.online`, dan sejenisnya) tidak butuh izin. Keyboard virtual bawaan juga tidak.

Aturan penulisan (dibaca statis, tanpa menjalankan program):

- Argumen harus tabel literal. Kunci hanya `mic`, `speech`, `internet`, masing-masing sekali.
- Alasan berupa teks berkutip `"..."` atau `'...'`: tidak kosong, maksimum 80 byte, tanpa variabel, penggabungan `..`, escape `\`, atau `[[ ]]`. Gunakan ASCII.
- Nama `permissions` dicadangkan: dipanggil tepat sekali dan tidak boleh dipakai sebagai nama lain (termasuk kunci tabel).
- Urutan penulisan = urutan izin ditanyakan.

Pemeriksaan di editor:

| Kondisi | Hasil |
| --- | --- |
| `permissions` tidak ada atau bukan pernyataan pertama | error |
| Format lama `--@icon` / `--@permission` | error |
| Data diakses tanpa deklarasi | error |
| Alasan kosong, nama tidak dikenal, ganda, atau bukan teks literal | error |
| Dideklarasikan tetapi tidak pernah dipakai | peringatan |

### Aturan untuk AI verifier

Deklarasi resmi hanyalah isi `permissions({...})`; komentar tidak pernah dianggap deklarasi atau bukti. Nilai apakah setiap alasan sesuai dengan pemakaian data di kode (yang direkam, dikirim, atau ditranskripsi). Kunci di dalam tabel `permissions` bukan pemakaian data.

### Perilaku saat dijalankan

- **Simulator** menanyakan setiap izin yang dideklarasikan setiap kali program dijalankan.
- **Perangkat** menanyakan sekali saat aplikasi pertama dibuka, lalu menyimpan jawabannya. Pengguna bisa mengubahnya di Settings > Apps > (aplikasi) > Permissions. Menghapus aplikasi menghapus status izinnya; memperbarui mempertahankannya.
- Menutup kartu konfirmasi dengan Back atau Home membatalkan pembukaan tanpa menyimpan jawaban.
- Aplikasi yang tidak memenuhi kriteria paket menampilkan laman "App blocked".

### Saat izin ditolak

Aplikasi tetap berjalan; tangani penolakannya:

| Panggilan | Hasil |
| --- | --- |
| `net.*` (permintaan) | `nil, envelope` dengan `error = "permission_denied"`, `stage = "app"`; callback tidak dipanggil |
| `mic.start()`, `speech.transcribe()` | `nil, envelope` dengan `error = "permission_denied"` |
| `mic.level()` | `nil` |
| `mic.read()` | tanpa sampel |
| `vyn.request("audio.level")` | `ok = false`, `error = "permission_denied"` |

`app.permission("mic" | "speech" | "internet")` mengembalikan `"granted"`, `"denied"`, atau `"undeclared"`.

```lua
permissions({ internet = "Mengambil data dari server" })

local status = "..."
if app.permission("internet") == "granted" then
  net.get("https://example.com/cuaca", function(res) status = res.ok and "OK" or "Gagal" end)
else
  status = "Izinkan internet di Settings > Apps"
end

function draw()
  screen.text(10, 10, status, 0xFFFFFF, 2)
end
```

Panggilan lewat alias (`local n = net`) tetap diperiksa. Akses yang tidak dideklarasikan tetapi lolos dari pemeriksaan kode akan dihentikan saat berjalan dan aplikasi diblokir.

## Alur program

Firmware menjalankan chunk Lua satu kali ketika aplikasi dibuka. Deklarasikan state di tingkat teratas, implementasikan `draw()` untuk menggambar layar, dan tambahkan callback input bila diperlukan. Firmware memanggil `draw()` pada setiap frame aplikasi; callback input dipanggil saat state input berubah atau menerima langkah, dan hasil `net` serta event `speech` dikirim ke callback masing-masing sebelum `draw()` frame berikutnya. Program harus mendefinisikan `draw()` global **atau** mendaftarkan laman lewat `nav.page` (setiap laman punya `draw()` sendiri; lihat [Navigasi dan laman](#navigasi-dan-laman-nav)). Tanpa keduanya, aplikasi gagal dimulai dengan error `script must define draw() or register pages with nav.page()`.

```lua
permissions({})

local count = 0

function draw()
  screen.text(4, 18, app.name)
  screen.line(4, 23, 124, 23)
  screen.text(4, 36, "Count: " .. count)
end

function on_touch(pad, touched)
  if touched then count = count + 1 end
end
```

Callback selain `draw()` opsional (termasuk `on_resize(width, height, orientation)`, dipanggil saat orientasi berubah, baik diputar pengguna maupun karena aplikasi meminta orientasi tertentu; lihat bagian *Orientasi layar*). Hindari loop tak berujung dan pekerjaan panjang di callback. Setiap pemanggilan dibatasi sekitar 30.000 instruksi Lua, dan seluruh state interpreter memiliki batas alokasi 512 KiB pada perangkat dengan PSRAM (48 KiB bila tidak ada PSRAM). Bila program melewati batas atau melempar error, firmware menghentikan aplikasi dan kembali ke menu aplikasinya.

## Bahasa dasar

Lua dasar yang digunakan di contoh:

| Bentuk | Arti |
|---|---|
| `local count = 0` | Membuat variabel lokal program. |
| `count = count + 1` | Mengubah nilai variabel. |
| `if touched then ... end` | Menjalankan blok jika kondisi benar. |
| `function draw() ... end` | Mendefinisikan fungsi callback. |
| `-- komentar` | Komentar satu baris. |
| `..` | Menggabungkan string, misalnya `"Skor: " .. score`. |
| `true` / `false` / `nil` | Boolean dan nilai kosong. |
| `math.max(a, b)` | Fungsi matematika; pustaka `math` tersedia. |

Pustaka standar yang tersedia: `base` (sebagian fungsi berbahaya dibuang), `table`, `string` (tanpa `string.dump`), `math`, dan `utf8`. Fungsi pemuatan kode, file, sistem operasi, package/module, coroutine, debug, dan akses jaringan langsung (socket) tidak tersedia; internet hanya lewat tabel [`net`](#internet-net). Variabel lokal diinisialisasi ulang saat aplikasi dibuka lagi; gunakan API `storage` untuk data yang perlu bertahan.

Untuk menyesuaikan runtime dengan toolchain ESP32, konfigurasi Lua menggunakan integer 32-bit dan floating-point 32-bit (`LUA_32BITS`). Hindari perhitungan yang mengandalkan integer 64-bit atau presisi `double`.

## Arsitektur tiga lapisan dan Device API

Akses perangkat dipisah menjadi tiga lapisan dengan tanggung jawab yang tidak boleh tercampur:

```text
[3] Aplikasi Lua            hanya memakai Device API: vyn.request(...) atau pembungkus lamanya
        |
[2] Broker Device API       src/vyn_api.cpp + app_lua.cpp
        |                   skema tetap: nama resource, parameter, field, satuan, rentang
        |                   validasi parameter -> panggil provider -> normalisasi hasil -> bentuk envelope
[1] HAL (provider)          chatbox_esp32s3.ino, bagian "PROVIDER HAL"
                            satu-satunya kode yang tahu MPU6050, ADC mikrofon/baterai, pad sentuh, buzzer, LED
```

Aturan yang dijamin firmware:

- Aplikasi **tidak pernah** menerima data mentah sensor. Yang diterima hanya nilai kanonik: nama field, satuan, kerangka sumbu, dan rentang selalu sama.
- Provider HAL **tidak pernah** menyentuh Lua. Ia hanya mengisi nilai sesuai skema; validasi dan format dilakukan broker.
- Mengganti sensor atau board hanya mengubah provider terkait (`vynBind(...)`). Skema, aplikasi Lua, simulator, dan panduan ini tidak berubah, sehingga satu aplikasi berjalan di perangkat keras berbeda.
- Resource yang tidak punya provider di suatu perangkat menghasilkan `error = "unsupported"`; aplikasi bisa memeriksanya lebih dulu dengan `vyn.has(resource)`.
- Layanan `net.http` ([internet](#internet-net)), `mic.stream` ([aliran mikrofon](#mikrofon-mic)), dan `speech.transcribe` ([suara ke teks](#suara-ke-teks-speech)) memakai provider HAL sendiri (`vynNetBind`, `vynMicBind`, `vynSpeechBind`) dan tabel Lua sendiri (`net`, `mic`, `speech`). Ketiganya bukan resource `vyn.request`: `vyn.request("net.http")` menghasilkan `unknown_resource`. Periksa keberadaannya dengan `vyn.has("net.http")` / `vyn.has("mic.stream")` / `vyn.has("speech.transcribe")`.

Kategori API:

| Kategori | Isi | Cara akses |
|---|---|---|
| Data hardware (baca) | gerak, baterai, suhu, waktu, tingkat suara, status pad/SW, uptime | `vyn.request` |
| Aktuator (perintah) | LED RGB, buzzer | `vyn.request` dengan params |
| Event input | `on_touch`, `on_sw`, `on_swipe`, `on_encoder`, `on_text`, `on_pointer` | callback (format sudah kanonik) |
| Navigasi laman | laman + stack riwayat, aturan tombol Back, `on_back` | tabel `nav` (lihat [Navigasi dan laman](#navigasi-dan-laman-nav)) |
| Internet | permintaan HTTP/HTTPS lewat ponsel, asinkron | tabel `net` (`vyn.has("net.http")`) |
| Aliran mikrofon | gelombang mentah int16 mono 8000 Hz (bukan rekaman) | tabel `mic` (`vyn.has("mic.stream")`) |
| Suara ke teks | transkripsi offline di ponsel atas audio yang diberikan program | tabel `speech` (`vyn.has("speech.transcribe")`) |
| Layanan platform | `loading`, `storage`, `keyboard.request`, `app.keep_alive`, metadata `app` | tabel masing-masing; bukan data hardware |
| Orientasi layar | meminta orientasi tertentu selama aplikasi/game tampil | `vyn.request("display.orientation", ...)` atau `screen.lock_orientation(...)` |
| Permukaan gambar | `screen.*` (kanvas warna 320x192 landscape atau 240x272 potret; posisi berupa piksel atau ekspresi relatif) | tabel `screen`; ukuran juga ada di `device.info` |

### `vyn.request(resource [, params])`

Satu bentuk request untuk semua data perangkat. Hasilnya selalu tabel envelope yang sama:

```lua
-- sukses
{ ok = true,  resource = "motion.orientation", ts = 123456, data = { pitch = 12.5, yaw = -3.0, roll = 0.4 } }
-- gagal
{ ok = false, resource = "motion.orientation", ts = 123456, error = "not_ready" }
```

| Field | Arti |
|---|---|
| `ok` | `true` bila `data` tersedia. |
| `resource` | Nama resource yang diminta. |
| `ts` | Waktu perangkat saat request dijawab, dalam ms (`millis()`). |
| `data` | Tabel field sesuai skema (hanya bila `ok`). Field, tipe, satuan, dan rentangnya tetap. |
| `error` | Hanya bila gagal: `unsupported`, `not_ready`, `busy`, `bad_param`, `unknown_resource`, atau `error`. |
| `detail` | Penjelasan singkat untuk `bad_param` dan `error`. |

`vyn.request` tidak melempar error Lua untuk kegagalan hardware atau parameter; periksa `ok`. Hanya argumen yang bukan string (nama) atau bukan tabel (params) yang melempar error. Pembungkus lama (`imu.angle()` dan lainnya) tetap berperilaku seperti sebelumnya: mengembalikan `nil` bila belum siap dan melempar error untuk parameter salah.

Fungsi pendukung: `vyn.has(resource)` (boolean, ada provider atau tidak), `vyn.list()` (array nama resource yang didukung perangkat ini), `vyn.version` (versi API, saat ini `7`). `vyn.list()` juga memuat `net.http`, `speech.transcribe`, dan `mic.stream` bila perangkat mendukungnya.

### Daftar resource v1

Resource baca (tanpa parameter kecuali disebut):

| Resource | Field `data` | Satuan dan rentang | Pembungkus lama |
|---|---|---|---|
| `device.info` | `api`, `display_w`, `display_h`, `pads`, `color`, `touch`, `net`, `speech` | integer / boolean (`net` = perangkat punya akses internet, `speech` = suara ke teks; keduanya sejak API versi 5. Aliran mikrofon tidak ada di sini: periksa dengan `vyn.has("mic.stream")` atau `mic.available()`). `display_w` / `display_h` adalah konstanta kontrak API (320 x 216), **bukan** ukuran kanvas aplikasi: untuk tata letak pakai `screen.width()` / `screen.height()` | - |
| `system.uptime` | `ms` | ms sejak boot | `input.millis()` |
| `system.time` | `weekday` (1=Sen..7=Min), `day`, `month`, `year`, `hour`, `minute`, `second` | integer; `not_ready` bila jam belum sinkron | `device.time()` |
| `system.temperature` | `celsius` | float, -50..200 | `device.temperature()` |
| `power.battery` | `percent` | integer 0..100 | `device.battery()` |
| `motion.orientation` | `pitch`, `yaw`, `roll` | derajat; -90..90, -180..180, -180..180; kerangka layar | `imu.angle()` |
| `motion.accel` | `x`, `y`, `z` | g; kerangka layar (X kanan, Y atas, Z keluar layar), termasuk gravitasi | `imu.accel()` |
| `audio.level` | `level` | integer 0..100, skala relatif; `busy` bila mikrofon sedang dipakai keyboard bawaan (tombol mik). Tetap berfungsi saat aliran `mic.start()` aplikasi aktif | `mic.level()` |
| `input.pad` (param `pad` 1..4, wajib) | `down` | boolean | `input.touch(pad)` |
| `input.switch` | `down` | boolean | `input.sw()` |
| `input.touch` | `down`, `x`, `y` | boolean, piksel; `x` 0..319, `y` 0..215 (dijepit skema). `unsupported` pada perangkat tanpa provider layar sentuh | `input.pointer()` |

Resource perintah (tanpa `data`; sukses = `ok = true`):

| Resource | Params | Keterangan | Pembungkus lama |
|---|---|---|---|
| `indicator.rgb` | `r`, `g`, `b` integer 0..255, atau `auto = true` | Mengambil alih LED dengan warna tetap, atau melepasnya ke ambient. | `rgb.set(r, g, b)`, `rgb.auto()` |
| `audio.tone` | `freq` 100..10000 Hz, `ms` 1..2000 (keduanya wajib) | Dibunyikan lewat buzzer; diabaikan bila sistem dimute. | `sound.buzzer(freq, ms)` |

Resource baca + tulis (param opsional; tanpa param = hanya membaca status):

| Resource | Params | Field `data` | Keterangan | Pembungkus |
|---|---|---|---|---|
| `display.orientation` | `lock` (string, opsional): `"portrait"`, `"landscape"`, atau `"auto"` | `orientation` (`"portrait"` / `"landscape"`, yang SEDANG berlaku), `lock` (permintaan aplikasi saat ini), `locked` (boolean, `true` bila `lock` bukan `"auto"`) | Meminta orientasi tertentu selama aplikasi tampil; `"auto"` melepas permintaan. Nilai `lock` selain tiga di atas = `bad_param`; potret pada perangkat tanpa PSRAM = `unsupported`. Lihat *Meminta orientasi tertentu*. | `screen.lock_orientation(mode)`, `screen.unlock_orientation()`, `screen.is_orientation_locked()` |

Contoh:

```lua
permissions({ mic = "Membaca suara dari mikrofon" })

function draw()
  local o = vyn.request("motion.orientation")
  if o.ok then
    screen.text(4, 18, string.format("Roll: %d", math.floor(o.data.roll)))
  else
    screen.text(4, 18, "Sensor: " .. o.error)   -- not_ready / unsupported
  end

  if vyn.has("audio.level") then
    local m = vyn.request("audio.level")
    if m.ok then screen.fill_rect(4, 40, math.floor(m.data.level * 120 / 100), 8) end
  end
end

function on_sw(pressed)
  if pressed then vyn.request("indicator.rgb", { r = 255, g = 0, b = 0 }) end
end
```

Parameter bertipe string dapat dibatasi daftar nilai sah lewat `choices` di `VynParamSpec` (contoh `lock` pada `display.orientation`: `"portrait|landscape|auto"`); broker menolak nilai lain dengan `bad_param` sebelum provider dipanggil. Menambah resource baru berarti: (1) tambah entri di tabel skema `src/vyn_api.cpp` dan `VynId` di `src/vyn_api.h`, (2) tulis provider di bagian "PROVIDER HAL" lalu `vynBind(...)`, (3) tambahkan definisi yang sama di prelude simulator dan di tabel ini. Layanan seperti `net`, `mic`, dan `speech` tidak memakai `VynId`: masing-masing punya struct provider sendiri di `vyn_api.h` (`VynNetProvider`, `VynMicProvider`, `VynSpeechProvider`) yang diikat lewat `vynNetBind` / `vynMicBind` / `vynSpeechBind`.

## API perangkat

### Layar LCD dan sistem posisi

Area gambar aplikasi berwarna (RGB) dan **ukurannya mengikuti orientasi layar**: **320×192 piksel** pada landscape (layar 320×240) atau **240×272 piksel** pada potret (layar 240×320). Pengguna memutar orientasi lewat tombol *rotate* di kanan bar navigasi, sehingga **program tidak boleh mengasumsikan ukuran tetap**: baca `screen.width()` / `screen.height()` atau pakai ekspresi relatif dan `screen.split` (lihat *Orientasi layar* di bawah). Di bawah ini angka 320×192 adalah ukuran landscape. Area itu berada di antara dua bar sistem. Di atasnya ada bar judul setinggi 24 piksel (nama aplikasi dan tombol tutup), dan di bawahnya ada **bar navigasi kosong setinggi 24 piksel** (setinggi kotak navigasi) yang berisi kotak navigasi sistem; keduanya digambar firmware. Koordinat `(0, 0)` Lua berada tepat di bawah bar judul, dan titik paling bawah adalah `screen.height() - 1` (`y = 191` pada landscape, `y = 271` pada potret). Ini adalah batas resolusi virtual aplikasi: semua yang berada di luar area (termasuk di atas kedua bar) dipotong, dan sentuhan di kedua bar tidak diteruskan ke Lua. `device.info` melaporkan konstanta kontrak `display_w = 320` dan `display_h = 216` (tepi bawah area aplikasi pada layar fisik, tanpa bar navigasi); itu bukan ukuran kanvas `screen`, jadi jangan dipakai untuk tata letak. Jangan menaruh tombol atau elemen penting di dekat tepi bawah yang membutuhkan area di bawahnya; gunakan `screen.height()` atau ekspresi relatif seperti `"100%-8"` agar tata letak mengikuti tinggi area. Warna berupa bilangan bulat `0xRRGGBB` (lihat `screen.rgb` dan `screen.hsv`); bila argumen warna dihilangkan dipakai warna pena (`screen.color`, default putih di awal tiap frame).

#### Dua cara menentukan posisi dan ukuran

Setiap argumen **posisi atau ukuran** (x, y, lebar, tinggi, radius, ujung garis/segitiga) menerima salah satu dari:

1. **Angka**: piksel absolut seperti biasa. Pecahan dibulatkan ke piksel terdekat (`12.5` menjadi `13`). Nilai dijepit ke -2000..2000.
2. **String ekspresi relatif**: posisi dihitung dari ukuran layar atau elemen lain. Program tetap benar bila ukuran layar berubah.

Kedua bentuk bisa dicampur dalam satu panggilan:

```lua
screen.rect(10, "50%", "100%-20", 30)    -- x absolut, y 50% tinggi, lebar = layar dikurangi 20 px
```

#### Sintaks ekspresi

Ekspresi adalah jumlah atau selisih beberapa **suku**, misalnya `"100%-8"` atau `"50% + @judul.h + 4"`. Spasi boleh dipakai, tanda `+`/`-` di depan suku pertama boleh.

| Suku | Arti |
|---|---|
| `12`, `12.5`, `12px` | Piksel. Sufiks `px` opsional. |
| `50%` | Persen dari panjang sumbu argumen itu: argumen x dan lebar memakai lebar layar (`screen.width()`: 320 landscape / 240 potret), argumen y dan tinggi memakai tinggi area (`screen.height()`: 192 landscape / 272 potret), radius memakai sisi layar terpendek. |
| `50%w`, `50%h` | Memaksa persen dari lebar atau tinggi layar, apa pun posisi argumennya. Berguna untuk tinggi yang sebanding dengan lebar, misalnya kotak persegi: `screen.rect(10, 10, "30%w", "30%w")`. |
| `50%@kartu.w` | Persen dari satu properti elemen lain. |
| `@kartu.right` | Nilai satu properti elemen lain. |

Properti elemen (`@nama.properti`):

| Properti | Isi |
|---|---|
| `left` atau `x` | Tepi kiri. |
| `top` atau `y` | Tepi atas. |
| `right` | Tepi kanan (`x + w`). |
| `bottom` | Tepi bawah (`y + h`). |
| `w` atau `width` | Lebar. |
| `h` atau `height` | Tinggi. |
| `cx`, `cy` | Titik tengah horizontal dan vertikal. |

Elemen yang bisa diacu:

| Nama | Isi |
|---|---|
| `screen` | Seluruh area gambar: `0, 0, screen.width(), screen.height()` (320×192 landscape, 240×272 potret). |
| `prev` | Elemen yang **terakhir digambar** pada frame ini (awal frame = seluruh layar). |
| nama buatan | Elemen yang diberi nama lewat `screen.name(...)` atau didaftarkan lewat `screen.mark(...)`. |

Kotak elemen untuk tiap bentuk: `rect`, `fill_rect`, `round_rect`, `fill_round_rect`, dan `gradient` memakai kotaknya sendiri; `text` memakai kotak teks (lebar `huruf × 6 × ukuran`, tinggi `8 × ukuran`); `circle` dan `fill_circle` memakai kotak pembatas (`2r + 1`); `line`, `triangle`, dan `fill_triangle` memakai kotak pembatas titiknya; `pixel` memakai kotak 1×1. Elemen bernama dan `prev` **dimulai ulang tiap frame**, jadi hanya bisa diacu setelah digambar pada frame yang sama (tidak ada acuan ke depan).

Ekspresi yang salah (misalnya `"50%x"`, elemen belum ada, properti tidak dikenal) menghentikan aplikasi dengan pesan runtime error yang menyebut nomor argumennya.

#### Perataan titik acuan: `screen.align`

Secara bawaan `(x, y)` adalah pojok kiri-atas. `screen.align` mengubah arti `(x, y)` menjadi titik acuan lain pada bentuk, sehingga elemen bisa ditengahkan atau dirapatkan ke tepi tanpa menghitung lebarnya:

```lua
screen.align(horizontal [, vertical])
```

| Nilai | Arti |
|---|---|
| `"left"`, `"center"`, `"right"` | Titik acuan horizontal: tepi kiri, tengah, tepi kanan. |
| `"top"`, `"middle"`, `"bottom"` | Titik acuan vertikal: tepi atas, tengah, tepi bawah. |

Kedua argumen boleh ditulis dalam urutan apa saja, dan satu argumen cukup untuk mengubah satu sumbu (sumbu yang tidak disebut tidak berubah), misalnya `screen.align("bottom")`. `screen.align()` tanpa argumen mengembalikan ke `"left"` dan `"top"`. Perataan berlaku untuk `text`, `rect`, `fill_rect`, `round_rect`, `fill_round_rect`, dan `gradient` sampai dipanggil lagi atau frame berakhir (otomatis direset di awal tiap `draw()`). `circle` dan `fill_circle` selalu berpusat di `(x, y)`; `line`, `triangle`, dan `pixel` tidak terpengaruh.

```lua
screen.align("center", "middle")
screen.fill_round_rect("50%", "50%", "60%", "30%", 12, screen.rgb(40, 120, 200))   -- kotak di tengah layar
screen.text("50%", "50%", "OK", screen.rgb(255, 255, 255), 2)                      -- teks tepat di tengah kotak
```

#### Memberi nama dan mengacu elemen

| Fungsi | Penggunaan |
|---|---|
| `screen.name(id)` | Memberi nama pada elemen yang **baru saja digambar** supaya bisa diacu `@id.properti`. |
| `screen.mark(id, x, y, w, h)` | Mendaftarkan sebuah area **tanpa menggambar** (mis. kolom layout). Posisi dan ukuran boleh berupa ekspresi; `screen.align` tidak dipakai. |
| `screen.rel(ekspresi [, sumbu])` | Menghitung ekspresi menjadi bilangan bulat piksel. `sumbu` adalah `"x"` (default), `"y"`, atau `"r"`; menentukan basis `%`. |
| `screen.box(id)` | Menghasilkan empat angka `x, y, w, h` dari `"screen"`, `"prev"`, atau elemen bernama. |
| `screen.text_width(teks [, ukuran])` | Lebar teks dalam piksel (tinggi huruf = `8 × ukuran`). |

Nama berisi 1-12 karakter (huruf, angka, `_`), maksimal 16 nama bersamaan; nama `screen` dan `prev` dicadangkan. Memberi nama yang sama lagi menimpa elemen sebelumnya.

```lua
permissions({})

function draw()
  screen.clear(screen.rgb(10, 12, 24))

  -- Header: lebar penuh dikurangi margin 4% di kiri dan kanan
  screen.fill_round_rect("4%", "3%", "92%", "14%", 8, screen.rgb(30, 60, 140))
  screen.name("header")

  -- Teks di tengah header
  screen.align("center", "middle")
  screen.text("50%", "@header.cy", "DASHBOARD", screen.rgb(255, 255, 255), 2)

  -- Dua kartu berdampingan di bawah header, jarak 4% dari tepi dan antar kartu
  screen.align("left", "top")
  screen.fill_round_rect("4%", "@header.bottom+8", "44%", "50%", 8, screen.rgb(40, 40, 60))
  screen.name("kiri")
  screen.fill_round_rect("@kiri.right+4%", "@kiri.top", "@kiri.w", "@kiri.h", 8, screen.rgb(40, 40, 60))

  -- Status di pojok kanan-bawah, 8 px dari tepi
  screen.align("right", "bottom")
  screen.text("100%-8", "100%-8", "v1.0", screen.rgb(150, 150, 150))
end
```

#### Orientasi layar: landscape dan potret

Layar bisa diputar antara **landscape (320×192)** dan **potret (240×272)** oleh pengguna (tombol rotate di kanan bar navigasi; perubahan diberi animasi putar). Cara kerjanya sama seperti Android/iOS atau HTML/CSS: firmware **tidak** menskalakan atau memutar gambar aplikasi, tetapi memberi aplikasi kanvas dengan ukuran baru, lalu **`draw()` dijalankan ulang dan aplikasi menyusun tata letak sendiri**. Pada frame pertama sesudah rotasi `draw()` sudah memakai ukuran baru. Perubahan yang perlu dipahami:

- `screen.width()`, `screen.height()`, persen (`"50%"`), `@screen.*`, dan `screen.box("screen")` selalu mengikuti orientasi saat ini.
- Koordinat `on_pointer` dan `input.pointer()` memakai sistem koordinat kanvas yang sama (potret: `x` 0..239, `y` 0..271), jadi hit-test yang memakai posisi relatif atau `screen.box(...)` tetap benar tanpa perubahan.
- Elemen bernama dan `prev` dimulai ulang tiap frame, sehingga tata letak yang dihitung di `draw()` otomatis mengikuti orientasi.
- Kode yang **menulis angka mentah** (`320`, `192`, `160`, `96`, `x = 300`) akan terpotong atau menumpuk di potret. Ganti dengan ekspresi relatif atau hitung dari `screen.width()` / `screen.height()`.
- Ukuran huruf tetap 1..4 (font 6×8 dikali ukuran). Di potret lebar hanya 240 px: bila teks tidak muat, kecilkan `ukuran`, singkat teksnya, atau pindahkan ke baris berikutnya (`screen.text_width(teks, ukuran)` memberi lebar sebenarnya).

**`on_resize(width, height, orientation)`** (opsional) dipanggil SEKALI saat orientasi berubah, sebelum `draw()` berikutnya. `width`/`height` adalah ukuran kanvas baru, `orientation` adalah `"landscape"` atau `"portrait"`. Gunakan untuk menghitung ulang state yang bergantung ukuran (posisi bola, grid permainan, tinggi gulir). Aplikasi yang tidak memerlukannya cukup menggambar berdasarkan ukuran terbaru di `draw()`. Untuk aplikasi berlaman, lihat bagian *Orientasi* di [Navigasi dan laman](#navigasi-dan-laman-nav).

**`screen.split(main, side, size [, size_potret [, gap]])`** adalah padanan `flex-direction` yang berganti menurut orientasi. Ia mendaftarkan dua area bernama (tanpa menggambar) yang bisa diacu dengan `@nama.properti`:

| Orientasi | Susunan |
|---|---|
| landscape | area `side` di **kanan**, lebar `size`; area `main` di kiri (sisanya) |
| potret | area `side` pindah ke **bawah**, tinggi `size_potret` (bila dihilangkan = `size`); area `main` di atas (sisanya) |

`size` boleh angka atau ekspresi; persen dihitung dari sumbu panel itu (lebar layar saat landscape, tinggi area saat potret). `gap` adalah jarak antar area dalam piksel (angka). Fungsi ini mengembalikan `true` bila potret.

```lua
permissions({})

-- Permainan dengan area bermain dan panel tombol:
-- landscape: panel tombol di kanan (30% lebar); potret: panel tombol di bawah (25% tinggi)
local score = 0

function draw()
  screen.clear(screen.rgb(10, 12, 24))
  local portrait = screen.split("game", "ctrl", "30%", "25%", 4)

  -- area permainan
  screen.fill_round_rect("@game.left+4", "@game.top+4", "@game.w-8", "@game.h-8", 8, screen.rgb(24, 28, 56))
  screen.align("center", "middle")
  screen.text("@game.cx", "@game.cy", "Skor: " .. score, screen.rgb(255, 255, 255), portrait and 2 or 3)

  -- panel kontrol: dua tombol, ditumpuk vertikal di landscape, berdampingan di potret
  screen.align("left", "top")
  if portrait then
    screen.fill_round_rect("@ctrl.left+4", "@ctrl.top+4", "50%@ctrl.w-6", "@ctrl.h-8", 8, screen.rgb(40, 120, 200))
  else
    screen.fill_round_rect("@ctrl.left+4", "@ctrl.top+4", "@ctrl.w-8", "50%@ctrl.h-6", 8, screen.rgb(40, 120, 200))
  end
end

function on_pointer(state, x, y)
  if state == "down" then score = score + 1 end
end
```

Catatan: ekspresi hanya mendukung `+` dan `-` (tanpa `/` atau `*`); pecahan ditulis sebagai persen elemen lain (`"50%@ctrl.w"`). Untuk hitungan lain, ambil ukuran dengan `screen.box("ctrl")` dan hitung di Lua:

```lua
local cx_, cy_, cw, ch = screen.box("ctrl")
local half = cw // 2          -- lalu pakai angka piksel biasa
```

Pola umum tanpa `screen.split`:

```lua
permissions({})

function draw()
  local W, H = screen.width(), screen.height()
  if screen.is_portrait() then
    -- susunan vertikal: judul, konten, tombol di bawah
  else
    -- susunan horizontal: konten kiri, tombol di kanan
  end
end

function on_resize(w, h, orientation)
  -- reset state yang bergantung ukuran, mis. posisi bola
  ball_x, ball_y = w // 2, h // 2
end
```

Yang dilakukan firmware (bukan aplikasi): bar judul 24 px di atas dan bar navigasi 24 px di bawah (handle + tombol rotate) tetap digambar sistem dan otomatis menyesuaikan lebar; orientasi pilihan pengguna disimpan dan dipulihkan saat perangkat dinyalakan (orientasi yang diminta aplikasi tidak pernah disimpan); layar sistem yang belum punya tata letak potret (Home, chat, dsb.) ditampilkan dalam mode kompatibilitas berskala 75% di tengah layar.

#### Meminta orientasi tertentu (kunci orientasi)

Tidak semua aplikasi cocok di dua orientasi: game vertikal paling pas potret, papan piano atau game balap paling pas landscape. Aplikasi dan game (keduanya sama) boleh **meminta orientasi tertentu**. Aturan yang dijalankan firmware:

- Saat aplikasi tampil, layar **diputar ke orientasi yang diminta**, dengan animasi putar yang sama seperti tombol rotate.
- Perputaran ini **sementara**. Orientasi pilihan pengguna (yang dipilih lewat tombol rotate) tidak diubah dan tidak ditulis ke penyimpanan. Begitu aplikasi ditutup, disuspend, error, atau dihapus, layar kembali ke orientasi pilihan pengguna. Bila perangkat di-reboot, ia juga mulai di orientasi terakhir pilihan pengguna, bukan orientasi yang diminta aplikasi.
- Selama aplikasi meminta orientasi, **tombol rotate hilang** dari bar navigasi dan dari keyboard virtual, sehingga pengguna tidak bisa memutar layar aplikasi itu.
- Layar sistem yang dibuka dari aplikasi itu (keyboard virtual, dialog Suspend/Close) tetap di orientasi yang diminta selama aplikasinya masih tampil, supaya layar tidak berputar bolak-balik.
- Setiap program dimulai **tanpa** permintaan (`"auto"`). Aplikasi yang disuspend lalu dilanjutkan otomatis diputar lagi ke orientasi yang diminta (permintaannya ikut tersimpan bersama state Lua).

| Fungsi | Penggunaan |
|---|---|
| `screen.lock_orientation(mode)` | `mode` adalah `"portrait"`, `"landscape"`, atau `"auto"`. Mengembalikan `true` bila diterima, `false` bila perangkat tidak mendukungnya (mis. potret pada perangkat tanpa PSRAM; aplikasi tetap berjalan di orientasi yang berlaku). Nilai lain melempar error Lua. |
| `screen.unlock_orientation()` | Sama dengan `lock_orientation("auto")`: kembali ke orientasi pilihan pengguna dan tombol rotate muncul lagi. |
| `screen.is_orientation_locked()` | `true` bila aplikasi sedang meminta orientasi tertentu. |

Fungsi ini pembungkus tipis di atas `vyn.request("display.orientation", { lock = mode })` (lihat tabel resource).

**Waktu penerapan.** Permintaan diproses asinkron. Panggil di **kode level-atas** (di luar fungsi apa pun) supaya aplikasi langsung dibuka dalam orientasi yang benar: firmware menahan frame pertama (`draw()` belum dipanggil) sampai putaran selesai (paling lama sekitar 2,5 detik; bila putaran gagal, aplikasi tetap tampil di orientasi yang berlaku). Tepat setelah pemanggilan, `screen.width()` dan `screen.height()` **masih** memberi ukuran lama; ukuran baru sampai lewat `on_resize(width, height, orientation)` sebelum `draw()` berikutnya. Bila orientasi yang diminta sama dengan orientasi pengguna, tidak ada putaran dan tidak ada `on_resize`. Karena itu, ambil ukuran di `draw()` dan `on_resize()`, jangan di kode level-atas.

Aplikasi boleh mengganti permintaannya kapan saja (mis. menu potret, permainan landscape); tiap perubahan memutar layar dengan animasi. Memanggil `lock_orientation` dengan nilai yang sama berulang kali aman dan tidak memutar ulang.

```lua
permissions({})

-- Game vertikal: selalu potret
screen.lock_orientation("portrait")

local px            -- posisi pemain; diisi saat draw() pertama (ukuran layar sudah potret)

function on_resize(w, h, orientation)
  px = w // 2       -- dipanggil sekali setelah layar selesai diputar
end

function draw()
  local W, H = screen.width(), screen.height()
  px = px or W // 2
  screen.clear(screen.rgb(8, 10, 24))
  screen.fill_circle(px, H - 20, 8, screen.rgb(80, 200, 255))
end
```

```lua
-- Menu potret, permainan landscape
local playing = false
screen.lock_orientation("portrait")

function start_game()
  playing = true
  screen.lock_orientation("landscape")   -- layar berputar; on_resize memberi ukuran baru
end

function end_game()
  playing = false
  screen.lock_orientation("portrait")    -- atau screen.unlock_orientation() untuk mengembalikan pilihan pengguna
end
```

#### Fungsi gambar

| Fungsi | Penggunaan |
|---|---|
| `screen.text(x, y, teks [, warna [, ukuran]])` | Menulis teks ASCII, maksimal 120 karakter. Font 6×8 piksel dikali `ukuran` 1..4 (default 1). Byte non-ASCII diabaikan. |
| `screen.line(x1, y1, x2, y2 [, warna])` | Menggambar garis. |
| `screen.pixel(x, y [, warna])` | Menggambar satu piksel. |
| `screen.rect(x, y, w, h [, warna])` | Persegi panjang tanpa isi (diabaikan bila `w` atau `h` ≤ 0). |
| `screen.fill_rect(x, y, w, h [, warna])` | Persegi panjang terisi. |
| `screen.round_rect(x, y, w, h, r [, warna])` | Persegi panjang bersudut membulat tanpa isi; `r` dibatasi setengah sisi terpendek. |
| `screen.fill_round_rect(x, y, w, h, r [, warna])` | Versi terisi. |
| `screen.circle(x, y, r [, warna])` | Lingkaran tanpa isi; `(x, y)` adalah pusat. |
| `screen.fill_circle(x, y, r [, warna])` | Lingkaran terisi. |
| `screen.triangle(x1, y1, x2, y2, x3, y3 [, warna])` | Segitiga tanpa isi. |
| `screen.fill_triangle(x1, y1, x2, y2, x3, y3 [, warna])` | Segitiga terisi. |
| `screen.gradient(x, y, w, h, warna1, warna2 [, vertikal])` | Gradasi linear dari `warna1` ke `warna2`; vertikal (atas ke bawah) bila `vertikal` dihilangkan atau `true`, horizontal bila `false`. |
| `screen.clear([warna])` | Mengisi seluruh area (default hitam). |
| `screen.color(warna)` | Menetapkan warna pena. |
| `screen.rgb(r, g, b)` | Menghasilkan warna dari komponen 0..255. |
| `screen.hsv(h, s, v)` | Menghasilkan warna dari `h` 0..359, `s` dan `v` 0..100. |
| `screen.width()` | Lebar area gambar saat ini: `320` (landscape) atau `240` (potret). |
| `screen.height()` | Tinggi area gambar saat ini: `192` (landscape) atau `272` (potret). |
| `screen.orientation()` | `"landscape"` atau `"portrait"`. |
| `screen.is_portrait()` | `true` bila layar sedang potret. |
| `screen.split(main, side, size [, size_potret [, gap]])` | Membagi layar menjadi dua area bernama yang berganti susunan menurut orientasi (lihat *Orientasi layar*). |
| `screen.lock_orientation(mode)` | Meminta orientasi `"portrait"`, `"landscape"`, atau `"auto"` selama aplikasi tampil; layar diputar sementara dan tombol rotate hilang. Mengembalikan `true`/`false` (lihat *Meminta orientasi tertentu*). |
| `screen.unlock_orientation()` | Melepas permintaan orientasi (sama dengan `lock_orientation("auto")`). |
| `screen.is_orientation_locked()` | `true` bila aplikasi sedang meminta orientasi tertentu. |

Argumen warna adalah bilangan bulat `0xRRGGBB` dan bukan posisi, jadi tidak menerima ekspresi. Radius `r` pada `round_rect` dan `circle` menerima ekspresi (persen dihitung dari sisi layar terpendek); ukuran huruf `ukuran` tetap bilangan bulat 1..4.

Contoh koordinat absolut (tetap berlaku dan tidak berubah):

```lua
screen.rect(8, 24, 112, 28)
screen.fill_circle(64, 38, 5)
screen.text(14, 58, "Halo", screen.rgb(255, 220, 90), 2)
```

Kapan memakai yang mana: koordinat absolut cocok untuk gambar piksel yang presisi (sprite, grid permainan, tata letak tetap). Posisi relatif cocok untuk antarmuka (header, kartu, tombol, teks tengah, status di sudut) karena tata letaknya mengikuti ukuran layar dan elemen di sekitarnya, dan tidak perlu menghitung ulang bila Anda mengubah satu ukuran.

Tidak ada buffer gambar pribadi atau akses piksel arbitrer dari Lua.

### Animasi loading bawaan (`loading`)

Aplikasi bisa memakai animasi loading yang sama dengan milik sistem. Loading buatan sendiri dengan fungsi `screen.*` tetap boleh.

| Fungsi | Tampilan |
| --- | --- |
| `loading.overlay(total [, opsi])` | Besar di tengah area aplikasi, latarnya digelapkan. |
| `loading.custom(x, y, sisi, total [, opsi])` | Di dalam kotak 1:1 yang ukuran dan posisinya Anda tentukan, latar tidak digelapkan. |

Keduanya **digambar per frame**: panggil di `draw()` selama proses berlangsung, paling akhir supaya berada di atas gambar lain. Berhenti dipanggil berarti loading hilang; tidak ada fungsi `show` / `hide`.

#### `total`: ukuran data diketahui atau tidak

`total` **wajib diisi**:

- angka lebih besar dari 0: ukuran data diketahui. Satuannya bebas (byte, potongan, langkah), asal sama dengan `done`;
- `false` (atau angka 0 ke bawah): tidak diketahui. **Cincin progres dan persentase dilarang.**

Mengisi `nil` atau tipe lain menghasilkan runtime error. Hati-hati bila `total` berasal dari variabel: tulis `total or false` bila variabelnya bisa `nil`.

#### Opsi

| Field | Bawaan | Arti |
| --- | --- | --- |
| `anim` | `true` | Tiga lingkaran pelangi berputar. |
| `ring` | `false` | Cincin progres. Butuh `total` yang diketahui. |
| `done` | `0` | Bagian yang sudah selesai; dibatasi ke 0 sampai `total`. |
| `number` | tidak ada | `"percent"` atau `"stopwatch"`. Hanya salah satu. `"percent"` butuh `total` yang diketahui. |
| `since` | tidak ada | **Wajib** untuk `"stopwatch"`: nilai `input.millis()` saat proses dimulai. Simpan sekali saja, jangan diisi ulang tiap frame. |

Stopwatch tampil dalam detik dengan satu angka di belakang koma, tanpa satuan. Persentase dibulatkan ke bawah, sehingga `100%` baru muncul saat `done` mencapai `total`.

#### Ukuran dan posisi (`custom`)

- `x, y` adalah titik acuan kotak (bawaan: pojok kiri-atas). Mendukung [ekspresi relatif](#sintaks-ekspresi) dan `screen.align`.
- `sisi` adalah lebar sekaligus tinggi kotak, minimal 40 dan maksimal sisi terpendek area aplikasi (192 pada landscape, 240 pada potret). Persen dihitung dari sisi terpendek itu. Nilai di luar batas dijepit.
- Kotak selalu digeser masuk ke dalam area aplikasi.
- Ukuran dan posisi tiap komponen di dalam kotak diatur sistem agar muat: animasi dan cincin mengisi kotak, angka berada di bawah animasi (atau di tengah cincin bila `anim = false`), dan angka tanpa komponen lain berada di tengah.
- Kotak ini menjadi `@prev`, sehingga bisa dipakai untuk menaruh teks di dekatnya.

Pada `overlay`, ukuran dan posisinya tetap (animasi 120×120 di tengah, angka di bawahnya) dan hanya area aplikasi yang digelapkan; bar judul dan bar navigasi tidak.

#### Nilai balik

`true`, atau `false, alasan`:

| `alasan` | Arti |
| --- | --- |
| `"total_unknown"` | `ring` atau `"percent"` diminta tanpa `total`. Bagian itu dibuang, komponen lain (bila ada) tetap digambar. |
| `"empty"` | Tidak ada komponen untuk digambar. |
| `"limit"` | Lebih dari 4 loading dalam satu frame. |

#### Hal yang perlu diperhatikan

- **Sentuhan tidak diblokir**, termasuk saat `overlay` tampil. Abaikan input di callback Anda selama proses berjalan.
- Back tetap mengikuti aturan aplikasi; `loading` tidak membatalkan proses apa pun.
- Panggil paling banyak satu `overlay` per frame (dua kali berarti latar digelapkan dua kali).
- Jaga `sisi` dan urutan pemanggilan tetap sama antar frame. Mengubahnya membuat animasi mulai ulang atau ekornya meloncat.
- **Di simulator,** `loading` belum tentu tersedia. Bila program juga dijalankan di sana, periksa dulu dengan `if loading then ... end`.

#### Contoh

Tekan SW untuk memulai. Tiga detik pertama ukuran data belum diketahui, sesudahnya diketahui.

```lua
permissions({})

local mulai = nil

function on_sw(pressed)
  if pressed and not mulai then mulai = input.millis() end
end

function draw()
  screen.text(8, 8, "Tekan SW untuk mulai")
  if not mulai then return end

  local lama = input.millis() - mulai
  if lama < 3000 then
    loading.overlay(false, { number = "stopwatch", since = mulai })
  elseif lama < 8000 then
    loading.overlay(5000, { done = lama - 3000, ring = true, number = "percent" })
  else
    mulai = nil
  end
end
```

Versi kecil di pojok kanan atas, tanpa menutup layar:

```lua
screen.align("right", "top")
loading.custom("100%-8", 8, 64, 200, { done = 50, ring = true, number = "percent" })
screen.align()
```

### Input

| Fungsi | Hasil |
|---|---|
| `input.touch(pad)` | Status sentuh pad, dengan `pad` bernilai 1 sampai 4. |
| `input.sw()` | `true` selama sakelar SW rotary encoder tertekan. |
| `input.millis()` | Waktu perangkat dalam milidetik (`millis()` Arduino). |

Callback input bersifat opsional:

| Callback | Argumen | Perilaku |
|---|---|---|
| `on_touch(pad, touched)` | Nomor pad 1–4 dan boolean | Dipanggil saat status stabil setiap pad berubah, baik saat disentuh maupun dilepas. Ini bukan callback klik, klik ganda, atau tahan. |
| `on_sw(pressed)` | Boolean | Dipanggil saat SW ditekan (`true`) dan dilepas (`false`) selama aplikasi masih berjalan. Menahan SW tidak lagi keluar dari aplikasi: tahan SW bebas dipakai aplikasi (lihat di bawah untuk pewaktuan klik dan tahan). Jika aplikasi keluar saat SW masih ditekan, callback release dikirim lebih dulu. |
| `on_swipe(direction)` | `"left"` atau `"right"` | Dipanggil saat firmware mendeteksi gesture swipe yang valid. Gesture turun dipetakan ke `"right"` dan gesture naik ke `"left"` oleh pemetaan pad firmware. |
| `on_encoder(step)` | Integer `+1` atau `-1` | Dipanggil sekali untuk setiap langkah encoder. Putaran cepat dikirim sebagai beberapa callback langkah, bukan satu delta besar. |
| `on_pointer(state, x, y)` | `"down"`/`"move"`/`"up"` dan koordinat | Sentuhan layar mentah; lihat [Layar sentuh](#layar-sentuh-koordinat-jari). |
| `on_text(text, submitted)` | String dan boolean | Hasil `keyboard.request()`: dipanggil sekali setelah pengguna menutup keyboard virtual. Lihat bagian [Keyboard virtual](#keyboard-virtual-input-teks). |

Callback input tidak menerima klik tunggal/ganda atau event hold. Touch callback melaporkan transisi kontak yang sudah distabilkan, sehingga satu gerakan swipe dapat memicu transisi sentuh dan callback swipe. Tahan SW bebas dipakai aplikasi dan tidak lagi mengeluarkan aplikasi. Firmware menunggu ±500 ms setelah SW ditekan untuk membedakan screenshot, sehingga klik singkat dikirim sebagai `on_sw(true)` lalu `on_sw(false)` berurutan saat SW dilepas, sedangkan SW yang ditahan ≥ 500 ms mengirim `on_sw(true)` pada saat itu dan `on_sw(false)` saat dilepas. Aplikasi dapat mengukur lama tahan dari selisih waktu kedua callback (misalnya dengan penghitung frame di `draw()`).

Pintasan sistem yang tetap dimiliki firmware pada SW dan encoder: SW ditahan sambil memutar encoder zig-zag = screenshot. Selama penentuan itu (SW ditekan kurang dari ±500 ms) putaran encoder tidak dikirim sebagai `on_encoder`; setelah SW ditahan ≥ 500 ms putaran kembali menjadi `on_encoder`. Keluar dari aplikasi dilakukan dengan mengetuk tombol x di kanan bar judul (24 px teratas), yang membuka dialog Suspend/Close.

GPIO3 dan GPIO7 memakai margin 1,35× hanya pada ambang yang berasal dari span sentuhan terkonfirmasi. Lantai tap dan swipe dari MAD/noise peak dibatasi masing-masing 400 dan 240 hitungan agar derau RF tidak menaikkan ambang tanpa batas sebelum sentuhan pertama. Pulsa swipe pada kedua pad harus bertahan minimal 14 ms dan sentuhan stabil minimal 120 ms. Nilai ini kompromi perangkat lunak; kabel touch yang panjang dan berdekatan dengan MT3608/RF tetap dapat memerlukan perbaikan routing atau shielding.

Jika sentuhan tetap tidak terbaca, aktifkan `TOUCH_DEBUG` di sketch sementara dan periksa baseline, MAD, noise peak, span, serta ambang tiap pad melalui Serial saat radio dan MT3608 berada pada kondisi operasional. Pastikan kalibrasi berlangsung saat semua pad tidak disentuh. Ambang disetel khususnya pada `touchPadTapFloor()` dan parameter `TOUCH_*` di sketch; jangan menaikkan ambang global berdasarkan ghost touch satu pad.

Contoh membaca status saat menggambar:

```lua
permissions({})

function draw()
  screen.text(4, 24, input.touch(1) and "PAD 1 DOWN" or "PAD 1 UP")
  screen.text(4, 40, input.sw() and "SW DOWN" or "SW UP")
end
```

### Layar sentuh (koordinat jari)

Aplikasi dapat menerima koordinat jari di layar LCD. Ada dua cara, dan memakai salah satunya sudah cukup untuk mengaktifkan **mode pointer**:

| Cara | Penggunaan |
|---|---|
| `on_pointer(state, x, y)` | Callback event. Cukup mendefinisikan fungsi ini agar mode pointer aktif. |
| `input.pointer()` | Polling di `draw()`. Menghasilkan tiga nilai `down, x, y`, atau `nil` bila layar sentuh tidak ada. Memanggilnya menyalakan mode pointer selama ±1,5 detik sejak panggilan terakhir. Ia dibungkus di atas resource `input.touch`, sehingga `x` dijepit 0..319 dan `y` dijepit 0..215 oleh skema; untuk koordinat penuh di potret (`y` sampai 271) pakai `on_pointer`. |

Argumen `on_pointer`:

| Argumen | Isi |
|---|---|
| `state` | `"down"` saat jari menyentuh, `"move"` saat posisinya berubah, `"up"` saat jari diangkat. |
| `x`, `y` | Koordinat piksel di **area aplikasi**: `x` 0..`screen.width()-1`, `y` 0..`screen.height()-1` (landscape 0..319 × 0..191, potret 0..239 × 0..271). Titik `(0, 0)` berada tepat di bawah bar judul sistem, sama dengan koordinat `screen.*`. Pada `"up"` yang dikirim adalah posisi terakhir jari. |

Di mode pointer, layar **tidak lagi berperan sebagai SW dan pad touch**: ketuk tidak menjadi klik SW, tahan tidak menjadi tahan SW, seret vertikal tidak menjadi `on_encoder`, dan usap horizontal tidak menjadi `on_swipe`. Seluruh sentuhan di area aplikasi dikirim apa adanya sebagai koordinat dan status tekan. Hal yang tetap dimiliki sistem:

- Bar judul (24 px teratas): hanya hiasan, tombol x di kanan tidak berfungsi. Keluar dari aplikasi lewat handle navigasi sistem (seret ke atas = Home, ke kiri = Back, ke kanan = Recents).
- Pad touch fisik, tombol SW fisik, dan encoder fisik tetap mengirim `on_touch`, `on_sw`, `on_swipe`, dan `on_encoder` seperti biasa.
- Handle navigasi sistem, tombol *rotate* di kanan bar navigasi (bila aplikasi tidak mengunci orientasi), dan keyboard virtual tetap menang atas aplikasi.

Aplikasi yang tidak memakai `on_pointer` maupun `input.pointer()` berperilaku seperti sebelumnya (ketuk = SW, seret = encoder, usap = swipe).

`"move"` hanya dikirim bila koordinat berubah dibanding event sebelumnya.

Contoh menggambar titik di bawah jari dan tombol yang bisa ditekan, dengan hit-test memakai posisi relatif:

```lua
permissions({})

local px, py, down = 0, 0, false
local pressed = 0

function draw()
  screen.clear(screen.rgb(10, 12, 24))

  -- Tombol di tengah; kotaknya diberi nama agar bisa dipakai untuk hit-test
  screen.align("center", "middle")
  screen.fill_round_rect("50%", "50%", "40%", "20%", 10, screen.rgb(40, 120, 200))
  screen.name("tombol")
  local bx, by, bw, bh = screen.box("tombol")
  screen.text("50%", "50%", "Ditekan: " .. pressed, screen.rgb(255, 255, 255))

  if down then
    screen.fill_circle(px, py, 6, screen.rgb(255, 220, 90))
    if px >= bx and px < bx + bw and py >= by and py < by + bh then
      screen.align("center", "top")
      screen.text("50%", "@tombol.bottom+8", "di dalam tombol", screen.rgb(120, 255, 160))
    end
  end
end

function on_pointer(state, x, y)
  px, py = x, y
  down = state ~= "up"
  if state == "down" then pressed = pressed + 1 end
end
```

Polling tanpa callback:

```lua
permissions({})

function draw()
  local down, x, y = input.pointer()
  if down then screen.fill_circle(x, y, 5) end
end
```

### Buzzer

```lua
sound.buzzer(frequency_hz, duration_ms)
```

- Frekuensi yang diizinkan: 100–10.000 Hz.
- Durasi yang diizinkan: 1–2.000 ms.
- Perintah diabaikan saat buzzer dimute pada sistem.

Contoh: `sound.buzzer(2200, 50)`.

### Sensor gerak (IMU)

> `imu.*`, `device.*`, `rgb.*`, `mic.level`, `sound.buzzer`, dan `input.touch/sw/millis` adalah pembungkus tipis di atas `vyn.request` (tabel resource di atas). Data, satuan, dan rentangnya identik.

Nilai berasal dari resource `motion.*`; pada perangkat ini sumbernya MPU6050 yang sudah difilter firmware (filter Kalman), tetapi aplikasi hanya melihat nilai kanonik. Hanya nilai sudut dan percepatan yang tersedia; tidak ada data mentah gyro atau log.

| Fungsi | Hasil |
|---|---|
| `imu.angle()` | Tiga angka `x, y, z`: sudut dalam derajat. |
| `imu.accel()` | Tiga angka `x, y, z`: percepatan dalam g. |

Kedua fungsi menghasilkan `nil` bila sensor belum siap. Sensor dibangunkan otomatis pada panggilan pertama dan butuh sekitar 0,2 detik sebelum nilainya tersedia, jadi periksa `nil` terutama di awal program. Sensor akan tidur lagi sendiri bila program berhenti memanggilnya.

Sumbu mengikuti layar: **X** = kanan layar, **Y** = atas layar, **Z** = keluar layar (ke arah pengguna). Posisi acuan 0° adalah perangkat tegak.

| Sudut | Arti |
|---|---|
| `x` (pitch) | -90 sampai 90. `+90` bila layar menghadap ke atas, `-90` bila menghadap ke bawah. |
| `y` (yaw) | -180 sampai 180. Relatif terhadap posisi saat sensor bangun dan hanyut pelan; bukan arah kompas. |
| `z` (roll) | -180 sampai 180. `0` tegak, positif bila sisi kanan layar terangkat. Tidak stabil saat perangkat rebah rata (layar menghadap atas/bawah). |

Percepatan termasuk gravitasi: perangkat diam dan tegak menghasilkan sekitar `x=0, y=1, z=0`.

```lua
permissions({})

function draw()
  local ax, ay, az = imu.accel()
  local px, py, pz = imu.angle()
  if ax then
    screen.text(4, 18, string.format("Roll: %d", math.floor(pz)))
    screen.text(4, 30, string.format("Acc Y: %.2f g", ay))
  else
    screen.text(4, 18, "Sensor belum siap")
  end
end
```

### Baterai, suhu, dan waktu

| Fungsi | Hasil |
|---|---|
| `device.battery()` | Persentase baterai, bilangan bulat 0–100. |
| `device.temperature()` | Suhu chip ESP32-S3 dalam °C (angka pecahan). |
| `device.time()` | Tabel waktu lokal, atau `nil` bila jam belum sinkron. |

Field tabel `device.time()`:

| Field | Isi |
|---|---|
| `weekday` | Hari dalam minggu: 1 = Senin sampai 7 = Minggu. |
| `day` | Tanggal (1–31). |
| `month` | Bulan (1–12). |
| `year` | Tahun, misalnya `2026`. |
| `hour` | Jam (0–23). |
| `minute` | Menit (0–59). |
| `second` | Detik (0–59). |

```lua
permissions({})

local days = {"Sen", "Sel", "Rab", "Kam", "Jum", "Sab", "Min"}

function draw()
  local t = device.time()
  if t then
    screen.text(4, 18, days[t.weekday] .. " " .. t.day .. "/" .. t.month .. "/" .. t.year)
    screen.text(4, 30, string.format("%02d:%02d:%02d", t.hour, t.minute, t.second))
  end
  screen.text(4, 44, "Baterai: " .. device.battery() .. "%")
  screen.text(4, 54, string.format("Suhu: %.1f C", device.temperature()))
end
```

### LED RGB

LED RGB onboard normalnya berputar warna sendiri (ambient). Program tidak perlu memanggil apa pun untuk itu. Program hanya perlu mengambil alih bila ingin mengatur warnanya sendiri.

| Fungsi | Perilaku |
|---|---|
| `rgb.set(r, g, b)` | Mengambil alih LED dengan warna tetap. Setiap komponen bilangan bulat 0–255. `rgb.set(0, 0, 0)` mematikan LED. |
| `rgb.auto()` | Melepas kontrol dan mengembalikan LED ke ambient normal. |

Kontrol dilepas otomatis saat program berhenti atau keluar ke menu. Warna dikalikan batas kecerahan firmware, jadi 255 tidak berarti kecerahan LED penuh. Nilai di luar 0–255 menghasilkan runtime error. Pemanggilan `rgb.set` tidak perlu diulang tiap frame; cukup saat warna berubah.

```lua
local alert = false

function on_touch(pad, touched)
  if not touched then return end
  alert = not alert
  if alert then rgb.set(255, 0, 0) else rgb.auto() end
end
```

### Mikrofon (`mic`)

Mikrofon punya dua bentuk yang terpisah:

- **Tingkat suara**: `mic.level()`, satu angka kenyaringan relatif. Murah, aman dipanggil tiap frame.
- **Aliran gelombang mentah** (API 6): `mic.start()` lalu `mic.read()` mengambil sampel suara apa adanya. Cocok untuk pengukur suara, tuner, deteksi tepuk, visualizer gelombang, atau rekaman buatan program sendiri.

Aliran adalah **aliran sampel, bukan rekaman**. Formatnya tetap: **int16 little-endian, mono, `mic.state().rate` Hz (8000), terpusat di nol**. Firmware hanya menyimpan ring buffer **2 detik** (16.000 sampel); program yang terlambat membaca kehilangan sampel **tertua**, dan jumlahnya dilaporkan (`lost`). Aliran tidak ada hubungannya dengan `speech`: program bebas memakainya dan baru memberikan hasilnya ke [`speech.transcribe`](#suara-ke-teks-speech) bila mau.

| Fungsi | Hasil |
|---|---|
| `mic.available()` | `true` bila perangkat punya aliran mikrofon (sama dengan `vyn.has("mic.stream")`). |
| `mic.start()` | `true` bila mulai mencuplik. Gagal: `nil, galat` (tabel galat: `{ event = "start", ok = false, resource = "mic.stream", ts, error, stage, detail }`). Kode umum: `busy` (keyboard bawaan sedang memakai mikrofon, atau aliran sudah berjalan), `no_memory`, `unsupported`. |
| `mic.stop()` | Berhenti mencuplik; `true` bila memang ada yang dihentikan. Sampel yang tersisa di ring buffer **masih bisa dibaca**. |
| `mic.read([max [, fmt]])` | `data, count, first, lost`. `max` = 1..4096 (default 1024; di luar itu error Lua). `fmt` = `"pcm16"` (default, 2 byte per sampel) atau `"ulaw"` (G.711, 1 byte per sampel, separuh memori). `data` = string biner; `count` = jumlah **sampel** di `data` (0 bila belum ada); `first` = nomor urut sampel pertama sejak `mic.start()` (0, 1, 2, ...); `lost` = sampel yang terbuang tepat **sebelum** `first` karena program terlambat membaca. |
| `mic.state()` | Tabel `{ active, rate, available, total, lost, level }`: sedang mencuplik, laju (Hz), sampel yang menunggu dibaca, sampel tercuplik sejak `start`, sampel terbuang sejak `start`, tingkat suara 0..100. |
| `mic.level()` | Tingkat suara 0 (sunyi) sampai 100 (keras), skala relatif (bukan desibel). Tetap berfungsi saat aliran aktif. `nil` bila mikrofon sedang dipakai keyboard bawaan. |
| `mic.unpack(data [, i [, j]])` | Ubah string `pcm16` menjadi tabel bilangan bulat (-32768..32767). `i`, `j` = rentang sampel (mulai 1). **Maksimal 4096 sampel** sekali panggil. |
| `mic.pack(tabel)` | Kebalikannya: tabel angka menjadi string `pcm16`; nilai dijepit ke -32768..32767. **Maksimal 8192 sampel** sekali panggil. |

Aturan penting:

- **Satu mikrofon, satu pemilik.** Selama aliran aplikasi aktif, tombol mik keyboard bawaan menolak mulai, dan sebaliknya `mic.start()` gagal `busy` selama keyboard memakainya.
- **Sistem yang menghentikan aliran** saat aplikasi meninggalkan layar atau layar mati; `mic.state().active` menjadi `false`. Saat aplikasi ditutup, aliran dan sisa sampelnya dibuang. Selalu periksa `active` sebelum menganggap aliran masih berjalan.
- **Baca tiap frame di `draw()`.** Pada ±30 frame per detik, 8000 Hz berarti ±270 sampel baru per frame; `mic.read(512)` atau `mic.read(1024)` cukup. Ring buffer hanya 2 detik, jadi jangan menunda pembacaan lama.
- **Hemat memori.** `pcm16` 4096 sampel = 8 KB string, dan `mic.unpack` menjadikannya tabel 4096 angka. Untuk rekaman panjang simpan potongan `mic.read(n, "ulaw")` (separuh memori) lalu kirim ke `speech.transcribe`.
- Selama `mic.read` / `mic.unpack` dipakai dalam loop, ingat batas 30.000 instruksi per callback: proses sampel secukupnya per frame.

```lua
permissions({ mic = "Membaca suara dari mikrofon" })

-- Pengukur suara + gelombang: sentuh pad untuk mulai/berhenti.
local running, peak, wave = false, 0, {}
local info = "Sentuh untuk mulai"

function on_touch(pad, touched)
  if not touched then return end
  if running then
    mic.stop(); running = false; info = "Berhenti"
  else
    local ok, err = mic.start()
    if ok then running = true; info = "Mendengarkan..." else info = err.stage .. ": " .. err.error end
  end
end

function draw()
  screen.clear()
  if running then
    if not mic.state().active then running = false; info = "Dihentikan sistem" end
    local data, count, first, lost = mic.read(256)
    if count > 0 then
      wave = mic.unpack(data)
      peak = 0
      for i = 1, #wave do local v = math.abs(wave[i]); if v > peak then peak = v end end
    end
  end
  screen.text(4, 4, info)
  screen.text(4, 16, "Puncak: " .. peak .. "  Level: " .. (mic.level() or 0))
  local mid = screen.rel("60%", "y")
  screen.line(0, mid, "100%", mid, screen.rgb(60, 60, 60))
  for i = 1, #wave, 2 do
    local x = math.floor((i - 1) * screen.width() / #wave)
    screen.pixel(x, mid + math.floor(wave[i] * 40 / 32768), screen.rgb(0, 255, 160))
  end
end
```

Di simulator, aliran memakai mikrofon browser (butuh izin; diturunkan ke 8000 Hz, mono, int16, ring buffer 2 detik, `lost` dan `first` berlaku sama). Bila izin ditolak atau tidak ada mikrofon, aliran disintesis dari slider **mic level** (derau), jadi program tetap bisa diuji.

### Keyboard virtual (input teks)

Program dapat meminta pengguna mengetik teks lewat keyboard virtual perangkat (carousel karakter yang sama dengan chat). Program tidak menggambar atau mengendalikan keyboard; ia hanya meminta teks dan menerima hasilnya di callback `on_text`.

```lua
keyboard.request(prompt [, initial [, max_len]])
```

| Argumen | Isi |
|---|---|
| `prompt` | String petunjuk yang tampil di kolom teks selama kolom masih kosong. ASCII cetak, maksimal 15 karakter (sisanya dipotong). |
| `initial` | Opsional. Isi awal kolom teks (default kosong). Dipotong sesuai `max_len`. |
| `max_len` | Opsional. Panjang teks maksimum, bilangan bulat 1–4000 (default 32). Di luar rentang ini menghasilkan runtime error. |

`keyboard.request` **tidak memblokir** dan menghasilkan `true` bila permintaan diterima, atau `false` bila ditolak karena permintaan sebelumnya masih terbuka. Keyboard dibuka firmware segera setelah callback yang memanggilnya selesai. Hasilnya datang lewat callback:

| Callback | Perilaku |
|---|---|
| `on_text(text, submitted)` | `submitted = true` dan `text` berisi teks bila pengguna menekan ikon kirim (teks boleh kosong). `submitted = false` dan `text = ""` bila pengguna membatalkan lewat ikon tutup. Dipanggil tepat sekali per permintaan yang diterima. |

Selama keyboard terbuka, `draw()` dan callback input (`on_touch`, `on_sw`, `on_swipe`, `on_encoder`) dijeda, lalu berlanjut setelah `on_text` dipanggil. Program tetap berjalan dan state-nya tidak hilang. Keyboard hanya mendukung ASCII; karakter lain diabaikan. Tombol mikrofon di keyboard (speech-to-text) hanya aktif bila Wi-Fi terhubung, dan hasilnya tetap masuk ke kolom teks. Jika program dihentikan, dihapus, atau layar berpindah ke laman lain selagi keyboard terbuka, permintaan dibatalkan dan `on_text` tidak dipanggil. Di dalam `on_text` program boleh langsung memanggil `keyboard.request` lagi.

**Memanggil dari tombol SW.** Bila `keyboard.request` dipanggil saat SW sedang ditekan (misalnya di `on_sw(true)`), firmware menunggu SW dilepas dulu. Keyboard baru terbuka setelah SW dilepas, baik pada klik singkat maupun pada SW yang ditahan. Bila penekanan itu ternyata dipakai sebagai screenshot, permintaan dibuang dan `on_text("", false)` dipanggil. Bila dipanggil dari `on_sw(false)`, `draw()`, atau callback lain, keyboard terbuka segera.

Karena permintaan dibuka setelah callback selesai, jangan mengandalkan `keyboard.request` di tingkat teratas chunk saat aplikasi pertama kali dimuat; panggil dari `draw()` atau callback input, atau gunakan flag seperti pada contoh.

```lua
permissions({})

local name = storage.get("name") or "(kosong)"
local asked = false

function draw()
  screen.text(4, 18, "Nama:")
  screen.text(4, 30, name)
  screen.text(4, 50, "Klik SW: ganti nama")
end

function on_sw(pressed)
  if pressed and not asked then
    asked = keyboard.request("Nama", name ~= "(kosong)" and name or "", 16)
  end
end

function on_text(text, submitted)
  asked = false
  if submitted and #text > 0 then
    name = text
    storage.set("name", name)
  end
end
```

### Internet (`net`)

Aplikasi dapat mengakses internet lewat **ponsel** yang tersambung (aplikasi Native): jam mengirim permintaan lewat relay BLE, ponsel menjalankan HTTP/TLS sungguhan, lalu jawabannya kembali ke jam. Resource: `net.http` (`vyn.has("net.http")`, `net.online()`, atau `vyn.request("device.info").data.net`). Tanpa ponsel yang tersambung, permintaan langsung gagal dengan galat `link` / `disconnected`.

**Asinkron, tidak pernah memblokir.** `net.request` hanya memulai permintaan dan langsung kembali dengan sebuah `id`. Hasilnya tiba kemudian: lewat **callback** `callback(res, id)` yang dipanggil sebelum `draw()` frame berikutnya, atau lewat **polling** `net.poll(id)` di `draw()`. Pilih salah satu cara untuk setiap permintaan. Aplikasi hanya melihat bentuk kanonik (status HTTP, header berhuruf kecil, body berupa byte mentah, dan galat berstruktur), bukan detail jalur BLE atau ponsel.

| Fungsi | Hasil |
|---|---|
| `net.request(opsi [, callback])` | Memulai permintaan. Sukses: `id` (integer). Gagal: `nil, galat` (tabel galat, bentuknya sama dengan hasil gagal di bawah, `id = 0`). `opsi` adalah tabel (lihat di bawah). |
| `net.request(url [, callback])` | Singkatan untuk GET. |
| `net.get(url [, opsi [, callback]])`, `net.head(...)`, `net.delete(...)` | Pintasan; `method` dan `url` diisi otomatis. |
| `net.post(url, body_atau_form [, opsi [, callback]])`, `net.put(...)`, `net.patch(...)` | Pintasan dengan isi: argumen ke-2 berupa **string** menjadi `body`, berupa **tabel** menjadi `form`. |
| `net.poll(id)` | `nil` bila masih berjalan; **tabel hasil** sekali saja bila sudah selesai (setelah itu `id` dilepas); `false` bila `id` tidak dikenal atau sudah diambil. |
| `net.cancel(id)` | Membatalkan permintaan. `true` bila ada, `false` bila `id` tidak dikenal. Tidak ada callback setelahnya. |
| `net.pending()` | Jumlah permintaan milik aplikasi ini yang belum selesai dan belum diambil. |
| `net.online()` | `true` bila ponsel tersambung. |
| `net.urlencode(teks)` | Percent-encoding (`A-Z a-z 0-9 - _ . ~` tetap, sisanya `%XX`). |
| `net.base64(teks)`, `net.unbase64(teks)` | Base64. `unbase64` juga menerima base64url dan menghasilkan `nil, "invalid base64"` bila tidak valid. |
| `net.basic_auth(user [, pass])` | String `"Basic ..."` siap dipakai sebagai nilai header `Authorization`. |

Opsi `net.request` (hanya `url` yang wajib):

| Opsi | Tipe | Arti |
|---|---|---|
| `url` | string | `http://` atau `https://`, maksimal 512 karakter. Fragmen `#...` dibuang (tidak pernah dikirim). Spasi dan karakter kontrol ditolak: encode dengan `net.urlencode`. |
| `method` | string | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, atau `HEAD` (huruf besar/kecil boleh). Default `GET`, atau `POST` bila ada `body` / `form`. |
| `headers` | tabel `{nama = nilai}` | Nilai berupa string atau angka. Maksimal 12 header, total ≤ 1536 byte. |
| `query` | tabel `{nama = nilai}` | Ditambahkan ke URL sebagai `?a=1&b=2` (atau `&...` bila URL sudah punya `?`). Nama dan nilai **di-encode otomatis**; jangan di-encode dua kali. Nilai: string, angka, atau boolean. |
| `form` | tabel `{nama = nilai}` | Dikirim sebagai `application/x-www-form-urlencoded` (di-encode otomatis). Tidak boleh bersamaan dengan `body`. |
| `body` | string | Isi mentah (teks, JSON, ...). Tidak boleh untuk `GET` / `HEAD`. |
| `content_type` | string | Mengisi header `Content-Type`; menang atas `Content-Type` di `headers`. Untuk `form` otomatis `application/x-www-form-urlencoded`. |
| `timeout` | ms | 1000..60000, default 15000. |
| `max_response` | byte | 1..98304, default 16384. Jawaban yang lebih besar **dipotong** (`truncated = true`), bukan galat. |
| `redirect` | boolean | Ikuti redirect (default `true`). |

Header yang diatur ponsel dan **tidak boleh** dipakai aplikasi: `Host`, `Content-Length`, `Connection`, `Transfer-Encoding`, `Upgrade`, `Expect`, `TE`, `Trailer`, `Keep-Alive`, `Accept-Encoding`, `X-HTTP-Method-Override`, serta semua yang berawalan `Proxy-` atau `Sec-`. Memakainya menghasilkan galat `app` / `bad_request`.

Batas: body permintaan ≤ 32768 byte; **maksimal 4 permintaan berjalan sekaligus per aplikasi** (yang kelima ditolak dengan `app` / `too_many_requests`; tunggu satu selesai). Perangkat menjalankan beberapa permintaan secara paralel dan menjadwalkan sisanya.

#### Hasil

Callback dan `net.poll` memberi tabel envelope yang bentuknya selalu sama:

```lua
-- jawaban HTTP diterima (status berapa pun, termasuk 404 / 500)
{ ok = true, resource = "net.http", ts = 123456, id = 3,
  data = { status = 200, success = true, reason = "OK",
           headers = { ["content-type"] = "application/json" },
           body = "...", bytes = 1234, truncated = false, elapsed_ms = 840 } }
-- gagal di jalur (tidak ada jawaban HTTP)
{ ok = false, resource = "net.http", ts = 123456, id = 3,
  error = "timeout", stage = "net", detail = "Request timed out" }
```

| Field `data` | Arti |
|---|---|
| `status`, `reason` | Kode dan teks status HTTP. |
| `success` | `true` bila `status` 200..299. |
| `headers` | Tabel `nama = nilai`; nama huruf kecil. Header berulang: yang terakhir menang. |
| `body` | Isi jawaban sebagai string Lua (byte mentah, bisa biner). |
| `bytes` | Panjang `body` dalam byte. |
| `truncated` | `true` bila jawaban lebih besar dari `max_response` dan dipotong. |
| `elapsed_ms` | Waktu dari permintaan dimulai sampai jawaban tiba. |

**Status HTTP 4xx/5xx bukan galat transport:** tetap `ok = true` dengan `data.status = 404` dan seterusnya. Periksa `data.success` atau `data.status`. `ok = false` hanya bila tidak ada jawaban HTTP yang bisa dipakai.

#### Galat

Setiap galat membawa **tahap** (di mana gagalnya), **kode** (`error`), dan pesan (`detail`):

| `stage` | Artinya | Kode yang umum |
|---|---|---|
| `app` | Ditolak sebelum menyentuh apa pun | `bad_request` (parameter salah; `detail` menjelaskan), `too_many_requests`, `cancelled` |
| `device` | Gagal di jam sebelum dikirim | `no_memory`, `queue_full`, `unsupported` (perangkat tanpa provider internet) |
| `link` | Tautan jam ↔ ponsel | `disconnected` (ponsel tidak tersambung), `upload_failed`, `timeout` (ponsel tidak menjawab) |
| `phone` | Di ponsel, sebelum menyentuh internet | tidak ada internet, HTTP polos (`http://`) diblokir, alamat lokal diblokir. Kodenya ditentukan aplikasi Native; andalkan `stage` dan `detail`, bukan kode tertentu |
| `net` | Di internet | `dns`, `connect`, `timeout`, `tls`, `io`, `redirect` |
| `response` | Jawaban diterima tetapi tidak bisa dipakai | `too_large`, `malformed` |

Kesalahan **tipe** pada argumen (misalnya `url` bukan string, `timeout` bukan angka, `body` dan `form` sekaligus, callback bukan fungsi) melempar runtime error Lua dan menghentikan aplikasi, seperti API lain. Semua kegagalan lain (URL tidak valid, header terlarang, terlalu banyak permintaan, ponsel putus) **tidak** melempar error: `net.request` mengembalikan `nil, galat`, atau galat tiba di callback / `net.poll`.

#### Aturan penting

- Semua permintaan milik aplikasi dibatalkan otomatis saat aplikasi ditutup, disuspend, atau error. Callback tidak dipanggil lagi.
- Callback boleh langsung meminta permintaan baru; slotnya sudah bebas saat callback dipanggil. Tiap callback punya anggaran instruksi sendiri (±30.000).
- `body` disalin ke memori Lua dan ikut dihitung dalam batas alokasi interpreter (512 KiB dengan PSRAM, **48 KiB tanpa PSRAM**). Pilih `max_response` sekecil yang cukup. Jangan menyimpan banyak jawaban besar sekaligus.
- Tidak ada pustaka JSON. Ambil nilai dari jawaban kecil dengan `string.match` / `string.find`, dan jangan mengurai jawaban besar dalam satu panggilan (batas ±30.000 instruksi per callback atau `draw()`); bagi pekerjaannya ke beberapa frame.
- Jangan menaruh kunci API atau token di source program: source tersimpan di katalog. Bila perlu, minta pengguna mengetiknya lewat [keyboard virtual](#keyboard-virtual-input-teks) dan simpan di `storage`.
- Permintaan memakai baterai dan tautan BLE yang lambat. Jangan mengirim permintaan setiap frame; kirim saat ada aksi pengguna atau dengan jeda wajar, dan pakai `net.pending()` / flag agar tidak menumpuk.

Contoh dengan callback (SW memulai, hasil tampil di layar):

```lua
permissions({ internet = "Mengambil data dari server" })

local status = "Tekan SW untuk mengambil data"
local req = nil

local function on_result(res)
  req = nil
  if not res.ok then
    status = res.stage .. "/" .. res.error             -- mis. link/disconnected, net/timeout
  elseif not res.data.success then
    status = "HTTP " .. res.data.status                 -- mis. 404
  else
    local temp = res.data.body:match('"temp"%s*:%s*(-?[%d%.]+)')
    status = temp and ("Suhu: " .. temp .. " C") or "Data tidak dikenali"
  end
end

function draw()
  screen.clear(screen.rgb(10, 12, 24))
  screen.text(4, 8, status, screen.rgb(255, 255, 255))
end

function on_sw(pressed)
  if not pressed or req then return end
  if not net.online() then status = "Ponsel tidak tersambung"; return end
  local id, err = net.get("https://api.example.com/weather",
                          { query = { city = "Semarang" }, timeout = 8000, max_response = 2048 }, on_result)
  if id then req = id; status = "Mengambil..." else status = err.detail end
end
```

Contoh polling dengan POST form (tabel menjadi `form`):

```lua
permissions({ internet = "Mengambil data dari server" })

local id, result = nil, "-"

function on_sw(pressed)
  if not pressed or id then return end
  local err
  id, err = net.post("https://api.example.com/echo", { name = "VYN", n = 3 })
  if not id then result = err.detail end
end

function draw()
  if id then
    local res = net.poll(id)                            -- nil = masih berjalan
    if res then
      id = nil
      result = res.ok and ("HTTP " .. res.data.status) or (res.stage .. "/" .. res.error)
    end
  end
  screen.clear()
  screen.text(4, 8, result)
end
```

**Di simulator,** permintaan dijalankan dengan `fetch()` browser, jadi "internet perangkat" adalah koneksi komputer Anda. Validasi, batas, bentuk hasil, dan galat tahap `app` identik dengan perangkat. Kotak **Ponsel tersambung** di panel simulator mensimulasikan ponsel putus (`link` / `disconnected`, juga untuk `speech`); HTTP polos dan alamat lokal ditolak dengan tahap `phone` (kode `blocked` di simulator). Perbedaan yang perlu diingat:

- **CORS berlaku di simulator.** Server harus mengizinkan origin halaman creator; bila tidak, hasilnya `net` / `connect` dengan pesan yang menyebut CORS. Di perangkat tidak ada CORS, jadi permintaan yang gagal di simulator karena CORS bisa tetap berhasil di jam.
- Browser tidak membedakan `dns`, `connect`, dan `tls`; semuanya muncul sebagai `connect`. Header jawaban terbatas pada yang diekspos server (`Access-Control-Expose-Headers`).
- `body` diperlakukan sebagai teks UTF-8; body biner tidak dipertahankan byte demi byte (simulator memberi peringatan di log).
- `redirect = false` tidak bisa menampilkan jawaban 3xx di browser (hasilnya `net` / `redirect`).
- Antrean paralel jam (beberapa permintaan jalan, sisanya antre) tidak disimulasikan; hanya batas 4 permintaan per aplikasi yang berlaku.

### Suara ke teks (`speech`)

Mengubah **audio yang diberikan program** menjadi teks **offline**: tanpa internet, tanpa kunci API, tanpa layanan pihak ketiga. Mesinnya Whisper Small (Q5_1, multibahasa) yang berjalan di aplikasi Native (ponsel). Resource: `speech.transcribe` (`vyn.has("speech.transcribe")`, atau `speech.available()`).

**`speech` tidak merekam.** Sejak API 6, `speech.start` dan `speech.stop` dihapus. Tugas `speech` hanya **mengirim audio yang Anda berikan lalu menerima teksnya**. Sumber audionya bebas: hasil [`mic.read`](#mikrofon-mic), berkas yang diunduh lewat [`net`](#internet-net), atau hasil olahan program sendiri. Merekam, memberi indikator, dan menentukan kapan berhenti sepenuhnya urusan program.

**Transkripsi berjalan di latar belakang** di ponsel; program tidak pernah diblokir. Audio **disalin** saat `speech.transcribe` kembali, jadi string audio boleh langsung dibuang. Hanya **satu transkripsi pada satu waktu**; kanal ke ponsel dipakai bersama keyboard bawaan (tombol mik), sehingga keduanya saling menolak (`busy`).

#### `speech.transcribe(audio [, opsi] [, callback])`

Hasil: `true` bila pengiriman dimulai, atau `nil, galat` (tabel galat dengan `event = "start"`, bentuknya seperti di bawah). Hasil teks datang kemudian lewat `callback(ev)` dan/atau `speech.poll()`.

`audio` adalah **string biner**, ATAU **tabel (array) berisi string potongan** (maksimal 4096 potongan, digabung di sisi native sehingga tidak perlu `table.concat` yang menggandakan memori Lua).

`opsi` (semua opsional):

| Opsi | Nilai | Keterangan |
|---|---|---|
| `format` | `"pcm16"`, `"ulaw"`, `"wav"` | `pcm16` = 16 bit little-endian (2 byte/sampel); `ulaw` = G.711 8 bit (1 byte/sampel); `wav` = berkas WAV mono PCM 16 bit atau u-law 8 bit lengkap dengan header. Bawaan: `"wav"` bila audio diawali `RIFF....WAVE`, selain itu `"pcm16"`. |
| `rate` | 3000..16000 | Laju sampel (Hz). Bawaan 8000 (`mic.state().rate`). Diabaikan untuk `wav` karena dibaca dari header. |
| `language` | `"auto"` (bawaan) atau kode 2-3 huruf kecil | `"id"`, `"en"`, `"ja"`, ... |
| `normalize` | `true` (bawaan) / `false` | Hanya untuk `pcm16`: buang offset DC, redam lonjakan, kuatkan bila pelan. `false` = kirim persis apa adanya. |

Batas: **maksimal 256.000 sampel** (250 KB terkirim, sekitar 32 detik pada 8 kHz) dan **minimal 0,5 detik**. `pcm16` memakai memori dua kali `ulaw`, sedangkan heap Lua dibatasi; untuk rekaman panjang kumpulkan potongan `mic.read(n, "ulaw")` ke tabel, lalu kirim tabel itu dengan `format = "ulaw"` dan `rate = mic.state().rate`.

| Fungsi | Hasil |
|---|---|
| `speech.cancel()` | Buang semuanya (pengiriman, pemrosesan, hasil). Tidak ada event setelahnya. |
| `speech.state()` | Tabel status: `state` (`"idle"` / `"processing"`), `stage` (saat `processing`: `"sending"`, `"loading"`, `"transcribing"`), `progress` (0..100 saat `sending`, tahap lain 0), `pending` (jumlah event yang belum diambil). |
| `speech.poll()` | Event berikutnya, atau `nil`. Alternatif tanpa callback. |
| `speech.online()` | `true` bila ponsel tersambung (dibutuhkan untuk transkripsi). |
| `speech.available()` | `true` bila perangkat punya fitur ini. |
| `speech.ascii(teks)` | Ubah teks UTF-8 hasil transkripsi ke ASCII aman untuk layar dan keyboard (tanda baca pintar jadi biasa, karakter lain dibuang). |

#### Event

Callback `callback(ev)` dipanggil di thread program sebelum `draw()` frame berikutnya. Tanpa callback, ambil event dengan `speech.poll()`. Bentuk `ev` tetap: `{ event, ok, resource = "speech.transcribe", ts, ... }`. Callback dilepas setelah event `result`.

| `ev.event` | Kapan | Field |
|---|---|---|
| `"progress"` | Tahap pemrosesan berganti (pada tahap `"sending"`, juga tiap persen kirim naik) | `stage` = `"sending"` (mengirim audio ke ponsel; konversi audio dilaporkan sebagai `"sending"` 0%), `"loading"` (ponsel memuat model), `"transcribing"` (mengubah ke teks); pada `"sending"` ada juga `progress` = 0..100 (persen audio yang sudah diterima ponsel). Tahap `"loading"` dan `"transcribing"` tidak punya persen |
| `"result"` | Selesai (event terakhir) | sukses: `ok = true`, `data = { text, lang, duration_ms, elapsed_ms, truncated }`. Gagal: `ok = false`, `error` (kode), `stage` (tahap), `detail` (pesan) |

`data.text` berupa UTF-8 (maksimum 16.000 byte, lebih panjang dipotong dan `truncated = true`). `data.lang` bahasa yang dipakai atau terdeteksi. `data.duration_ms` panjang audio, `data.elapsed_ms` waktu dari pengiriman dimulai sampai hasil tiba.

Galat selalu punya tahap: `app` (ditolak sebelum menyentuh apa pun: bahasa, format, atau laju salah; audio kosong, terlalu singkat, terlalu panjang, atau WAV tidak valid), `device` (jam: kanal sibuk, memori kurang), `link` (tautan jam-ponsel: ponsel tidak tersambung, upload gagal), `phone` (ponsel: model suara tidak ada atau gagal dimuat, RAM ponsel kurang, pengenalan gagal, tidak ada ucapan). Kode yang umum:

| `error` | `stage` | Arti |
|---|---|---|
| `bad_request` | `app` | `language`, `format`, atau `rate` salah; audio kosong; `pcm16` berjumlah byte ganjil; WAV bukan RIFF/WAVE, bukan mono, atau bukan PCM 16 bit / u-law 8 bit |
| `too_short` | `app` | Audio kurang dari 0,5 detik |
| `too_long` | `app` | Audio lebih dari 256.000 sampel |
| `busy` | `device` | Sudah ada transkripsi berjalan / kanal dipakai keyboard bawaan |
| `no_memory` | `device` | Memori jam tidak cukup (mis. menggabung potongan audio) |
| `unsupported` | `device` | Perangkat tidak punya fitur ini |
| `disconnected` | `link` | Ponsel tidak tersambung |
| `upload_failed`, `timeout` | `link` | Audio gagal terkirim / ponsel berhenti menjawab |
| `no_speech` | `app` / `phone` | Hanya derau / tidak ada ucapan yang dikenali |
| `model_missing`, `model_load_failed`, `no_memory`, `transcribe_failed` | `phone` | Masalah model / RAM / pengenalan di ponsel |

**Model di ponsel berupa sesi.** Model dimuat ke RAM ponsel saat dibutuhkan, dipakai, lalu dibuang bila beberapa menit tidak ada permintaan. Akibatnya permintaan pertama setelah lama menganggur memunculkan tahap `"loading"` beberapa detik. Transkripsi audio panjang bisa memakan waktu mendekati panjang audio; pantau lewat event `progress` / `speech.state()`. Mengirim audio lewat BLE juga butuh waktu (tahap `"sending"`).

```lua
permissions({ mic = "Membaca suara dari mikrofon", speech = "Mengubah rekaman menjadi teks" })

-- Tekan pad: mulai merekam; tekan lagi: kirim ke speech.transcribe. Rekaman memakai mic (u-law, hemat memori).
local ui, info, text = "idle", "Sentuh untuk merekam", ""
local chunks, samples = {}, 0
local MAX = 8000 * 20            -- maksimal 20 detik

local function on_speech(ev)
  if ev.event == "progress" then
    info = ev.stage .. (ev.progress and (" " .. ev.progress .. "%") or "")
  elseif ev.ok then
    ui = "done"; text = speech.ascii(ev.data.text); info = ev.data.lang .. " " .. ev.data.elapsed_ms .. " ms"
  else
    ui = "idle"; info = ev.stage .. ": " .. ev.error
  end
end

local function send()
  mic.stop()
  repeat                          -- ambil sisa sampel di ring buffer
    local data, n = mic.read(4096, "ulaw")
    if n > 0 then chunks[#chunks + 1] = data; samples = samples + n end
  until n == 0
  local ok, err = speech.transcribe(chunks, { format = "ulaw", rate = mic.state().rate, language = "id" }, on_speech)
  chunks, samples = {}, 0
  if ok then ui = "wait"; info = "Mengirim..." else ui = "idle"; info = err.stage .. ": " .. err.error end
end

function on_touch(pad, touched)
  if not touched then return end
  if ui == "rec" then
    send()
  elseif ui ~= "wait" then
    local ok, err = mic.start()
    if ok then ui = "rec"; text = ""; info = "Merekam..." else info = err.stage .. ": " .. err.error end
  end
end

function draw()
  if ui == "rec" then
    local data, n = mic.read(1024, "ulaw")
    if n > 0 then chunks[#chunks + 1] = data; samples = samples + n end
    if samples >= MAX or not mic.state().active then send() end   -- batas program sendiri / dihentikan sistem
  end
  screen.clear()
  screen.text(4, 4, info)
  if ui == "rec" then screen.fill_rect(4, 20, math.floor((mic.level() or 0) * 120 / 100), 8) end
  screen.text(4, 40, text)
end
```

Di simulator, browser tidak bisa mengenali audio mentah, jadi mesinnya adalah Web Speech API (disarankan Chrome atau Edge; butuh izin mikrofon) yang **mendengarkan mikrofon selama aliran `mic.start()` aktif**; `speech.transcribe` mengembalikan ucapan yang jatuh di jendela audio terakhir aliran. Perbedaan dari perangkat: audio dari sumber lain (WAV unduhan, hasil olahan program) dan aliran yang disintesis dari slider (tanpa mikrofon asli) menghasilkan `no_speech`; `language = "auto"` dan `language` lain memakai bahasa browser untuk pengenalan (opsi ini hanya mengisi `data.lang`); tahap `sending` dan `loading` hanya disimulasikan (persen kirim naik bertahap). Validasi (format, laju, WAV, batas 0,5 detik dan 256.000 sampel) dan semua galat tahap `app` sama persis dengan perangkat. Kotak **Ponsel tersambung** di simulator juga berlaku di sini: bila dimatikan, `speech.transcribe` gagal dengan `link` / `disconnected` dan `speech.online()` menghasilkan `false`.

### Metadata dan kontrol aplikasi

Tabel `app` hanya-baca dari sisi program melalui API publik yang disediakan:

| Field | Isi |
|---|---|
| `app.id` | ID katalog aplikasi. |
| `app.name` | Nama aplikasi. |
| `app.keep_alive()` | Fungsi tanpa argumen untuk mencegah aplikasi ditutup otomatis saat idle (lihat di bawah). |
| `app.exit()` | Fungsi tanpa argumen yang menutup aplikasi (CLOSE), sama dengan `nav.exit()`. Firmware menutup aplikasi pada pemeriksaan frame berikutnya, bukan seketika; sisa kode di callback yang memanggilnya tetap dijalankan. |

Aplikasi dan game yang dibiarkan tanpa input (sentuhan, tombol, atau encoder) selama sekitar 2 menit ditutup otomatis oleh firmware dan kembali ke menu. Program yang memang perlu tetap berjalan tanpa input, misalnya jam, monitor sensor, atau permainan yang berjalan sendiri, memanggil `app.keep_alive()` agar waktu idle dihitung ulang dari nol. Selama dipanggil berkala, layar juga tidak masuk mode standby. Panggil seperlunya, misalnya di `draw()` saat program masih aktif; berhenti memanggilnya berarti aplikasi kembali tunduk pada timeout idle.

```lua
permissions({})

function draw()
  app.keep_alive()
  local t = device.time()
  if t then
    screen.text(4, 30, string.format("%02d:%02d:%02d", t.hour, t.minute, t.second))
  end
end
```

Contoh: `screen.text(4, 18, app.name)`.

### Navigasi dan laman (`nav`)

Aplikasi yang punya beberapa layar (daftar, detail, pengaturan, dialog konfirmasi) sebaiknya dibagi menjadi **laman** (*page*). Tiap laman punya fungsinya sendiri (`draw`, `on_swipe`, `on_sw`, ...) dan perpindahan antar laman diingat dalam **stack riwayat**, seperti activity stack Android atau riwayat browser. Tombol **Back** sistem memakai stack itu: Back kembali ke laman sebelumnya, dan aplikasi baru ditutup (CLOSE) bila aturan Back laman memutuskan keluar atau yang tersisa hanya laman akar.

Hal yang tidak berubah:

- Aplikasi **tanpa** `nav.page` berjalan persis seperti sebelumnya: `draw()` dan callback global, Back = tutup aplikasi (atau fungsi global `on_back()` bila ada; lihat di bawah).
- Tombol **Home** dan **Menu/Recents** tidak lewat `nav`. Keduanya selalu menutup tampilan dan men-*suspend* aplikasi. Stack tetap utuh, dan saat aplikasi dilanjutkan, laman terakhir tampil lagi.
- Bar judul sistem memakai `title` laman aktif bila ada; selain itu memakai nama aplikasi. `title` hanya menampilkan ASCII; karakter non-ASCII tidak ditampilkan.

#### Mendaftarkan laman: `nav.page(nama, handler)`

Panggil di **kode level-atas**, satu kali per laman. `handler` adalah tabel:

```lua
permissions({})

nav.page("daftar", {
  title = "Daftar",                 -- opsional: judul bar atas
  back  = "pop",                    -- opsional: aturan Back (bawaan "pop")
  draw  = function() ... end,       -- WAJIB
  on_enter = function(params, alasan, hasil) ... end,
  on_leave = function(alasan) ... end,
  on_back  = function() ... end,
  on_pointer = function(state, x, y) ... end,
  on_touch = function(pad, touched) ... end,
  on_sw = function(pressed) ... end,
  on_swipe = function(direction) ... end,
  on_encoder = function(step) ... end,
  on_text = function(text, submitted) ... end,
  on_resize = function(width, height, orientation) ... end,
})
```

| Field | Tipe | Arti |
|---|---|---|
| `draw` | fungsi, **wajib** | Dipanggil tiap frame selama laman ini tampil. |
| `title` | string | Judul bar atas, menggantikan nama aplikasi. |
| `back` | string | Aturan Back laman ini (lihat *Aturan Back*). |
| `on_back` | fungsi | Menangani Back secara dinamis (lihat *Aturan Back*). |
| `on_enter`, `on_leave` | fungsi | Siklus hidup laman (lihat di bawah). |
| `on_pointer`, `on_touch`, `on_sw`, `on_swipe`, `on_encoder`, `on_text`, `on_resize` | fungsi | Sama seperti callback global dengan nama yang sama (argumen identik), tetapi khusus laman ini. |

Aturan pendaftaran:

- Nama laman 1 sampai 16 karakter: huruf, angka, `_`, `-`, `.`. Nama `pop`, `exit`, dan `ignore` dicadangkan untuk aturan Back. Nama harus unik.
- Maksimal 32 laman terdaftar.
- Field fungsi harus fungsi dan `title`/`back` harus string, kalau tidak `nav.page` melempar error.
- Tanpa pemanggilan `nav.start`, **laman yang pertama didaftarkan** menjadi laman akar setelah kode level-atas selesai.

**Pemilihan callback.** Saat ada event input, firmware memanggil handler dengan nama itu milik **laman aktif**; bila laman aktif tidak punya, firmware memanggil fungsi **global** dengan nama yang sama (jadi callback global bisa dipakai bersama oleh semua laman). Hal yang sama berlaku untuk mode pointer: `on_pointer` di laman aktif, atau `on_pointer` global, mengaktifkan pengiriman sentuhan mentah; perpindahan laman memperbarui keputusan ini otomatis. `draw()` global tidak dipakai bila aplikasi mendaftarkan laman. Callback `net` dan `speech` tidak terikat laman (callback-nya tetap dipanggil walau laman sudah berganti).

#### Fungsi navigasi

| Fungsi | Hasil | Arti |
|---|---|---|
| `nav.start(nama [, params])` | - | Menjadikan `nama` laman akar; stack dikosongkan. Alasan `on_enter`: `"start"`. |
| `nav.push(nama [, params])` | - | Membuka laman di atas laman sekarang; laman sekarang **tetap di stack**. Maksimal 12 laman di stack. |
| `nav.replace(nama [, params])` | - | Mengganti laman teratas (yang diganti dibuang dari stack). |
| `nav.reset(nama [, params])` | - | Laman baru menjadi akar dan seluruh riwayat dibuang. |
| `nav.pop([hasil])` | boolean | Kembali satu laman. `hasil` (nilai apa pun) dikirim ke `on_enter` laman tujuan. `false` bila sudah di laman akar (tidak terjadi apa-apa). |
| `nav.pop_to(nama [, inklusif [, hasil]])` | boolean | Memangkas stack sampai laman `nama` tampil lagi; `inklusif = true` membuang `nama` itu juga. `false` bila `nama` tidak ada di stack atau stack akan kosong. |
| `nav.back()` | boolean | Sama dengan menekan Back (menjalankan `on_back` / aturan `back`). `true` bila ditangani di dalam aplikasi, `false` bila aplikasi sedang ditutup. |
| `nav.exit()` | - | Menutup aplikasi (CLOSE). Sama dengan `app.exit()`. |
| `nav.current()` | nama, params | Laman teratas dan params-nya (`nil` bila aplikasi tidak memakai laman). |
| `nav.params()` | params | Params laman teratas. |
| `nav.depth()` | integer | Jumlah laman di stack (0 bila tidak memakai laman). |
| `nav.stack()` | array | Nama laman dari akar ke atas, mis. `{ "daftar", "detail" }`. |
| `nav.can_back()` | boolean | `true` bila `nav.pop()` bisa kembali (stack lebih dari satu). |
| `nav.has(nama)` | boolean | Laman `nama` terdaftar. |
| `nav.in_stack(nama)` | boolean | Laman `nama` sedang ada di stack. |

`params` bisa nilai apa pun (biasanya tabel). Yang disimpan adalah **referensi**, bukan salinan: mengubah tabel itu dari laman lain terlihat oleh laman yang memilikinya. Nama laman yang belum didaftarkan menghasilkan error `unknown page '<nama>' (register it with nav.page)` dan aplikasi dihentikan.

#### Siklus hidup: `on_enter` dan `on_leave`

`on_enter(params, alasan, hasil)` dipanggil setiap kali laman menjadi laman teratas:

| `alasan` | Kapan |
|---|---|
| `"start"` | Laman dibuka sebagai akar (`nav.start`, atau akar otomatis saat aplikasi dimulai). |
| `"push"` | Dibuka lewat `nav.push`. |
| `"replace"` | Menggantikan laman sebelumnya lewat `nav.replace` (atau Back bernama laman yang tidak ada di stack). |
| `"reset"` | Menjadi akar baru lewat `nav.reset`. |
| `"back"` | Laman ini tampil lagi karena laman di atasnya ditutup (`nav.pop`, `nav.pop_to`, Back). `hasil` berisi argumen `nav.pop(hasil)` / `nav.pop_to(..., hasil)`; `nil` bila tidak ada. |

`on_leave(alasan)` dipanggil saat laman ditinggalkan. `alasan`: `"push"` (tertutup tetapi tetap di stack), `"pop"`, `"replace"`, atau `"reset"`. **Dilarang memanggil `nav.*` di dalam `on_leave`** (error `cannot navigate inside on_leave`). Di `on_enter` boleh berpindah laman lagi (mis. mengalihkan ke laman login), tetapi rantai perpindahan dibatasi 8 tingkat (error `navigation loop`).

Variabel Lua milik aplikasi tidak direset oleh perpindahan laman, jadi inisialisasi ulang di `on_enter` bila perlu. Yang dibuang saat laman ditutup hanya entri stack dan params-nya; tabel handler laman tetap terdaftar.

#### Aturan Back

Saat Back ditekan, firmware memeriksa laman teratas dengan urutan ini:

1. Bila laman punya `on_back`, ia dipanggil tanpa argumen:
   - `true`: Back sudah ditangani sendiri oleh laman; tidak terjadi apa-apa lagi.
   - **string**: aturan sesaat untuk Back ini (nilai seperti `back` di bawah, mengabaikan `back` laman).
   - `nil`/`false`/lainnya: lanjut ke langkah 2.
2. Aturan `back` laman (bawaan `"pop"`):

| Aturan | Arti |
|---|---|
| `"pop"` | Kembali ke laman sebelumnya di stack. Di laman akar: aplikasi ditutup. |
| `"exit"` | Menutup aplikasi dari laman ini, berapa pun isi stack. |
| `"ignore"` | Back tidak melakukan apa-apa (mis. saat proses penting berjalan). |
| `"<nama laman>"` | Pindah ke laman itu. Bila ada di stack, stack dipangkas sampai laman itu; bila tidak, laman ini **diganti** olehnya. Nama laman sendiri = tidak melakukan apa-apa. |

String aturan harus 1 sampai 16 karakter; selain itu terjadi error. `on_back` yang melempar error menghentikan aplikasi seperti error callback lain.

**Aplikasi tanpa `nav.page`:** Back memanggil fungsi global `on_back()` bila ada (mengembalikan `true` = ditangani, aplikasi tetap berjalan); bila tidak ada, atau mengembalikan selain `true`, aplikasi ditutup.

#### Orientasi

Bila orientasi berganti selagi laman tertutup (tetap di stack), laman yang kembali tampil lewat `"back"` menerima `on_resize(width, height, orientation)` miliknya **sebelum** `on_enter`. Untuk perubahan orientasi saat laman sedang tampil, firmware memicu `on_resize` hanya bila aplikasi mendefinisikan fungsi global `on_resize`; bila ada, firmware memanggil handler `on_resize` laman aktif lebih dulu dan fungsi global bila laman tidak punya. Praktisnya, bila tiap laman perlu `on_resize` sendiri, definisikan juga `on_resize` global (boleh kosong).

#### Contoh: tiga laman dengan hasil balik

```lua
permissions({})

local items = { "Apel", "Jeruk", "Mangga" }
local pilih = 1
local dibeli = {}

nav.page("daftar", {
  title = "Daftar",
  back  = "exit",                      -- Back di sini langsung menutup aplikasi
  draw  = function()
    for i, nama in ipairs(items) do
      local y = 8 + (i - 1) * 26
      if i == pilih then screen.fill_rect(0, y - 4, screen.width(), 24, 0x204060) end
      screen.text(8, y, nama .. (dibeli[nama] and "  (dibeli)" or ""), 0xFFFFFF, 2)
    end
  end,
  on_encoder = function(step) pilih = (pilih - 1 + step) % #items + 1 end,
  on_sw = function(pressed)
    if pressed then nav.push("detail", { nama = items[pilih] }) end
  end,
  on_enter = function(params, alasan, hasil)
    if alasan == "back" and hasil then dibeli[hasil.nama] = true end   -- hasil dari laman "konfirm"
  end,
})

nav.page("detail", {
  title = "Detail",                    -- back bawaan "pop": kembali ke "daftar"
  draw  = function()
    screen.text(8, 12, nav.params().nama, 0xFFFFFF, 3)
    screen.text(8, 60, "Tekan SW untuk beli", 0x909090, 2)
  end,
  on_sw = function(pressed)
    if pressed then nav.push("konfirm", nav.params()) end
  end,
})

nav.page("konfirm", {
  title = "Konfirmasi",
  draw  = function()
    screen.text(8, 12, "Beli " .. nav.params().nama .. "?", 0xFFFFFF, 2)
    screen.text(8, 60, "SW = ya, Back = batal", 0x909090, 2)
  end,
  on_sw = function(pressed)
    if pressed then
      -- pangkas "konfirm" dan "detail", kembali ke "daftar" membawa hasil
      nav.pop_to("daftar", false, { nama = nav.params().nama })
    end
  end,
})
```

Alurnya: `daftar` (akar otomatis, karena didaftarkan pertama) → SW → `detail` → SW → `konfirm`. SW di `konfirm` memangkas stack kembali ke `daftar` sambil mengirim `hasil`; Back di `konfirm` atau `detail` hanya kembali satu laman; Back di `daftar` menutup aplikasi karena `back = "exit"`.

### Penyimpanan NVS per aplikasi/game

Tabel `storage` menyimpan nilai di NVS pada namespace khusus milik ID aplikasi/game yang sedang berjalan. Data tidak dibagi dengan program lain dan otomatis dihapus saat aplikasi/game dihapus dari perangkat. Namespace juga mencatat ID pemilik untuk mencegah benturan hash ID mengakses atau menghapus data program lain.

| Fungsi | Perilaku |
|---|---|
| `storage.get(key)` | Menghasilkan nilai tersimpan, atau `nil` jika key belum ada. |
| `storage.set(key, value)` | Menyimpan string, angka, atau boolean dan menghasilkan `true` jika berhasil. |
| `storage.remove(key)` | Menghapus satu key dan menghasilkan `true` jika ada, `false` jika tidak ada. |

Key harus berisi 1–15 byte dan tidak boleh menggunakan key internal `__owner`. Nilai string dibatasi 1.023 byte dan tidak boleh mengandung byte NUL; angka harus finite. Key/value yang tidak valid, benturan ID, atau kegagalan NVS menghasilkan runtime error Lua dan aplikasi dihentikan oleh firmware. Tulis hanya saat nilai berubah, bukan setiap frame, untuk mengurangi penulisan flash.

```lua
permissions({})

local bestScore = storage.get("best_score") or 0

function draw()
  screen.text(4, 18, "Best: " .. bestScore)
end

function on_encoder(step)
  bestScore = math.max(0, bestScore + step)
  storage.set("best_score", bestScore)
end
```

Nilai yang disimpan mempertahankan tipe string, angka integer/pecahan, atau boolean. `storage.remove(key)` menghapus satu nilai; menghapus aplikasi/game dari perangkat menghapus seluruh namespace program tersebut.

## Contoh interaksi

### Counter dengan touch, SW, swipe, dan encoder

```lua
permissions({})

local count = 0

function draw()
  screen.text(4, 18, "INPUT COUNTER")
  screen.line(4, 23, 124, 23)
  screen.text(4, 36, "Count: " .. count)
  screen.text(4, 52, "Swipe kiri: kurang")
end

function on_touch(pad, touched)
  if touched then count = count + 1 end
end

function on_sw(pressed)
  if pressed then count = count + 1 end
end

function on_swipe(direction)
  if direction == "right" then
    count = count + 1
  else
    count = math.max(0, count - 1)
  end
end

function on_encoder(step)
  count = math.max(0, count + step)
end
```

Untuk contoh lebih lengkap, lihat folder [app-store-examples/](./app-store-examples/). Setiap contoh berisi `main.lua`, record JSON untuk RTDB, dan ikon/thumbnail.

## Record katalog Firebase

Lua disimpan sebagai string UTF-8 pada field `code`, sedangkan record tetap memakai bentuk:

```json
{
  "id": "app_counter_01",
  "name": "Input Counter",
  "type": "app",
  "version": "1.0.0",
  "thumbnail": "00003C7EFFFFFFFFFFFFFFFF7E3C0000",
  "icon": "0000FFE0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001111111111111111111111111111111111111111111111111111111111111111000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  "description": "Contoh input perangkat.",
  "code": "permissions({})\n\nlocal count = 0\n\nfunction draw()\n  screen.text(4, 18, \"Count: \" .. count)\nend\n\nfunction on_encoder(step)\n  count = count + step\nend"
}
```

Di JSON, baris baru dalam `code` di-escape sebagai `\n`; pada Lua source, itu adalah baris baru sungguhan. Jangan mengisi field `code` dengan objek JSON DSL. Batas source adalah 64 KiB UTF-8. Program akan divalidasi dengan interpreter firmware sebelum disimpan.

Thumbnail OLED berukuran 16×16 piksel, monokrom, MSB-first. Representasi hex-nya harus tepat 64 digit (32 byte).

## Membuat dan mengunggah program

1. Salin salah satu folder di [app-store-examples/](./app-store-examples/) dan edit `main.lua`. Pertahankan `draw()` (atau laman `nav.page` beserta `draw`-nya) dan callback dengan nama/argumen sesuai panduan ini.
2. Ubah `code` di `record.json` agar source-nya sama dengan `main.lua`; pastikan `thumbnail.hex` sesuai dengan field `thumbnail`.
3. Buka [app-store-admin.html](./app-store-admin.html) dari local web server dan pilih ZIP lengkap. Setelah ZIP diparse, periksa seluruh kolom yang terisi (termasuk dropdown `app/game`), lalu tekan satu tombol **Unggah ke Firebase RTDB**. ZIP dibatasi 2 MiB dan source Lua 64 KiB UTF-8.
4. Hubungkan perangkat ke Android app dan unduh aplikasi. Native menjadi perantara katalog dan BLE (tidak mengeksekusi Lua), dan **harus meneruskan `record.icon`** ke jam ([cara pengiriman](#pengiriman-ikon-untuk-pengembang-native)). Untuk program yang memakai `net` dan `speech`, Native juga mengerjakan permintaan HTTP dan transkripsi suara.
5. Firmware menerima source melalui BLE, memvalidasinya sebagai Lua text, menyimpannya di SPIFFS, lalu menjalankan interpreter saat aplikasi dibuka. Source invalid ditolak. Saat runtime terjadi error/batas terlampaui, aplikasi dihentikan dan UI kembali ke menu terkait. Partisi board harus menyertakan SPIFFS. Firmware memformat partisi SPIFFS bila mount gagal; proses ini menghapus semua file di partisi tersebut. Data aplikasi lama pada LittleFS tidak dipindahkan otomatis dan harus diunduh kembali.

## Catatan keamanan dan batasan

- Jangan pernah memasukkan kredensial, token, atau rahasia dalam source program. Ini berlaku juga untuk kunci API yang dipakai lewat `net`: source tersimpan di katalog dan dapat dibaca.
- Sandbox tidak membuat input uploader/database aman secara otomatis. Aturan RTDB menentukan siapa yang dapat membaca dan menulis; hindari aturan publik untuk produksi.
- Animasi loading bawaan (`loading`): maksimal 4 per frame, sisi kotak `custom` minimal 40 piksel.
- Source program dibatasi 64 KiB, alokasi interpreter 512 KiB (48 KiB pada perangkat tanpa PSRAM), dan callback/initialization Lua masing-masing dibatasi sekitar 30.000 instruksi.
- Satu-satunya jalur ke hardware adalah Device API (`vyn.request` dan pembungkusnya) serta kanvas `screen`. Operasi hardware terbatas ke layar, status input, permintaan teks lewat keyboard virtual (`keyboard.request`), suara ke teks (`speech`), buzzer, LED RGB, serta pembacaan sensor gerak, baterai, suhu chip, waktu, tingkat suara mikrofon, dan aliran gelombang mentah mikrofon (`mic`, ring buffer 2 detik; pembacaan semuanya hanya-baca). Satu-satunya jalur ke internet adalah `net` (HTTP/HTTPS lewat ponsel; maksimal 4 permintaan sekaligus, body permintaan ≤ 32 KiB, jawaban ≤ 96 KiB, header sensitif diblokir). Program tidak dapat mengakses Wi-Fi, socket, BLE langsung, filesystem, proses lain, atau GPIO arbitrer.
- Internet (`net`): selalu periksa `ok` dan `data.success`; permintaan dibatalkan saat aplikasi ditutup; jangan membuat permintaan tiap frame; `max_response` ikut menentukan pemakaian memori Lua.
- Navigasi laman (`nav`): maksimal 32 laman terdaftar, 12 laman di stack riwayat, nama laman 1 sampai 16 karakter, rantai `on_enter` yang berpindah laman dibatasi 8 tingkat, dan `nav.*` dilarang di dalam `on_leave`. Pelanggaran melempar error dan menghentikan aplikasi.
- Memory exhaustion atau runtime error mengakhiri aplikasi. Gunakan state lokal kecil dan render layar di `draw()` alih-alih menjalankan loop.
- Aliran mikrofon (`mic`): satu mikrofon, satu pemilik (keyboard bawaan dan aplikasi saling menolak); sistem menghentikan aliran saat aplikasi meninggalkan layar atau layar mati, dan membuangnya saat aplikasi ditutup. Program yang terlambat membaca kehilangan sampel tertua (lihat `lost`).
- Suara ke teks (`speech`): `speech` tidak merekam, hanya mengirim audio yang diberikan program (maksimal 256.000 sampel, sekitar 32 detik pada 8 kHz; minimal 0,5 detik) dan menerima teksnya. Satu transkripsi pada satu waktu; transkripsi dibuang otomatis saat program ditutup.

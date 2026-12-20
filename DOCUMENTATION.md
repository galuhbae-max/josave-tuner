# In-depth Work Analysis Document: Honda K-Line Flasher & Protocols

In-depth Work Analysis Document K-Line (ISO 14230 / KWP2000), Mathematical formulas Seed-Key, Calculation Checksum, and the packet structure of the box ECM motorcycle Honda all

---

## 1. Operation of the Physical Layer (Physical Layer & Hardware)

### Cable structure K-Line
- **Cable structure**: Single-wire Half-Duplex (A single line Transmit and receive on the same line)
- **Voltage level**: 0V - 12V (Low = Dominant/0V, High = Recessive/12V Pull-up)
- **Connectivity chip**: FTDI FT232RL / FT232R Connect in conjunction with a voltage level converter (K-Line Transceiver such as L9637D, MC33660 or a transistor circuit Pull-up 510 $\Omega$ enter 12V)
- **phenomenon TX Echo**: Due to the line TX and RX When connected via the K-Line, any data transmitted by the computer is immediately echoed back to the RX port. Consequently, the software must filter out this "echo"—matching the length of the command originally sent—before it can read the actual response from the control unit. ECM

---

## 2. Communication Initialization Sequence (ISO 14230-2 Fast Initialization)

Before the ECM responds, the program must send a wake-up signal (Wake-Up Pattern):

```mermaid
sequenceDiagram
    participant PC as Computer (FTDI K-Line)
    participant ECM as ECM (Honda)

    Note over PC: 1. Set Baud Rate = 10,400 (8N1)
    Note over PC: 2. Switch to Bit-bang mode and hold the signal Low (0V) for 70ms
    PC->>ECM: Low Pulse 70ms (Fast Init Break)
    Note over PC: 3. Switch back to High (12V)
    Note over PC: 4. Switch back to UART mode at 10,400 Baud
    Note over PC,ECM: 5. Wait 130ms for the ECM to become ready
    PC->>ECM: Send Wake-up Packet (FE 04 72 8C)
    ECM-->>PC: Respond with readiness status for communication
```

---

## 3. Format Paket dan Rumus Checksum Honda

### Format Paket
$$\text{[Header]} + \text{[Panjang]} + \text{[Layanan / Byte Data...]} + \text{[Checksum]}$$

- **Header**:
  - `0xFE`: Tester Present / Wakeup (Penguji Hadir / Bangunkan)
  - `0x72`: Diagnostic Data Request / Reset / DTC (Permintaan Data Diagnostik / Atur Ulang / DTC)
  - `0x7D` / `0x7E`: Paket Layanan Keihin
  - `0x7B` / `0x7C`: Paket Layanan Shindengen
- **Length (Panjang)**: Total panjang keseluruhan paket (termasuk Header, Length, Data, dan Checksum)
- **Checksum**: Hasil dari perhitungan **Two's Complement** (Komplemen Dua)

### Rumus Perhitungan Checksum Honda (Checksum8BitHonda)
$$\text{Checksum} = ((\sum_{i=0}^{N-1} \text{Byte}_i \oplus 0\text{xFF}) + 1) \ \& \ 0\text{xFF}$$
Sebagai alternatif, rumus ini setara dengan:
$$\text{Checksum} = (0\text{x}100 - (\sum \text{Byte}_i \ \& \ 0\text{xFF})) \ \& \ 0\text{xFF}$$

---

## 4. Referensi Perintah

| Perintah (Heksadesimal) | Fungsi | Deskripsi |
| :--- | :--- | :--- |
| `FE 04 72 8C` | **Bangun (Wake-up) / Tester Present** | Membangunkan ECM dan memverifikasi koneksi. |
| `72 05 00 F0 99` | **Baca ID ECM (Tabel 00 F0)** | Membaca kode identifikasi (ID) ECM. |
| `72 07 72 00 00 05 10` | **Baca ID ECM (Tabel 00 Offset 00)** | Perintah alternatif untuk membaca kode identifikasi ECM. |
| `7D 06 01 01 03 78` | **Baca Jumlah Flash (Keihin)** | Membaca berapa kali memori flash pada ECU Keihin telah ditulis |
| `7B 06 02 01 03 79` | **Baca Jumlah Flash (Shindengen)** | Membaca berapa kali memori flash pada ECU Shindengen telah ditulis |
| `72 05 60 01 28` | **Hapus DTC** | Menghapus kode masalah diagnostik (DTC) dari memori |
| `72 05 60 03 26` | **Reset ECM** | Mengatur ulang nilai adaptasi ECM |
| `7E 07 01 0E 01 90 DB` | **Atur Baud Rate Cepat (Keihin)** | Mengubah kecepatan komunikasi Keihin menjadi 62.500 baud |
| `7C 07 02 0E 01 00 6C` | **Atur Baud Rate Cepat (Shindengen)** | Mengatur kecepatan komunikasi Shindengen ke 62.500 baud |
| `7E 0B 01 0B 00 00 00 FF FF FF 6E` | **Hapus Flash (Keihin)** | Memberikan perintah untuk menghapus memori Flash Keihin |
| `7C 0B 02 0B 00 00 00 FF FF FF 6F` | **Hapus Flash (Shindengen)** | Memberikan perintah untuk menghapus memori Flash Shindengen |

---

## 5. Algoritme Dekripsi Seed-Key (Akses Keamanan Shindengen)

Unit kontrol Shindengen (seperti yang terdapat pada PCX160, Lead125 4V, Click160, ADV160, dan Giorno 125) menggunakan sistem keamanan *challenge-response* (tantangan-respons):

### 1. Prosedur Penulisan Kunci (Flash)
1. Program mengirimkan permintaan *Seed* (nilai awal): `7B 07 02 05 00 00 00 [Checksum]`
2. ECM merespons dengan *Seed* 2-byte: $[S_0, S_1]$
3. Program mencari tanda pengenal (*signature*) `11 12 13 14 15 15 17` di dalam berkas BIN.
4. Setelah tanda pengenal tersebut, program mencari identifier `0xEE` beserta `0x00 / 0xFF` untuk mengekstrak tiga nilai parameter:
   - $V_5 = \text{LittleEndian}(\text{BIN}[0..1])$
   - $V_6 = \text{LittleEndian}(\text{BIN}[2..3])$
   - $V_7 = \text{LittleEndian}(\text{BIN}[4..5])$
5. Hitung kode kunci (Key):
   $$\text{SeedValue} = (S_0 \ll 8) \mid S_1$$
   $$V_8 = (V_6 \times (\text{SeedValue} + V_5)) \ \& \ 0\text{xFFFF}$$
   $$\text{KeyValue} = \begin{cases} (V_8 + (\text{SeedValue} \pmod{V_7})) \ \& \ 0\text{xFFFF} & \text{jika } V_7 > 0 \\ (V_8 + \text{SeedValue}) \ \& \ 0\text{xFFFF} & \text{jika } V_7 = 0 \end{cases}$$
6. Kirim kode respons ke ECM: `7B 07 02 06 [Key_High] [Key_Low] [Checksum]`

### 2. Prosedur Kunci Pemulihan (Pemulihan Perangkat)
- Temukan signature `91 91 0D 00 9E 8D` dan ekstrak 6 byte yang mendahuluinya untuk menghitung kunci pemulihan.
---

## 6. Algoritma Perhitungan Checksum Berkas BIN

### 1. ECU Keihin (Penjumlahan 8-bit)
- Hitung jumlah 8-bit dari semua byte di dalam berkas, tidak termasuk byte pada posisi `ChecksumOffset`:
$$\text{Sum} = \sum_{i \neq \text{ChecksumOffset}} \text{BIN}[i] \pmod{256}$$
- Tetapkan nilai checksum:
$$\text{BIN}[\text{ChecksumOffset}] = (-\text{Sum}) \ \& \ 0\text{xFF}$$
- Hasilnya adalah: $\sum_{i=0}^{\text{FileSize}-1} \text{BIN}[i] \equiv 0 \pmod{256}$

### 2. ECU Shindengen (Penjumlahan 32-bit Little-Endian)
- Cari tanda pengenal (signature) `11 12 13 14 15 15 17` serta identifier `D0 07` untuk menemukan posisi checksum (berukuran 4 byte).
- Hitung jumlah 32-bit (32-bit sum) dari data yang berada sebelum dan sesudah kolom checksum tersebut:
$$\text{TotalSum} = \sum \text{WordsBefore} + \sum \text{WordsAfter}$$
- Hitung checksum 32-bit:
$$\text{Checksum32} = (0 - \text{TotalSum}) \ \& \ 0\text{xFFFFFFFF}$$
- Tulis nilai 4-byte tersebut dalam format Little-Endian ke lokasi checksum di dalam berkas.

---

## 7. Alat Penghapus Kata Sandi dan Konversi Berkas TunerPro

### Penghapus Kata Sandi TunerPro
- **Kunci Utama (Master Key)**: `$9Ad0$!#*)1QqPow^`
- **Algoritme**: `MD5(MasterKey)` menghasilkan kunci 128-bit, yang kemudian digunakan untuk dekripsi melalui `RC4`.
- Program ini menghapus tag `<openpassword>` dan `<modifypassword>` serta mengubah atribut `<flags>`, sehingga berkas dapat langsung dibuka tanpa memerlukan kata sandi.

### Dekripter ACG & ECU
- **Kunci .ACG**: `@Shinden@9919` (Didekripsi menggunakan Rijndael CBC Mode)
- **Kunci .ECU**: `@ecu_homdaa!&2023*mnhdaK#^&hcbaHBQD@0lanmBV#!` (Didekripsi menggunakan Rijndael CBC Mode)

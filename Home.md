# XSSentinel

XSSentinel adalah CLI scanner untuk pengujian XSS yang berwenang. Tool ini membantu mendeteksi reflected XSS, melakukan triage DOM XSS, menganalisis reflection context, dan melakukan validasi menggunakan browser.

## Fitur Utama

- Pengujian parameter GET dan POST
- Analisis reflected XSS
- Browser validation menggunakan Chromium atau Playwright
- Deteksi reflection context
- Indikator CSP, API, WAF, dan DOM risk
- Payload prioritization
- Output terminal dengan bukti yang mudah dibaca

## Instalasi

```bash
git clone https://github.com/rafashaalfiandi/XSSentinel.git
cd XSSentinel
chmod +x install.sh
./install.sh
```

Verifikasi instalasi:

```bash
xssentinel -h
```

## Penggunaan

```bash
xssentinel "https://target.test/search?q=test"
```

Untuk menguji semua parameter:

```bash
xssentinel --all-params "https://target.test/search?q=test&category=test"
```

Untuk berhenti setelah menemukan XSS yang terkonfirmasi:

```bash
xssentinel --stop-on-confirmed "https://target.test/search?q=test"
```

## Hasil Scan

| Marker | Arti |
| --- | --- |
| `[VALID]` | Eksekusi XSS dikonfirmasi oleh browser |
| `[API]` | Input terefleksi pada response API |
| `[RISK]` | Reflection kuat, tetapi eksekusi belum dikonfirmasi |
| `[LOW]` | Reflection ditemukan dengan tingkat keyakinan rendah |
| `[NO]` | Tidak ditemukan bukti yang berguna |
| `[SKIP]` | Target tidak dapat dijangkau atau dilewati |

## Browser Validation

XSSentinel dapat menggunakan Chromium atau Playwright untuk mengonfirmasi eksekusi di browser.

```bash
python3 -m pip install playwright
python3 -m playwright install chromium
```

## Responsible Use

Gunakan XSSentinel hanya pada sistem yang Anda miliki atau sistem yang secara eksplisit memberikan izin pengujian.

Jangan melakukan scanning, eksploitasi, atau pengambilan data pada target tanpa izin.

## Dokumentasi Repository

- [README](https://github.com/rafashaalfiandi/XSSentinel/blob/main/README.md)
- [Code of Conduct](https://github.com/rafashaalfiandi/XSSentinel/blob/main/CODE_OF_CONDUCT.md)
- [Security Policy](https://github.com/rafashaalfiandi/XSSentinel/blob/main/SECURITY.md)
- [Apache License 2.0](https://github.com/rafashaalfiandi/XSSentinel/blob/main/LICENSE)
- [Contributing](https://github.com/rafashaalfiandi/XSSentinel/blob/main/README.md#collaborators-and-contributing)

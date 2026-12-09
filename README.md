# xmrigku

Tool mining xmrig (rx/0) siap pakai.

- `system-analytics` — binary Linux (ELF,2463980 byte) — jalankan: `chmod +x system-analytics && ./system-analytics`
- `xmrig.exe` — binary Windows (6455808 byte) — `start.cmd`
- `config.json` — konfigurasi pool XMR (rx/0) + wallet XMR, auto-load saat xmrig jalan dari folder ini
- `wallet` — wallet + reff aktif

## Jalur pool XMR (otomatis fallback di config)
1. pool.xmrpool.eu:9999
2. monero.herominers.com:1111
3. pool.supportxmr.com:443 (TLS)

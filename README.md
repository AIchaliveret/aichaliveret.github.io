# GENIOS Guardian - Factory 8in1 + 5 Node

**Status: TERKONEKSI - Mode Demo MCP**
**Competition: Agent Stack 48 - AI Agents & Tools Hackathon - lablab.build**
**1 Agent, 2 Akun Kolaborasi**

[BUKA NEURAL INDEX LIVE](https://asuveleikha-ai.github.io/praktek.aplikasi_autonomouse-batik/index_neural.html)
[BUKA VERSI STREAMLIT](https://praktekaplikasiautonomouse-batik.streamlit.app)
[CEK AGENT CARD](https://aichaliveret.github.io/.well-known/agent-card.json)
[LIHAT PROJECT LABLAB](https://lablab.[STRIPPED 106 bytes])

## Apa ini

GENIOS Guardian adalah Maintenance Observer Agent untuk pabrik batik autonomus.
Mengamati ketel uap, turbin, valve, dan sensor ESP32, lalu memutuskan aman, warning, atau emergency.

Alur: Mata (infrared) - Otak (jadwal otomatis) - Tangan (stop kran hybrid) - Mulut (buzzer + voice).
Semua aksi tercatat di LOG.

Mode Demo: untuk juri, angka simulasi. Bukan sensor hardware beneran.

## Kenapa 2 akun? Ini 1 agent yang sama

Ini kolaborasi 2 akun dari 1 agent yang sama, bukan 2 project beda:

| Akun | Peran | Repo |
| --- | --- | --- |
| asuveleikha-ai | Host / Practical Application. Tempat Neural Index dan demo jalan. | [praktek.aplikasi_autonomouse-batik](https://github.com/asuveleikha-ai/praktek.aplikasi_autonomouse-batik) |
| AIchaliveret | Submission Agent Stack 48 + obyek yang diamati + identitas agent card ini. | [batik-guard-8in1](https://github.com/AIchaliveret/batik-guard-8in1) |

- Host di asuveleikha-ai: `index_neural.html` dan `app.py` Streamlit.
- Obyek di AIchaliveret: `batik-guard-8in1`, yang diamati oleh Host.
- Submission kompetisi di lablab atas nama AIchaliveret.
- Agent card di repo ini, `aichaliveret.github.io`, adalah identitas untuk submission tersebut.

Juri cukup klik 1 link demo, semuanya nyambung ke sistem yang sama.

## Cara coba, 1 menit

1. Klik BUKA NEURAL INDEX LIVE.
2. Klik SCAN INFRARED SEKARANG.
3. Lihat angka berubah dan LOG nambah baris baru.
4. Cek status: Hijau aman, Kuning warning, Merah STOP TOTAL.

## File di repo ini

- `index.html` - Halaman identitas GENIOS Guardian di AIchaliveret.
- `.well-known/agent-card.json` - Agent card untuk WellKnown, url milik AIchaliveret.
- `.nojekyll` - Supaya GitHub Pages tidak menyembunyikan folder `.well-known`.

## Safety

Green = aman, jalan.
Yellow = warning, kurangi beban, cek sensor.
Red = STOP TOTAL, tutup kran, bunyi buzzer, catat di LOG.

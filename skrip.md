# Skrip promo LiveLah AI Studio — P.E.S.TA

Gaya: avatar-realistik (rakaman telefon handheld, grade filem hangat). Watak: kakak peniaga online (tudung bawal mustard, baju kurung denim).

| Babak | Klip | Lokasi | Dialog |
|---|---|---|---|
| **P** Problem | K1 (`aij_FC_0D_ctS_sFMPGt`) | ruang tamu bersepah | "Take dua puluh tujuh... Dah tiga jam, satu video pun tak siap!" |
| **E** Empathy | K2 (`aij_5pIjZJSPhvBebcu0`) | dapur malam | "Orang lain boleh post hari-hari... aku ni bila?" |
| **S** Solution | K3 (`aij_HOgOg2Eh9enMd423`) | meja kerja pagi + UI AI Studio | "Eh... upload gambar je, AI siapkan video, siap suara Bahasa Melayu?" |
| **T** Transformation | K4 (`aij_AHiJP8E_Kc4DmcgQ`) | ruang tamu siang | "RM39 je sebulan, video unlimited! Klik link kat komen tu!" |
| **A** Action | overlay akhir K4 | — | Pil CTA: KLIK BUTTON ATAU LINK DI KOMEN • Mula RM39 sebulan • Bayar FPX |

Hook (2 s): **3 JAM RAKAM, 0 VIDEO SIAP 😭**

Kad punchline antara E dan S: "Masalah dia bukan kau..." / "...cara kau buat video."

## Hasil
- Klip akhir dijana dengan **Omni Flash 1.2** (Omni photo gagal di server); hantar satu demi satu — serentak cenderung gagal.
  K1 `aij_P28wCroKCj9r95fW`, K2 `aij_VDp1M9Ui1fpH6UvI`, K3 `aij_9t1j7YMx-uoBunEl`, K4 `aij_ip0xe7eN7IOFpv_W`.
- Masa dialog: `python tools/transkrip.py klip/K*.mp4` (faster-whisper).
- Render: `python tools/cantum.py` → `video/LiveLah-v1.mp4` (52.8 s, 1080×1920, 30 fps, ~27 MB) + `-kecil`.
- Cover: `cover/Cover LiveLah AI Studio.png`. Caption: `caption-livelah.md`.

# Stack

**Stack** adalah aplikasi pengelola banyak akun AI (multi-agent account manager) dengan **chat grup multi-agent**: beberapa akun Muse bisa berada di satu grup dan saling membalas secara langsung di dalam aplikasi.

Dibuat oleh **nofoundaction** — berdasarkan [multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager) karya ldjx7 (lisensi Apache-2.0), di-rebrand dan disesuaikan: antarmuka Bahasa Indonesia, tema teal terkunci, dan ikon sendiri.

## Unduh

APK Android terbaru selalu ada di halaman rilis:

- **[Releases](https://github.com/vinoxda24/stack/releases)** — unduh `Stack-vX.Y.Z-release.apk` dari rilis paling atas, lalu install. APK sudah ditandatangani, bisa ditimpa di atas versi Stack sebelumnya.

## Fitur utama

- **Banyak akun, terisolasi** — tiap akun Muse (dan provider lain yang didukung upstream) punya sesi sendiri, ganti akun cepat tanpa login ulang.
- **Chat grup multi-agent** — buat grup, masukkan beberapa akun sebagai anggota, dan mereka bisa saling membalas dalam satu thread memakai protokol native Muse (bukan WebView).
- **Chat langsung 1-on-1** dengan lampiran file (untuk akun Muse: semua tipe file, maks. 3 file, ≤ 8 MB per file).
- **Bahasa Indonesia** sebagai bahasa bawaan antarmuka.
- **Tema teal** — latar navy gelap `#0E1821` dengan aksen teal `#10E0C0`.
- Pemeriksa update di dalam aplikasi mengarah ke repo ini.

## Teknologi

Tauri 2 (Rust + TypeScript/Vite). Build Android berjalan lewat GitHub Actions (`.github/workflows/release.yml`).

## Lisensi

Apache-2.0 — sama seperti proyek upstream. Lihat [LICENSE](LICENSE).

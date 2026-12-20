# weather-prediction
still fixes
#!/usr/bin/env python3
"""
Polymarket Weather Bot v9.0 — Multi-Model Ridge MOS + EMOS + Portfolio Kelly (Termux-ready)
================================================================
Ditulis ulang dari v7.10 berdasarkan code review. Ringkasan perubahan:

[FIX-1] Bucket suhu pakai koreksi kontinuitas. Market resolve pada suhu
        BULAT (Wunderground), jadi "between 76-77°F" = P(75.5 <= T < 77.5),
        bukan P(76 <= T <= 77). v7.10 menghitung bucket setengah lebar →
        P(YES) selalu diremehkan → bot hampir pasti pilih NO.
        "X or below" / "X or higher" ikut dikoreksi ±0.5.
[FIX-2] Parser tidak lagi menebak "angka < 50 = Celsius". Itu membuat
        "between 44-45°F" terbaca 111°F (bug musim dingin). Sekarang
        default °F; market °C ditolak (tidak didukung) bukan ditebak.
[FIX-3] Market HARI INI: suhu "max sejauh ini" bukan forecast. Sekarang
        final_max = max(obs_max_sejauh_ini, forecast_sisa_hari), dihitung
        sebagai P(final <= t) = Phi((t-M)/s_obs) * Phi((t-mu)/sigma).
        Tanggal target = tanggal LOKAL kota (bukan UTC), dengan aturan DST
        AS dihitung sendiri (tanpa zoneinfo/tzdata, aman di Termux).
[FIX-4] Filter MIN_PRICE=0.55 (yang membuat sisi YES hampir mustahil lolos)
        diganti filter SIMETRIS di kedua sisi + syarat edge setelah fee.
        Harga diambil dari ORDER BOOK CLOB (best ask / VWAP sesuai ukuran
        stake), bukan outcomePrices Gamma.
[FIX-5] Probabilitas model di-shrink ke harga market:
        p = w*p_model + (1-w)*p_market. Selisih model-vs-market yang
        ekstrem (> MAX_DISAGREEMENT) dianggap error model, bukan peluang.
[FIX-6] Satu LEDGER (track.json) sebagai satu-satunya sumber kebenaran.
        Tidak ada counter wins/losses terpisah, tidak ada thread
        wait_and_check → hasil trade tidak bisa terhitung dobel.
        Shares & harga = fill NYATA (bukan ceil(bet/price)); fee masuk PnL.
[FIX-7] Sizing: fractional Kelly dari EQUITY terkini (compounding), bukan
        bankroll statis. Trade yang Kelly-nya di bawah ~separuh minimum
        platform di-SKIP (v7.10 membulatkan semuanya ke $1 → Kelly mati).
[FIX-8] SSL verification AKTIF secara default (CA bundle Termux/certifi).
        Mode tidak aman hanya jika WBOT_INSECURE_SSL=1 (tidak disarankan).
[NEW]   Riwayat trade, winrate + interval kepercayaan Wilson 95%,
        profit factor, expectancy, max drawdown, Brier model vs market,
        breakdown per arah/kota/harga/lead-time, kalibrasi forecast.
[NEW]   DEFAULT = PAPER (simulasi). Live hanya jika WBOT_LIVE=1.
[v8.11 / DIAGNOSIS — TIDAK MENGUBAH TRADING] Lapangan (9 Nov 2026): 12 scan berturut-turut hanya mencetak
        "Tidak ada event ditemukan (slug/tanggal?)" sehingga shadow log berhenti mengumpulkan data, dan bot tak bisa
        membedakan PENYEBABNYA (HTTP 403/halaman blokir, daftar kosong, market tertutup, koneksi). Kini pesan itu menyebut
        penyebab dari respons yang SUDAH diterima (tanpa request tambahan; catatan dibungkus try/except), dan perintah
        `probe` melakukan satu GET per slug (hari ini..+2) lalu memberi vonis. Keputusan, Kelly, equity, risk_gate,
        fee, parser dan scan_events (hasil) tidak berubah.
[v8.10 / PAKET A — TIDAK MENGUBAH TRADING] Hanya pelaporan; keputusan, Kelly, equity, risk_gate, hard-stop dan
        PnL yang dibukukan TETAP memakai FEE_PER_SHARE (2¢ rata) seperti v8.9 (diuji: ledger/equity/risk_gate identik
        sebelum-sesudah semua laporan). Temuan audit 9 Nov 2026: fee resmi Polymarket kategori Weather = shares × 0,05
        × p × (1−p), hanya taker (maks 1,25¢/share di 50¢; 0,45¢ di 10¢) → fee 2¢ di kode 1,6×–4,4× terlalu besar.
        Baru: (1) `stats`/`readiness` menampilkan "PnL fee resmi" berdampingan dengan PnL dibukukan;
        (2) perintah `noise`: SD per trade, peluang hard-stop karena noise murni pada stake/modal sekarang (simulasi
        berbiji tetap + CI), dan jumlah trade untuk membuktikan edge ±$0,10/±$0,05; (3) shadow log mencatat baris
        {"type":"fee"} (feesEnabled/feeSchedule dari Gamma, sekali per market per proses) + perintah `feecheck` untuk
        memverifikasi fee asli pasar cuaca; baris ini diabaikan semua pembaca sinyal. Batas: fee resmi dihitung di
        harga fill rata-rata (VWAP) dan belum dibulatkan ke 5 desimal; tingkat 0,05 berasal dari dokumen, bukan dari API.
[FIX-19 / v8.9] HARD STOP dan PAUSE tidak lagi menghentikan pencatatan shadow. Cacat: di run(), hard-stop
        drawdown MENGAKHIRI proses dan setiap pause/batas harian MELEWATI scan_cycle → log shadow berhenti persis
        saat data validasi model paling berharga (log 3 Nov: 0 baris selama pause 12 jam). Kini gerbang risiko
        hanya menutup PEMBUKAAN trade (scan_cycle(allow_trade=False)): evaluasi, shadow_log, settle tetap jalan,
        tidak ada order sama sekali (juga di LIVE). Hard-stop dicetak sekali; `ack-stop` tetap satu-satunya cara
        melanjutkan trade (tanpa restart). Baru: WBOT_TRADE=0 = mode SHADOW-ONLY eksplisit (pengganti trik
        WBOT_MIN_EDGE=0.99). Perilaku saat gerbang terbuka tidak berubah (diuji: ledger identik dengan v8.8).
[FIX-18 / v8.8] KELENGKAPAN hari observasi diukur dari CELAH di jendela sore (11:00-19:00 lokal, tempat puncak
        suhu terjadi), bukan dari jumlah rekaman. Cacat v8.7: ambang n>=270 mengira NWS selalu memberi ~300
        rekaman/hari, padahal hari-hari terbaru hanya ~180-195 → semua hari baru dicap parsial dan bukti
        aturan observasi berhenti bertambah. `dayobs` kini mencatat "gap_pm" (menit celah terpanjang);
        parsial bila gap_pm > WBOT_DAYOBS_MAX_GAP_MIN (120; PRIOR, belum divalidasi — karena gap_pm dicatat,
        ambang bisa dikalibrasi ulang tanpa mengambil ulang data). Baris lama tanpa gap_pm tetap memakai n.
        TIDAK MENGUBAH TRADING: hanya pengumpulan dayobs, laporan `signals`/`readiness`. collect_dayobs kini
        memanggil nws_obs_records langsung, jadi nws_obs_day (jalur trading) tidak tersentuh.
[FIX-16 / v8.7] Data observasi harian PARSIAL tidak lagi dibekukan. `collect_dayobs` dulu menyimpan satu kali
        walau NWS hanya mengembalikan separuh hari (n=141-245 dari ~300) sehingga uji aturan observasi
        gagal pada 4 dari 14 hari-kota. Kini hari dengan n < WBOT_DAYOBS_MIN_N (270) tidak ditulis, dicoba
        ulang tiap jam sampai lengkap; di hari terakhir retensi NWS ditulis dengan "partial": true. Baris
        parsial lama (dari v8.6) otomatis diambil ulang. `signals`/`readiness` mengecualikan hari parsial
        (pada log nyata: METAR+menit-non-5 cocok 10/10 pada 10 hari lengkap).
[FIX-17 / v8.7] Analisis `signals` (grid σ, grid gabungan, sumber μ) kini menjepit σ kandidat ke
        [SIGMA_MIN, SIGMA_MAX] persis seperti sigma_for_lead. Sebelumnya σ×0,4 diuji tanpa lantai 1,0°F
        sehingga rekomendasinya terlalu optimistis di lead pendek (ROI simulasi +12% → +5,5% setelah
        diperbaiki, CI 90% [-14%, +26%]: tak bisa dibedakan dari nol).
[CAL / v8.7] Default kalibrasi: WBOT_FC_BIAS=0.5 dan WBOT_SIGMA_SCALE=0.4 (dulu 0 dan 1). Dasar: 14 hari-kota
        (Chicago+NYC, 16-22 Okt 2026), Brier terkoreksi 0,044 vs asli 0,056 vs pasar 0,032 → model TETAP
        kalah dari pasar. Bukti lemah; hanya untuk PAPER. Setel WBOT_FC_BIAS=0 WBOT_SIGMA_SCALE=1 untuk
        perilaku v8.6.
[FIX-14 / v8.6] BIANG "100% NO": aturan stake-minimum di size_stake. Dengan equity $7 dan quarter-Kelly,
        stake harus >= $0.50. Edge yang dibutuhkan ~0.25 di harga share 0.10 (YES murah) tetapi hanya
        ~0.04-0.08 di harga 0.70-0.85 (NO mahal) → arah ditentukan HARGA, bukan peluang. Diukur dengan
        evaluate_market sendiri: equity $7 → 0 YES / 882 NO; equity $100 → 881 YES / 1556 NO.
        PAPER kini memakai stake rata (WBOT_PAPER_FLAT=1) saat Kelly < minimum, sehingga statistik paper
        mengukur EDGE, bukan aturan harga. Tiap trade dicatat "sizing": flat | kelly.
        LIVE tidak diubah, tetapi bot memperingatkan bila equity di bawah batas simetri (~$20).
[FIX-15 / v8.6] "obs max sejauh ini" tidak boleh turun (terlihat 53,6 → 52,0°F pada scan #18). Dalam sumber
        yang sama nilainya kini monoton (respons API parsial tak menurunkannya); bila sumber berpindah
        (semua ↔ METAR) event dilewati karena angkanya tak sebanding.
[NEW-8.5] Tiga aturan observasi diuji terhadap HASIL RESOLUSI sungguhan: tiap hari-kota yang
        sudah settle dicatat max-nya menurut (semua data | METAR berlabel | METAR ∪ rekaman
        menit non-kelipatan-5), termasuk backfill hari yang masih dalam retensi NWS.
[NEW-8.5] `signals`: tafsir λ<0 yang benar, grid σ diperluas + peringatan di tepi grid,
        perbandingan sumber μ (max per-jam vs high harian NWS).
[NEW-8.5] Penjaga koherensi: batas rasio σ 2,0 → 1,5 (dikecualikan jika pasar sudah menentukan).
[NEW-8.5] `readiness`: gerbang go/no-go sebelum live — berbasis bukti statistik per hari-kota,
        BUKAN per trade (trade yang dibutuhkan untuk edge 5% ≈ 384). Lulus ≠ jaminan profit.
[FIX-12] `doctor` memilih sampel order book dari bucket berharga MENENGAH. v8.3 memilih
        bucket tertinggi — yang pada akhir hari bisa 100% dan memang tak punya ask —
        lalu salah menandai ❌. Sisi kosong pada harga ekstrem kini dianggap wajar.
[FIX-13] Aturan observasi BELUM terbukti. Data nyata: pasar Chicago cocok dengan max
        SEMUA data (57,2°F), pasar NYC cocok dengan max METAR (63,0°F). Maka kedua
        angka dicatat berdampingan; event hari-ini dilewati bila keduanya berselisih
        ≥1,5°F; `signals` menguji aturan mana yang cocok dengan hasil resolusi.
[FIX-10] Penjaga koherensi: sebelum mempercayai selisih model-vs-pasar pada satu
        bucket, distribusi model harus masuk akal terhadap distribusi yang
        disiratkan pasar (pusat ≤ 2°F, σ ≤ 2× σ pasar). Data nyata (`doctor`)
        menunjukkan pusat NWS-hourly 1–3°F di bawah pasar dan σ model 2,3× lebih
        lebar → "edge" yang muncul = salah-spesifikasi model, bukan peluang.
[FIX-11] Observasi: METAR/SPECI diutamakan (≈ sumber resolusi Wunderground);
        data 5-menitan non-METAR bisa menaikkan 'max sejauh ini'.
[NEW]   `signals` kini mencari koreksi pusat (μ) dan skala σ terbaik bersama-sama.
[FIX-9] Diagnosis SSL yang BENAR. "Hostname mismatch" (sertifikat yang disajikan
        bukan milik host) berarti koneksi dialihkan/dicegat (blokir ISP/DNS,
        VPN mati, proxy) — BUKAN masalah CA bundle. Error dikelompokkan
        (hostname / CA / jam), dilog sekali per 30 menit (bukan puluhan baris
        per scan), dan host yang gagal SSL di-"istirahatkan" 2 menit.
        `doctor` kini membaca sertifikat yang benar-benar disajikan server.
[NEW]   `selftest`: uji internal tanpa jaringan (termasuk uji regresi
        bias-NO).
[NEW]   `doctor`: periksa tiap batas komponen (Gamma → parser → order book
        → NWS → model) pada data NYATA sebelum bot dijalankan.
[NEW]   Shadow log: SEMUA bucket yang dievaluasi dicatat (bukan hanya yang
        ditrade) lalu di-settle otomatis. `signals` menghitung bobot blend
        optimal, skala sigma terbaik, dan apakah model memang mengalahkan
        market — tanpa mempertaruhkan uang.

INSTALL (Termux):
  pkg install python openssl ca-certificates
  pip install requests filelock py-clob-client-v2
  (filelock opsional — ada fallback; klien CLOB hanya perlu untuk LIVE)

JALANKAN:
  python weather_bot_v8.py selftest          # uji internal (tanpa jaringan)
  python weather_bot_v8.py doctor            # cek API nyata (tanpa trade, tanpa PK)
  python weather_bot_v8.py                   # PAPER mode (tanpa private key)
  export PK="0x..."; export FUNDER_ADDRESS="0x..."; export WBOT_LIVE=1
  python weather_bot_v8.py                   # LIVE
  termux-wake-lock                           # cegah HP tidur saat bot jalan

PERINTAH:
  doctor [live]              cek koneksi/format API pada data nyata (jalankan PERTAMA)
  signals                    analisis shadow log: bobot blend, skala sigma, regime, aturan observasi
  readiness                  gerbang go/no-go sebelum live (bukti statistik, bukan jaminan profit)
  stats [live|paper|all]     statistik lengkap + winrate (+ PnL dengan fee resmi)
  noise [mode]               risiko hasil-kebetulan: SD, peluang hard-stop karena noise, trade untuk bukti edge
  probe                      diagnosis Gamma: satu GET per slug + vonis (jalankan bila "Tidak ada event ditemukan")
  evidence                   bukti model vs pasar: selisih Brier+CI, λ (keyakinan efektif), sinyal lolos setelah biaya (laporan)
  calibrate-mos              latih bobot Ridge MOS + EMOS σ dari truth_noaa.csv & forecast_openmeteo.csv → weather_bot_mos.json
  backtest                   uji mundur walk-forward (v8 baseline vs v9 MOS+EMOS+Fee Resmi+Kelly) pada data historis
  feecheck                   verifikasi feeSchedule Gamma yang tercatat di shadow log vs fee resmi 0,05
  history [N] [mode]         N trade terakhir (default 20)
  calibration [mode]         kalibrasi probabilitas & error forecast
  export [mode]              tulis CSV semua trade
  import-v7 <track_v7.json>  impor riwayat v7.x (ditandai legacy)
  wallet                     saldo wallet vs ledger (butuh PK)
  ack-stop                   lanjutkan setelah hard-stop drawdown
  reset                      arsipkan ledger+state, mulai dari nol

ENV PENTING (semua opsional, prefix WBOT_):
  WBOT_LIVE=1  WBOT_BANKROLL=7  WBOT_MODEL_WEIGHT=0.6  WBOT_KELLY_FRACTION=0.25
  WBOT_STATE_FILE / WBOT_TRACK_FILE (instance kedua)  WBOT_INSECURE_SSL=1
"""

import os, sys, json, time, math, re, random, tempfile, shutil, socket, ssl
from urllib.parse import urlparse
from datetime import datetime, timezone, timedelta, date


# ── SSL — AMAN secara default ─────────────────────────────
def _setup_ssl():
    if os.getenv("WBOT_INSECURE_SSL") == "1":
        # Opt-in saja. Memutus perlindungan MITM pada bot yang menandatangani order.
        import ssl
        ssl._create_default_https_context = ssl._create_unverified_context
        try:
            import urllib3
            urllib3.disable_warnings()
        except Exception:
            pass
        import requests.sessions as _rs
        _orig_request = _rs.Session.request
        def _patched(self, *a, **kw):
            kw["verify"] = False
            return _orig_request(self, *a, **kw)
        _rs.Session.request = _patched
        try:
            import httpx as _hx
            _orig_init = _hx.Client.__init__
            def _hinit(self, *a, **kw):
                kw["verify"] = False
                _orig_init(self, *a, **kw)
            _hx.Client.__init__ = _hinit
        except Exception:
            pass
        print("⚠️  WBOT_INSECURE_SSL=1 — verifikasi SSL DIMATIKAN. Hanya untuk debugging.",
              flush=True)
        return
    if os.getenv("SSL_CERT_FILE"):
        os.environ.setdefault("REQUESTS_CA_BUNDLE", os.environ["SSL_CERT_FILE"])
        return
    prefix = os.getenv("PREFIX", "")
    cands = []
    if prefix:
        cands.append(os.path.join(prefix, "etc", "tls", "cert.pem"))   # Termux
    cands += ["/etc/ssl/certs/ca-certificates.crt", "/etc/ssl/cert.pem"]
    for c in cands:
        if os.path.exists(c):
            os.environ["SSL_CERT_FILE"] = c
            os.environ.setdefault("REQUESTS_CA_BUNDLE", c)
            return
    try:
        import certifi
        os.environ["SSL_CERT_FILE"] = certifi.where()
        os.environ.setdefault("REQUESTS_CA_BUNDLE", certifi.where())
    except Exception:
        pass

_setup_ssl()
import requests


# ══════════════════════════════════════════════════════════
# CONFIG  (override lewat env WBOT_<NAMA>)
# ══════════════════════════════════════════════════════════
VERSION = "9.0"

def cfg(name, default):
    v = os.getenv("WBOT_" + name)
    if v is None:
        return default
    try:
        return type(default)(v)
    except Exception:
        return default

LIVE           = os.getenv("WBOT_LIVE", "0") == "1"
DRY_RUN        = not LIVE
PRIVATE_KEY    = os.getenv("PK")
FUNDER_ADDRESS = os.getenv("FUNDER_ADDRESS")      # wajib untuk LIVE (tidak ada default)
MODE           = "live" if LIVE else "paper"

# ── Bankroll & sizing ─────────────────────────────────────
BANKROLL_START   = cfg("BANKROLL", 7.0)           # modal awal (USDC) untuk hitung equity
KELLY_FRACTION   = cfg("KELLY_FRACTION", 0.25)    # quarter Kelly
MAX_STAKE_FRAC   = cfg("MAX_STAKE_FRAC", 0.20)    # maks 20% equity per trade
MIN_STAKE        = cfg("MIN_STAKE", 1.0)          # minimum order market Polymarket (USDC)
MIN_STAKE_RATIO  = cfg("MIN_STAKE_RATIO", 0.5)    # skip jika Kelly < 50% dari MIN_STAKE
TRADE_ENABLED    = cfg("TRADE", 1)                # 0 = SHADOW-ONLY: scan + shadow log jalan, TIDAK ada trade baru
PAPER_FLAT       = cfg("PAPER_FLAT", 1)           # PAPER: Kelly < minimum → stake rata MIN_STAKE (bukan skip). LIVE tidak terpengaruh.
FEE_PER_SHARE    = cfg("FEE", 0.02)               # fallback bila WBOT_FEE_MODE=flat
FEE_MODE         = os.getenv("WBOT_FEE_MODE", "official").lower()   # official | flat | maker
EXEC_MODE        = os.getenv("WBOT_EXEC_MODE", "taker").lower()     # taker | maker | hybrid
JOINT_KELLY      = cfg("JOINT_KELLY", 1)          # 1 = optimasi Kelly gabungan antar-bucket dalam 1 event

# ── Sinyal & filter (SIMETRIS YES/NO) ─────────────────────
MODEL_WEIGHT     = cfg("MODEL_WEIGHT", 0.6)       # bobot model vs harga market
MIN_EDGE_ABS     = cfg("MIN_EDGE", 0.05)          # p_blend - (harga + fee) minimal
MIN_EV_ROI       = cfg("MIN_EV_ROI", 0.08)        # expected return per $ minimal
MIN_PRICE        = cfg("MIN_PRICE", 0.08)         # harga fill per share, kedua sisi
MAX_PRICE        = cfg("MAX_PRICE", 0.92)
MAX_SPREAD       = cfg("MAX_SPREAD", 0.08)        # ask - bid maksimal
MAX_DISAGREEMENT = cfg("MAX_DISAGREEMENT", 0.35)  # |p_model - mid| > ini = curiga error model
MIN_VOLUME       = cfg("MIN_VOLUME", 100.0)
LIMIT_MARGIN     = cfg("LIMIT_MARGIN", 0.01)

# ── Risiko ────────────────────────────────────────────────
MAX_OPEN_POSITIONS      = cfg("MAX_OPEN", 5)
MAX_POS_PER_EVENT       = cfg("MAX_POS_EVENT", 2)
MAX_EVENT_EXPOSURE_FRAC = cfg("MAX_EVENT_EXPOSURE", 0.40)
MAX_DEPLOYED_FRAC       = cfg("MAX_DEPLOYED", 0.70)
DAILY_LOSS_LIMIT_FRAC   = cfg("DAILY_LOSS_FRAC", 0.30)   # rugi bersih harian (realized) → pause
DAILY_NEW_STAKE_FRAC    = cfg("DAILY_STAKE_FRAC", 0.60)  # total stake baru per hari UTC
HARD_STOP_DRAWDOWN      = cfg("HARD_STOP_DD", 0.40)      # drawdown dari puncak equity → STOP
LOSS_STREAK_THRESHOLD   = cfg("LOSS_STREAK", 4)
LOSS_STREAK_PAUSE_HRS   = cfg("LOSS_STREAK_HRS", 12.0)

# ── Timing ────────────────────────────────────────────────
SCAN_INTERVAL    = cfg("SCAN_INTERVAL", 600)
SCAN_DAYS        = cfg("SCAN_DAYS", 2)            # hari lokal ini + besok
MAX_HOURS_LEFT   = cfg("MAX_HOURS", 72.0)         # batas ATAS saja (endDate Polymarket tidak dipakai sbg batas bawah)
PEAK_HOUR_LOCAL  = cfg("PEAK_HOUR", 16)           # jam lokal perkiraan puncak harian

# ── Model suhu ────────────────────────────────────────────
# sigma(lead) = clamp((BASE + PER_HOUR * jam_ke_puncak) * SCALE, MIN, MAX)
# Ini PRIOR. Refit lewat `calibration` setelah ada trade resolved + final_obs.
SIGMA_BASE       = cfg("SIGMA_BASE", 1.2)
SIGMA_PER_HOUR   = cfg("SIGMA_PER_HOUR", 0.085)
SIGMA_MIN        = cfg("SIGMA_MIN", 1.0)
SIGMA_MAX        = cfg("SIGMA_MAX", 5.0)
SIGMA_SCALE      = cfg("SIGMA_SCALE", 0.4)    # v8.7: dari 1.0 (σ lama terlalu lebar; lihat CAL v8.7)
OBS_SIGMA        = cfg("OBS_SIGMA", 0.8)          # ketidakpastian obs max (special obs/rounding)
OBS_METAR_ONLY   = cfg("OBS_METAR_ONLY", 1)       # 1 = pakai METAR/SPECI saja bila cukup (resolusi pasar = METAR via Wunderground)
OBS_RULE         = cfg("OBS_RULE", "metar")       # subset bila OBS_METAR_ONLY=1: "metar" (berlabel) | "m51" (METAR ∪ rekaman menit non-kelipatan-5)
OBS_MIN_METAR    = cfg("OBS_MIN_METAR", 3)       # minimal jumlah METAR agar filter dipakai (jika kurang → semua observasi)
OBS_DISAGREE_MAX = cfg("OBS_DISAGREE", 1.5)       # °F: event har

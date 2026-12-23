# TMDBKids CloudStream Plugin

![CloudStream](https://img.shields.io/badge/CloudStream-Extension-3B82F6?style=for-the-badge)
![Shortcode](https://img.shields.io/badge/Shortcode-tmdbkids-10B981?style=for-the-badge)
![Family](https://img.shields.io/badge/Rating-Family%20Friendly-06B6D4?style=for-the-badge)
![Quality](https://img.shields.io/badge/Quality-Up%20to%204K-8B5CF6?style=for-the-badge)
[![GitHub Stars](https://img.shields.io/github/stars/streamcraftlabs/cloudstream-kids-plugin?style=for-the-badge&color=F59E0B)](https://github.com/streamcraftlabs/cloudstream-kids-plugin/stargazers)
[![Issues & Requests](https://img.shields.io/badge/Issues%20%26-Requests-EC4899?style=for-the-badge)](https://github.com/streamcraftlabs/cloudstream-kids-plugin/issues/new/choose)

Family-friendly **TMDB** extension (**TMDBKids**) for **CloudStream** providing Kids & Family Movies, TV Series, and Anime up to **4K (2160p)** from 5 concurrent sources (**VidRock**, **VidNest**, **VidLink**, **VixSrc**, and **HiAnime**) with Original Voice audio and built-in multi-language subtitles.

> **Other CloudStream Repositories:** **[TMDBStream](https://github.com/streamcraftlabs/cloudstream-plugin)** (`tmdbhub` — Full Global, Asian & Anime catalog up to 4K) · **[TMDBIndo](https://github.com/streamcraftlabs/cloudstream-tmdbindo-plugin)** (`tmdbindo` — TMDB catalog with Indonesian subtitles) · **[IndoSub CloudStream](https://github.com/streamcraftlabs/indosub-cloudstream-plugin)** (`subindocs` — Standalone Indonesian subtitle extensions)


---

## Support This Project

If you find **TMDBKids** useful, please consider giving this repository a **⭐ Star** on GitHub so more families can discover it!

### Card / Google Pay / Apple Pay / PayPal (Instant)

[![Support via SociaBuzz](https://img.shields.io/badge/Donate-Card%20%2F%20GPay%20%2F%20PayPal-10B981?style=for-the-badge)](https://sociabuzz.com/craftlabdigital/support)

Instant checkout via **Google Pay**, **Apple Pay**, **Visa / Mastercard**, **PayPal**, or regional e-wallets *(no account required)*: **[sociabuzz.com/craftlabdigital/support](https://sociabuzz.com/craftlabdigital/support)**

### Crypto (BTC / USDT)

| Network | Asset | Wallet Address | QR Code |
|---|---|---|---|
| **Bitcoin** | `BTC` | `bc1qjyghmxasr0rv9yxq9js5wntwv7gxu25dvkagxa` | <img src="assets/btc-qr.png" alt="Bitcoin (BTC) QR Code" width="140"> |
| **Ethereum (ERC-20) / Arbitrum** | `USDT` | `0x70a2799432e460f9ca67b069184af475686a7a28` | <img src="assets/usdt-erc20-qr.png" alt="USDT Ethereum / Arbitrum QR Code" width="140"> |

---

## Installation in CloudStream

**Option 1 — 1-Click Install (Android phones & tablets):**

[![Install in CloudStream](https://img.shields.io/badge/1--Click%20Install-CloudStream-2563EB?style=for-the-badge)](https://streamcraftlabs.github.io/cloudstream-kids-plugin/)

**Option 2 — Manual Install (Android TV & Mobile):**

1. Open the **CloudStream** app on your Android phone, tablet, or Android TV.
2. Go to **Settings** → **Extensions** → **Add repository**.
3. Enter the **Shortcode**:

```text
tmdbkids
```

*(Or paste the full repository URL directly:)*

```text
https://raw.githubusercontent.com/streamcraftlabs/cloudstream-kids-plugin/builds/repo.json
```

4. Open the **TMDBKids CloudStream** repository and install **TMDBKids**.
5. Updates are built and published automatically via CI whenever a new version is released.

---

## Included Sources

All sources run concurrently inside **TMDBKids** and fetch their **own independent subtitle tracks** to ensure proper playback synchronization.

| Source | Media Types | Built-in Subtitles |
|---|---|---|
| **VidRock** | Movies, TV Series, Anime | Multi-language |
| **VidNest** | Movies, TV Series | Multi-language |
| **VidLink** | Movies, TV Series | Multi-language |
| **VixSrc** | Movies, TV Series | Multi-language |
| **HiAnime** | Kids Anime *(TMDB → AniList)* | Multi-language |

---

## Key Features

- **Family-Friendly Catalog & Studio Categories:** Curated home categories (`Popular Family Movies`, `Popular Kids Series`, `Top Family Movies`, `Top Kids Series`, `Disney & Pixar`, `DreamWorks`, `Illumination`, `Studio Ghibli`, `Animation Movies`, `Cartoons & Kids TV`, `Family Adventure`, `Family Comedy`, `Family Fantasy`, `Family Sci-Fi`, `Kids Anime`, plus filtered `Search`).
- **Age-Rating Enforcement Everywhere:** Filters `Home`, `Search`, and `loadLinks()` *(anti-bypass guard against TMDB Recommendations)* using US certifications (`G`, `PG`, `PG-13` / `TV-Y`, `TV-Y7`, `TV-G`, `TV-PG`, Family `TV-14`) and blocks adult/Horror/Thriller/Crime/War genres.
- **Optional Strict Kids Mode:** Switch between **Family (`G / PG / PG-13`)** and **Strict Kids (`G / PG Only`)** right inside Settings.
- **Strict Original-Voice Filtering:** Automatically filters out regional/dubbed mirrors and selects only sources matching the title's original audio language.
- **Native On-Device Decryption:** Runs AES-256-GCM, SHA-256, and XSalsa20-Poly1305 directly inside Android without any external server.
- **Smart Quality Filtering & Deduplication:** Prioritizes **2160p (4K)**, **1080p**, **720p**, **480p**, and **Auto** with zero duplicate sources or resolutions.
- **Built-in Multi-Language Subtitles:** Attaches clean, normalized soft subtitles from active video sources only, automatically reads CloudStream's **Settings → Subtitles** (*Auto-select* & *Download languages*), and handles protected HiAnime subtitle streams seamlessly.

---

## Optional Settings

In **CloudStream → Settings → Extensions → TMDBKids CloudStream → TMDBKids (Settings icon)**, you can optionally configure:
- **Content Rating Mode:** Choose **Family (`G / PG / PG-13`)** *(default)* or **Strict Kids (`G / PG Only`)**.
- **Digital Releases Only:** Toggle on/off to show only movies with Digital/Physical releases and aired series across both the home page and search *(enabled by default; refresh the home page after changing)*.
- **Subtitle Grouping:** Choose **By Provider** (`[VidNest] English`) or **By Language** (`English • VidNest`).
- **Auto-Select Subtitle Priority:** Automatically prioritize subtitles matching the top video source (`Auto`), lock a preferred provider (`VidNest`, `VidRock`, `VidLink`, `HiAnime`), or sort purely alphabetically (`None`).
- **VidRock / VidNest / VidLink / VixSrc Custom Mirror URL:** Override default domains if blocked by your ISP.
- **Use Built-in Stream Proxy (VidLink):** Enable only if direct VidLink playback fails on your network.

---

## Troubleshooting & Community

- **Update Cache / SHA-256 Mismatch:** CloudStream caches extension manifests for ~15 minutes. If you see a `DigestException` right after a new release, wait ~15 minutes or go to Android **App Info → CloudStream → Force Stop → Clear Cache** and update again.
- **Subtitle Filtering:** To show only your preferred languages in the player, configure **Settings → Subtitles → Auto select language / Download languages** in CloudStream — **TMDBKids** reads those preferences automatically.
- **ISP Domain Blocks:** Set a working mirror domain inside the plugin's Settings dialog if a source is blocked by your network.
- **Bug Reports & Requests:** Encountered a broken title or stream error? Feel free to open an issue on the [Issues page](https://github.com/streamcraftlabs/cloudstream-kids-plugin/issues).

# VALDA Reader — Open-Source & Third-Party Notices (`THIRD_PARTY_NOTICES.md`)

> **Disclaimer:** Engineering tracking sheet based on installed package metadata and model cards — not formal legal advice. Do a quick final check with a software/IP lawyer before selling commercially.

---

## 🔴 Must Fix / Isolate Before Selling Closed-Source

| Component | Current License | Risk | Planned Fix / Action | Status |
| :--- | :--- | :--- | :--- | :--- |
| **`PyMuPDF`** (`pymupdf`) | AGPL-3.0 or Artifex Commercial | Requires open-sourcing the whole app or buying a commercial license. | Replaced with **`pypdf`** (BSD-3-Clause) in `src/parsers/pdf_parser.py` & `requirements.txt`. | **Done (Phase 1)** |
| **`EbookLib`** | AGPL-3.0+ | Requires open-sourcing the whole app or buying a commercial license. | Replaced with Python stdlib **`zipfile` + `xml.etree.ElementTree`** + `beautifulsoup4` (MIT) in `src/parsers/epub_parser.py` & `requirements.txt`. | **Done (Phase 1)** |
| **`piper-tts`** (1.8.0) *(bundles `espeak-ng`)* | GPL-3.0-or-later | Direct import/bundling in a closed-source app triggers GPL obligations. | **Removed direct import from `src/tts/speech_worker.py` & `requirements.txt`.** Closed-source Windows release bundles (`build_windows.py`) exclude `piper` and `espeak` completely and run native Windows Speech + MIT OpenVoice V2 (`0 GPL imports`). Optional home/dev neural helper sits detached in `external_tools/piper_subprocess.py` (never bundled in commercial builds). | **Decoupled (Ready)** |

---

## 🟡 Commercial OK — Action Required Before Release

| Component | License | What You Must Do Before Selling | Status |
| :--- | :--- | :--- | :--- |
| **`PySide6`** | LGPL-3.0 | **Desktop:** Keep Qt dynamically linked, include LGPL-3.0 license notice, and allow users to swap the Qt DLLs. **Mobile (Play Store / App Store):** LGPL compliance is harder — consider Flutter (BSD-3) or React Native / Tauri (MIT/Apache-2.0) for the mobile build. | Notice included in About dialog |
| **`pyphen`** | Tri-license: GPL / LGPL / **MPL-1.1** | Elect **MPL-1.1** (or LGPL). Only share changes if you modify `pyphen`'s own files. Include copyright/license notice. | Notice included in About dialog |
| **`pyttsx3`** | MPL-2.0 | Safe commercially. Only share changes if you modify `pyttsx3`'s own files. Include license notice. | Notice included in About dialog |
| **`en_GB-cori-medium`** (voice) | Dataset: **CC BY 4.0** | Commercial use allowed. Add **attribution** in About/Credits: *NVIDIA Hi-Fi TTS Dataset (OpenSLR 109), Cori Samuel / LibriVox.* | Added to About dialog |
| **`af_ZA-google-medium`** (voice) | Dataset: **CC BY-SA 4.0** | Commercial use allowed. Add **attribution** (*OpenSLR 32*). Keep the `.onnx` + `.json` files **separate from your proprietary code** (e.g., downloadable voice pack); any *modified* model weights must remain CC BY-SA 4.0. | Added to About dialog + `.gitignore` |
| **`OpenDyslexic`** (font) | SIL OFL 1.1 | Commercial bundling inside the app is allowed. **Do not** sell font files standalone or reuse the name on modified fonts. Include OFL 1.1 notice. | Added to About dialog |

---

## 🟢 Fully Permissive (Just Include Standard Copyright Notice)

| Component | License | Notes |
| :--- | :--- | :--- |
| **`onnxruntime`** | MIT | Safe for closed-source commercial sale. |
| **OpenVoice V2 ONNX** (`tone_converter.onnx`, `tone_ref_encoder_q8.onnx` — MyShell.ai / Q-P1NG export) | MIT | Zero-shot custom Mom/Dad voice cloning in both English & Afrikaans. Free for commercial use; preserve copyright notice. |
| **`av` (PyAV)** | BSD-3-Clause *(wraps LGPL FFmpeg)* | Decodes uploaded `.mp3`/`.m4a`/`.ogg` voice samples for custom voices (dependency of `faster-whisper`). |
| **`beautifulsoup4`** | MIT | Safe for closed-source commercial sale. |
| **`sounddevice`** | MIT | Safe for closed-source commercial sale. |
| **`numpy`** | BSD-3-Clause (+ 0BSD / MIT / Zlib / CC0) | Safe for closed-source commercial sale. |
| **`requests`** | Apache-2.0 | Safe for closed-source commercial sale; include Apache-2.0 notice. |
| **`pypdf`** | BSD-3-Clause | Active replacement for `PyMuPDF`. |
| **`rapidocr-onnxruntime`** | Apache-2.0 | Offline photo & camera OCR page scanner. |
| **PP-OCR / RapidOCR EN+Latin ONNX models** (`assets/ocr/`) | Apache-2.0 | English PP-OCRv3 detector + Latin recognition model for accurate English & Afrikaans scans. |
| **`faster-whisper`** | MIT | Offline bilingual Reading Partner speech recognition (EN + AF). |
| **`opencv-python`** | Apache-2.0 | Image handling dependency for RapidOCR. |
| **Python stdlib** (`zipfile`, `xml.etree`, `sqlite3`) | PSF License | Active replacement for `EbookLib`; local DB. |

---

## Pre-Launch Checklist (When Ready to Sell)
- [x] Remove `PyMuPDF` and `EbookLib` from `requirements.txt` and `src/` (and uninstall from `venv`).
- [x] Confirm `assets/voices/` is in `.gitignore` and distributed separately as downloadable voice packs (keeps repo small and isolates `CC BY-SA 4.0` weights).
- [ ] Decide on final commercial TTS distribution model (`sherpa-onnx` Apache-2.0 / OS-native / separate GPL subprocess) so `piper-tts` / `espeak-ng` is not linked into closed-source app code.
- [x] Add `THIRD_PARTY_NOTICES.md` to the repo root and surface it inside the in-app **About & Licenses** dialog.
- [x] Verify every attribution listed above appears in the **About & Licenses** dialog.
- [ ] If building an Android/iOS store app, confirm LGPL dynamic-linking feasibility or migrate mobile UI to a permissive toolkit (e.g., Flutter).
- [ ] Optional: Quick sign-off from a software/IP lawyer before taking payments.

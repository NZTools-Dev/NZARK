# NZARK

**초경량·초고속 Windows 64비트 네이티브 압축 유틸리티**  
**Ultra-Lightweight, High-Speed Native Win64 Archiver** by [NZTools](https://nztools.dev)

[한국어](#한국어) | [English](#english) | [Screenshots](#screenshots)

---

## Screenshots

| Windows 11 Modern Context Menu | Translucent Floating Pack Box |
| :---: | :---: |
| ![NZARK Context Menu](screenshots/nzark_contextmenu.png) | ![NZARK Pack Box](screenshots/nzark_packbox.png) |

| Quick View & `Space` Quick-Look Preview | Settings & Menu Customization |
| :---: | :---: |
| ![NZARK Quick View](screenshots/nzark_quickview.png) | ![NZARK Settings](screenshots/nzark_settings.png) |

---

## 한국어

### 주요 특징
- **초경량·초고속 ZIP 엔진**: `libdeflate` SIMD(AVX2) 정적 내장, 멀티스레드 및 대용량 단일 파일 블록 병렬 압축, HDD/SSD 자동 감지, 기압축 파일 Smart Store 패스.
- **탐색기 중심 워크플로우**: Windows 11 모던 우클릭 메뉴 및 클래식 메뉴 지원 (계단식 / 나열식 및 항목별 ON/OFF 사용자 지정).
- **알아서 풀기 (Smart Extract)**: 단일 루트면 현재 폴더에, 다중 항목이면 폴더를 자동 생성해 깔끔하게 해제.
- **반투명 플로팅 `압축 박스 (Pack Box)`**: 여러 폴더에 흩어진 파일/폴더를 드래그 앤 드롭으로 모아 한 번에 압축하거나, 여러 ZIP 파일을 재압축 없이 무손실 병합 (`Shift + 클릭` 시 저장 위치 직접 지정).
- **빠른 목록 보기 (`Quick View`) & `Space` 미리보기**: Virtual ListView 기반 즉시 열람, `Space` 키로 이미지/텍스트 메모리 즉시 미리보기.
- **보안 & 호환성**:
  - **AES-256 (WinZip AE-2) 암호화 압축** 및 **AES-128/192/256 · 구형 ZipCrypto 암호 해제** 기본 내장 (외부 DLL 없이 Windows CNG `bcrypt.dll` 사용)
  - 위험 확장자 25종 선택적 MOTW(`:Zone.Identifier`) 전파
  - macOS 메타데이터(`__MACOSX`, `._*`, `.DS_Store`) 자동 제외
  - 한글/다국어 파일명 완벽 보정 (UTF-8, CP949 폴백, NFD→NFC, Info-ZIP `0x7075`)
  - 사전 디스크 여유 공간 검사 및 부족 시 자동 보호
- **다국어 UI**: 한국어 / English 자동 감지 및 실시간 전환.

### 설치 및 사용법
- **설치 버전 (`NZARK_Setup_v*.exe`)**: 설치 마법사를 실행하면 `C:\Program Files\NZTools\NZARK`에 설치되며, 우클릭 메뉴와 압축 파일 아이콘이 자동 등록됩니다. 업데이트 시 실행 중인 압축 작업을 강제 종료하지 않고 안전하게 업그레이드합니다.
- **포터블 버전 (`NZARK_v*_Lite.zip` / `Full.zip`)**:
  1. 원하는 폴더에 압축을 해제합니다.
  2. `nzark.exe`를 실행하여 **[우클릭 메뉴 등록 / 복구]** 버튼을 클릭하면 별도 스크립트나 SDK 없이 Windows 11 모던 메뉴와 클래식 메뉴가 등록됩니다.
  3. 제거 시 **[우클릭 메뉴 해제]** 버튼으로 깔끔하게 정리할 수 있습니다.

### 확장 포맷 지원 (`codecs\` 폴더)
기본 내장 엔진으로 `.zip` / `.cbz` 압축·해제 및 `.alz` / `.egg`(기본 방식) 해제를 지원하며, `codecs\` 폴더에 아래 모듈을 두면 추가 포맷을 지원합니다 (Full 에디션 및 설치판에 기본 포함):
- `codecs\7z.dll` — **`.7z` 압축 지원** 및 **35종 이상 확장 포맷 해제** (`.7z`, `.rar`, `.tar`, `.gz`, `.xz`, `.bz2`, `.zst`, `.lzh`/`.lha`, `.arj`, `.iso`, `.udf`, `.cab`, `.wim`/`.esd`, `.dmg`, `.deb`, `.rpm`, `.chm`, `.vhd`/`.vhdx`/`.vmdk` 등)
- `codecs\UnEGG64.dll` — `.alz`, `.egg` (AZO/LZMA/BZip2/분할 압축 포함) 해제

---

## English

### Key Features
- **Ultra-Lightweight, High-Speed ZIP Engine**: Statically linked `libdeflate` SIMD (AVX2), multithreaded & large-file block-parallel compression, automatic HDD/SSD detection, and Smart Store passthrough for pre-compressed files.
- **Explorer-First Workflow**: Native Windows 11 Modern Context Menu & Classic Context Menu support (Cascade / Flat mode and per-item ON/OFF customization).
- **Smart Extract**: Automatically extracts directly when there is a single root item, or creates a subfolder when multiple root items exist.
- **Translucent Floating `Pack Box`**: Collect files and folders across multiple directories via drag-and-drop and compress at once, or merge multiple ZIP archives losslessly without recompression (`Shift + Click` to choose output folder).
- **Quick View & `Space` Preview**: Instant Virtual ListView archive browser with `Space`-key in-memory Quick-Look preview for images and text files.
- **Security & Compatibility**:
  - Built-in **AES-256 (WinZip AE-2) encryption** and **AES-128/192/256 & legacy ZipCrypto decryption** via native Windows CNG (`bcrypt.dll`, zero external DLLs)
  - Selective MOTW (`:Zone.Identifier`) propagation for 25 risky extensions
  - Automatic macOS junk filtering (`__MACOSX`, `._*`, `.DS_Store`)
  - Accurate Unicode filename handling (UTF-8, CP949 fallback, NFD→NFC, Info-ZIP `0x7075`)
  - Pre-flight disk free space check with automatic partial-file cleanup on `ERROR_DISK_FULL`
- **Bilingual UI**: Automatic Korean / English detection with live switching in Settings.

### Installation & Portable Usage
- **Installer (`NZARK_Setup_v*.exe`)**: Installs to `C:\Program Files\NZTools\NZARK` and automatically registers context menus and archive icons. Supports live upgrades without force-closing active compression jobs.
- **Portable (`NZARK_v*_Lite.zip` / `Full.zip`)**:
  1. Extract to any folder.
  2. Run `nzark.exe` and click **[Register / Repair Context Menu]** — registers Windows 11 Modern & Classic context menus with zero external scripts or Windows SDK.
  3. Click **[Unregister Context Menu]** anytime to cleanly remove shell entries.

### Extended Format Codecs (`codecs\` folder)
Built-in engine handles `.zip` / `.cbz` and basic `.alz` / `.egg`. Place optional codecs in `codecs\` (pre-bundled in Full Edition & Installer):
- `codecs\7z.dll` — **`.7z` compression** and **35+ archive formats extraction** (`.7z`, `.rar`, `.tar`, `.gz`, `.xz`, `.bz2`, `.zst`, `.lzh`/`.lha`, `.arj`, `.iso`, `.udf`, `.cab`, `.wim`/`.esd`, `.dmg`, `.deb`, `.rpm`, `.chm`, `.vhd`/`.vhdx`/`.vmdk`, etc.)
- `codecs\UnEGG64.dll` — Extract `.alz`, `.egg` (including AZO/LZMA/BZip2 and split archives)

---

## License & Links

- **NZARK**: Copyright © 2026 NZTools. Freeware for personal and non-commercial use.
- **Third-Party Licenses**: See `THIRD_PARTY_LICENSES.txt` included in this package.
- **Homepage**: https://nztools.dev
- **Blog & Support**: https://blog.nztools.dev

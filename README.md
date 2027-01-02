# Feather One

스크린 캡처, 화면 녹화, 압축(Zipper), PDF 뷰어, 빠른 미리보기(Peeker)를 하나로 묶은 무료 Windows 프로그램입니다.

## 다운로드

[Releases](https://github.com/dooslab/feather-one-release/releases)에서 받으세요.

- `FeatherOne-<버전>-setup.exe` — 설치 프로그램. **현재 사용자용**(관리자 권한 필요 없음)과 **모든 사용자용**(관리자 권한) 중에서 고르며, 탐색기 우클릭 메뉴를 함께 등록합니다.
- `SHA256SUMS.txt` — 받은 파일이 맞는지 확인하는 SHA-256 값

Windows 10 (2004 이상), Windows 11 x64

## 기능

- **Peeker**: 탐색기에서 파일 선택 후 Space → 미리보기, Esc나 Space로 닫기, ← →로 이전/다음 파일 (이미지(SVG·PSD 포함), 엑셀/CSV, 텍스트·코드, Markdown·Mermaid, 소리, 동영상, PDF, 압축 파일·ISO 목록, 안드로이드 앱(APK) 정보, Word(DOCX) 문서, 파워포인트(PPTX) 슬라이드)
- **스크린 캡처**: Print Screen 영역/창, Ctrl+Print Screen 전체 화면, Ctrl+Shift+Print Screen 스크롤 캡처
- **그림 편집**: 캡처한 그림이나 Peeker로 연 그림에서 E → 선·화살표·네모·동그라미·글자를 넣고, Ctrl+V로 글이나 이미지도 붙여넣기 → Ctrl+C로 복사, Ctrl+S로 저장
- **화면 녹화**: F8 영역/창, Ctrl+F8 전체 화면 — MP4(PC 소리·마이크) 또는 GIF
- **Zipper (압축 · 풀기)**: zip, 7z(AES-256 암호), tar, tar.gz, tar.bz2, tar.xz (RAR은 지원하지 않음)
- **PDF 뷰어**
- **탐색기 우클릭 → Feather One ▸**: 여기에 ZIP 파일로 압축, 여기에 압축풀기, 압축풀기..., 압축하기..., Peeker로 보기 (여러 파일을 고르면 창 하나에서 ← → 로 넘겨 보기)
- **Windows 통합 · 확장자 연결**: 형식별로 Feather One을 기본 앱 후보로 올려, 더블클릭하면 Peeker나 Zipper로 열 수 있습니다
- **화면 언어**: 한국어 · English · 日本語 · 简体中文 (설정 › 화면에서 고름, 처음에는 Windows 표시 언어를 따름)

단축키는 설정에서 바꿀 수 있습니다.

무료 프로그램입니다 · [오픈소스 구성 요소](#오픈소스-구성-요소)

개발: **DOOSOLUTION**

> 아직 코드 서명이 되어 있지 않아 처음 실행할 때 Windows SmartScreen 경고가 나올 수 있습니다. "추가 정보 → 실행"을 누르세요.

## 개인정보

- 새 버전 확인: 하루 한 번 GitHub에서 최신 버전 정보를 받습니다 (설정에서 끌 수 있음).
- 오류 정보: 오류로 꺼지면 다음 실행 때 보낼지 묻고, 동의한 경우에만 (또는 "묻지 않고 보내기"를 켠 경우) 앱 · Windows 버전, 그래픽 카드와 드라이버, 오류가 난 위치를 보냅니다. 보던 파일의 내용 · 이름, 사용자 이름은 보내지 않으며, 받는 서버(Cloudflare)는 IP 주소를 저장하지 않습니다.
- 그 밖에는 아무것도 보내지 않습니다. 캡처한 그림과 녹화 영상은 이 PC에만 저장됩니다.

## 오픈소스 구성 요소

Feather One은 아래 오픈소스 프로그램과 글꼴, 아이콘을 사용합니다. 만든 분들께 감사드립니다.
각 구성 요소의 저작권 고지와 라이선스 전문은 설치 폴더의 `THIRD-PARTY-NOTICES.txt`에 있습니다.

| 구성 요소 | 쓰는 곳 | 라이선스 |
|---|---|---|
| [egui / eframe](https://github.com/emilk/egui) | 화면(UI) | MIT OR Apache-2.0 |
| [PDFium (pdfium-binaries)](https://github.com/bblanchon/pdfium-binaries) | PDF 표시 | BSD-3-Clause 외 |
| [pdfium-render](https://github.com/ajrcarey/pdfium-render) | PDFium 연결 | MIT OR Apache-2.0 |
| [zip](https://github.com/zip-rs/zip2) | ZIP 압축/해제 | MIT |
| [sevenz-rust2 / lzma-rust2](https://github.com/hasenbanck/sevenz-rust2) | 7Z 압축/해제 | Apache-2.0 |
| [tar · flate2 · bzip2](https://github.com/alexcrichton/tar-rs) | TAR, GZ, BZ2 | MIT OR Apache-2.0 |
| [xcap](https://github.com/nashaofu/xcap) | 화면 캡처 | Apache-2.0 |
| [arboard](https://github.com/1Password/arboard) | 클립보드 | MIT OR Apache-2.0 |
| [image](https://github.com/image-rs/image) | 이미지 읽기/저장 | MIT OR Apache-2.0 |
| [calamine · csv](https://github.com/tafia/calamine) | 엑셀/CSV 미리보기 | MIT · Unlicense OR MIT |
| [rodio](https://github.com/RustAudio/rodio) | 소리 재생 | MIT OR Apache-2.0 |
| [global-hotkey · tray-icon](https://github.com/tauri-apps/global-hotkey) | 단축키, 알림 영역 | MIT OR Apache-2.0 |
| [rfd](https://github.com/PolyMeilex/rfd) | 파일 열기/저장 창 | MIT |
| [windows-rs](https://github.com/microsoft/windows-rs) | Windows API | MIT OR Apache-2.0 |
| [Pretendard](https://github.com/orioncactus/pretendard) | 한글 글꼴 | SIL OFL 1.1 |
| [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) | 고정폭 글꼴 | SIL OFL 1.1 |
| [Remix Icon 4.8.0](https://github.com/Remix-Design/RemixIcon) | 아이콘 | Apache-2.0 |

<details>
<summary>Rust 라이브러리 전체 목록 (290개)</summary>

| 이름 | 버전 | 라이선스 |
|---|---|---|
| [accesskit](https://github.com/AccessKit/accesskit) | 0.25.2 | MIT OR Apache-2.0 |
| [accesskit_consumer](https://github.com/AccessKit/accesskit) | 0.39.3 | MIT OR Apache-2.0 |
| [accesskit_windows](https://github.com/AccessKit/accesskit) | 0.35.3 | MIT OR Apache-2.0 |
| [accesskit_winit](https://github.com/AccessKit/accesskit) | 0.34.3 | Apache-2.0 |
| [adler2](https://github.com/oyvindln/adler2) | 2.0.1 | 0BSD OR MIT OR Apache-2.0 |
| [aes](https://github.com/RustCrypto/block-ciphers) | 0.9.4 | MIT OR Apache-2.0 |
| [ahash](https://github.com/tkaitchuck/ahash) | 0.8.17 | MIT OR Apache-2.0 |
| [aho-corasick](https://github.com/BurntSushi/aho-corasick) | 1.1.5 | Unlicense OR MIT |
| [arboard](https://github.com/1Password/arboard) | 3.7.0 | MIT OR Apache-2.0 |
| [arrayvec](https://github.com/bluss/arrayvec) | 0.7.9 | MIT OR Apache-2.0 |
| [atoi_simd](https://github.com/RoDmitry/atoi_simd) | 0.18.1 | MIT OR Apache-2.0 |
| [base64](https://github.com/marshallpierce/rust-base64) | 0.23.1 | MIT OR Apache-2.0 |
| [bincode](https://github.com/servo/bincode) | 1.3.3 | MIT |
| [bit-set](https://github.com/contain-rs/bit-set) | 0.8.0 | Apache-2.0 OR MIT |
| [bit-vec](https://github.com/contain-rs/bit-vec) | 0.8.0 | Apache-2.0 OR MIT |
| [bit_field](https://github.com/phil-opp/rust-bit-field) | 0.10.4 | MIT OR Apache-2.0 |
| [bitflags](https://github.com/bitflags/bitflags) | 1.3.2 | MIT OR Apache-2.0 |
| [bitflags](https://github.com/bitflags/bitflags) | 2.13.2 | MIT OR Apache-2.0 |
| [block-buffer](https://github.com/RustCrypto/utils) | 0.12.2 | MIT OR Apache-2.0 |
| [block-padding](https://github.com/RustCrypto/utils) | 0.4.2 | MIT OR Apache-2.0 |
| [bumpalo](https://github.com/fitzgen/bumpalo) | 3.20.4 | MIT OR Apache-2.0 |
| [bytemuck](https://github.com/Lokathor/bytemuck) | 1.25.2 | Zlib OR Apache-2.0 OR MIT |
| [bytemuck_derive](https://github.com/Lokathor/bytemuck) | 1.12.1 | Zlib OR Apache-2.0 OR MIT |
| [byteorder](https://github.com/BurntSushi/byteorder) | 1.5.1 | Unlicense OR MIT |
| [byteorder-lite](https://github.com/image-rs/byteorder-lite) | 0.1.0 | Unlicense OR MIT |
| [bytes](https://github.com/tokio-rs/bytes) | 1.12.2 | MIT |
| [bzip2](https://github.com/trifectatechfoundation/bzip2-rs) | 0.6.1 | MIT OR Apache-2.0 |
| [calamine](https://github.com/tafia/calamine) | 0.40.0 | MIT |
| [cbc](https://github.com/RustCrypto/block-modes) | 0.2.1 | MIT OR Apache-2.0 |
| [cfb](https://github.com/mdsteele/rust-cfb) | 0.17.0 | MIT |
| [cfg-if](https://github.com/rust-lang/cfg-if) | 1.0.5 | MIT OR Apache-2.0 |
| [chrono](https://github.com/chronotope/chrono) | 0.4.46 | MIT OR Apache-2.0 |
| [cipher](https://github.com/RustCrypto/traits) | 0.5.2 | MIT OR Apache-2.0 |
| [clipboard-win](https://github.com/DoumanAsh/clipboard-win) | 5.5.0 | BSL-1.0 |
| [cmov](https://github.com/RustCrypto/utils) | 0.5.4 | Apache-2.0 OR MIT |
| [codepage](https://github.com/hsivonen/codepage) | 0.1.3 | Apache-2.0 OR MIT |
| [color](https://github.com/linebender/color) | 0.3.3 | Apache-2.0 OR MIT |
| [color_quant](https://github.com/image-rs/color_quant.git) | 1.1.0 | MIT |
| [const-oid](https://github.com/RustCrypto/formats) | 0.10.3 | Apache-2.0 OR MIT |
| [constant_time_eq](https://codeberg.org/cesarb/constant_time_eq) | 0.6.2 | CC0-1.0 OR MIT-0 OR Apache-2.0 |
| [core_detect](https://github.com/thomcc/core_detect) | 1.0.0 | MIT OR Apache-2.0 |
| [cpal](https://github.com/RustAudio/cpal) | 0.18.2 | Apache-2.0 |
| [cpubits](https://github.com/RustCrypto/utils) | 0.1.1 | MIT OR Apache-2.0 |
| [cpufeatures](https://github.com/RustCrypto/utils) | 0.3.2 | MIT OR Apache-2.0 |
| [crc32fast](https://github.com/srijs/rust-crc32fast) | 1.5.6 | MIT OR Apache-2.0 |
| [crossbeam-channel](https://github.com/crossbeam-rs/crossbeam) | 0.5.17 | MIT OR Apache-2.0 |
| [crossbeam-deque](https://github.com/crossbeam-rs/crossbeam) | 0.8.8 | MIT OR Apache-2.0 |
| [crossbeam-epoch](https://github.com/crossbeam-rs/crossbeam) | 0.9.21 | MIT OR Apache-2.0 |
| [crossbeam-utils](https://github.com/crossbeam-rs/crossbeam) | 0.8.23 | MIT OR Apache-2.0 |
| [crypto-common](https://github.com/RustCrypto/traits) | 0.2.2 | MIT OR Apache-2.0 |
| [csv](https://github.com/BurntSushi/rust-csv) | 1.4.0 | Unlicense OR MIT |
| [csv-core](https://github.com/BurntSushi/rust-csv) | 0.1.13 | Unlicense OR MIT |
| [ctutils](https://github.com/RustCrypto/utils) | 0.4.9 | Apache-2.0 OR MIT |
| [cursor-icon](https://github.com/rust-windowing/cursor-icon) | 1.2.0 | MIT OR Apache-2.0 OR Zlib |
| [dasp_sample](https://github.com/rustaudio/sample.git) | 0.11.0 | MIT OR Apache-2.0 |
| [debug_unsafe](https://github.com/RoDmitry/debug_unsafe) | 0.1.4 | MIT OR Apache-2.0 |
| [deflate64](https://github.com/anatawa12/deflate64-rs) | 0.1.12 | MIT |
| [deranged](https://github.com/jhpratt/deranged) | 0.5.9 | MIT OR Apache-2.0 |
| [digest](https://github.com/RustCrypto/traits) | 0.11.3 | MIT OR Apache-2.0 |
| [directories](https://github.com/soc/directories-rs) | 6.0.0 | MIT OR Apache-2.0 |
| [dirs-sys](https://github.com/dirs-dev/dirs-sys-rs) | 0.5.0 | MIT OR Apache-2.0 |
| [document-features](https://github.com/slint-ui/document-features) | 0.2.12 | MIT OR Apache-2.0 |
| [dpi](https://github.com/rust-windowing/winit) | 0.1.2 | Apache-2.0 AND MIT |
| [ecolor](https://github.com/emilk/egui) | 0.38.0 | MIT OR Apache-2.0 |
| [eframe](https://github.com/emilk/egui/tree/main/crates/eframe) | 0.38.0 | MIT OR Apache-2.0 |
| [egui](https://github.com/emilk/egui) | 0.38.0 | MIT OR Apache-2.0 |
| [egui-winit](https://github.com/emilk/egui/tree/main/crates/egui-winit) | 0.38.0 | MIT OR Apache-2.0 |
| [egui_extras](https://github.com/emilk/egui) | 0.38.0 | MIT OR Apache-2.0 |
| [egui_glow](https://github.com/emilk/egui/tree/main/crates/egui_glow) | 0.38.0 | MIT OR Apache-2.0 |
| [either](https://github.com/rayon-rs/either) | 1.19.0 | MIT OR Apache-2.0 |
| [emath](https://github.com/emilk/egui/tree/main/crates/emath) | 0.38.0 | MIT OR Apache-2.0 |
| [encoding_rs](https://github.com/hsivonen/encoding_rs) | 0.8.44 | (Apache-2.0 OR MIT) AND BSD-3-Clause |
| [enum-map](https://codeberg.org/sugar700/enum-map) | 3.1.0 | MIT OR Apache-2.0 |
| [enum-map-derive](https://codeberg.org/sugar700/enum-map) | 1.0.1 | MIT OR Apache-2.0 |
| [enumn](https://github.com/dtolnay/enumn) | 0.1.14 | MIT OR Apache-2.0 |
| [epaint](https://github.com/emilk/egui/tree/main/crates/epaint) | 0.38.0 | MIT OR Apache-2.0 |
| [epaint_default_fonts](https://github.com/emilk/egui/tree/main/crates/epaint_default_fonts) | 0.38.0 | (MIT OR Apache-2.0) AND OFL-1.1 AND Ubuntu-font-1.0 |
| [equivalent](https://github.com/indexmap-rs/equivalent) | 1.0.3 | Apache-2.0 OR MIT |
| [error-code](https://github.com/DoumanAsh/error-code) | 3.4.0 | BSL-1.0 |
| [euclid](https://github.com/servo/euclid) | 0.22.14 | MIT OR Apache-2.0 |
| [exr](https://github.com/johannesvollmer/exrs) | 1.74.3 | BSD-3-Clause |
| [extended](https://github.com/depp/extended-rs) | 0.1.0 | MIT |
| [fancy-regex](https://github.com/fancy-regex/fancy-regex) | 0.16.2 | MIT |
| [fast-float2](https://github.com/Alexhuszagh/fast-float-rust) | 0.2.4 | MIT OR Apache-2.0 |
| [fax](https://github.com/pdf-rs/fax) | 0.2.7 | MIT |
| [fdeflate](https://github.com/image-rs/fdeflate) | 0.3.7 | MIT OR Apache-2.0 |
| [fearless_simd](https://github.com/linebender/fearless_simd) | 1.3.0 | Apache-2.0 OR MIT |
| [fearless_simd_macros](https://github.com/linebender/fearless_simd) | 0.1.0 | Apache-2.0 OR MIT |
| [filetime](https://github.com/alexcrichton/filetime) | 0.2.30 | MIT OR Apache-2.0 |
| [flate2](https://github.com/rust-lang/flate2-rs) | 1.1.11 | MIT OR Apache-2.0 |
| [fnv](https://github.com/servo/rust-fnv) | 1.0.7 | Apache-2.0 OR MIT |
| [foldhash](https://github.com/orlp/foldhash) | 0.2.0 | Zlib |
| [font-types](https://github.com/googlefonts/fontations) | 0.12.7 | MIT OR Apache-2.0 |
| [getrandom](https://github.com/rust-random/getrandom) | 0.4.4 | MIT OR Apache-2.0 |
| [gif](https://github.com/image-rs/image-gif) | 0.14.2 | MIT OR Apache-2.0 |
| [global-hotkey](https://github.com/tauri-apps/global-hotkey) | 0.11.0 | Apache-2.0 OR MIT |
| [glow](https://github.com/grovesNL/glow) | 0.17.0 | MIT OR Apache-2.0 OR Zlib |
| [glutin](https://github.com/rust-windowing/glutin) | 0.32.3 | Apache-2.0 |
| [glutin-winit](https://github.com/rust-windowing/glutin) | 0.5.0 | MIT |
| [glutin_egl_sys](https://github.com/rust-windowing/glutin) | 0.7.1 | Apache-2.0 |
| [glutin_wgl_sys](https://github.com/rust-windowing/glutin) | 0.6.1 | Apache-2.0 |
| [guillotiere](https://github.com/nical/guillotiere) | 0.7.0 | MIT OR Apache-2.0 |
| [half](https://github.com/VoidStarKat/half-rs) | 2.7.1 | MIT OR Apache-2.0 |
| [harfrust](https://github.com/harfbuzz/harfrust) | 0.15.0 | MIT |
| [hashbrown](https://github.com/rust-lang/hashbrown) | 0.17.2 | MIT OR Apache-2.0 |
| [hmac](https://github.com/RustCrypto/MACs) | 0.13.0 | MIT OR Apache-2.0 |
| [hybrid-array](https://github.com/RustCrypto/hybrid-array) | 0.4.16 | MIT OR Apache-2.0 |
| [image](https://github.com/image-rs/image) | 0.25.10 | MIT OR Apache-2.0 |
| [image-webp](https://github.com/image-rs/image-webp) | 0.2.5 | MIT OR Apache-2.0 |
| [indexmap](https://github.com/indexmap-rs/indexmap) | 2.15.0 | Apache-2.0 OR MIT |
| [inout](https://github.com/RustCrypto/utils) | 0.2.6 | MIT OR Apache-2.0 |
| [itertools](https://github.com/rust-itertools/itertools) | 0.15.0 | MIT OR Apache-2.0 |
| [itoa](https://github.com/dtolnay/itoa) | 1.0.19 | MIT OR Apache-2.0 |
| [keyboard-types](https://github.com/rust-windowing/keyboard-types) | 0.8.3 | MIT OR Apache-2.0 |
| [kurbo](https://github.com/linebender/kurbo) | 0.13.1 | Apache-2.0 OR MIT |
| [lazy_static](https://github.com/rust-lang-nursery/lazy-static.rs) | 1.5.1 | MIT OR Apache-2.0 |
| [lebe](https://github.com/johannesvollmer/lebe) | 0.5.3 | BSD-3-Clause |
| [libbz2-rs-sys](https://github.com/trifectatechfoundation/libbzip2-rs) | 0.2.7 | bzip2-1.0.6 |
| [libloading](https://github.com/nagisa/rust_libloading/) | 0.8.9 | ISC |
| [libloading](https://github.com/nagisa/rust_libloading/) | 0.9.1 | ISC |
| [linebender_resource_handle](https://github.com/linebender/raw_resource_handle) | 0.1.1 | Apache-2.0 OR MIT |
| [linked-hash-map](https://github.com/contain-rs/linked-hash-map) | 0.5.6 | MIT OR Apache-2.0 |
| [litrs](https://github.com/LukasKalbertodt/litrs) | 1.1.0 | MIT OR Apache-2.0 |
| [lock_api](https://github.com/Amanieu/parking_lot) | 0.4.14 | MIT OR Apache-2.0 |
| [log](https://github.com/rust-lang/log) | 0.4.35 | MIT OR Apache-2.0 |
| [lzma-rust2](https://github.com/hasenbanck/lzma-rust2/) | 0.25.0 | Apache-2.0 |
| [lzma-rust2](https://github.com/hasenbanck/lzma-rust2/) | 0.26.1 | Apache-2.0 |
| [maybe-owned](https://github.com/rustonaut/maybe-owned) | 0.3.4 | MIT OR Apache-2.0 |
| [memchr](https://github.com/BurntSushi/memchr) | 2.8.4 | Unlicense OR MIT |
| [mime](https://github.com/hyperium/mime) | 0.3.18 | MIT OR Apache-2.0 |
| [mime_guess2](https://github.com/ttys3/mime_guess2) | 2.3.1 | MIT |
| [miniz_oxide](https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide) | 0.8.9 | MIT OR Zlib OR Apache-2.0 |
| [miniz_oxide](https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide) | 0.9.1 | MIT OR Zlib OR Apache-2.0 |
| [moxcms](https://github.com/awxkee/moxcms.git) | 0.8.2 | BSD-3-Clause OR Apache-2.0 |
| [muda](https://github.com/tauri-apps/muda) | 0.22.2 | Apache-2.0 OR MIT |
| [multiversion](https://github.com/calebzulawski/multiversion) | 0.8.1 | MIT OR Apache-2.0 |
| [multiversion-macros](https://github.com/calebzulawski/multiversion) | 0.8.1 | MIT OR Apache-2.0 |
| [multiversion_no_op](https://github.com/hsivonen/multiversion_no_op) | 1.0.0 | Apache-2.0 OR MIT |
| [nohash-hasher](https://github.com/paritytech/nohash-hasher) | 0.2.0 | Apache-2.0 OR MIT |
| [num-bigint](https://github.com/rust-num/num-bigint) | 0.4.8 | MIT OR Apache-2.0 |
| [num-conv](https://github.com/jhpratt/num-conv) | 0.2.2 | MIT OR Apache-2.0 |
| [num-integer](https://github.com/rust-num/num-integer) | 0.1.47 | MIT OR Apache-2.0 |
| [num-rational](https://github.com/rust-num/num-rational) | 0.4.2 | MIT OR Apache-2.0 |
| [num-traits](https://github.com/rust-num/num-traits) | 0.2.19 | MIT OR Apache-2.0 |
| [once_cell](https://github.com/matklad/once_cell) | 1.21.4 | MIT OR Apache-2.0 |
| [option-ext](https://github.com/soc/option-ext.git) | 0.2.0 | MPL-2.0 |
| [parking_lot](https://github.com/Amanieu/parking_lot) | 0.12.5 | MIT OR Apache-2.0 |
| [parking_lot_core](https://github.com/Amanieu/parking_lot) | 0.9.12 | MIT OR Apache-2.0 |
| [pbkdf2](https://github.com/RustCrypto/password-hashes) | 0.13.0 | MIT OR Apache-2.0 |
| [pdfium-render](https://github.com/ajrcarey/pdfium-render) | 0.9.7 | MIT OR Apache-2.0 |
| [peniko](https://github.com/linebender/peniko) | 0.6.1 | Apache-2.0 OR MIT |
| [pin-project-lite](https://github.com/taiki-e/pin-project-lite) | 0.2.19 | Apache-2.0 OR MIT |
| [piston-float](https://github.com/pistondevelopers/float.git) | 1.0.1 | MIT |
| [plist](https://github.com/ebarnard/rust-plist/) | 1.10.5 | MIT |
| [png](https://github.com/image-rs/image-png) | 0.18.1 | MIT OR Apache-2.0 |
| [polycool](https://github.com/linebender/kurbo) | 0.4.0 | MIT OR Apache-2.0 |
| [powerfmt](https://github.com/jhpratt/powerfmt) | 0.2.1 | MIT OR Apache-2.0 |
| [ppmd-rust](https://github.com/hasenbanck/ppmd-rust) | 1.6.0 | CC0-1.0 OR MIT-0 |
| [proc-macro2](https://github.com/dtolnay/proc-macro2) | 1.0.107 | MIT OR Apache-2.0 |
| [profiling](https://github.com/aclysma/profiling) | 1.0.18 | MIT OR Apache-2.0 |
| [pxfm](https://github.com/awxkee/pxfm) | 0.2.1 | BSD-3-Clause OR Apache-2.0 |
| [qoi](https://github.com/aldanor/qoi-rust) | 0.4.1 | MIT OR Apache-2.0 |
| [quick-error](http://github.com/tailhook/quick-error) | 2.0.1 | MIT OR Apache-2.0 |
| [quick-xml](https://github.com/tafia/quick-xml) | 0.42.0 | MIT |
| [quote](https://github.com/dtolnay/quote) | 1.0.47 | MIT OR Apache-2.0 |
| [raw-window-handle](https://github.com/rust-windowing/raw-window-handle) | 0.6.2 | MIT OR Apache-2.0 OR Zlib |
| [rayon](https://github.com/rayon-rs/rayon) | 1.12.0 | MIT OR Apache-2.0 |
| [rayon-core](https://github.com/rayon-rs/rayon) | 1.13.0 | MIT OR Apache-2.0 |
| [read-fonts](https://github.com/googlefonts/fontations) | 0.46.0 | MIT OR Apache-2.0 |
| [regex-automata](https://github.com/rust-lang/regex) | 0.4.19 | MIT OR Apache-2.0 |
| [regex-syntax](https://github.com/rust-lang/regex) | 0.8.12 | MIT OR Apache-2.0 |
| [rfd](https://github.com/PolyMeilex/rfd) | 0.18.0 | MIT |
| [rodio](https://github.com/RustAudio/rodio) | 0.23.0 | MIT OR Apache-2.0 |
| [ron](https://github.com/ron-rs/ron) | 0.12.3 | MIT OR Apache-2.0 |
| [rustversion](https://github.com/dtolnay/rustversion) | 1.0.23 | MIT OR Apache-2.0 |
| [ryu](https://github.com/dtolnay/ryu) | 1.0.23 | Apache-2.0 OR BSL-1.0 |
| [same-file](https://github.com/BurntSushi/same-file) | 1.0.6 | Unlicense OR MIT |
| [scopeguard](https://github.com/bluss/scopeguard) | 1.2.0 | MIT OR Apache-2.0 |
| [self_cell](https://github.com/Voultapher/self_cell) | 1.3.0 | Apache-2.0 OR GPL-2.0-only |
| [serde](https://github.com/serde-rs/serde) | 1.0.230 | MIT OR Apache-2.0 |
| [serde_core](https://github.com/serde-rs/serde) | 1.0.230 | MIT OR Apache-2.0 |
| [serde_derive](https://github.com/serde-rs/serde) | 1.0.230 | MIT OR Apache-2.0 |
| [serde_json](https://github.com/serde-rs/json) | 1.0.157 | MIT OR Apache-2.0 |
| [sevenz-rust2](https://github.com/hasenbanck/sevenz-rust) | 0.28.0 | Apache-2.0 |
| [sha1](https://github.com/RustCrypto/hashes) | 0.11.0 | MIT OR Apache-2.0 |
| [sha2](https://github.com/RustCrypto/hashes) | 0.11.3 | MIT OR Apache-2.0 |
| [simd-adler32](https://github.com/mcountryman/simd-adler32) | 0.3.10 | MIT |
| [simdutf8](https://github.com/rusticstuff/simdutf8) | 0.1.5 | MIT OR Apache-2.0 |
| [skrifa](https://github.com/googlefonts/fontations) | 0.49.0 | MIT OR Apache-2.0 |
| [smallvec](https://github.com/smallvec/smallvec) | 1.16.6 | MIT OR Apache-2.0 |
| [smol_str](https://github.com/rust-analyzer/smol_str) | 0.2.2 | MIT OR Apache-2.0 |
| [stable_deref_trait](https://github.com/storyyeller/stable_deref_trait) | 1.2.1 | MIT OR Apache-2.0 |
| [static_assertions](https://github.com/nvzqz/static-assertions-rs) | 1.1.0 | MIT OR Apache-2.0 |
| [symphonia](https://github.com/pdeljanov/Symphonia) | 0.5.5 | MPL-2.0 |
| [symphonia-bundle-flac](https://github.com/pdeljanov/Symphonia) | 0.5.5 | MPL-2.0 |
| [symphonia-bundle-mp3](https://github.com/pdeljanov/Symphonia) | 0.5.5 | MPL-2.0 |
| [symphonia-codec-aac](https://github.com/pdeljanov/Symphonia) | 0.5.5 | MPL-2.0 |
| [symphonia-codec-pcm](https://github.com/pdeljanov/Symphonia) | 0.5.5 | MPL-2.0 |
| [symphonia-codec-vorbis](https://github.com/pdeljanov/Symphonia) | 0.5.5 | MPL-2.0 |
| [symphonia-core](https://github.com/pdeljanov/Symphonia) | 0.5.5 | MPL-2.0 |
| [symphonia-format-isomp4](https://github.com/pdeljanov/Symphonia) | 0.5.5 | MPL-2.0 |
| [symphonia-format-ogg](https://github.com/pdeljanov/Symphonia) | 0.5.5 | MPL-2.0 |
| [symphonia-format-riff](https://github.com/pdeljanov/Symphonia) | 0.5.5 | MPL-2.0 |
| [symphonia-metadata](https://github.com/pdeljanov/Symphonia) | 0.5.5 | MPL-2.0 |
| [symphonia-utils-xiph](https://github.com/pdeljanov/Symphonia) | 0.5.5 | MPL-2.0 |
| [syn](https://github.com/dtolnay/syn) | 2.0.119 | MIT OR Apache-2.0 |
| [syn](https://github.com/dtolnay/syn) | 3.0.10 | MIT OR Apache-2.0 |
| [synstructure](https://github.com/mystor/synstructure) | 0.14.0 | MIT |
| [syntect](https://github.com/trishume/syntect) | 5.3.0 | MIT |
| [tar](https://github.com/composefs/tar-rs) | 0.4.46 | MIT OR Apache-2.0 |
| [target-features](https://github.com/calebzulawski/target-features) | 0.1.6 | MIT OR Apache-2.0 |
| [thiserror](https://github.com/dtolnay/thiserror) | 2.0.21 | MIT OR Apache-2.0 |
| [thiserror-impl](https://github.com/dtolnay/thiserror) | 2.0.21 | MIT OR Apache-2.0 |
| [tiff](https://github.com/image-rs/image-tiff) | 0.11.3 | MIT |
| [time](https://github.com/time-rs/time) | 0.3.55 | MIT OR Apache-2.0 |
| [time-core](https://github.com/time-rs/time) | 0.1.9 | MIT OR Apache-2.0 |
| [time-macros](https://github.com/time-rs/time) | 0.2.32 | MIT OR Apache-2.0 |
| [tracing](https://github.com/tokio-rs/tracing) | 0.1.44 | MIT |
| [tracing-core](https://github.com/tokio-rs/tracing) | 0.1.37 | MIT |
| [tray-icon](https://github.com/tauri-apps/tray-icon) | 0.28.0 | MIT OR Apache-2.0 |
| [typed-path](https://github.com/chipsenkbeil/typed-path) | 0.13.0 | MIT OR Apache-2.0 |
| [typeid](https://github.com/dtolnay/typeid) | 1.0.3 | MIT OR Apache-2.0 |
| [typenum](https://github.com/paholg/typenum) | 1.20.1 | MIT OR Apache-2.0 |
| [unicase](https://github.com/seanmonstar/unicase) | 2.10.0 | MIT OR Apache-2.0 |
| [unicode-general-category](https://github.com/yeslogic/unicode-general-category) | 1.1.0 | Apache-2.0 |
| [unicode-ident](https://github.com/dtolnay/unicode-ident) | 1.0.27 | (MIT OR Apache-2.0) AND Unicode-3.0 |
| [unicode-properties](https://github.com/unicode-rs/unicode-properties) | 0.1.5 | (MIT OR Apache-2.0) AND Unicode-3.0 |
| [unicode-segmentation](https://github.com/unicode-rs/unicode-segmentation) | 1.14.0 | MIT OR Apache-2.0 |
| [utf16string](https://github.com/getsentry/utf16string) | 0.2.0 | MIT OR Apache-2.0 |
| [uuid](https://github.com/uuid-rs/uuid) | 1.29.3 | Apache-2.0 OR MIT |
| [vecmath](https://github.com/pistondevelopers/vecmath.git) | 1.0.0 | MIT |
| [vello_common](https://github.com/linebender/vello) | 0.4.0 | Apache-2.0 OR MIT |
| [vello_cpu](https://github.com/linebender/vello) | 0.4.0 | Apache-2.0 OR MIT |
| [walkdir](https://github.com/BurntSushi/walkdir) | 2.5.1 | Unlicense OR MIT |
| [web-time](https://github.com/daxpedda/web-time) | 1.1.0 | MIT OR Apache-2.0 |
| [weezl](https://github.com/image-rs/weezl) | 0.1.12 | MIT OR Apache-2.0 |
| [widestring](https://github.com/VoidStarKat/widestring-rs) | 1.2.1 | MIT OR Apache-2.0 |
| [winapi-util](https://github.com/BurntSushi/winapi-util) | 0.1.11 | Unlicense OR MIT |
| [windows](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows](https://github.com/microsoft/windows-rs) | 0.62.2 | MIT OR Apache-2.0 |
| [windows-collections](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows-collections](https://github.com/microsoft/windows-rs) | 0.3.2 | MIT OR Apache-2.0 |
| [windows-core](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows-core](https://github.com/microsoft/windows-rs) | 0.62.2 | MIT OR Apache-2.0 |
| [windows-future](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows-future](https://github.com/microsoft/windows-rs) | 0.3.2 | MIT OR Apache-2.0 |
| [windows-implement](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows-implement](https://github.com/microsoft/windows-rs) | 0.60.2 | MIT OR Apache-2.0 |
| [windows-interface](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows-interface](https://github.com/microsoft/windows-rs) | 0.59.3 | MIT OR Apache-2.0 |
| [windows-link](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows-link](https://github.com/microsoft/windows-rs) | 0.2.1 | MIT OR Apache-2.0 |
| [windows-numerics](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows-numerics](https://github.com/microsoft/windows-rs) | 0.3.1 | MIT OR Apache-2.0 |
| [windows-reference](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows-result](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows-result](https://github.com/microsoft/windows-rs) | 0.4.1 | MIT OR Apache-2.0 |
| [windows-strings](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows-strings](https://github.com/microsoft/windows-rs) | 0.5.1 | MIT OR Apache-2.0 |
| [windows-sys](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows-sys](https://github.com/microsoft/windows-rs) | 0.52.0 | MIT OR Apache-2.0 |
| [windows-sys](https://github.com/microsoft/windows-rs) | 0.59.0 | MIT OR Apache-2.0 |
| [windows-sys](https://github.com/microsoft/windows-rs) | 0.61.2 | MIT OR Apache-2.0 |
| [windows-targets](https://github.com/microsoft/windows-rs) | 0.52.6 | MIT OR Apache-2.0 |
| [windows-threading](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows-threading](https://github.com/microsoft/windows-rs) | 0.2.1 | MIT OR Apache-2.0 |
| [windows-time](https://github.com/microsoft/windows-rs) | 0.101.0 | MIT OR Apache-2.0 |
| [windows_x86_64_msvc](https://github.com/microsoft/windows-rs) | 0.52.6 | MIT OR Apache-2.0 |
| [winit](https://github.com/rust-windowing/winit) | 0.30.13 | Apache-2.0 |
| [winreg](https://github.com/gentoo90/winreg-rs) | 0.56.0 | MIT |
| [xcap](https://github.com/nashaofu/xcap.git) | 0.10.1 | Apache-2.0 |
| [yaml-rust](https://github.com/chyh1990/yaml-rust) | 0.4.5 | MIT OR Apache-2.0 |
| [yoke](https://github.com/unicode-org/icu4x) | 0.8.4 | Unicode-3.0 |
| [yoke-derive](https://github.com/unicode-org/icu4x) | 0.8.4 | Unicode-3.0 |
| [zerocopy](https://github.com/google/zerocopy) | 0.8.66 | BSD-2-Clause OR Apache-2.0 OR MIT |
| [zerocopy-derive](https://github.com/google/zerocopy) | 0.8.66 | BSD-2-Clause OR Apache-2.0 OR MIT |
| [zerofrom](https://github.com/unicode-org/icu4x) | 0.1.8 | Unicode-3.0 |
| [zerofrom-derive](https://github.com/unicode-org/icu4x) | 0.1.8 | Unicode-3.0 |
| [zeroize](https://github.com/RustCrypto/utils) | 1.9.2 | Apache-2.0 OR MIT |
| [zeroize_derive](https://github.com/RustCrypto/utils) | 1.5.0 | Apache-2.0 OR MIT |
| [zip](https://github.com/zip-rs/zip2) | 9.9.0 | MIT |
| [zlib-rs](https://github.com/trifectatechfoundation/zlib-rs) | 0.6.9 | Zlib |
| [zmij](https://github.com/dtolnay/zmij) | 1.0.23 | MIT |
| [zopfli](https://github.com/zopfli-rs/zopfli) | 0.8.4 | Apache-2.0 |
| [zstd](https://github.com/gyscos/zstd-rs) | 0.14.5 | BSD-3-Clause |
| [zstd-safe](https://github.com/gyscos/zstd-rs) | 8.4.0 | BSD-3-Clause |
| [zstd-sys](https://github.com/gyscos/zstd-rs) | 2.2.0+zstd.1.6.0 | BSD-3-Clause AND BSD-2-Clause |
| [zune-core](https://github.com/etemesi254/zune-image) | 0.5.4 | MIT OR Apache-2.0 OR Zlib |
| zune-inflate | 0.2.54 | MIT OR Apache-2.0 OR Zlib |
| [zune-jpeg](https://github.com/etemesi254/zune-image/tree/dev/crates/zune-jpeg) | 0.5.15 | MIT OR Apache-2.0 OR Zlib |

</details>

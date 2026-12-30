# DLA-CW Decoder rev.01

**Low-level communication, high-tech engineering.**

ローレベル研究会 / JP7DLA

Raspberry Pi Pico（RP2040）を使った、アマチュア無線用の独立型CW（モールス符号）受信デコーダー。無線機のAF出力からリアルタイムで復号し、タッチ付きTFTに表示します。PC不要で動作し、USBシリアルによるモニターにも対応します。

A standalone CW receive decoder for amateur radio, built around the original Raspberry Pi Pico. It supports international Morse and Japanese Wabun, touch-screen settings, signal visualization, manual pitch selection, and USB serial output.

| 項目 | 内容 |
|---|---|
| Hardware | rev.01（ユニバーサル基板試作機） |
| Firmware | v1.0.0（TEST16ベース） |
| 初号機完成 | 2026-12-29 |
| 対象ボード | Raspberry Pi Pico（RP2040、非W） |
| AF入出力 | 3.5mm AF IN / THRU（パッシブ式） |
| 表示 | MSP2807 2.8インチ SPI TFT、320×240 横向き、抵抗膜タッチ |

![システム構成図](docs/system.svg)

## 主な機能

- 欧文（ENG）、和文（JPN）、AUTO：ホレ／ラタの切替信号に基づく。文脈による自動言語推定ではない。
- ADC 8kHz連続サンプリング（DMA）、Goertzel法、20ms解析窓 / 5msホップ。
- 12〜32WPMの自動速度推定 / 固定速度、PITCH 300〜1200Hz（10Hz刻み）。
- VRによるAF入力レベル調整と、ソフトウェア感度設定。
- RX ON/OFF：適応しきい値、ガード周波数、位相によるピッチ照合、短い途切れの抑制。
- CRT風文字表示、AFレベルメーター、CWインジケーター、オンボードLED ON/OFF。
- シグナルグラフ（TONE / ON / OFF / KEY、目標50列/秒）。
- スペクトラムによる手動同調アシスト（300〜1200Hz、25Hz刻み37点、目標5回/秒）。ピーク付近をタップして設定する方式で、AFCによる自動追従は行わない。
- タッチメニュー、受信画面のCLEAR、3点キャリブレーション、Flash設定保存、確認付きFACTORY RESET。
- SDカード接続用SPI1をハードウェアに用意（ファームウェア未実装・未検証）。

## 操作画面

[画面プレビュー（受信画面、設定メニュー、リセット確認）](docs/ui-preview.png)  
※ TEST16の実際の描画処理をPCで模擬実行した画面。実機写真ではありません。

MENUで各種設定を変更します。CLEARは受信画面の履歴を消去します。AFメーター部のタップで AF → GR（シグナルグラフ）→ TN（同調アシスト）→ AF を切り替え、TNのピークをタップするとPITCHが変わります。設定を保持したい場合はSAVEを実行してください。表示モードは保存対象外です。

詳しい操作と初期値は [操作説明](docs/operation.md) を参照してください。

## USBシリアル出力

通常ビルドでは復号文字のみをUTF-8で出力します（欧文・和文共通）。起動バナー、設定通知、約10秒間隔の性能測定ログは既定で無効です。接続中の復号文字を逐次送信し、自動改行・行単位のフレーミングは追加しません。

開発・比較試験ではCMake設定で `DLA_CW_RX_DIAG=ON`（性能測定）、`DLA_CW_USB_STATUS=ON`（起動・状態通知）を個別に有効化できます。詳細は [操作説明](docs/operation.md#usbシリアル診断) を参照してください。

## ファイル構成

| ファイル | 内容 |
|---|---|
| [src/DLA-CW-Decoder-v1.0.0.c](src/DLA-CW-Decoder-v1.0.0.c) | 製品版Cソース（TEST16ベース、版表示・USB診断の既定値変更） |
| [CMakeLists.txt](CMakeLists.txt) | Pico SDK用ビルド定義 |
| [docs/operation.md](docs/operation.md) | 操作・設定・診断ログ |
| [docs/hardware.md](docs/hardware.md) | 回路・最終配線・実装上の注意 |
| [docs/bom.csv](docs/bom.csv) | 部品表（UTF-8 CSV） |
| [docs/system.svg](docs/system.svg) | システム構成図 |
| [docs/af-schematic.svg](docs/af-schematic.svg) | AF入力回路図 |
| [docs/ui-preview.png](docs/ui-preview.png) | 模擬描画プレビュー |
| [docs/validation.md](docs/validation.md) | 試験記録、既知の制約・未試験項目 |
| [CHANGELOG.md](CHANGELOG.md) | リリース変更履歴 |
| [third_party/DejaVu-font-NOTICE.txt](third_party/DejaVu-font-NOTICE.txt) | 欧文フォントのライセンス通知 |

## ビルド（Windows 11 / VS Code または CLI）

開発環境：Raspberry Pi Pico VS Code拡張、Pico SDK 2.3.1、Arm GNU Toolchain 15_2_Rel1。SDK、コンパイラ、CMake、Ninjaは別途準備してください。SDK本体は同梱していません。

VS Codeで既存のPico C/C++プロジェクトを使う場合は、ボードを `pico`、USB stdioを有効、UART stdioを無効に維持し、ソースを差し替えます。リンクライブラリは同梱CMakeLists.txtを参照してください。

CLIの例（PowerShell、SDK・ツールチェーンのパスは実環境に合わせる）：

```powershell
$env:PICO_SDK_PATH = "C:/path/to/pico-sdk"
cmake -S . -B build -G Ninja -DPICO_BOARD=pico
cmake --build build
```

生成される `build/DLA-CW-Decoder.uf2` を、BOOTSELを押しながらUSB接続して起動した `RPI-RP2` ドライブにコピーします。

> TEST16は実機動作確認済み。配布用v1.0.0ソースおよびCMakeはこのアーカイブ作成時点でPico SDKによる再ビルド未検証です。UF2は同梱していません。Pico WにはオンボードLED制御等の変更が必要なため、現版の対象外です。

## 重要な留意事項

- TFT VCCはUSB VBUS（5V）、TFT LED端子は3.3V、TFT上の電源選択J1は開放。使用するモジュールの仕様とランド状態を事前に確認すること。
- GP26に直接5Vや無線機のスピーカー出力を入力しないこと。AF回路を実装し、低い音量から調整する。
- 設定は内蔵Flash末尾8KiBに保存。設定レコードv4はv1〜v3から読み込み移行可能。旧ファームではv4レコードを認識できない。
- SAVE、校正、RESETではADCを一時停止する。受信を取りこぼす可能性がある。
- 復号結果はQRM・QSB・送信符号の癖等の影響を受ける。聞き取り補助として使用し、内容は耳でも確認する。
- SDカード保存・自動同調・実験的な欧文連続符号置換（TEST15T2）はv1.0.0の対象外。
- 長時間連続運転はエージング中。詳細は [試験記録](docs/validation.md) を参照。

## ライセンスと公開範囲

プロジェクト本体の公開ライセンスは未決定です。第三者フォントのライセンス通知はソースおよびthird_partyに保持しています。SDK等の外部依存関係は各配布元のライセンスに従います。

本アーカイブは公開用のコード・回路資料のみを含みます。基板裏面写真、個人的な受信音源、実機設定値、旧暫定製作図は含めません。ハードウェア資料は完成機の結線記録であり、製造用PCB/Gerberデータではありません。

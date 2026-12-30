# Hardware rev.01 — 完成機構成・結線記録

完成時点: 2026-12-29。AK1E013A（95×72 mm、2.54 mmピッチ、片面ユニバーサル基板）に、Picoと横向きTFT、AFジャック、ADC回路を実装。USB端子は正面から見て右側。VRは表面から調整可能。AFジャックは上辺、TFTは下部。写真の実装に合わせ、C2はD2の下に移動した。これはネット単位の記録であり、個々のはんだ位置の完全な検査図ではない。

![AF回路図](af-schematic.svg)

## AF回路（部品面の並び）

R1 → R2 → R3 → D1 → D2 → C2 の順に並べ、写真正面の右側にADC共通ノードをまとめた。

| 部品 | 左側 | 右側 |
|---|---|---|
| R1 10k | C1 + | ADC |
| R2 10k | 3V3 | ADC |
| R3 10k | AGND | ADC |
| D1 | 3V3（K・帯） | ADC（A） |
| D2 | AGND（A） | ADC（K・帯） |
| C2 10nF | AGND | ADC |

C1 10µFの負端子はVR1ワイパー、正端子はR1へ。VR1（20kΩ）はJ1のLを入力、GNDを反対側固定端子へ。上記ADC共通ノードはPico GP26（物理31番）へ接続。入力なしの理論DCバイアスは約1.65V。R3・D2・C2はPico AGND（物理33番）へ共通接続。AFジャックとVRのGNDはPico物理18番へ。AGNDとGNDはPico内部で共通だが、外部の帰路を分ける。

## AF IN / THRU（同一5ピンジャック）

プラグ挿入口を正面から見ると、左から **2, 3, 1, 4, 5**（現物の確認済み配列に基づく）。

| ピン | 信号 | 結線 |
|---|---|---|
| 2 | L / TIP | J1↔J2、VR1入力へ分岐 |
| 3 | NC | 未接続 |
| 1 | G / SLEEVE | J1↔J2、VR1 GND、Pico GND 18番 |
| 4 | NC | 未接続 |
| 5 | R / RING | J1↔J2 |

ジャックの端子番号はこの試作品の部品に限る。別型番は導通で特定する。AF THRUはパッシブ式で電源なしでも音声通過が可能。L/Rの直結混合はしない。

## TFT / タッチ（SPI0）

| MSP2807 主14ピン（VCC側から） | 信号 | Pico GPIO / 電源 | Pico物理ピン |
|---:|---|---|---:|
| 1 | VCC | VBUS 5V | 40 |
| 2 | GND | GND | 38 |
| 3 | CS | GP1 | 2 |
| 4 | RESET | GP5 | 7 |
| 5 | DC | GP4 | 6 |
| 6 | SDI (MOSI) | GP3 | 5 |
| 7 | SCK | GP2 | 4 |
| 8 | LED | 3V3(OUT) | 36 |
| 9 | SDO (MISO) | NC | — |
| 10 | T_CLK | GP2（SCKを共有） | 4 |
| 11 | T_CS | GP6 | 9 |
| 12 | T_DIN | GP3（MOSIを共有） | 5 |
| 13 | T_DO | GP0 | 1 |
| 14 | T_IRQ | GP7 | 10 |

TFTボード上のJ1（電源選択ランド）は **開放**。AFジャックのJ1とは別。VCCは5Vであり、LED（制御入力）およびSPI信号は3.3V。TFT上の電源選択J1を短絡しているモジュールへ5Vを入力しない。TFT・タッチの電源帰路はPico GND（38番）。

## SD拡張（SPI1：はんだ付け済、未実装）

| TFTのJ4 | 信号 | Pico GPIO | 物理ピン |
|---:|---|---|---:|
| 1（角ランド） | SD_CS | GP13 | 17 |
| 2 | SD_MOSI | GP15 | 20 |
| 3 | SD_MISO | GP12 | 16 |
| 4 | SD_CLK | GP14 | 19 |

R4 10kΩはSD_CSと3V3(OUT)の間。TFTスロットの電源はモジュール内で供給。v1.0.0はSPI1の初期化もファイル処理も実装していない。SDカードは未検証。将来はCMD/DAT信号のプルアップ要件、電源安定性、信号品質、書き込み待ち時間を確認する。

## Picoその他

- GP25: オンボードLED（非W版）。外付け配線なし。メニューのLED ON/OFFはこのLEDのみを制御し、TFTバックライトには影響しない。
- VSYS / 3V3_EN / ADC_VREF: 外部接続なし（本試作の設計）。
- 3V3(OUT)（36番）：R2、D1のK、TFT LED、R4。
- VBUS（40番）：TFT VCCのみ。3V3系へ直結しない。

## 実装・製造上の注意

TFT下の約2mmの隙間は現物実測に基づく概算。ダイオード・C2・リード・SDスロットとの干渉、TFT支持、裏面絶縁は現物確認が必要。専用PCB化は次版で行う。完成機の個々のホール座標は未採寸なので、本書からそのままガーバーや現物同寸配置を生成しないこと。

参考: [MSP2807 メーカー回路図](https://www.lcdwiki.com/res/MSP2807/MSP2807-2.8-SPI.pdf) / [Raspberry Pi Pico documentation](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html)

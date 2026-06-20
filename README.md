# Lilt5R Mk2

### ホームポジションで親指に仕事をさせる。QMK/Remap対応の進化系。

Liltは、メインキーボードの手前に配置することを想定した、XIAO RP2040搭載のミニマルなマクロパッドです。親指や左手をホームポジションからわずかに手前にスライドさせるだけで、頻繁に使うショートカットやレイヤー操作にアクセスできます。

Mk2ではファームウェアをQMKへ刷新し、ブラウザ上で直感的にキーマップを即時変更できる「Remap」に完全対応しました。

## Features

- **Ergonomic Design:** 腕を大きく動かす必要がなく、タイピングのフローを止めることなく直感的に操作可能。
- **MCU:** Seeed Studio XIAO RP2040
- **Controls:** 5 x Mechanical Switches + 1 x Rotary Encoder (EC11)
- **Firmware:** QMK Firmware (Full Remap / VIA Compatible)

## Layer Design & Navigation

Lilt5R Mk2は、強力なQMKファームウェアの恩恵により、コンパクトながら圧倒的な多機能性を実現する**「6レイヤー構造」**を採用しています。
ロータリーエンコーダーのプッシュ（SW6）や各スイッチをトリガーに、WindowsとmacOSの双方に最適化されたレイヤーへと一瞬で切り替えることができます。

- **Layer 0 (Win Base):** Windows用のデフォルト。通常ショートカットやメディアコントロール。
- **Layer 1 (Win Fn):** Windows用のファンクション。Fキー操作や、エンコーダーによる仮想デスクトップ切り替え。
- **Layer 2 (Mac Base):** macOS用のデフォルト。Mac専用のショートカット（スクショ等）に最適化。
- **Layer 3 (Mac Fn):** macOS用のファンクション。Fキー操作や、エンコーダーによる操作スペース切り替え。
- **Layer 4 (Win to Mac Switch):** WindowsモードからMacモードへの切り替えコントロール。
- **Layer 5 (Mac to Win Switch):** MacモードからWindowsモードへの切り替えコントロール。

### Special Shortcuts (OS Toggling)
ホームポジションを崩さないための工夫として、エンコーダープッシュ（SW6）を押しながらSW1をタップするだけで、ONになっている最上位レイヤーを制御し、Windows環境とMac環境をシームレスに行き来できます。

これにより、ボタンを探す手間を省き、指のわずかな動きだけで複雑なクロスプラットフォームのワークフローを制御できます。

## Hardware Specification

- **Microcontroller:** Raspberry Pi RP2040 (XIAO)
- **Connectivity:** USB-C
- **Remap Compatibility:** WebUSBを介して、ブラウザ上からリアルタイムにキーマッピングやエンコーダー挙動の書き換えが可能。

## Design Inspiration

デザインはミニマルな美学にインスパイアされています。

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

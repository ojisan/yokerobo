# UIAPduino WebHID Lab

**UIAPduino（HID ProMicro CH32V003）をブラウザからよけロボを動かすページ集です。**
インストールもアカウントも要りません。Chrome か Edge で開くだけです。

 **サイト URL**: https://tarosay.github.io/uiap-hid-web/
を基本によけロボが動くようにしました。tarosayさんありがとうございました。


### URB EE Lab ? 保存先を I2C EEPROM に替えた版

[URB EE Lab]はI2C EEPROM**（24FC256 32KB ）にプログラムと `$変数` を保存する版です。
配線でスレーブアドレスを **0x50にしています。
（24FC256 と同じバスに載せるときは 0x52 側）。


#### ビルド済みファームを直接書き込む

コンポーネントを選んで `.ino` を生成し Arduino IDE で書き込む道に加えて、
**ビルド済みのファームをブラウザから流し込む**道を用意しました。
`rv003usb` ブートローダ（1209:B803）へ WebHID で書き込みます。

| 選ぶもの | 中身 |
|---|---|
| **サーボ版**（既定） | `Pw` + `Q1` `Ad` `Se` `Np` `Us` `Rn` `Ec` |
| **ブザー版** | `Tn` + `Q1` `Ad` `Se` `Np` `Us` `Rn` `Ec` |
| 自分で選ぶ | 従来どおり。コンポーネントを選んで `.ino` をビルド |

`Tn`（ブザー）と `Pw`（サーボ）は同じタイマーの分周器を共有するため同時に選べません。
**選ぶのは「ブザーか、サーボか」だけ**で、ほかは全部入りです。

ファームはページに base64 で埋め込んであり、焼く前に**生成される `.ino` の SHA-256 を
その場で計算して突き合わせます。**食い違えば書き込まずに止まるので、
「ページだけ新しくてファームが古い」状態で焼くことがありません。

> （プログラム転送・自動実行・`$変数` と配列の読み出し・ブラウザからのファーム書き込み・NeoPixel の動作）。
> ピン 6 の ADC / PWM も確認しました（PWM は URB Block Lab の基板で）。


### コンポーネント一覧

BASE（GPIO / wait_ms / if / unless / until / case-when / loop / for / while / && / || / puts "文字列" / `warn` デバッグ出力 / def（引数付き最大2個） / require）= **12,964 B**。
そこに必要な機能だけを足して、16 KB の Flash に収めます。

| ID | 内容 | Flash 増分 |
|----|------|-----------|
| Q1 | Q16.8 固定小数点演算（四則演算・比較・case/when・ラムダ式） | +592 B |
| Tn | Tone ? 周波数制御（ブザー・メロディ） | +476 B |
| Pw | PWM デューティ比（モータ・サーボ・LED調光） | +548 B |
| Ad | ADC アナログ入力（整数 0?255） | +328 B |
| Us | 超音波センサ HC-SR04（距離 cm） | +156 B |
| I2 | I2C / Wire（SDA=pin3 / SCL=pin4・100kHz） | +1,448 B |
| Rn | 乱数 rand / srand（引数なしの `srand` は電源を入れたときの RAM の中身を種にする） | +264 B |
| Tm | 絶対周期 ? ずれない周期（`every_ms`）と時間計測（`Timer`） | +384 B |
| Ve | 変数の拡張 ? 数値SD変数（`$`永続変数・3つ目以降の数値変数・数値配列。確認は `warn`） | +1,516 B |
| Sv | SD変数・数値出力（PRINT_REG・文字変数・to_s。**Ve の機能を含む**） | +2,832 B |

> `warn 変数` は数値を **DEVICE LOG** へ送るデバッグ出力（Ruby の `Kernel#warn` = stderr に相当）。
> 数値の文字列化をブラウザ側で行うため **Sv 不要**で使えます（Q1+Sv 構成のみ Flash 16KB 超過のため非搭載 ? `puts`/`p` で代替）。

### UIAPruby サンプルコード

```ruby
# LED チカ
led = GPIO.new(2, GPIO::OUT)
loop do
  led.toggle
  sleep(0.2)
end
```

```ruby
# ボタンでLED制御
led    = GPIO.new(2, GPIO::OUT)
button = GPIO.new(11, GPIO::IN | GPIO::PULL_UP)
loop do
  if button.low?
    led.on
  else
    led.off
  end
end
```

```ruby
# アナログ値で LED の点滅間隔が変わる（Ad 単独）
led = GPIO.new(2, GPIO::OUT)
sensor = ADC.new(0)   # 対応ピン: 0, 1, 12, 15, 16
loop do
  v = sensor.read     # 0?255 の整数
  led.toggle
  wait_ms v * 2
  wait_ms 20
end
```

```ruby
# HC-SR04 超音波距離センサ（配線: TRIG→pin3(PC1)  ECHO→pin4(PC2)  VCC→5V  GND→GND）
sonar = Ultrasonic.new(3, 4)
loop do
  puts sonar.read   # 距離 (cm) を HID コンソールへ出力（0 = 範囲外）
  sleep(0.5)
end
```

```ruby
# $ で始まる変数は SD カードに保存され、電源を切っても残る（Sv）
$count = $count + 1
s = $count.to_s
msg = "count="
msg << s
puts msg
```

```ruby
# def 引数付き（コンパイル時に定数として展開、Q1 不要）
def blink(pin, ms)
  led = GPIO.new(pin, GPIO::OUT)
  led.write(1)
  sleep(ms)
  led.write(0)
  sleep(ms)
end

blink(2,  0.5)
blink(10, 0.25)
```

```ruby
# 多重代入: 2 変数を 1 行で初期化（Q1 コンポーネント必要）
led = GPIO.new(2, GPIO::OUT)
on_ms, off_ms = 200, 800

loop do
  led.on
  wait_ms on_ms
  led.off
  wait_ms off_ms
end
```


### よけロボの ピン配置（UIAPruby 対応）

|ピン番号 | CH32V003 | 用途 |
|---|:---|:---|
| 0 | PA1 | MOT2A(左モータ）
| 1 | PA2 | ADC(A0) ||
| 2 | PC0 | LED 出力（基板上 LED） |
| 3 | PC1 | SDA（I2C）|
| 4 | PC2 | SCL（I2C) |
| 5 | PC3 | MOT1A(右モータ）|
| 6 | PC4 | MOT1B(右モータ）|
| 7 | PC5 | LED3(indicator) |
| 8 | PC6 | NEOPIXEL |
| 9 | PC7 | LED2(indicator) |
|10 | PD0 | HC-SR04 ECHO |
|11 | PD1 | HC-SR04 TRIG |
|12 | PD2 | MOT2B(左モータ) |
|13 | PD3 | USB-C D+ |
|14 | PD4 | USB-C D- | 
|15 | PD5 | ADC(A5) |  
|16 | PD6 | LED(LineTrace) |  
|17 | PD7 | RESET |  
---


## 各ページの機能



## 必要なもの

### ハードウェア
- よけロボ専用基板（UIAPduino V1.4準拠）
- USB ケーブル（デバイスと PC を接続）

### ソフトウェア
- **Chrome** または **Edge**（WebHID / Web Serial API 対応ブラウザ）? **これだけで使えるページもあります**
- **Arduino IDE** 2.x（スケッチを自分でビルドする場合）
- **UIAPduino ボードパッケージ**（スケッチを自分でビルドする場合）? Board Manager に以下の URL を追加してインストール
  ```
  https://raw.githubusercontent.com/tarosay/board_manager_files/main/package_uiap_hid_index.json
  ```
  | 対象 | 必要バージョン | 理由 |
  |---|---|---|
  | URB EE Lab | **v1.2.15 以降** | NeoPixel の回転・減光が `NeoPixelmin::getPixels()`（v1.2.13）を使う。v1.2.14 まではピン 11（PD1）が IO として働かない |

  > **URB EE Lab のビルド済みファームを書き込むだけなら、Arduino IDE もボードパッケージも要りません。**
- **com0com**（HID-Serial Bridge を使う場合のみ）? 仮想 COM ペアドライバ（Windows 用）

---

## 使い方

1. Arduino IDE を開き、ボードを **「HID ProMicro CH32V003」** に設定
2. Tools → USB → 使用するスケッチに合わせたモードを選択（例: **Keyboard+Mouse+WebHID**）
3. デモページの「ZIPダウンロード」ボタンで ZIP を取得し展開するか、コピーして Arduino IDE に貼り付け、書き込む
   （ZIP を展開すると `スケッチ名/スケッチ名.ino` の構成になり、Arduino IDE でそのまま開ける）
   （または `File → Examples → WebHID → WebHIDTest` から直接開く）
4. Chrome / Edge でサイトを開き、デモページへ移動
5. 「デバイスを選択して接続」ボタンから UIAPduino を選択
   （**usagePage: 0xFF00 でフィルタされるため、WebHID コレクションのみ表示されます**）
6. ページ上の UI でデータ送受信を試す

---

## WebHID 通信の概要

```
[Web ブラウザ]                              [UIAPduino]
 sendFeatureReport()  ─── EP0 ──────────?  usb_handle_user_data()
                         Control Transfer        ↓
                         32 バイト（v1.1.5 以降）  WebHID.recv()  /  hid.Recv()

 inputreport イベント  ?─── EP3 ──────────  WebHID.send()  /  hid.Print()
                         Interrupt IN           ↑
                         8 バイト / 10ms   usb_handle_user_in_request()
```

| 方向 | エンドポイント | プロトコル | サイズ |
|------|--------------|-----------|--------|
| Web → デバイス | EP0 | Control Transfer (Feature Report) | スケッチの `recv` バッファサイズに依存 |
| デバイス → Web | EP3 | Interrupt IN | 8 バイト / パケット |

> **Feature Report サイズについて**  
> arduino_core_ch32 **v1.1.5** で Feature Report サイズが **16 → 32 バイト** に変更されました。  
> スケッチ内の `WebHID.recv(buf, sizeof(buf))` に渡すバッファサイズが、  
> USB ディスクリプタに登録される Feature Report サイズになります。  
> ブラウザは接続時にディスクリプタを読み取り、そのサイズに合わせた `sendFeatureReport()` のみ受け付けます。  
> 各ページはデバイス接続時にサイズを自動検出し、UI に反映します。
>
> | ボードパッケージ | Feature Report サイズ |
> |-----------------|----------------------|
> | arduino_core_ch32 v1.1.3 以前 | 16 バイト |
> | arduino_core_ch32 v1.1.5 以降 | 32 バイト |

> **USB Low Speed の制約**  
> Interrupt エンドポイントの最大パケットサイズは **8 バイト**固定。  
> 16 バイト以上を返す場合は 8 バイトずつ複数回 `WebHID.send()` を呼ぶ。

### 通信インターフェイス定義

| 用語 | 区間 | 技術 |
|------|------|------|
| **HID通信** | UIAPduino ? ブラウザ | USB HID（WebHID API）|
| **WebCom通信** | ブラウザ ? 仮想COMポート | Web Serial API |
| **VirtualCOM通信** | 仮想COMペア内部（COM8 ? COM9）| com0com |
| **COMモニタ通信** | 仮想COMポート ? モニタアプリ | シリアル通信 |

### マーカーバイト一覧

| マーカー | 名称 | 方向 |
|---------|------|------|
| `0x50` | Print | UIAPduino → ブラウザ |
| `0x51` | GetPos | 双方向 |
| `0x52` | Write | UIAPduino → ブラウザ |
| `0x53` | Ready | UIAPduino → ブラウザ |
| `0x01` | 接続通知 | ブラウザ → UIAPduino |

### プロトコル仕様

**Print（`0x50`）** ? `hid.Print()` / `hid.Println()` / `hid.Clear()`

| byte | 内容 |
|------|------|
| 0 | `0x50`（マーカー） |
| 1 | flags: `0x80`=続きあり / `0x04`=クリア |
| 2?7 | テキスト本体（最大 6 文字、`0x00` 埋め） |

※ 改行は `0x0A` をテキストに含めて送信（NL フラグは廃止）

**Write（`0x52`）** ? `hid.Write()`

| byte | 内容 |
|------|------|
| 0 | `0x52`（マーカー） |
| 1 | flags: `0x80`=続きあり |
| 2 | ペイロード長（0?5） |
| 3?7 | バイナリペイロード |

**Ready（`0x53`）** ? `hid.Ready()`（任意使用）

| byte | 内容 |
|------|------|
| 0 | `0x53`（マーカー） |
| 1?7 | `0x00`（予約） |

**接続通知（`0x01`）** ? HID接続時にブラウザが送信

| byte | 内容 |
|------|------|
| 0 | `0x01`（接続通知マーカー） |
| 1? | `0x00`（未使用） |

UIAPduino 側の `hid.WaitAvailable()` がこれを検出して処理を開始する。

---

## ファイル構成

```
docs/                           ← GitHub Pages のルート
  index.html                    ← ポータルページ（デモ一覧・WebHID 解説）
  echo.html                     ← Echo Test デモ
  keyboard.html                 ← Keyboard Practice（コメント外し形式）
  keyboard2.html                ← Keyboard Practice 2（switch 文形式）
  mouse.html                    ← Mouse Practice（固定座標）
  mouse2.html                   ← Mouse Practice 2（GetPos / Hid クラス）
  maze-solver.html              ← Maze Solver（迷路探索アルゴリズムの練習）
  snake.html                    ← Snake Solver（経路探索アルゴリズムの練習）
  rock-dodge.html               ← Rock Dodge（リスクとリターンの判断）
  snake-vs.html                 ← Snake VS（対戦アルゴリズム / vs CPU・2P 対戦）
  hid-console.html              ← HID Console（デバッグ / ユーティリティ）
  hid-graph.html                ← HID Graph（数値のグラフ化と CSV 保存）
  hid-serial-bridge.html        ← HID-Serial Bridge（com0com 経由シリアル中継）
  hid-test.html                 ← HID 接続チェック（ボタン 1 つの簡易チェック。requestDevice / open / getDevices と判定）
  sd-file.html                  ← SD Filemanager（SD カードファイル管理）
  midi-to-midb.html             ← MIDI → MIDB Converter（SAM2695 用）
  uiapruby.html                 ← URB Lab（コンポーネント選択式 Ruby → URB1 コンパイラ + TinyVM 実行環境）
  uiapruby-ee.html              ← URB EE Lab（保存先が I2C EEPROM の版。NeoPixel / UART / EEPROM 変数ビューア / ファーム書き込み）
  uiapruby-block.html           ← URB Block Lab（Blockly でブロックを組む子ども向けの入口。.rb で保存 / 読み込み、?rb= でギャラリーから開く）
  lib/
    prism/                      ← @ruby/prism WASM（Ruby の AST 解析）
    blockly/                    ← Blockly 一式（Apache-2.0。圧縮済みファイルをそのまま同梱）
    urb/
      compiler.js               ← Ruby AST → URB1 コンパイラ（EE Lab と Block Lab で共有）
      eeprom.js                 ← WebHID で EEPROM に読み書きする接続（同上）
    flasher/
      rv003usb_webflasher.js    ← rv003usb ブートローダへの書き込み（MIT。上流をそのまま同梱）
      sketchBins.js             ← ビルド済みファーム 6 種を base64 で内包（tools/embed-bins.mjs が生成）
      blockBin.js               ← URB Block Lab 専用ファーム 1 本（tools/build-block-bin.mjs が生成）
      rv003usb_reader.js        ← ブートローダから Flash を読み出して照合する（フラッシャから読み出し部分だけ写したもの。MIT）
      knownBins.js              ← これまでに配ったファームのハッシュ一覧（tools/gen-known-bins.mjs が生成）
  favicon.svg                   ← 全ページ共通ファビコン
  images/
    com0com.jpg                 ← com0com Setup GUI スクリーンショット
    WakayamarbLOGO.png          ← Wakayama.rb コミュニティロゴ
    24x24みかん.png             ← sv-dotart サンプルのドット絵原図
    UIAPduinoBlock.png          ← URB Block Lab のロゴ（256px 版も同梱）
    urb-block-icon-32.png       ← URB Block Lab のファビコン（ロゴのパズルのブロックだけ、32×32）
    urb_block_banner.png        ← URB Block Lab の SNS リンクカード画像（og:image、1734×907）
    urbgallery.png              ← URB ギャラリーの絵（384px 版を URB Block Lab のギャラリー案内で使用）
    UIAPDuinoICON.png           ← UIAPduino のアイコン（256px 版も同梱）
  sketches/                     ← スケッチ置き場（Arduino IDE 風サブフォルダ）
    WebHIDTest/
      WebHIDTest.ino            ← Echo Test スケッチ（16 バイト Feature Report）
    HidBridgeTest/
      HidBridgeTest.ino         ← HID-Serial Bridge テストスケッチ（Raw エコーバック）
      Hid.h                     ← Hid クラス宣言
      Hid.cpp                   ← Hid クラス実装
    HidMonitorTest/
      HidMonitorTest.ino        ← HID-Serial Bridge Protocol モード用スケッチ
      Hid.h                     ← Hid クラス宣言
      Hid.cpp                   ← Hid クラス実装
    KeyboardPractice/
      KeyboardPractice.ino      ← Keyboard Practice スケッチ（正解）
    KeyboardSwitch/
      KeyboardSwitch.ino        ← Keyboard Practice 2 スケッチ（正解）
    MousePractice/
      MousePractice.ino         ← Mouse Practice スケッチ
    MousePractice2/
      MousePractice2.ino        ← Mouse Practice 2 スケッチ
      Hid.h                     ← Hid クラス宣言
      Hid.cpp                   ← Hid クラス実装
    HidPrint/
      HidPrint.ino              ← HID Console デモスケッチ
      Hid.h                     ← Hid クラス宣言
      Hid.cpp                   ← Hid クラス実装
    HidGraph/
      HidGraph.ino              ← HID Graph デモスケッチ（はずむボールの高さを送る。センサー不要）
      Hid.h                     ← Hid クラス宣言
      Hid.cpp                   ← Hid クラス実装
    MazeSolver/
      MazeSolver.ino            ← 迷路探索アルゴリズム（メインスケッチ）
      MazeHID.h                 ← MazeHID クラス（WebHID 通信を担当）
    SnakeSolver/
      SnakeSolver.ino           ← スネーク経路アルゴリズム（メインスケッチ）
      SnakeHID.h                ← SnakeHID クラス（WebHID 通信を担当）
    RockDodge/
      RockDodge.ino             ← 岩よけ＋アイテム取得アルゴリズム（メインスケッチ）
      RockDodgeHID.h            ← RockDodgeHID クラス（WebHID 通信を担当）
    SnakeVS/
      SnakeVS.ino               ← 対戦スネークアルゴリズム（メインスケッチ）
      SnakeVSHID.h              ← SnakeVSHID クラス（WebHID 通信を担当）
    WebHID_SD/
      WebHID_SD.ino             ← SD Filemanager スケッチ（32 バイト Feature Report）
    MidbPlayer/
      MidbPlayer.ino            ← MIDI (.midb) 再生スケッチ（32 バイト Feature Report）
      UIAPSerial.h              ← 軽量 USART1 クラス（宣言）
      UIAPSerial.cpp            ← 軽量 USART1 クラス（実装）
    UIAPrubyVm*/                ← URB Lab TinyVM ファーム（コンポーネント組み合わせ別の動作確認済みビルド。
                                   配布はページ内の generateIno がブラウザで生成）
    Measure_*/                  ← コンポーネント別 Flash サイズ計測用スケッチ
tools/
  gen-ino.js                    ← uiapruby.html の generateIno を抜いて .ino を出す検証用
  embed-bins.mjs                ← URB EE Lab の配布ファームを作る。generateIno →
                                   arduino-cli → .bin → base64 を一連で回し
                                   docs/lib/flasher/sketchBins.js を生成する
  gen-known-bins.mjs            ← git の履歴から配布ファームのハッシュを集め、knownBins.js を生成する
                                   （embed-bins.mjs と build-block-bin.mjs が最後に呼ぶ）
README.md
```

> `tools/embed-bins.mjs` は `npm run build` に繋いでいません。`.bin` を作るには
> arduino-cli が要るためです。生成物はリポジトリに追跡させ、`generateIno` を直したときだけ
> リポジトリのルートで `node tools/embed-bins.mjs` を走らせてください。
> 走らせ忘れると、ページ側の SHA-256 照合が書き込みを止めます。

---

## Hid クラス API

`HidBridgeTest` / `HidMonitorTest` / `HidPrint` / `HidGraph` スケッチで共通して使用する `Hid` クラスのメソッド一覧。

| メソッド | プロトコル | 説明 |
|---------|-----------|------|
| `Print(const char* s)` | `0x50` | テキスト送信（改行なし）|
| `Print(int v)` | `0x50` | 整数送信（改行なし）|
| `Println(const char* s = "")` | `0x50` | テキスト送信 + 改行（`0x0A`）|
| `Println(int v)` | `0x50` | 整数送信 + 改行（`0x0A`）|
| `Clear()` | `0x50` CLEAR | 画面クリア |
| `Write(const uint8_t* buf, uint8_t len)` | `0x52` | バイナリ送信（`0x00` 含むデータも正確に転送）|
| `Send(const uint8_t* buf, uint8_t len)` | Raw | マーカーなし Raw 送信 |
| `Ready()` | `0x53` | 準備完了通知（任意）|
| `Recv(uint8_t* buf, uint8_t maxLen)` | ? | Feature Report 受信。戻り値: 受信バイト数 |
| `WaitAvailable(uint32_t timeoutMs = 0)` | ? | Feature Report 到着まで待つ。**データを消費しない**。`0` = 無限待ち |
| `GetPos(int16_t& x, int16_t& y)` | `0x51` | カーソル座標取得。500 ms タイムアウト |

> **LTO（Link Time Optimization）について**  
> CH32V003 は Flash 16 KB。LTO が有効なため、スケッチで使用しないメソッドはビルド時に自動削除されます。





## 関連リポジトリ

| リポジトリ | 説明 |
|-----------|------|
| [urb-gallery](https://github.com/tarosay/urb-gallery) | URB ギャラリー ? みんなの作品（`.rb` を並べて Block Lab で開く） |
| [arduino_core_ch32](https://github.com/tarosay/arduino_core_ch32) | UIAPduino Arduino コア（WebHID ファームウェア含む） |
| [board_manager_files](https://github.com/tarosay/board_manager_files) | Board Manager 用インデックス JSON |
| [Wakayama.rb](https://wakayamarb.org) | UIAPruby 開発元 ? 和歌山発 Ruby コミュニティ |

---

## ライセンス

MIT License ? 詳細は [LICENSE](LICENSE) を参照
"# yokerobo" 

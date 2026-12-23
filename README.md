# UIAPduino WebHID Lab

**UIAPduino（HID ProMicro CH32V003）をブラウザからよけロボを動かすページ集です。**
インストールもアカウントも要りません。Chrome か Edge で開くだけです。

 **サイト URL**: https://tarosay.github.io/uiap-hid-web/
を基本によけロボが動くようにしました。


### URB EE Lab ? 保存先を I2C EEPROM に替えた版

[URB EE Lab](https://tarosay.github.io/uiap-hid-web/uiapruby-ee.html) は、SD カードの代わりに
**I2C EEPROM**（24FC256 32KB / CAT24M01WI 128KB）にプログラムと `$変数` を保存する版です。
CAT24M01WI は A1 の配線でスレーブアドレスを **0x50/0x51** と **0x52/0x53** のどちらにもできます
（24FC256 と同じバスに載せるときは 0x52 側）。
SD カードを使わないぶん **SPI が丸ごと空き**、その上に載る機能が増えます。

- **BASE が 3,360 B 小さい**（`UIAPrubyVm` 12,504 B → `UIAPrubyEeVm` 9,144 B）。
  コンポーネントに使える余地が約 1.9 倍になり、`Q1` + `Se` + `Np` + `Ec` が同時に載る
- **ビルド不要で始められる** ? ビルド済みファームをブラウザから直接書き込めます。
  **Arduino IDE もボードパッケージも要りません**（後述）
- **`Np` / `Nr`（NeoPixel）** ? SPI1 が空いたことで初めて可能になった。DIN はピン 8 固定
- **`Se`（UART）** ? GPS 受信やマイコン間通信に使える。ピン 15/16
- **`Ev` / `Ec`（EEPROM 変数）** ? SD 版の `Ve` / `Sv` に相当。ファイル操作が
  アドレス計算 1 回になり、数値変数は約半分（+1,512 B → +820 B）
- **EEPROM 変数ビューア** ? ブラウザから `$変数` の現在値を読み出せる（読み取り専用）。画面に出ている数値配列を **CSV で保存**できる（添字で揃えて縦に並べる）。
  配列の「全部読む」は、途中で読み込みエラーが出ても**読めた要素を残して止まった要素から読み直す**。
  同じ位置で 10 回続けて失敗したら止まり、もう一度押すと続きから読み足す
- ピン 3(SDA) / 4(SCL) は EEPROM が占有。SD 版で塞がっていた 6・7・8・9 は解放
- I2C スレーブは使用不可（自分のプログラムを読めなくなるため）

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

> ? **24FC256（32KB）と CAT24M01WI（128KB）の両方で実機確認済み**です
> （プログラム転送・自動実行・`$変数` と配列の読み出し・ブラウザからのファーム書き込み・NeoPixel の動作）。
> CAT24M01WI は **64KB 境界（0x10000）をまたぐ読み書き**も確認しました。
> ピン 6 の ADC / PWM も確認しました（PWM は URB Block Lab の基板で）。
> 電源を切ってからの永続と、`Se` のマイコン間通信はこれからです。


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

TinyVM 命令セット・URB1 フォーマット・ピン配置の全リファレンスは [URB Lab ページ内](https://tarosay.github.io/uiap-hid-web/uiapruby.html)に掲載しています。

### UIAPduino ピン配置（UIAPruby 対応）

| Arduino ピン | CH32V003 | PWM | ADC | 用途 |
|---|---|:---:|:---:|---|
| 2 | PC0 | ? | ? | LED 出力（基板上 LED） |
| 3 | PC1 | ? | ? | SDA（I2 コンポーネント）/ HC-SR04 TRIG 推奨 |
| 4 | PC2 | ? | ? | SCL（I2 コンポーネント）/ HC-SR04 ECHO 推奨 |
| 5 | PC3 | ? | ? | PWM / Tone ブザー |
| 11 | PD1 | ? | ? | タクトスイッチ |
| 0, 1, 12, 15, 16 | PA1/PA2/PD2/PD5/PD6 | ? | ? | アナログ入力 |
| **6** | **PC4** | **?\*** | **?\*** | ? SD カード SS 専用 ? 使用不可 |
| 7 / 8 / 9 | PC5/PC6/PC7 | ? | ? | ? SD カード SCK/MOSI/MISO 専用 ? 使用不可 |

> \* ハードウェアは PWM・ADC 対応だが、SD カード搭載版では SS として占有されるため使用不可。

---


## 各ページの機能

### HID-Serial Bridge（デバッグ / ユーティリティ）
- UIAPduino の **HID通信**を **WebCom通信**（Web Serial API）経由で仮想 COM ポートへ中継するブリッジ
- **com0com**（仮想 COM ペアドライバ）で作った VirtualCOM 通信ペアを使い、Arduino IDE シリアルモニタ／TeraTerm・Python・C# などと UIAPduino をシリアル通信感覚でつなげる
- HID と WebCom 両方の接続が完了すると**ブリッジを自動開始**
- **HID受信モード**: Protocol モード（デフォルト）と Raw Binary モードを切替可能
  - **Protocol モード**: `0x50`/`0x52` パケットをデコードしてテキスト・バイナリを WebCom 通信へ転送（`HidMonitorTest` スケッチ向け）
  - **Raw Binary モード**: 全バイトをそのまま WebCom 通信へ転送（`HidBridgeTest` スケッチ向け）
- モード切替でスケッチビューアが対応スケッチに自動切り替わる
- WebCom 通信 → HID通信：常に Raw。Feature Report サイズ単位でバッファリング + 30 ms タイムアウトフラッシュ
- HID 接続時に接続通知（`0x01` Feature Report）を送信し UIAPduino の `WaitAvailable()` を解除
- Feature Report サイズをデバイスの HID ディスクリプタから**自動検出**
- ページ内にセットアップガイド（com0com インストール・設定・使い方）とプロトコル仕様を掲載

### HID Console（デバッグ / ユーティリティ）
- UIAPduino の `hid.Print()` / `hid.Println()` / `hid.Clear()` 出力をブラウザでリアルタイム表示（緑端末 UI）
- HID 接続時に接続通知（`0x01` Feature Report）を送信し UIAPduino の `WaitAvailable()` を解除
- `0x53` Ready 通知を受信してログ表示
- DEC / HEX / ASCII モードで任意データを送信 → Arduino 側 `hid.Recv()` で受け取り
- Feature Report サイズをデバイスの HID ディスクリプタから**自動検出**
- バイトプレビューグリッドで送信内容を確認しながら入力
- 送受信ログ（タイムスタンプ付き TX / RX）
- ページ内にプロトコル仕様を掲載

### HID Graph（デバッグ / ユーティリティ）
- UIAPduino の `hid.Print()` / `hid.Println()` で出した数値を、届いたそばからグラフにし、記録を CSV で保存するページ。
  受け取るものは HID Console と同じ Print プロトコル（`0x50`）で、スケッチ側の作りは変えなくてよい
- **作った理由は、「縦軸 1 本で自動調整し、凡例で表示・非表示を切り替える」作りのグラフが気に入らないこと。**
  このページは**値ごとに段を分けて縦に積み**、段ごとに縦軸を持ち、横軸（時刻）だけを全段でそろえる。
  大きさの違う値が同時に見え、目盛りも読めて、上下で同じ時刻を見比べられる
- **数値の書き方は自動で見分ける。**1 行に数値 1 つ（`123`）／1 行に複数（`12,34,56`・`12 34 56`）／名前つき（`temp:23 hum:45`）。
  名前に単位を書ける（`temp[℃]:23` → 見出し「temp [℃]」）。名前のない値は「値1」「値2」…で、名前と単位はページ上で書き換えられる
- **数値とするのは、3 つの書き方にきっちり合う行だけ。**合わない行（`start`・`sensor error`・`count = 5`）は「印」になり、
  届いた時刻に全段を貫く縦線が出て、いちばん上の段の上の端に文字が出る（マウスを乗せると全文）。
  行の中の数値を拾う作りにしなかったのは、`sensor error 3` のエラー番号まで線になるため
- **接続した直後は、最初の改行までを読まずに捨てる。**基板がすでに動いていると、行の途中から届くため（`h[mm]:523` の `23` だけが届くと「値1」の段ができ、点が 1 つだけなので 10 秒で空欄になり、消せない段として残っていた）。
  捨てた文字は HID コンソールに灰色で出す。`hid.Clear()` が届いた時は次が行の始まりなので、そこから読む
- 受け取ったバイトは 1 行分ためてから UTF-8 として読む。`℃` のような 3 バイトの文字が、6 文字ずつのパケットの区切りで分かれて届いても化けない
- 横軸と CSV の時刻は、**ページがその行の改行を受け取った時刻**（記録を始めてからの ms）。スケッチを変えずに済ませるため、基板の `millis()` は使わない
- 時間のグラフは、直近の幅（5・10・30・60 秒）を流し続ける。「一時停止」かグラフのドラッグで止まり、止めている間は
  ドラッグで過去へ・ホイールで幅の伸縮（全段がいっしょに動く）。止めている間もデータは受け取り続け、「再開」で最新に戻る。
  ホイールを止めている間だけにしたのは、流れている間はページのスクロールに使うため
- マウスを乗せると全段を貫く縦線が出て、その時刻にいちばん近い点の値が段ごとに出る。時刻は下の軸に出る
- 縦軸は「自動」（見えている範囲の最小?最大）が基本で、段ごとに「固定」へ切り替えて下と上の値を入れられる
- 段の高さは画面の高さを等分する。1 段が 80 px を下回る時だけ、グラフの中を縦にスクロールする
- 段は、見出しの左のつかむ印を上下にドラッグして入れ替えられる（測定中も可）。CSV の列も同じ並びになる。
  持った段は浮いてマウスに付いてきて、ほかの段は落とす場所を空けるようによけ、離すとその場所へ収まる。
  段が多くてグラフの中がスクロールしている時は、持った段を上下の端へ運ぶと自動でスクロールする
- 途中で値が増えたら、その時点で段をいちばん下に足す。来なくなった値は、来ていない間だけ線が途切れる
  （その値のいつもの間隔より、4 倍かつ 250 ms 以上長く空いた時を「来ていない」とみなす）
- **式の段。**見出しの「＋変化」で、その値を時間で微分した段がすぐ下にできる（距離 → 速度 → 加速度。単位は `cm` → `cm/s` → `cm/s2` と自動）。
  「＋ 式の段」で、自分で式を書く段ができる。使えるのは四則演算・括弧・`^`・`abs sqrt sin cos atan2 log min max`・`d(名前, N)`・`avg(名前, N)`
  - `d(名前, N)` は、続いた N 点に最小二乗で直線を当てはめた傾き。隣り合う 2 点の差にしなかったのは、値の揺れと受け取った時刻の揺れ（10 ms ほど）が
    そのまま大きくなり、加速度が読めなくなるため。N は 3 以上の奇数
  - `d()` と `avg()` の結果は、**N 点の真ん中の点の時刻**に置く。線の先は今より手前で止まるが、元の値の段と時刻が正しくそろう
  - 2 つ以上の値を使う式は、その値が**同じ行でそろって届いた時だけ**計算する（時刻の違う値を黙って組み合わせない）
  - 式の中では段の名前で値を指す。段の名前を書き換えると、その名前を使っている式も書き換わる
- XY（散布図）に切り替えられる。X と Y の値を選び、同じ行で届いた値どうしを点にする。描くのは時間のグラフと同じ幅の点で、古い点ほど薄い
- **記録を消すきっかけは 2 つだけ。**ページの「クリア」と、スケッチの `hid.Clear()`。基板をつなぎ直しただけでは消えない（USB が一瞬抜けただけで消えないように）。
  消す直前の記録は 1 回分だけ取ってあり、「消す前の記録を保存」で CSV にできる。段の名前・単位・式・並び・縦軸の設定は、消しても残る
- **CSV。**「全部を保存」と「表示中の範囲を保存」。列は `時刻 [ms]`・値（段の並び順、見出しは `temp [℃]` の形）・`印`。届いた 1 行が CSV の 1 行。
  届いた値は届いた文字のまま、式の値は有効数字 6 桁（N 点の真ん中の点の行に入る）。文字コードは UTF-8（BOM 付き。Excel で化けず、`2` も失わない）。
  保存のダイアログで場所と名前を選ぶ。名前の初期値は `graph-年月日-時分秒.csv`（記録を始めた日時）
- **警報（上限・下限）。**段の見出しの「警報」で上限・下限を決めると、範囲の中から外へ出た時に知らせる。
  自動でデータを取っていて、変化があったらアラートとしてスマホに届く、という使い方のため
  - いつもすること: グラフに赤い印（CSV では、その値の行の「印」の列に入る。印だけの行を作らないので、CSV に空欄の行は増えない）、
    外にいる間は段の見出し・グラフの枠・今の値を赤くする。決めた値はグラフに赤い点線で出す
  - 選べること（「警報の知らせ方」で入・切。全部の段に効く）: 音を鳴らす、スマホに知らせる（[ntfy](https://ntfy.sh/)）。
    ntfy はトピック名を入れるだけでアカウントが要らず、このサイトからの送信を受け付けている（CORS の問い合わせで確かめた。Discord の Webhook も受け付ける。Slack の Webhook は受け付けない）。
    トピック名と入・切は、そのブラウザの `localStorage` にだけ覚える。
    「警報の知らせ方」に ntfy の使い方を 4 段で書いた（アプリを入れる →「＋」でトピックを購読 → 同じ名前を入れる →「試しに送る」）。
    iPhone で、アプリには届くのに通知に出ない時は、購読を消して購読し直す（ntfy の説明書の既知の問題にある直し方）ことも書いた
  - 外にいる間は、値が届くたびに知らせない。戻った時は印だけ。音とスマホは、同じ段では 1 分に 1 回まで（しきい値の近くで値が揺れる時のため）
  - 縦軸の「固定」の上・下とは別に持つ。縦軸は見え方のため、上限・下限は知らせるためで、役目が違う（例: 縦軸は 0?1023、知らせるのは 800 を超えた時）
  - 式の段にも使える。`d()` の値は N 点の真ん中の時刻に置かれるので、遅れて調べる（段ごとに、調べ終えた行を覚えておく）
  - 入れなかったもの: PC の通知（ntfy で足りる）、一時停止（見ている途中で画面が止まると困る）、基板への合図（スケッチ側にも処理が要る）。
    超えた時に自動で CSV を保存することは、できない（保存のダイアログは人の操作の直後にしか出せない）
- **書き出していない記録があるまま閉じようとすると、ブラウザが「離れますか」と聞く**（`beforeunload`）。
  センサーの値をずっと記録しているときに、手違いでブラウザを閉じて、取ったデータを消してしまうのを防ぐため。
  「全部を保存」で書き出した行数を覚えておき、それより後の行が 1 行でもあれば聞く（測定中は、保存した直後でもまた聞かれるようになる）。
  「表示中の範囲を保存」は一部なので数えない。「消す前の記録」が書き出されないまま残っている時も聞く。
  聞く文はブラウザが決めるもので、このページからは変えられない
- **Excel でグラフにすると、印の行（値の列が空欄）で線が切れる。**保存ボタンのすぐ下に、線をつなぐ設定
  （グラフを右クリック →「データの選択」→「非表示および空白のセル」→「データ要素を線で結ぶ」）の案内を置いた。
  印を次の数値の行に入れて空欄をなくす作りにしなかったのは、印の時刻が実際に届いた時刻からずれるため。
  別の行で届く値（`temp` と `hum` を別の行で出すスケッチ）でも同じ空欄ができるので、どのみちこの設定で対応する
- HID Console から持ってきたのは、接続・HID コンソール（届いた文字をそのまま表示。数値として読んだ行は緑、印になった行は橙）・スケッチソースの 3 つ。
  送信とログは HID Console の役目なので持ってきていない
- デモスケッチ `HidGraph.ino` は、センサーなしで試せるもの。ボールを 1 m から落としてはずませる計算をし、高さを 50 ms ごとに `h[mm]:値` で送る。
  床に当たった時の `bounce` と落とし直す時の `drop` が印になり、「＋変化」を 2 回押すと、落ちている間の加速度が -9800 mm/s2 あたりに出る
- ページ内に使い方と仕様を掲載

### HID 接続チェック（デバッグ / ユーティリティ）
- **機器がつながらないときに、どこで止まっているかを自分で切り分ける**ための診断ページ。スケッチ不要・1 ファイル完結・外部ライブラリなし。**機器には何も書き込まない**
- **表に出すのは「チェックする」ボタン 1 つと、3 行の結果だけ。**ボタン 1 回で「ブラウザ → 機器を選べる → 機器を開ける」を続けて行い、
  各行に ?（問題なし）／！（確かめること）／?（つまずき）を出す。**全部 ? なら「OK　この機器はブラウザから使えます」と、何の機器だったかだけを出す**
- **つまずいたら、その行に短い理由を出し、下の「くわしく」の該当する段を自動で開いて赤枠で示し、そこまでスクロールする。**各行の「くわしく」からも開ける
- ブラウザが対応していないときは、開いた瞬間に ? とつまずいた場所を出し、ボタンを押せなくする
- 説明は全部「くわしく」の折りたたみの中。判定の色は 緑＝問題なし／青＝いまの状態の説明／黄＝確かめること／赤＝つまずき／灰＝このページでは判定しない
  - ① ブラウザ: `navigator.hid` の有無 / `window.isSecureContext` / `location.protocol` / `userAgent`。
    使えないときは、PC の Chrome・Edge で開く／`https://` で開き直す、を案内（Android は別の案内）
  - ② 機器を選べる: `requestDevice({ filters: [] })` を**ボタン 1 回につき 1 回**、ほかの await より先に呼ぶ（クリック直後でないと出せないため）。
    絞り込まないので、選ぶ画面がそもそも出るかが分かる。`SecurityError`・`NotAllowedError`・選ばれなかったとき、それぞれに意味と次にやることを出す。
    同じ段に「このサイトで許可済みの機器」（`getDevices()`。開いた時点・USB の抜き挿し・チェックのあとに取り直す）
  - ③ 機器を開ける: 選んだ機器を `open()` してすぐ `close()`。開けなければ、ほかのアプリ・ほかのブラウザが使っていないか、挿し直しを案内する。
    このページが開いたものだけを閉じる
  - 「**UIAPduino の 2 通りの挿し方**」（見出しの下の「挿し方」リンクからも開く）
    - ふだん（ボタンを押さずに挿す）… `1209:D004`「UIAPduino WebHID」。arduino_core_ch32 で作ったプログラムが名乗る番号
    - 書き込みモード（ボタンを押しながら挿して、すぐ離す）… `1209:B803`、OS の画面では「32V003」。UIAP が付けた番号。終わらせる処理をしない限り続く
- **入口で案内と判定が変わる。**
  - `?mode=boot`（URB Block Lab の「? 準備」から）… 冒頭は「ファームウェアを書き込む前の確認です。ボタンを押しながら挿して、すぐ離してください」。
    32V003（`1209:B803`）なら ?「OK　ファームウェアを書き込める状態です」、ふだんの状態（`1209:D004`）や別の機器なら ！で挿し直しを案内する。
    一覧に何も選ばれなかったときも、ボタンを押しながら挿し直すよう案内する
  - 印なし（トップページ・直接のリンク）… 冒頭に 2 通りの挿し方を両方出し、どちらの状態でも開ければ OK
- **名前で判定するのは、知っている番号（`KNOWN` の表。いまは `1209:D004`・`1209:B803`）だけ。**
  それ以外の機器は「異常」と言わず、灰色で「このページが知っている番号ではありません」と生の値を出す。番号は `KNOWN` に 1 行足せば増やせる
- 機器ごとに `productName`（空文字なら「(空文字)」）/ `vendorId` / `productId`（10 進と 16 進）/ `usagePage`/`usage`（collections の全数）を表示。
  失敗時は `error.name` と `error.message` の**両方**を出す
- 巻末に折りたたみで「**しくみ**」（つながるまでの 3 段階＝選べる・開ける・やり取りできる／許可はサイトごと・機器ごと／
  選ぶ画面はクリック直後だけ／UIAPduino は 2 つの機器に見える／番号の読み方）と「**結果の早見表**」

### Echo Test
- **Feature Report 送信**（Web → UIAPduino）: 接続時にデバイスから Feature Report サイズを自動検出し、グリッドを動的生成
- **Input Report 受信ログ**（UIAPduino → Web）: エコーバックと 1 秒ごとのカウンターを表示
- **スケッチソースビューア**: `WebHIDTest.ino` をページ内でシンタックスハイライト表示

### Keyboard Practice
- UIAPduino をキーボード HID として動かす 5 ステップのチュートリアル
- 各ステップのコードブロックをコメントアウトから外して書き込む練習形式
- ワークエリア（textarea）に UIAPduino がタイプした内容が流れ込み、正解と一致すると ? 表示
- **Step 1**: `Keyboard.print()` で文字列を入力
- **Step 2**: カーソルキー（`KEY_LEFT_ARROW`）で移動して文字を修正
- **Step 3**: `KEY_BACKSPACE` で文字を削除
- **Step 4**: `KEY_RETURN` で改行
- **Step 5**: `KEY_HOME` で行頭に移動して文字を挿入

### Keyboard Practice 2 ? switch 文
- Practice 1 と同じ 5 ステップを **switch 文**で書き直す練習
- 1 回書き込めばブラウザからステップを自由に切り替えて何度でも実行できる
- switch 文・`case`・`break` の使い方を実際に動かしながら学べる

### Mouse Practice
- HID マウスの基本操作を **固定座標**で練習するページ
- クリック・四角形頂点クリック・ドラッグ・円ドラッグを段階的に確認できる
- `.ino` に座標を直接埋め込む形式で、マウス HID の仕組みを体験できる
- `hidPrint()` などのスタンドアロン関数で HID コンソールへ出力

### Mouse Practice 2 ? GetPos（C++ クラス設計の練習）
- `hid.GetPos(x, y)` でカーソル座標を動的取得し、相対移動量を計算する発展版
- ブラウザウィンドウの位置・サイズに依存せず動作
- Mouse Practice の `hidPrint()` スタンドアロン関数を **Hid クラスのメソッド**として実装し直す C++ OOP の練習
- `hid.Print()` / `hid.Println()` / `hid.GetPos()` / `hid.Recv()` を持つ `Hid` クラスを `Hid.h` / `Hid.cpp` に分離

### SD Filemanager（SD カードファイル管理）
- UIAPduino SD に挿した SD カードの内容をブラウザからリスト表示・ファイルダウンロード
- ファイル・**空のフォルダ**の削除に対応（コマンド `CMD_DEL` / `CMD_RMDIR`）
- `SDmin.h`（軽量 SD ライブラリ）を使用し、LFN（長いファイル名）にも対応
- ページ上のソースビューアで `WebHID_SD.ino` を確認・ダウンロード可能

### MIDI → MIDB Converter（SAM2695 用 MIDI プレイヤー）
- MIDI ファイル（.mid）をドラッグするだけで `.midb` バイナリに変換・ダウンロード
- サーバーへのアップロード不要（ブラウザ完結）
- `.midb` 形式: `MIDB` マジック + `[uint16_t 遅延ms][uint8_t データ長][MIDIバイト列]` の繰り返し
- 変換後の `.midb` を SD カードに入れ、`MidbPlayer.ino` を書き込んだ UIAPduino SD に接続した SAM2695 で再生
- MIDI Format 0/1 対応・マルチトラックマージ・テンポチェンジ処理
- SAM2695（GM/GS MIDI 音源 IC）の仕様説明をページ下部に掲載

### Snake Solver（経路探索アルゴリズムの練習）
- UIAPduino が 16×16 の盤面で岩を避けながら指定ステップ数伸び続けるレベル制ゲーム
- Web ページがゲームを進行し、UIAPduino は `snake.sendDir(dx, dy)` で次の方向を返すだけ
- 実装済みアルゴリズム: BFS 最大空間優先（岩があっても最も広い空間へ進む）
- レベルクリアごとに岩が 3 個増加、失敗しても同レベルで岩・スタート位置を変えてリトライ
- `SnakeHID` クラス（`SnakeHID.h`）に通信をカプセル化、C++ クラス設計の練習も兼ねる

### Rock Dodge（リスクとリターンの判断を学ぶ）
- 落ちてくる岩をよけながら**得点アイテム**を拾うレベル制ゲーム（全レベル 120 ステップ固定）
- **セーフティライン**（画面の水色）に乗っている限り岩には絶対に当たらない。岩の湧きは毎回
  「ライン上の仮想プレイヤーが生き残れること」を検証してから配置される
- ただし乗っているだけでは**アイテムノルマ**（Lv1 で 6 個 → Lv5 で 10 個）に届かずゲームオーバー。
  安全運転で取れるのは 1 面 7?9 個なので、**得点はラインを外れた先にしかない**
- アイテムの得点は「ラインを何ティック外れる必要があるか（リスク d）」に連動。
  得点の帯は互いに重なっているので「浅いのに高いアタリ」「深いのに安いハズレ」がある
- **壁の岩の一部が 2?4 列つながってアイテムに変わる**（隙間とは別の開口部）。奥へ入るほど高得点
- ラインから 2 列以上離れると湧きが敵対化 ? 壁の隙間がラインの位置に寄り、
  **盤面の途中（12 行目・猶予 3 ティック）から狙い岩**が降ってくる
- ★（面クリアアイテム）は得点 0 で即クリア＋ノルマ免除。深い位置に湧くので、
  順調なときは踏まないように**避けるのが正解**
- **脱出路の仕掛け**: 壁の奥のお宝には、数ティック後の壁に「そこから届く★」が
  仕込まれることがある（深いお宝の約 4 割）。詰み確定に見えて狙える状況を意図的に作っている
- 配布スケッチは時空間先読みで生存＋±1 列のタダ取りまで（岩には当たらないがノルマ壁で止まる）
- ランキングは localStorage に名前つきで保存（名前は `#define PLAYER_NAME`）

### Snake VS（対戦アルゴリズムの練習）
- 16×16 の盤面で 2 匹が**毎ティック 1 マス成長**し、壁・岩・どちらかの体に触れたら死亡。
  生き残ったほうがラウンド勝ち。頭が同じマスに入る／頭を入れ替える動きは両者死亡＝引き分け
- **vs CPU（1台）**: CPU 5 段ラダー（ランダム → 貪欲 → BFS 最大空間 → **ボロノイ** →
  ボロノイ＋先読み）を 3 本勝負（2 本先取）で勝ち上がる。ランキングは撃破した最高レベル
- **2P 対戦（2台）**: UIAPduino 2 台で直接対戦。**5 本勝負**で引き分けも 1 本として数え、
  勝ち数が多いほうが勝ち（同数なら試合も引き分け）。ランキングは**連勝記録**
  （負けても引き分けても 0 に戻るので、自然に勝ち抜き戦になる）
- **相手の体は「相手の頭の軌跡」**。縮まないので、頭の座標 2 バイトを送るだけで
  デバイス側が相手の体を完全に復元できる（盤面全体を送る必要がない）
- スタート位置は **180° 回転対称の 6 パターン**からラウンドごとにランダム。
  どのパターンでも位置の有利不利が生じない（開始時の陣地が 115 対 115 で一致することを実測）
- **ロックステップ進行** ? 相手の `CMD_DIR` を待ってから次のティックへ進むので、
  USB の遅延や計算時間では勝敗が決まらない（2 秒タイムアウト・3 回連続で反則負け）
- 開始時に「**3・2・1・スタート**」のカウントダウン。この時間で準備通信（RESET → 岩 → START）を
  済ませるので、待ち時間がそのまま演出になる。2P では 2 台ぶんの準備をこの窓が吸収する
- **陣地（ボロノイ図）の可視化トグル** ? どちらが先に到達できるかを色分け表示。
  観客に優勢が一目で伝わり、挑戦者には CPU Lv4 が何を最大化しているかが見える
- 効果音（WebAudio で合成・音源ファイル不要）とミュートトグル
- `SnakeVSHID` クラス（`SnakeVSHID.h`）に通信をカプセル化

### Maze Solver（迷路探索アルゴリズムの練習）
- Web ページが生成した迷路を UIAPduino が **WebHID 経由**でリアルタイムに探索するゲーム
- `maze.sense(x, y)` / `maze.moveTo(x, y)` の 2 関数だけでアルゴリズムを実装できる
- スケッチに実装済みのアルゴリズム:
  - **右手法**（Wall Follower）
  - **DFS**（深さ優先探索）
  - **Greedy DFS**（マンハッタン距離でゴール方向を優先する DFS）
  - **BFS**（幅優先探索・最短経路保証）
- WebHID 通信の詳細を `MazeHID` クラス（`MazeHID.h`）に分離し、C++ クラス設計の練習も兼ねる
- Web 側でも BFS による **回答表示**（ゴールまでの最短経路をキャンバス上に緑表示）が可能

### 全ページ共通
- スケッチソースビューア（シンタックスハイライト・コピー・**ZIPダウンロード**・GitHub リンク）
  - 「ZIPダウンロード」ボタンで全ファイルを `スケッチ名/スケッチ名.ino` 構成の ZIP として取得。Arduino IDE でそのまま開ける
- WebHID 接続 / 切断（USB 抜き差しも `navigator.hid` レベルで自動検知）
- Feature Report サイズをデバイスの HID ディスクリプタから自動検出（スケッチ切り替えに対応）
- ログパネル（TX / RX / SYS）

---

## 必要なもの

### ハードウェア
- **UIAPduino** (HID ProMicro CH32V003) ? Board Version V1.4 以降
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
  | URB Lab（SD 版） | **v1.2.15 以降** | SDmin のランダムアクセス API と v1.2.7 の ADC ピン修正。v1.2.14 まではピン 11（PD1）が IO として働かない |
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

---

## 変更履歴

### 2026-11-10 (5)

**HID Console / HID Graph ? 「Arduino の hid.Print()」を「UIAPduino の hid.Print()」に直した**

- `hid.Print()` は Arduino の標準の機能ではなく、スケッチのフォルダに入れている `Hid` クラス（`Hid.h` / `Hid.cpp`）の機能で、UIAPduino の上で動く。
  「Arduino の」と書くと、Arduino が標準で持っている機能のように読めてしまうため
- 直したのは、トップページの 2 枚のカード、README の各ページの機能の 2 か所、2 つのページの説明文（`<meta name="description">`）
- `hid-console.html` の「Arduino スケッチの hid.Print()」は、「Arduino IDE で書くスケッチの」と読めて間違いとは言えないので、そのままにした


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

[[Home]] > [[SoundFont 2 形式|Format]]

# SoundFont 2 形式

SoundFont 2 (拡張子 .sf2) ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_SoundFont で読みたい人は「レベル 3」から読んでください。
IO_SoundFont での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | SoundFont を使ったことがある人 | SoundFont とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | チャンクの見分け方と、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | チャンク ID の全一覧と表の検算、pdta のレコード、たどり方、ジェネレータとモジュレータのソースの全一覧、既定のモジュレータ、特別な値 |
| 4. 実務 | 実際のファイルを扱う人 | 読み方、版の違い、仕様書の誤植、FluidSynth の癖、落とし穴、安全、CVE、道具、うんちく |

例に使う `test.sf2` は、プリセット "Piano" → インストゥルメント "Piano" → サンプル "Sine" (正弦波 64 サンプル) の 1 本道だけを仕様どおりに合成した 672 バイトのファイルです。

# レベル 1: 入門

## SoundFont とは

SoundFont は、楽器の音 (録音した波形) と、それをどう鳴らすか (音の高さ・音量の変化・鍵盤の範囲など) をまとめて入れる形式です。
MIDI の演奏データ (SMF、[IO_MIDI の Format](https://github.com/yoya/IO_MIDI/wiki/Format)) を鳴らすソフトウェア音源 (FluidSynth など) が、音色の素材として読み込みます。

E-mu Systems と Creative Technology が作りました。1.0 は Creative のサウンドカード AWE32 (E-mu の EMU8000 チップ) とともに出て、2.0 で仕様が公開されました。今使われているのは 2.01 と、24 ビットのサンプルに対応した 2.04 です。

## 全体の形

SoundFont 2 は RIFF 形式です (WAV と同じコンテナ。[IO_WAV の Format](https://github.com/yoya/IO_WAV/wiki/Format))。RIFF の中に 3 つの LIST があります。

![SoundFont 2 ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_SoundFont/images/sf2-overview.svg)

1. INFO: 版、対象の音源、バンクの名前、作者などの文字情報。
2. sdta: 全部のサンプル (波形) を 1 本につなげたもの。
3. pdta: 音色の組み立て。どの波形を、どの鍵盤の範囲で、どんなパラメータで鳴らすかを、9 つの表 (サブチャンク) で表します。

音色は 2 段の組み立てです。

- プリセット: MIDI のバンクとプログラム番号で選ぶ、外から見える音色。いくつかのインストゥルメントを組み合わせます。
- インストゥルメント: 鍵盤の範囲などで分けた「ゾーン」ごとに、サンプルとパラメータを決めたもの。

# レベル 2: 基礎

## チャンクの見分け方

どのチャンクも「4 文字の ID」「4 バイトの大きさ」「中身」の順です。大きさには 8 バイトのヘッダを含みません。
`RIFF` と `LIST` は、中身の先頭 4 バイトが種類 (`sfbk`, `INFO`, `sdta`, `pdta`) です。

| LIST | サブチャンク | 中身 |
|---|---|---|
| INFO | `ifil` (必須) | SoundFont の版 (2 バイトずつの major, minor) |
| | `isng` (必須) | 対象の音源 (例 `EMU8000`) |
| | `INAM` (必須) | バンクの名前 |
| | `irom`, `iver` | ROM の名前と版 |
| | `ICRD`, `IENG`, `IPRD`, `ICOP`, `ICMT`, `ISFT` | 作成日、作者、製品、著作権、コメント、作ったツール |
| sdta | `smpl` | 16 ビットのサンプル |
| | `sm24` (2.04) | 24 ビットにするための下位 8 ビット |
| pdta | `phdr` `pbag` `pmod` `pgen` | プリセットの層 |
| | `inst` `ibag` `imod` `igen` | インストゥルメントの層 |
| | `shdr` | サンプルの見出し (位置、ループ、周波数など) |

3 つの LIST の順番と、pdta の中の 9 つのサブチャンクの順番は決まっています。

## 数はリトルエンディアン

2 バイトや 4 バイトの数は、下の桁のバイトが先に来ます (リトルエンディアン)。たとえば `22 56 00 00` は 0x5622 = 22050 です。

## 実際のバイト列

`test.sf2` を `xxd` で見ると、先頭はこうなっています。

```
00000000: 5249 4646 9802 0000 7366 626b 4c49 5354  RIFF....sfbkLIST
00000010: 3200 0000 494e 464f 6966 696c 0400 0000  2...INFOifil....
00000020: 0200 0100 6973 6e67 0800 0000 454d 5538  ....isng....EMU8
00000030: 3030 3000 494e 414d 0a00 0000 5465 7374  000.INAM....Test
00000040: 2042 616e 6b00 4c49 5354 e800 0000 7364   Bank.LIST....sd
00000050: 7461 736d 706c dc00 0000 0000 f50b 1816  tasmpl..........
```

- 0 バイト目の `RIFF` の大きさ `98 02 00 00` (664) は、ファイル全体 (672) から 8 を引いたもの。続く `sfbk` が種類です。
- 12 バイト目から `LIST` (大きさ 50) の `INFO`。`ifil` の `02 00 01 00` は版 2.01 です。
- 文字列は NUL (`00`) で終わり、長さは偶数です (`EMU8000` + NUL で 8 バイト、`Test Bank` + NUL で 10 バイト)。
- 70 (0x46) バイト目から `LIST` の `sdta`、82 (0x52) バイト目から `smpl` (大きさ 220 = 110 サンプル)。`00 00`, `f5 0b`, `18 16` … が波形です。

pdta はファイルの後半 (310 バイト目から) です。`phdr` の最初のレコードは次のとおりです。

```
00000140: 7461 7068 6472 4c00 0000 5069 616e 6f00  taphdrL...Piano.
00000150: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000160: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000170: 454f 5000 0000 0000 0000 0000 0000 0000  EOP.............
```

20 バイトの名前 `Piano` (残りは NUL で埋める) の後に、番号・バンクなど 18 バイトが続き、0x170 から次のレコード `EOP` (終端のレコード) です。

## IO_SoundFont で見る

`sample/sfdump.php` は、サブチャンクごとに中身を表示します ([[サンプル一覧|Samples]])。

```
% php sample/sfdump.php test.sf2
RIFF=>sfbk
  LIST=>INFO
    ifil: (size:4)
      sfVersion: 2.01
    isng: (size:8)
      sfEngine: EMU8000
    INAM: (size:10)
      sfName: Test Bank
  LIST=>sdta
    smpl: (size:220)
      Samples/2: 110 (16bit Samples)
  LIST=>pdta
    phdr: (size:76)
  [0]  PresetName: Piano  Preset: 0  Bank: 0  PresetBagNdx: 0  Library: 0  Genre: 0  MorphologyGenre: 0
  [1]  PresetName: EOP  Preset: 0  Bank: 0  PresetBagNdx: 1  Library: 0  Genre: 0  MorphologyGenre: 0
(以下略)
```

# レベル 3: 詳細

## チャンク ID の全一覧

SoundFont 2.04 で決まっているチャンクは、外側の 4 つ、INFO の 11、sdta の 2、pdta の 9 の計 26 です。RIFF の多くの形式と違い、INFO の中の知らないチャンクは無視してよいのに、それ以外の場所の知らないチャンクは構造の誤り (structural error) として扱う決まりです。

| ID | 場所 | 必須 | 中身と決まり | IO_SoundFont |
|---|---|---|---|---|
| `RIFF` `sfbk` | 先頭 | 必須 | ファイル全体 | 読む |
| `LIST` `INFO` | 1 番目 | 必須 | 文字情報 | 順番で読む (ID は確かめない) |
| `LIST` `sdta` | 2 番目 | 必須 | サンプル | 同上 |
| `LIST` `pdta` | 3 番目 | 必須 | 音色の組み立て (hydra) | 同上 |
| `ifil` | INFO | 必須 | 版。WORD 2 つ (major, minor)。常に 4 バイト。無いか 4 バイトでなければ読み込みを拒否 | 解釈する |
| `isng` | INFO | 必須 | 対象の音源。256 バイト以下。無い・終端が無い・知らない値なら `EMU8000` とみなす | 解釈する |
| `INAM` | INFO | 必須 | バンクの名前。256 バイト以下 | 解釈する |
| `irom` | INFO | 任意 | ROM の名前 (例 `1MGM`)。ROM のサンプルを使うなら `iver` とともに必須 | 生のまま |
| `iver` | INFO | 任意 | ROM の版。WORD 2 つ | 生のまま |
| `ICRD` | INFO | 任意 | 作成日。慣習は `May 1, 1995` のような英語の「月 日, 年」で 32 バイト以内 | 生のまま |
| `IENG` | INFO | 任意 | 音を作った人 | 解釈する |
| `IPRD` | INFO | 任意 | 対象の製品 (例 `SBAWE32`) | 生のまま |
| `ICOP` | INFO | 任意 | 著作権 | 解釈する |
| `ICMT` | INFO | 任意 | コメント。これだけ 65536 バイト以下 | 解釈する |
| `ISFT` | INFO | 任意 | 作ったツールと最後に直したツールを `:` でつないだもの (例 `Preditor 2.00a:Preditor 2.00a`) | 解釈する |
| `smpl` | sdta | 任意 | 16 ビット符号付きリトルエンディアンのサンプル | 解釈する |
| `sm24` | sdta | 任意 (2.04) | 各サンプルの下位 8 ビット | 生のまま |
| `phdr` | pdta | 必須 | プリセット (38 バイト × (数 + 1)) | 解釈する |
| `pbag` | pdta | 必須 | プリセットのゾーン (4 バイト) | 解釈する |
| `pmod` | pdta | 必須 | プリセットのモジュレータ (10 バイト) | 解釈する |
| `pgen` | pdta | 必須 | プリセットのジェネレータ (4 バイト) | 解釈する |
| `inst` | pdta | 必須 | インストゥルメント (22 バイト) | 解釈する |
| `ibag` | pdta | 必須 | インストゥルメントのゾーン (4 バイト) | 解釈する |
| `imod` | pdta | 必須 | インストゥルメントのモジュレータ (10 バイト) | 解釈する |
| `igen` | pdta | 必須 | インストゥルメントのジェネレータ (4 バイト) | 解釈する |
| `shdr` | pdta | 必須 | サンプルの見出し (46 バイト) | 解釈する |

INFO の文字列は、0 の終端を 1 つか 2 つ付けて全体を偶数バイトにします (`EMU8000` なら 7 文字 + 0 で 8 バイト、`General MIDI` なら 12 文字 + 0 + 0 で 14 バイト)。大文字小文字は区別します。

### 表の大きさの検算

pdta の表は、終端のレコードの開始番号から次の表の大きさが決まります。仕様はこの冗長さを使って壊れたファイルを見つけるよう求めています。

| 確かめること | 合わなければ |
|---|---|
| `phdr` の大きさが 38 の倍数で、レコードが 2 つ以上 | 拒否 |
| `pbag` の大きさ = 4 × 終端の `wPresetBagNdx` + 4 | 拒否 |
| `pgen` の大きさ = 4 × 終端ゾーンの `wGenNdx` + 4、`pmod` = 10 × `wModNdx` + 10 | 拒否 |
| `inst` が 22 の倍数で 2 つ以上、`ibag` = 4 × 終端の `wInstBagNdx` + 4 | 拒否 |
| `shdr` が 46 の倍数 | 拒否 |
| 開始番号が単調に増える | 拒否 |
| `instrument` の値が終端のインストゥルメント以上、`sampleID` が終端のサンプル以上 | 拒否 |
| ROM のサンプル (種類に 0x8000) があるのに有効な `irom` が無い | 拒否 |

`tests/data/bank.sf2` では、`phdr` が 114 バイト (= 38 × 3) で終端の `PresetBagNdx` が 3、`pbag` が 16 バイト (= 4 × 3 + 4) です。

## pdta のレコード

pdta のサブチャンクは、決まった大きさのレコードの配列です。どの表も、最後に終端のレコードが 1 つ付きます (`EOP`, `EOI`, `EOS` や、値がすべて 0 のレコード)。

| サブチャンク | 1 レコードの大きさ | 中身 | IO_SoundFont のキー |
|---|---|---|---|
| `phdr` | 38 | 名前 (20)、プログラム番号 (2)、バンク (2)、pbag の開始番号 (2)、予約 4 × 3 | `PresetName`, `Preset`, `Bank`, `PresetBagNdx`, `Library`, `Genre`, `MorphologyGenre` |
| `pbag` / `ibag` | 4 | ジェネレータの開始番号 (2)、モジュレータの開始番号 (2) | `GenNdx`, `ModNdx` |
| `pmod` / `imod` | 10 | ソース (2)、行き先 (2)、量 (2, 符号付き)、量のソース (2)、変換 (2) | `sfModSrcOper`, `sfModDestOper`, `modAmount`, `sfModAmtSrcOper`, `sfModTransOper` |
| `pgen` / `igen` | 4 | ジェネレータの番号 (2)、値 (2) | `sfGenOper`, `Amount` (範囲なら `Lo`, `Hi`) |
| `inst` | 22 | 名前 (20)、ibag の開始番号 (2) | `InstName`, `InstBagNdx` |
| `shdr` | 46 | 下の図 | `SampleName` ほか |

## プリセットからサンプルまでのたどり方

レコードどうしは番号 (インデックス) でつながっています。「このレコードの開始番号」から「次のレコードの開始番号 − 1」までが、そのレコードの範囲です (終端のレコードがあるので、最後のレコードにも「次」があります)。

![プリセットからサンプルまでのたどり方](https://raw.githubusercontent.com/wiki/yoya/IO_SoundFont/images/sf2-hierarchy.svg)

1. `phdr` のプリセットから、`pbag` のゾーンの範囲を得ます。
2. 各ゾーンの `pgen` の範囲のジェネレータを読みます。最後のジェネレータが `instrument` (41) なら、その値が `inst` の番号です。
3. `inst` から `ibag` のゾーンの範囲を得て、各ゾーンの `igen` を読みます。最後のジェネレータが `sampleID` (53) なら、その値が `shdr` の番号です。
4. `shdr` の開始・終わりの位置で、`smpl` の波形を切り出します。

最後のジェネレータが `instrument` / `sampleID` でない最初のゾーンは、「グローバルゾーン」で、ほかのゾーン全部に効く既定値です。

IO_SoundFont の `analyze()` は、各レコードに範囲の終わり (`_PresetBagNdxEnd`, `_GenNdxEnd`, `_ModNdxEnd`, `_InstBagNdxEnd`) を付けます。`tree()` (`sample/sftree.php`) はこの順にたどって表示します。

```
% php sample/sftree.php test.sf2
Bank: idx:0
  Preset: idx:0 name:'Piano' bag:0=>0
    presetBag: ndx:0
      Gen: idx:0 
        genOper:41(instrument) Amount:0
          name:'Piano' bagNdx: 0=>0
            InstBag: idx:0
              Gen: idx:0 
                genOper:43(keyRange) Lo:0 Hi:127
              Gen: idx:1 
                genOper:53(sampleID) Amount:0
                name:'Sine' start:0 loop:16=>48 end:64 sampleRate:22050 originalPitch:60 pitchCorrection:0 link:0 type:1(monoSample)
      Mod: idx:0 
        Type:0 P:0 D:0 CC:1 Index:91 DestOper:16(reverbEffectsSend) Amount:200 AmtSrcOper:Type:0 P:0 D:0 CC:0 Index:0(No Controller) TransOper:0
```

## ジェネレータ

ジェネレータは「番号と値」の組で、音の鳴らし方のパラメータを表します。よく使うものは次のとおりです (全部は下の「ジェネレータの全一覧」)。

| 番号 | 名前 | 内容 |
|---|---|---|
| 8 | initialFilterFc | ローパスフィルタの周波数 |
| 17 | pan | 左右の位置 |
| 33〜38 | delayVolEnv 〜 releaseVolEnv | 音量のエンベロープ (遅れ・立ち上がり・保持・減衰・持続・余韻) |
| 41 | instrument | 使うインストゥルメント (プリセットの層だけ) |
| 43 | keyRange | 鍵盤の範囲 (下位バイト Lo、上位バイト Hi) |
| 44 | velRange | ベロシティの範囲 |
| 48 | initialAttenuation | 音量を下げる量 |
| 51 / 52 | coarseTune / fineTune | 半音単位 / セント単位の音程の調整 |
| 53 | sampleID | 使うサンプル (インストゥルメントの層だけ) |
| 54 | sampleModes | ループの仕方 (0 ループしない、1 ループし続ける、3 鍵盤を離すまでループ) |
| 58 | overridingRootKey | 元の音程を上書きする |

- 値は 2 バイトで、多くは符号付きです。範囲 (43, 44) は 2 つの 1 バイトに分けます。
- 時間は「タイムセント」、音量は「センチベル」のような対数の単位です。
- プリセットの層の値は、インストゥルメントの層の値に足し合わせます。サンプルの位置など、インストゥルメントの層でしか使えないジェネレータもあります。
- `keyRange` があるときはゾーンの最初、`instrument` / `sampleID` は最後に置きます。

### ジェネレータの全一覧

番号は 0〜60 の 61 個で、そのうち 9 個 (14, 18, 19, 20, 42, 49, 55, 59, 60) は未使用・予約です。仕様 8.1.3 の表から、単位・範囲・既定値を写しています。種類は、索引 (Index)、範囲 (Range)、置き換え (Substitution)、サンプル (Sample)、値 (Value) の 5 つです。「I」はインストゥルメントの層でだけ使えるもの、「N」は発音中に変えても効かない (non-real-time) ものです。

![ジェネレータ番号の地図](https://raw.githubusercontent.com/wiki/yoya/IO_SoundFont/images/sf2-generators.svg)

| 番号 | 名前 | 種類 | 単位 | 範囲 | 既定値 | 内容 |
|---|---|---|---|---|---|---|
| 0 | startAddrsOffset | サンプル, I | サンプル | 0〜 | 0 | 再生開始位置を `Start` からずらす |
| 1 | endAddrsOffset | サンプル, I | サンプル | 〜0 | 0 | 終わりの位置をずらす |
| 2 | startloopAddrsOffset | サンプル, I | サンプル | | 0 | ループ開始をずらす |
| 3 | endloopAddrsOffset | サンプル, I | サンプル | | 0 | ループ終わりをずらす |
| 4 | startAddrsCoarseOffset | サンプル, I | 32768 サンプル | 0〜 | 0 | 0 番に 32768 倍で足す |
| 5 | modLfoToPitch | 値 | セント (振れ幅) | -12000〜12000 | 0 | モジュレーション LFO で音程を揺らす量 |
| 6 | vibLfoToPitch | 値 | セント | -12000〜12000 | 0 | ビブラート LFO で音程を揺らす量 |
| 7 | modEnvToPitch | 値 | セント | -12000〜12000 | 0 | モジュレーション EG で音程を動かす量 |
| 8 | initialFilterFc | 値 | 絶対セント | 1500〜13500 (20 Hz〜20 kHz) | 13500 (開放) | ローパスフィルタのカットオフ |
| 9 | initialFilterQ | 値 | cB | 0〜960 | 0 | フィルタのレゾナンス |
| 10 | modLfoToFilterFc | 値 | セント | -12000〜12000 | 0 | モジュレーション LFO でカットオフを動かす |
| 11 | modEnvToFilterFc | 値 | セント | -12000〜12000 | 0 | モジュレーション EG でカットオフを動かす |
| 12 | endAddrsCoarseOffset | サンプル, I | 32768 サンプル | 〜0 | 0 | 1 番に 32768 倍で足す |
| 13 | modLfoToVolume | 値 | cB | -960〜960 | 0 | モジュレーション LFO で音量を揺らす (トレモロ) |
| 14 | unused1 | | | | | 未使用。あれば無視 |
| 15 | chorusEffectsSend | 値 | 0.1% | 0〜1000 | 0 | コーラスへ送る量 |
| 16 | reverbEffectsSend | 値 | 0.1% | 0〜1000 | 0 | リバーブへ送る量 |
| 17 | pan | 値 | 0.1% | -500 (左)〜500 (右) | 0 (中央) | 左右の位置 |
| 18〜20 | unused2〜unused4 | | | | | 未使用 |
| 21 | delayModLFO | 値 | タイムセント | -12000〜5000 | -12000 | モジュレーション LFO が動き出すまでの時間 |
| 22 | freqModLFO | 値 | 絶対セント | -16000〜4500 | 0 (8.176 Hz) | モジュレーション LFO の周波数 |
| 23 | delayVibLFO | 値 | タイムセント | -12000〜5000 | -12000 | ビブラート LFO の遅れ |
| 24 | freqVibLFO | 値 | 絶対セント | -16000〜4500 | 0 (8.176 Hz) | ビブラート LFO の周波数 |
| 25 | delayModEnv | 値 | タイムセント | -12000〜5000 | -12000 | モジュレーション EG の遅れ |
| 26 | attackModEnv | 値 | タイムセント | -12000〜8000 | -12000 | 立ち上がり |
| 27 | holdModEnv | 値 | タイムセント | -12000〜5000 | -12000 | 頂点を保つ時間 |
| 28 | decayModEnv | 値 | タイムセント | -12000〜8000 | -12000 | 減衰 |
| 29 | sustainModEnv | 値 | -0.1% | 0〜1000 | 0 | 持続の高さ (頂点からの下げ幅) |
| 30 | releaseModEnv | 値 | タイムセント | -12000〜8000 | -12000 | 余韻 |
| 31 | keynumToModEnvHold | 値 | タイムセント/鍵 | -1200〜1200 | 0 | 鍵盤の位置で保持時間を変える |
| 32 | keynumToModEnvDecay | 値 | タイムセント/鍵 | -1200〜1200 | 0 | 鍵盤の位置で減衰時間を変える |
| 33 | delayVolEnv | 値 | タイムセント | -12000〜5000 | -12000 | 音量 EG の遅れ |
| 34 | attackVolEnv | 値 | タイムセント | -12000〜8000 | -12000 | 立ち上がり |
| 35 | holdVolEnv | 値 | タイムセント | -12000〜5000 | -12000 | 保持 |
| 36 | decayVolEnv | 値 | タイムセント | -12000〜8000 | -12000 | 減衰 |
| 37 | sustainVolEnv | 値 | cB (減衰量) | 0〜1440 | 0 | 持続の音量 (頂点からの下げ幅) |
| 38 | releaseVolEnv | 値 | タイムセント | -12000〜8000 | -12000 | 余韻 |
| 39 | keynumToVolEnvHold | 値 | タイムセント/鍵 | -1200〜1200 | 0 | 鍵盤の位置で保持時間を変える |
| 40 | keynumToVolEnvDecay | 値 | タイムセント/鍵 | -1200〜1200 | 0 | 鍵盤の位置で減衰時間を変える |
| 41 | instrument | 索引 | | | | 使うインストゥルメント。プリセットのゾーンの最後 |
| 42 | reserved1 | | | | | 予約 |
| 43 | keyRange | 範囲, N | ノート番号 | 0〜127 | 0-127 | ゾーンが有効な鍵盤の範囲。ゾーンの最初 |
| 44 | velRange | 範囲, N | ベロシティ | 0〜127 | 0-127 | ゾーンが有効なベロシティの範囲。keyRange の次 |
| 45 | startloopAddrsCoarseOffset | サンプル, I | 32768 サンプル | | 0 | 2 番に 32768 倍で足す |
| 46 | keynum | 置き換え, I, N | ノート番号 | 0〜127 | -1 (なし) | ノート番号をこの値とみなす |
| 47 | velocity | 置き換え, I, N | ベロシティ | 1〜127 | -1 (なし) | ベロシティをこの値とみなす |
| 48 | initialAttenuation | 値 | cB | 0〜1440 | 0 | 音量を下げる量 |
| 49 | reserved2 | | | | | 予約 |
| 50 | endloopAddrsCoarseOffset | サンプル, I | 32768 サンプル | | 0 | 3 番に 32768 倍で足す |
| 51 | coarseTune | 値 | 半音 | -120〜120 | 0 | 音程を半音単位で |
| 52 | fineTune | 値 | セント | -99〜99 | 0 | 音程をセント単位で |
| 53 | sampleID | 索引 | | | | 使うサンプル。インストゥルメントのゾーンの最後 |
| 54 | sampleModes | サンプル, I, N | ビットフラグ | | 0 | 下位 2 ビット: 0 ループなし、1 ループし続ける、2 未使用 (ループなしとみなす)、3 鍵を離すまでループして残りを鳴らす |
| 55 | reserved3 | | | | | 予約 |
| 56 | scaleTuning | 値, N | セント/鍵 | 0〜1200 | 100 | 1 鍵あたりの音程の差。0 なら鍵盤で音程が変わらない |
| 57 | exclusiveClass | サンプル, I, N | 番号 | 1〜127 | 0 (なし) | 同じ番号の音を鳴らすと、鳴っている音を素早く止める (ハイハットの開閉など)。範囲はプリセット全体 |
| 58 | overridingRootKey | サンプル, I, N | ノート番号 | 0〜127 | -1 (なし) | `shdr` の元の音程の代わりに使う |
| 59 | unused5 | | | | | 未使用 |
| 60 | endOper | | | | | 未使用。一覧の終わりを示す名前 |

単位は対数です。

- タイムセント: 秒数 t を `1200 × log2(t)` で表したもの。0 が 1 秒、-12000 は約 1 ミリ秒。仕様の例では 10 ミリ秒が -7973 です。遅れの欄では -32768 を「遅れなし」として使う慣習があります。
- センチベル (cB): 0.1 dB。960 cB が 96 dB。
- 絶対セント: 8.176 Hz (ノート番号 0 の C) を 0 として、1200 で 1 オクターブ。13500 が約 20 kHz。

プリセットの層の値は、インストゥルメントの層の値に足す相対値です。インストゥルメントの層の値は既定値を置き換える絶対値です。同じゾーンに同じ番号のジェネレータが 2 つあると、前のものを無視します。

## モジュレータ

モジュレータは「どのコントローラ (ソース) が、どのジェネレータ (行き先) を、どれだけ (量) 動かすか」です。ソースは 16 ビットに詰めてあります。

| ビット | 内容 | IO_SoundFont のキー |
|---|---|---|
| 0〜6 | 番号。CC が 0 なら 0 なし、2 ベロシティ、3 ノート番号、13 チャンネル・プレッシャー、14 ピッチホイールなど。CC が 1 なら MIDI のコントロールチェンジ番号 | `Index` |
| 7 | CC: 1 なら MIDI のコントロールチェンジ | `CC` |
| 8 | D: 向き (0 で値が増えると増える) | `D` |
| 9 | P: 極性 (0 で片側、1 で両側) | `P` |
| 10〜15 | カーブの種類 (0 直線、1 凹、2 凸、3 スイッチ) | `Type` |

`test.sf2` の `pmod` のソース `db 00` (0x00db) は、CC = 1、番号 0x5b = 91 (リバーブの深さのコントロールチェンジ) です。行き先 16 は reverbEffectsSend、量は 200 です。

![モジュレータのソースの 16 ビット](https://raw.githubusercontent.com/wiki/yoya/IO_SoundFont/images/sf2-modsource.svg)

### ソースの番号の全一覧

CC が 0 のとき (General Controller パレット) に使える番号は次の 8 つだけです。それ以外は予約で、その値を見たらモジュレータごと無視します。

| 番号 | 名前 | 内容 |
|---|---|---|
| 0 | No Controller | ソースなし。出力は 1 として扱う。モジュレータを止める手段ではない |
| 2 | Note-On Velocity | ノートオンのベロシティ |
| 3 | Note-On Key Number | ノートオンのノート番号 |
| 10 | Poly Pressure | ポリフォニック・キー・プレッシャー |
| 13 | Channel Pressure | チャンネル・プレッシャー |
| 14 | Pitch Wheel | ピッチベンド |
| 16 | Pitch Wheel Sensitivity | RPN 0 のピッチベンド・センシティビティ |
| 127 | Link | ほかのモジュレータの出力。量のソース (`sfModAmtSrcOper`) には使えない |

CC が 1 のとき (MIDI Controller パレット) は、番号が MIDI のコントロールチェンジ番号です。ただし 0 (バンクセレクト)、6 (データエントリー)、32、38、98〜101 (NRPN・RPN)、120〜127 (チャンネルモード) は使えず、33〜63 は 1〜31 の LSB のために空けておきます。これらを見たらモジュレータごと無視します。

カーブの種類は 0 直線、1 凹 (concave)、2 凸 (convex)、3 スイッチ (中央で最小から最大に切り替わる) の 4 つです。ビット 11〜15 のどれかが 1 ならモジュレータを無視します。

### 行き先、量、変換

- `sfModDestOper` はジェネレータの番号です。最上位ビットが 1 なら、残りの 15 ビットは同じゾーンの最初のモジュレータから数えたモジュレータの番号で、その出力をそのモジュレータのソースにつなぎます (linked modulator)。範囲外を指すリンクと、輪になったリンクは無視します。
- `modAmount` は符号付き 16 ビットです。
- `sfModTransOper` は 0 (直線) と 2 (絶対値) の 2 つだけが定義されています。
- ソース、行き先、量のソースの 3 つが同じモジュレータが 1 つのゾーンに 2 つあると、前のものを無視します。
- `imod` のモジュレータは同じ組の既定のモジュレータを置き換え、`pmod` のモジュレータは足し合わせます。2.00 ではモジュレータが未定義で、`pmod` と `imod` は 0 が 10 バイト (終端だけ) でした。

### 既定のモジュレータ

インストゥルメントの層には、ファイルに書かなくても次の 10 個のモジュレータがあるものとして扱います。止めるには、同じソース・行き先・量のソースのモジュレータを明示的に書いて (量を 0 にするなど) 置き換えるか打ち消します。

| 節 | ソース | 内容 | 行き先 | 量 |
|---|---|---|---|---|
| 8.4.1 | 0x0502 (凹, 減る向き, ベロシティ) | ベロシティで音量を下げる | 48 initialAttenuation | 960 cB |
| 8.4.2 | 0x0102 (直線, 減る向き, ベロシティ) | ベロシティでフィルタを閉じる | 8 initialFilterFc | -2400 セント |
| 8.4.3 | 0x000D (チャンネル・プレッシャー) | ビブラートの深さ | 6 vibLfoToPitch | 50 セント |
| 8.4.4 | 0x0081 (CC 1 モジュレーション) | ビブラートの深さ | 6 vibLfoToPitch | 50 セント |
| 8.4.5 | 0x0582 (凹, 減る向き, CC 7 ボリューム) | 音量 | 48 initialAttenuation | 960 cB |
| 8.4.6 | 0x028A (直線, 両極, CC 10 パン) | 左右の位置 | 17 pan (本文の表記は下の「誤植」を参照) | 1000 (0.1%) |
| 8.4.7 | 0x058B (凹, 減る向き, CC 11 エクスプレッション) | 音量 | 48 initialAttenuation | 960 cB |
| 8.4.8 | 0x00DB (CC 91) | リバーブ | 16 reverbEffectsSend | 200 (0.1%) |
| 8.4.9 | 0x00DD (CC 93) | コーラス | 15 chorusEffectsSend | 200 (0.1%) |
| 8.4.10 | 0x020E (両極, ピッチホイール)、量のソース 0x0010 (センシティビティ) | ピッチベンド | 音程 (本文は "Initial Pitch") | 12700 セント |

上の `test.sf2` の `pmod` (ソース 0x00DB、行き先 16、量 200) は、8.4.8 と同じ組です。`tests/data/bank.sf2` の `pmod` の 2 つ目は、ソース 0x0502 (8.4.1 と同じ) で変換を 2 (絶対値) にしたものです。

## サンプルの見出し (shdr)

![shdr のレコードのバイト配置](https://raw.githubusercontent.com/wiki/yoya/IO_SoundFont/images/sf2-shdr.svg)

| 位置 | 大きさ | 内容 | IO_SoundFont のキー |
|---|---|---|---|
| 0 | 20 | 名前 | `SampleName` |
| 20 | 4 | 開始 (smpl の先頭からのサンプル番号) | `Start` |
| 24 | 4 | 終わり (この番号のサンプルは含まない) | `End` |
| 28 | 4 | ループの開始 | `StartLoop` |
| 32 | 4 | ループの終わり | `EndLoop` |
| 36 | 4 | サンプリング周波数 | `SampleRate` |
| 40 | 1 | 元の音程 (MIDI のノート番号) | `OriginalPitch` |
| 41 | 1 | 音程の補正 (符号付き、セント) | `PitchCorrection` |
| 42 | 2 | ステレオの相手の shdr の番号 | `SampleLink` |
| 44 | 2 | 種類 (1 モノラル、2 右、4 左、8 リンク。ROM なら 0x8000 を足す) | `SampleType` |

`smpl` の中では、各サンプルの後に 0 のサンプルを 46 個以上置くことになっています。ループの前後には 8 サンプル以上の余裕が要ります。

## 特別な値

| 場所 | 値 | 意味 |
|---|---|---|
| 終端のレコードの名前 | `EOP` / `EOI` / `EOS` | プリセット・インストゥルメント・サンプルの表の終わり。`EOP` は任意 ("can optionally")、`EOI` と `EOS` は "should"。ほかの欄は慣習で 0 |
| `pmod` / `imod` / `pgen` / `igen` の終端 | 全部 0 | いつも無視する |
| `wBank` | 128 | GM のドラムセット (慣習) |
| `wPreset`, `wBank` | 0〜127 (バンクは 128 も) 以外 | 鳴らせないが、捨てずに保つ |
| `dwLibrary`, `dwGenre`, `dwMorphology` | 0 | 予約。読んだ値は保ち、新しく作るときは 0 |
| `smpl` の各サンプルの後 | 0 が 46 個以上 | 音程を上げて補間するとき、終わりの先を読んでもよいように置く |
| `dwSampleRate` | 0 | 不正。400 未満と 50000 超は再生できない機器がある |
| `byOriginalPitch` | 255 | 音程の無い音。128〜254 は不正で、不正値と 255 は 60 として扱う |
| `sfSampleType` | 1 / 2 / 4 / 8 | モノラル / 右 / 左 / リンク (リンクは未完成の定義) |
| `sfSampleType` | 0x8000 を足した値 (32769 など) | ROM のサンプル |
| `wSampleLink` | モノラルのとき | 意味なし。慣習で 0 |
| `sfModDestOper` | 最上位ビットが 1 | ほかのモジュレータへのリンク |
| モジュレータのソース | 0 (No Controller) | 出力 1 |
| ジェネレータの遅れ (21, 23, 25, 33) | -32768 | 遅れなし (慣習) |
| `keynum`, `velocity`, `overridingRootKey` | -1 | 使わない (既定値) |
| `exclusiveClass` | 0 | 排他なし |
| `sampleModes` | 2 | 未使用。ループなしとみなす |
| `sm24` の大きさ | `smpl` の半分 (奇数なら + 1) 以外 | `sm24` を無視して 16 ビットで鳴らす。`ifil` が 2.04 未満でも無視 |

サンプルの長さにも下限があります。サンプルは 48 点以上、ループは 32 点以上、ループの前後に 8 点以上で、`Start < StartLoop - 7`、`StartLoop < EndLoop - 31`、`EndLoop < End - 7` を満たすことが求められます。満たさない音は、機器によっては鳴らさなくてよいとされています。ループをきれいにつなぐため、`StartLoop` と `EndLoop` のそれぞれ前後 4 点ずつ (計 8 点) を同じ値にそろえるよう勧めています。

# レベル 4: 実務

## 仕様どおりの読み方

1. `RIFF` と `sfbk` を確かめ、`INFO`, `sdta`, `pdta` の 3 つの LIST をこの順に読みます。
2. `ifil` で版を確かめます。major が 2 でなければ、構造が違うものとして扱います。
3. pdta の 9 つのサブチャンクが、それぞれレコードの大きさの倍数であることを確かめます。
4. 各表の番号が、参照先の表のレコード数を超えないこと、開始番号が単調に増えることを確かめてから、たどります。

IO_SoundFont は LIST を順に `INFO`, `sdta`, `pdta` として入れ、中の ID は確かめません ([[設計|Design]] の「parse」)。

## 版や拡張の違い

| 版 | 違い |
|---|---|
| 2.00 / 2.01 | 16 ビットのサンプル。今あるファイルの多く |
| 2.04 | `sdta` に `sm24` (各サンプルの下位 8 ビット) を足して 24 ビットにできる。読めない音源は `sm24` を無視して 16 ビットで鳴らす |
| SF3 (非公式) | MuseScore などが使う、`smpl` を Ogg Vorbis で圧縮した形。公式の版ではない |

## 仕様書の誤植と食い違い

2.04 の PDF には、本文どうしが食い違う箇所があります。実装は構造体の定義と実際のファイルに合わせています。

- keyRange (43)・velRange (44) の説明 (8.1.2) は「下位バイトが最高、上位バイトが最低」と書いていますが、`rangesType` の構造体は `byLo`, `byHi` の順です。FluidSynth も `range.lo`、`range.hi` の順に読みます。`tests/data/bank.sf2` の `pgen` の keyRange は `2b 00 00 3f` で、1 バイト目 (下位) が Lo = 0、2 バイト目が Hi = 63 です。
- 8.4.1 (ベロシティ → 音量) の説明文は、ソースがベロシティ (index 2) なのに "MIDI key number" と書いています。
- 8.4.6 (CC 10 → パン) は、見出しはパンなのに、行き先を "Initial Attenuation" と書いています。
- 8.4.10 (ピッチホイール) の行き先 "Initial Pitch" は、ジェネレータの一覧にありません。
- 45 番・50 番の説明の例は、自分の名前ではなく `startAddrsCoarseOffset` / `endAddrsCoarseOffset` の名前で書いています。8.1.3 の表は単位を "smpls" としていますが、本文の定義は 32768 サンプル単位です。
- 2.04 の PDF の各ページの下には "SoundFont 2.01 Technical Specification ... Printed 12/10/1996" と残っています。版の歴史では 2.01 は 1997 年 8 月 2 日です。

## 実装による違い (FluidSynth)

FluidSynth の `src/synth/fluid_synth.c` と `src/sfloader/fluid_sffile.c` (2026 年 12 月の master) の扱いです。

- ベロシティ → フィルタの既定のモジュレータ (8.4.2) に、仕様に無い 2 つ目のソース (ベロシティ、スイッチ、増える向き) を付けています。ソースのコメントは、仕様はどちらとも取れるとしたうえで、評価の高い無料の SoundFont "Kingston Piano" がこのモジュレータを増える向きで打ち消そうとしているので、それに合わせたと説明しています。
- パンの既定のモジュレータは行き先を `GEN_PAN`、量を 500 にしています (仕様の表記は行き先 Initial Attenuation、量 1000)。
- ピッチホイールの既定のモジュレータの行き先は `GEN_FINETUNE` です。
- `ifil` の major が 2 未満なら読み込みを拒否し、3 は libsndfile を使ってビルドしたときだけ読みます (SF3)。3 より大きければ拒否します。
- `sm24` は `ifil` の major が 2 以上かつ minor が 4 以上のときだけ読み、大きさが `smpl` の半分 (奇数なら + 1) と違えば警告して無視します。
- サンプルの種類の 0x10 は、MuseScore の Werner Schweer の "sftools" に由来する Ogg Vorbis 圧縮の印 (仕様外の拡張) として扱います。0x8000 (ROM) のサンプルは無視します。

## よくある落とし穴

- 終端のレコード: 表の最後のレコードは本物のプリセットなどではありません。数えるときは 1 つ引きます。
- グローバルゾーン: 最初のゾーンに `instrument` / `sampleID` が無ければ、それは既定値のゾーンです。音を鳴らすゾーンとして扱わないようにします。
- 同じバンク・番号のプリセット: 重なっていることがあります。仕様では `phdr` で先に出てくるものが有効で、後のものも消さずに保つ決まりです。IO_SoundFont の `pdtaMap['phdr']` では後のものだけが残ります。
- ドラム: MIDI のチャンネル 10 (ドラム) は、バンク 128 のプリセットを使うのが慣習です。
- 名前の文字: 20 バイトちょうどの名前は NUL で終わりません。文字コードは ASCII が前提です。
- 奇数長のチャンク: RIFF では奇数長のチャンクの後にパディングの 1 バイトが入ります。SoundFont のチャンクは文字列も表も偶数長になるので普通は現れません。IO_SoundFont はパディングを読み飛ばしてチャンクの `_pad` に持ち、`build()` でそのまま書きます。

## 安全

SoundFont を読むプログラムでは、次の点に気を付けます。

- 番号の範囲: `PresetBagNdx`, `GenNdx`, `instrument`, `sampleID` などが、参照先の表の外を指すことがあります。配列の外を読まないよう確かめます。
- サンプルの位置: `Start`, `End`, ループの位置が `smpl` の大きさを超えたり、開始 > 終わりになったりすることがあります。
- 大きさ: チャンクの大きさがファイルの残りより大きいこと、レコードの大きさの倍数でないことがあります。
- 開始番号の順: バッグなどの開始番号が前のレコードより小さいと、範囲の大きさが負になります。

## 脆弱性の例

上の「安全」の項目は、実際の CVE に当たります。

| CVE | 対象 | 内容 (NVD の記述) |
|---|---|---|
| CVE-2021-21417 | FluidSynth | 不正な SoundFont の読み込みで use-after-free |
| CVE-2026-111123 | FluidSynth 2.6.1 まで | `pmod` / `imod` の行き先 63〜255 を確かめず、ボイスのジェネレータ配列の外に書き込む |
| CVE-2026-111136 | libInstPatch 1.1.7 まで | `pgen` / `igen` のジェネレータ番号の範囲を確かめず、ヒープの外に書き込む |
| CVE-2026-111154 | libTiMidity 0.2.8 まで | `pgen` / `igen` の範囲外の番号で、スタックの外に書き込む |
| CVE-2026-111155 | libTiMidity 0.2.8 まで | `sampleID` と `instrument` の値を確かめずに表の索引に使い、範囲外を読む |

ジェネレータやモジュレータの番号を配列の添字に使う前に、0〜60 (と定義済みの値) に収まるか確かめます。

## 道具

| 道具 | 使い方 |
|---|---|
| `fluidsynth -F out.wav file.sf2 song.mid` | SoundFont で MIDI を鳴らして WAV にする |
| Polyphone | SoundFont を開いて編集する GUI のエディタ |
| `xxd file.sf2 \| head` | 先頭のチャンクをバイト列で見る |
| `php sample/sfdump.php file.sf2` | IO_SoundFont でサブチャンクの中身を出す (`-h` でバイト列も) |
| `php sample/sftree.php file.sf2` | IO_SoundFont でプリセットからサンプルまでの木を出す |
| `php sample/sfextractsample.php file.sf2` | IO_SoundFont で、プリセットが使うサンプルを WAV に書き出す |

## IO_SoundFont でどこまで読めるか

INFO の文字列と版、`smpl` の 16 ビットのサンプル、pdta の 9 つの表を読みます。プリセットからサンプルまでをたどり、サンプルを WAV にし、.sf2 に書き戻せます。
`irom`, `iver`, `sm24` などは解釈しません。そのほかの制限は [[設計|Design]] の「既知の制限」にあります。

## 同じ Piano が二段の索引に登場する

`bank.sf2` のバンク 0・プリセット 0 は Piano です。プリセットの側にはグローバルゾーンと、インストゥルメントを選ぶゾーンがあり、後者の `instrument` ジェネレータが Piano Inst を指します。インストゥルメントの側にはゾーンが 2 つあり、どちらもサンプル SmpA を指します。ゾーンが 2 つあっても、波形が 2 つあるわけではありません。

このテストデータは各波形の後に値 0 のサンプルを 46 個置いています。16 ビットの `smpl` なら 92 バイトです。`shdr` の位置はサンプル単位なので、ファイル上の位置を求めるときは 2 倍します。次の波形の先頭と前の波形の終わりの間をすべて発音区間として数えると、この 0 の区間まで混ざります。

```mermaid
flowchart TD
A["プリセット 0 / バンク 0"] --> B["グローバルゾーンの設定"]
A --> C["instrument → Piano Inst"]
C --> D["インストゥルメントのゾーン 1"]
C --> E["インストゥルメントのゾーン 2"]
D --> F["同じサンプル SmpA"]
E --> F
```

[テストデータ生成コード](https://github.com/yoya/IO_SoundFont/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_SoundFont/blob/master/tests/run.php)

## うんちく

![SoundFont の版の系譜](https://raw.githubusercontent.com/wiki/yoya/IO_SoundFont/images/sf2-history.svg)

- hydra: pdta の 9 つのサブチャンクをまとめて "hydra" と呼びます。仕様は、9 つの頭を持つ神話の怪物 (ヒュドラ) にちなむと書いています。この構造は交換のためのもので、再生にも編集にも最適化していないので、読み込むソフトは自分の形に変換してよいとしています。
- 1.x から 2 へ: 1.0 は Creative Labs の AWE32 (EMU8000 チップ) とともに出た非公開の形式で、1.5 まで上位互換で改良されました。公開の要望に応えて Creative が公開を決め、互換を保てない改良もまとめて 2 にしました。2 で、プリセットの層の値を相対値にし、モジュレータを加えています。
- 版の歴史: 2.00a (1995 年 10 月 18 日、最初の公開草案)、2.00b (1997 年 5 月 2 日、layer / split を zone という用語に変更)、2.01 (1997 年 8 月 2 日、モジュレータと NRPN)、2.04 (2002 年 9 月 10 日、24 ビットのサンプル)。
- AWE32 の名残: 8.4.2 は、旧仕様にあった「音量 EG の立ち上がりが 7 ミリ秒未満のときだけ効く」という条件を外したと書いています。AWE32 互換にしたい音源のモードとして足してもよいとしています。
- 例文: `ICMT` の例は "This space unintentionally left blank." で、`ICMT` の用途を「下品でない (non-scatological) あらゆる用途」と書いています。

## 仕様

- [SoundFont Technical Specification 2.04](https://www.polyphone.io/doc/files/sf_specifications_v2.04.pdf) (E-mu Systems / Creative Technology。Polyphone が公開している写し)
- [SoundFont 2.00 の仕様のテキスト版](https://samples.ffmpeg.org/A-codecs/sf/sf2.txt)
- FluidSynth の [fluid_synth.c](https://github.com/FluidSynth/fluidsynth/blob/master/src/synth/fluid_synth.c)、[fluid_sffile.c](https://github.com/FluidSynth/fluidsynth/blob/master/src/sfloader/fluid_sffile.c)、[sfont.h](https://github.com/FluidSynth/fluidsynth/blob/master/include/fluidsynth/sfont.h)
- NVD: [CVE-2021-21417](https://nvd.nist.gov/vuln/detail/CVE-2021-21417)、[CVE-2026-111123](https://nvd.nist.gov/vuln/detail/CVE-2026-111123)、[CVE-2026-111136](https://nvd.nist.gov/vuln/detail/CVE-2026-111136)、[CVE-2026-111154](https://nvd.nist.gov/vuln/detail/CVE-2026-111154)、[CVE-2026-111155](https://nvd.nist.gov/vuln/detail/CVE-2026-111155)

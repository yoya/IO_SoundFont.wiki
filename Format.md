[[Home]] > [[SoundFont 2 形式|Format]]

# SoundFont 2 形式

SoundFont 2 (拡張子 .sf2) ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_SoundFont で読みたい人は「レベル 3」から読んでください。
IO_SoundFont での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | SoundFont を使ったことがある人 | SoundFont とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | チャンクの見分け方と、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | pdta のレコード、プリセットからサンプルまでのたどり方、ジェネレータ、モジュレータ |
| 4. 実務 | 実際のファイルを扱う人 | 読み方、版の違い、落とし穴、安全、道具 |

例に使う `test.sf2` は、プリセット "Piano" → インストゥルメント "Piano" → サンプル "Sine" (正弦波 64 サンプル) の 1 本道だけを仕様どおりに合成した 672 バイトのファイルです。

# レベル 1: 入門

## SoundFont とは

SoundFont は、楽器の音 (録音した波形) と、それをどう鳴らすか (音の高さ・音量の変化・鍵盤の範囲など) をまとめて入れる形式です。
MIDI の演奏データ (SMF、[IO_MIDI の Format](https://github.com/yoya/IO_MIDI/wiki/Format)) を鳴らすソフトウェア音源 (FluidSynth など) が、音色の素材として読み込みます。

E-mu Systems と Creative Technology が作りました。1.0 は Creative のサウンドカード AWE32 (E-mu の EMU8000 チップ) とともに出て、2.0 で仕様が公開されました。今使われているのは 2.01 と、24 ビットのサンプルに対応した 2.04 です。

## 全体の形

SoundFont 2 は RIFF 形式です (WAV と同じ入れ物。[IO_WAV の Format](https://github.com/yoya/IO_WAV/wiki/Format))。RIFF の中に 3 つの LIST があります。

![SoundFont 2 ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_SoundFont/images/sf2-overview.svg)

1. **INFO**: 版、対象の音源、バンクの名前、作者などの文字情報。
2. **sdta**: 全部のサンプル (波形) を 1 本につなげたもの。
3. **pdta**: 音色の組み立て。どの波形を、どの鍵盤の範囲で、どんなパラメータで鳴らすかを、9 つの表 (サブチャンク) で表します。

音色は 2 段の組み立てです。

- **プリセット**: MIDI のバンクとプログラム番号で選ぶ、外から見える音色。いくつかのインストゥルメントを組み合わせます。
- **インストゥルメント**: 鍵盤の範囲などで分けた「ゾーン」ごとに、サンプルとパラメータを決めたもの。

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

20 バイトの名前 `Piano` (NUL で詰める) の後に、番号・バンクなど 18 バイトが続き、0x170 から次のレコード `EOP` (終端のレコード) です。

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

ジェネレータは「番号と値」の組で、音の鳴らし方のパラメータを表します。60 個ほどあり、よく使うものは次のとおりです。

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

## よくある落とし穴

- **終端のレコード**: 表の最後のレコードは本物のプリセットなどではありません。数えるときは 1 つ引きます。
- **グローバルゾーン**: 最初のゾーンに `instrument` / `sampleID` が無ければ、それは既定値のゾーンです。音を鳴らすゾーンとして扱わないようにします。
- **同じバンク・番号のプリセット**: 重なっていることがあります。IO_SoundFont の `pdtaMap['phdr']` では後のものだけが残ります。
- **ドラム**: MIDI のチャンネル 10 (ドラム) は、バンク 128 のプリセットを使うのが慣習です。
- **名前の文字**: 20 バイトちょうどの名前は NUL で終わりません。文字コードは ASCII が前提です。
- **奇数長のチャンク**: RIFF では奇数長のチャンクの後に詰め物の 1 バイトが入ります。SoundFont のチャンクは文字列も表も偶数長になるので普通は現れず、IO_SoundFont も詰め物を扱いません。

## 安全

SoundFont を読むプログラムでは、次の点に気を付けます。

- **番号の範囲**: `PresetBagNdx`, `GenNdx`, `instrument`, `sampleID` などが、参照先の表の外を指すことがあります。配列の外を読まないよう確かめます。
- **サンプルの位置**: `Start`, `End`, ループの位置が `smpl` の大きさを超えたり、開始 > 終わりになったりすることがあります。
- **大きさ**: チャンクの大きさがファイルの残りより大きいこと、レコードの大きさの倍数でないことがあります。
- **開始番号の順**: バッグなどの開始番号が前のレコードより小さいと、範囲の大きさが負になります。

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

`bank.sf2` の bank 0 / preset 0 は Piano。preset 側には global zone と楽器を選ぶ zone があり、後者の instrument generator が Piano Inst を指す。さらに楽器側には 2 個の zone があり、どちらも sample A を参照する。2 zone はサンプル波形が 2 コピーあるという意味にはならない。

このテストは各波形の後にゼロの sample point を 46 個置く。16 bit の smpl データなら 92 バイト。サンプルヘッダの位置は sample point 単位なので、ファイル上の位置を求める際に 2 倍する。次の音の先頭と前の音の終端との差を、すべて発音区間として数えるとこの余白まで混ざる。

```mermaid
flowchart TD
A["preset 0 / bank 0"] --> B["global zone の設定"]
A --> C["instrument → Piano Inst"]
C --> D["楽器 zone 1"]
C --> E["楽器 zone 2"]
D --> F["同じ sample A"]
E --> F
```

[テストデータ生成コード](https://github.com/yoya/IO_SoundFont/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_SoundFont/blob/master/tests/run.php)

## 仕様

- [SoundFont Technical Specification 2.04](https://www.polyphone.io/doc/files/sf_specifications_v2.04.pdf) (E-mu Systems / Creative Technology。Polyphone が公開している写し)
- [SoundFont 2.00 の仕様のテキスト版](https://samples.ffmpeg.org/A-codecs/sf/sf2.txt)

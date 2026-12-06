[[Home]] > [[サンプル一覧|Samples]]

# サンプル一覧

`sample/` にあるスクリプトです。composer で入れた場合は、プロジェクトのトップで `php vendor/yoya/io_soundfont/sample/<スクリプト>` として動かします (カレントディレクトリの `vendor/autoload.php` を読みます)。
composer を使わない場合は、include_path から `IO/SoundFont.php` を読みます。

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `sfdump.php` | `[-h] <sf2>` または `[-h] -f <sf2>` | チャンク構造と中身を表示する。`-h` で 16 進ダンプを添える |
| `sftree.php` | `<sf2>` | プリセットからサンプルまでの木構造を表示する |
| `sfextractsample.php` | `<sf2> [<looptime>]` | プリセットから使われているサンプルを WAV に書き出す |
| `sfrebuild.php` | `-f <sf2>` | parse して build した .sf2 を標準出力に出す |

例の `test.sf2` は [[利用方|Usage]] と同じものです。

## sfdump.php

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
    pbag: (size:8)
  [0]  GenNdx: 0  ModNdx: 0
  [1]  GenNdx: 1  ModNdx: 1
    pmod: (size:20)
  [0]  sfModSrcOper:[Type:0,P:0,D:0,CC:1,Index:91]  sfModDestOper: 16  modAmount: 200  sfModAmtSrcOper:[Type:0,P:0,D:0,CC:0,Index:0]  sfModTransOper: 0
  [1]  sfModSrcOper:[Type:0,P:0,D:0,CC:0,Index:0]  sfModDestOper: 0  modAmount: 0  sfModAmtSrcOper:[Type:0,P:0,D:0,CC:0,Index:0]  sfModTransOper: 0
    pgen: (size:8)
  [0]  sfGenOper: 41  Amount: 0
  [1]  sfGenOper: 0  Amount: 0
(略)
    shdr: (size:92)
  [0]  SampleName: Sine  Start: 0  End: 64  StartLoop: 16  EndLoop: 48  SampleRate: 22050  OriginalPitch: 60  PitchCorrection: 0  SampleLink: 0  SampleType: 1
  [1]  SampleName: EOS  Start: 0  End: 0  StartLoop: 0  EndLoop: 0  SampleRate: 0  OriginalPitch: 0  PitchCorrection: 0  SampleLink: 0  SampleType: 0
```

pdta のレコードは、終端のレコードも含めてすべて表示します。ファイル名は `-f test.sf2` でも渡せます。引数が無いと使い方を表示して終了コード 1 で終わります。

`-h` を付けると、RIFF ヘッダ・各 LIST のヘッダ・各サブチャンク (ヘッダと中身) の元のバイト列を、それぞれの表示の後に 16 進ダンプで出します。`-h` はファイル名の前でも後でも構いません。

```
% php sample/sfdump.php -h tests/data/bank.sf2
RIFF=>sfbk
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  52 49 46 46 04 04 00 00  73 66 62 6b              RIFF    sfbk
  LIST=>INFO
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000                                       4c 49 53 54              LIST
0x00000010  ac 00 00 00 49 4e 46 4f                              INFO
    ifil: (size:4)
      sfVersion: 2.04
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000010                           69 66 69 6c 04 00 00 00          ifil    
0x00000020  02 00 04 00                                           
(略)
```

## sftree.php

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

`bag:0=>0` などは、使うレコードの番号の範囲 (終わりを含む) です。

## sfextractsample.php

プリセット → インストゥルメント → サンプルとたどり、使われているサンプルを `<サンプル番号>_<サンプル名>.wav` としてカレントディレクトリに書き出します。
名前の `/`, `\`, 制御文字は `_` に置き換えます。2 つめの引数 (秒) を与えると、ループ区間をその長さ以上になるまで繰り返します。

```
% php sample/sfextractsample.php test.sf2 3
Bank: idx:0
  Preset: idx:0 name:'Piano' bag:0=>0
    presetBag: ndx:0
name:'Piano' bagNdx: 0=>0
InstBag: idx:0
name:'Sine' start:0 loop:16=>48 end:64 sampleRate:22050 originalPitch:60 pitchCorrection:0 link:0 type:1(monoSample)
% ls *.wav
0_Sine.wav
```

- ループ区間の無いサンプル (`EndLoop` が `StartLoop` 以下) は、秒数を与えても繰り返しません。
- 引数が無いと使い方を表示して終了コード 1 で終わります。

## sfrebuild.php

parse した内容をそのまま build して標準出力に出します。`-f -` で標準入力から読みます。何も変えないので、元と同じバイト列になります (RIFF のサイズとデータの長さが合わないファイルでは、余りのバイトを書きません)。

```
% php sample/sfrebuild.php -f tests/data/bank.sf2 > out.sf2
% cmp tests/data/bank.sf2 out.sf2 && echo same
same
```

`-f` が無いか、ファイルが読めないときは使い方を表示して終了コード 1、parse や build で例外が出たときはメッセージを標準エラーに出して終了コード 1 で終わります。書き換えて書き出す例は [[利用方|Usage]] の「書き換えて書き戻す」にあります。

## 制限

- `sftree.php` は引数を確かめない。引数が無いと警告と例外になる。
- `sfextractsample.php` は `End` のサンプルまで含めて書き出すので、1 サンプル多い (`End` は仕様ではサンプルの直後の位置)。
- `sfextractsample.php` はモノラル 16 ビットとして書き出す。ステレオの組 (`SampleLink`)、24 ビット (`sm24`)、ジェネレータによる開始・終了位置のずらし (`startAddrsOffset` など) は扱わない。
- 同じサンプルを複数のゾーンが使うと、同じファイルを何度も書く。

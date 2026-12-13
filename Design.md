[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、プロパティとメソッドの一覧は [[機能|API]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_SoundFont` | 入口。RIFF `sfbk` と 3 つの LIST の parse / build / dump、pdta の analyze、木構造の表示 (tree) |
| `IO_SoundFont_Chunk` | サブチャンク 1 個。生のデータ、レコードへの解釈 (detail)、インデックスの終わりの計算、書き出し |
| `IO_SoundFont_Generator` | ジェネレータのレコード (pgen, igen) の読み書きと文字列化 |
| `IO_SoundFont_Modulator` | モジュレータのソース (sfModulator の 16 ビット) の読み書きと文字列化 |
| `IO_SoundFont_Sample` | サンプルヘッダのレコード (shdr) の書き出しと文字列化 |
| `IO_SoundFont_WaveData` | PCM データを WAV にする |
| `IO_SoundFont_Exception` | RIFF / sfbk / LIST の ID が違うとき、LIST の大きさとサブチャンクが合わないときの例外 |
| `IO_Bit` (別パッケージ) | バイト単位の読み書き |

`IO/SoundFont.php` は `IO/SoundFont/WaveData.php` を読みません。WAV を作るときは別に `require_once` します (composer の autoload では自動で読まれます)。

## sfbk

`parse()` は、RIFF `sfbk` の中の LIST を順に 3 つ読み、`sfbk` プロパティに入れます。

```
sfbk = array(
  'INFO' => array('ifil' => IO_SoundFont_Chunk, 'INAM' => ..., ...),
  'sdta' => array('smpl' => IO_SoundFont_Chunk),
  'pdta' => array('phdr' => ..., 'pbag' => ..., 'pmod' => ..., 'pgen' => ...,
                  'inst' => ..., 'ibag' => ..., 'imod' => ..., 'igen' => ..., 'shdr' => ...),
)
```

`IO_SoundFont_Chunk` は `id` (4 文字)、`data` (中身のバイト列)、`detail` (解釈した中身) を持ちます。
`detail` は `parseChunkData()` を呼ぶまで `null` です。`dump()` と `analyze()` が呼びます (`analyze()` は pdta のチャンクだけ)。

## detail のキー

| チャンク | detail |
|---|---|
| `ifil` | `sfVersionMajor`, `sfVersionMinor` |
| `INAM` / `isng` / `IENG` / `ISFT` / `ICMT` / `ICOP` | `sfName` / `sfEngine` / `sfEngineers` / `sfTools` / `Comments` / `Copyright` (末尾の NUL を含むバイト列) |
| `smpl` | `Samples` (16 ビット・リトルエンディアンの PCM) |
| `phdr` | レコードの配列。`PresetName`, `Preset`, `Bank`, `PresetBagNdx`, `Library`, `Genre`, `MorphologyGenre` |
| `pbag` / `ibag` | レコードの配列。`GenNdx`, `ModNdx` |
| `pgen` / `igen` | レコードの配列。`sfGenOper` と、`Amount` か (keyRange 43, velRange 44 では) `Lo`, `Hi` |
| `pmod` / `imod` | レコードの配列。`sfModSrcOper`, `sfModDestOper`, `modAmount`, `sfModAmtSrcOper`, `sfModTransOper`。ソースの 2 つは `Type`, `P`, `D`, `CC`, `Index` の配列 |
| `inst` | レコードの配列。`InstName`, `InstBagNdx` |
| `shdr` | レコードの配列。`SampleName`, `Start`, `End`, `StartLoop`, `EndLoop`, `SampleRate`, `OriginalPitch`, `PitchCorrection`, `SampleLink`, `SampleType` |

- 名前 (`PresetName` など) は 20 バイトのうち最初の NUL の手前までです。
- レコードの配列の最後は、仕様どおり終端のレコード (`EOP`, `EOI`, `EOS` など) です。
- ジェネレータの `Amount` は、instrument (41)、sampleID (53) と未使用・予約の番号は符号無し、それ以外は符号付きで読みます。
- モジュレータのソースは、`Index` が下位 7 ビット、`CC` がビット 7、`D` がビット 8、`P` がビット 9、`Type` が上位 6 ビットです。

## analyze と pdtaMap

`analyze()` は pdta のチャンクを解釈し、`pdtaMap` に入れます。

- `pdtaMap['phdr']` は `[バンク][プリセット番号]` でプリセットを引ける形です。終端のレコードは含みません。各プリセットには、使うバッグの最後の番号 `_PresetBagNdxEnd` が付きます。
- `pbag`, `ibag` には `_GenNdxEnd`, `_ModNdxEnd`、`inst` には `_InstBagNdxEnd` が付きます。どれも次のレコードの開始番号 - 1 (最後のレコードでは、参照先のレコード数 - 1) で、範囲は開始から終わりまでを含みます。
- そのほかのチャンクは `detail` をそのまま入れます。

`_` で始まるキーは `detail` 自体にも付きます (`phdr` を除く)。

たどり方は、プリセット → `pbag[PresetBagNdx .. _PresetBagNdxEnd]` → `pgen[GenNdx .. _GenNdxEnd]` → instrument (41) の `Amount` で `inst` → `ibag` → `igen` → sampleID (53) の `Amount` で `shdr` です。
`tree()` はこの順に、バッグごとのモジュレータも含めて表示します。

## build

`build()` は RIFF `sfbk` と 3 つの LIST を書き、LIST と RIFF のサイズを付け直します。チャンクごとに、

- `detail` が無い、または `parseChunkData()` の結果から変わっていない (`_` で始まるキーは比べない) ときは、`data` をそのまま書きます。
- `detail` を書き換えたときは、`detail` から作り直します。INFO の文字列は NUL で終わる偶数長にし、名前は 20 バイトに NUL で詰めます。

中身が奇数長なら、その後に `_pad` の 1 バイトを書きます (自分で作ったチャンクでは 0)。

何も書き換えなければ、元と同じバイト列になります。

# 実装詳細

## parse

- RIFF のサイズとデータの長さが合わないときは、メッセージを標準エラーに出して続けます。
- LIST の中は、残りが 8 バイト以上ある間、サブチャンクを読みます。同じ ID のサブチャンクが 2 つあると、後のものだけが残ります。
- 大きさが奇数のサブチャンクは、続くパディングの 1 バイトをチャンクの `_pad` に入れます (`data` には含めません)。
- サブチャンク (とパディング) が LIST の大きさを超えるとき、LIST の終わりに 8 バイト未満の余りがあるときは `IO_SoundFont_Exception` を投げます。
- LIST は順番に `INFO`, `sdta`, `pdta` として入れます。LIST の中の ID (`INFO` など) は確かめません。

## dump

`dump()` はサブチャンクごとに ID と大きさを表示し、`detail` があればその中身を表示します。
INFO の文字列は末尾の NUL を除いて表示します。`smpl` はサンプル数 (`Samples/2`) だけです。

`dump(array('hexdump' => true))` では、`RIFF=>sfbk` の行の後に RIFF ヘッダ (12 バイト)、`LIST=>...` の行の後に LIST のヘッダ (12 バイト)、各サブチャンクの表示の後にそのヘッダと中身を、`_sfdata` から IO_Bit の `hexdump()` で出します。位置は `parse()` が `_listOffsets` とチャンクの `_offset` に残したものです。

## エラー

- RIFF, sfbk, LIST の ID が違うときは `IO_SoundFont_Exception` を投げます。
- サブチャンクが LIST の大きさを超えるとき、LIST の終わりに余りがあるときも `IO_SoundFont_Exception` を投げます。
- データが途中で切れているときは、IO_Bit が例外を投げます (IO_Bit 4 では `IO_Bit_Exception`)。

# 既知の制限

- レコードの大きさの倍数でない pdta のチャンクがあると、`dump()` や `analyze()` が IO_Bit の例外で止まる。
- `irom`, `iver`, `sm24` などは解釈しない (dump は大きさだけ表示し、build はそのまま書く)。
- `pdtaMap['phdr']` は、同じバンクとプリセット番号のプリセットが複数あると後のものだけが残る。
- build で名前が 20 バイトを超えると切り詰める。ちょうど 20 バイトだと NUL で終わらない。
- `tree()` は呼ぶたびに `analyze()` をやり直す。
- サンプルの制限は [[サンプル一覧|Samples]] にあります。

[[Home]] > [[機能|API]]

# 機能

クラスごとのプロパティとメソッドの一覧です。データの形は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_SoundFont

| メソッド | 内容 |
|---|---|
| `parse($sfdata)` | .sf2 のデータを読み、`sfbk` に入れる。`true` を返す。ID が違えば `IO_SoundFont_Exception` |
| `analyze()` | pdta のチャンクを解釈し、`pdtaMap` を作る |
| `tree()` | プリセットからサンプルまでの木構造を表示する (中で `analyze()` を呼ぶ) |
| `dump($opts = array())` | チャンク構造と中身を表示する。`$opts['hexdump']` が真なら、RIFF ヘッダ・各 LIST のヘッダ (12 バイト)・各サブチャンク (ヘッダと中身) の元のバイト列を 16 進ダンプで添える |
| `build()` | .sf2 のデータを作って文字列で返す。LIST と RIFF のサイズは計算し直す。4 文字でない ID のチャンクがあると `IO_SoundFont_Exception` |
| `parseChunkLIST($reader)` / `buildChunkLIST($writer, $id_LIST, $chunkLIST)` | LIST を 1 個読む / 書く (`parse()` と `build()` の中で使う)。読むとき、サブチャンクが LIST の大きさを超える、または LIST の終わりに余りがあると `IO_SoundFont_Exception` |
| `bagTree()` `generatorTree()` `modulatorTree()` `instrumentTree()` | `tree()` の中で使う表示 |

| プロパティ | 内容 |
|---|---|
| `sfbk` | `'INFO'`, `'sdta'`, `'pdta'` → (サブチャンク ID → `IO_SoundFont_Chunk`) |
| `pdtaMap` | `analyze()` の結果 ([設計](https://github.com/yoya/IO_SoundFont/wiki/Design) の「analyze と pdtaMap」) |
| `_sfdata` | `parse()` に渡したデータ (`dump()` の 16 進ダンプ用) |
| `_listOffsets` | `'INFO'`, `'sdta'`, `'pdta'` → LIST の入力の中での位置 (`dump()` の 16 進ダンプ用) |

## IO_SoundFont_Chunk

| メソッド | 内容 |
|---|---|
| `parse($reader)` | ID、大きさ、中身を読む |
| `getDataSize()` | `data` の大きさ |
| `parseChunkData()` | `data` を解釈して `detail` に入れる。すでに `detail` があれば何もしない |
| `analyze($sfbk)` | インデックスの終わり (`_...End`) を付けた `detail` を返す。`phdr` では `[バンク][プリセット番号]` の配列 |
| `buildChunkData()` | 書き出す中身。`detail` を書き換えていなければ `data`、書き換えていれば `detail` から作る |
| `dump($opts = array())` / `dumpChunkData()` | 表示する (`dump()` は中で `parseChunkData()` を呼ぶ。`$opts['hexdump']` と `$opts['bitio']` (入力を読んだ IO_Bit) があれば、ヘッダと中身を 16 進ダンプする) |
| `IO_SoundFont_Chunk::stripInternalKeys($detail)` | レコードから `_` で始まるキーを除く |

| プロパティ | 内容 |
|---|---|
| `id` | サブチャンク ID (4 文字) |
| `data` | 中身のバイト列 |
| `detail` | 解釈した中身 ([設計](https://github.com/yoya/IO_SoundFont/wiki/Design) の「detail のキー」) |
| `_pad` | 大きさが奇数のときに後に続くパディングの 1 バイト。初期値は `"\0"` |
| `_offset` | 入力の中でのサブチャンクの位置。`parse()` で読んだものだけにあり、自分で作ったチャンクでは `null` (16 進ダンプしない) |

## IO_SoundFont_Generator

| メソッド | 内容 |
|---|---|
| `IO_SoundFont_Generator::parse($reader)` | レコードを 1 個読む |
| `IO_SoundFont_Generator::build($writer, $gen)` | レコードを 1 個書く |
| `IO_SoundFont_Generator::isSigned($genOper)` | `Amount` を符号付きで読み書きするか |
| `IO_SoundFont_Generator::string($gen)` | `genOper:41(instrument) Amount:0` のような文字列 |

ジェネレータの番号 → 名前の表は、グローバル変数 `$IO_SoundFont_Generator_Summary` (`[番号]['Name']`) にあります。

## IO_SoundFont_Modulator

| メソッド | 内容 |
|---|---|
| `IO_SoundFont_Modulator::parse($reader)` | ソース (16 ビット) を読み、`Type`, `P`, `D`, `CC`, `Index` の配列にする |
| `IO_SoundFont_Modulator::build($writer, $mod)` | ソースを書く |
| `IO_SoundFont_Modulator::string($mod)` | `Type:0 P:0 D:0 CC:1 Index:91` のような文字列。`CC` が 0 なら、分かる `Index` に名前を付ける |

`CC` が 0 のときの `Index` の名前の表は、グローバル変数 `$IO_SoundFont_Modulator_Index` にあります。

## IO_SoundFont_Sample

| メソッド | 内容 |
|---|---|
| `IO_SoundFont_Sample::build($writer, $sample)` | shdr のレコードを 1 個書く |
| `IO_SoundFont_Sample::string($sample)` | `name:'Sine' start:0 loop:16=>48 end:64 ...` のような文字列 |

`IO_SoundFont_Sample::parse()` は使われていません (shdr は `IO_SoundFont_Chunk::parseChunkData()` が読みます)。
`SampleType` → 名前の表は、グローバル変数 `$IO_SoundFont_Sample_Type` にあります。

## IO_SoundFont_WaveData

`require_once 'IO/SoundFont/WaveData.php';` で読みます。

| メソッド | 内容 |
|---|---|
| `IO_SoundFont_WaveData::makeWaveData($data, $nChannel, $sampleBits, $sampleRate)` | リニア PCM のデータに RIFF WAVE のヘッダ (44 バイト) を付けて返す |

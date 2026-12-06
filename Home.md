# 紹介

IO_SoundFont は、SoundFont 2 (.sf2) ファイルを解釈する PHP ライブラリです。
チャンク構造のダンプ、プリセット → インストゥルメント → サンプルの木構造の表示、サンプルの WAV への書き出しができます。
parse した内容を .sf2 に書き出す (build) こともできます。
バイト単位の読み書きに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

PHP 5.1 以降と IO_Bit (`~2.4.0 || ^4.0`) が必要です。

```
% composer require yoya/io_soundfont
```

composer を使わない場合は、IO_SoundFont と IO_Bit の `IO` を PHP の include_path に置きます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_SoundFont.git
% cp -r IO_Bit/IO IO_SoundFont/IO <PHP_INCLUDE_DIR>/.
```

`IO/SoundFont.php` は、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` を読みます。

## できること

- RIFF `sfbk` の 3 つの LIST (INFO, sdta, pdta) とサブチャンクを読む
- INFO の文字列 (名前、エンジン、作者、ツール、コメント、著作権) とバージョン
- pdta のレコード (プリセット、インストゥルメント、バッグ、ジェネレータ、モジュレータ、サンプルヘッダ) を配列にする
- プリセット → バッグ → ジェネレータ → インストゥルメント → サンプルの木構造をたどる・表示する
- 16 ビットの PCM サンプルを WAV にする (ループ区間を繰り返して伸ばすこともできる)
- .sf2 に書き出す。何も変えなければ元と同じバイト列、INFO の文字列や pdta のレコードを書き換えたらそこから作り直す (`sample/sfrebuild.php`)
- チャンク構造のダンプに、RIFF ヘッダ・各 LIST のヘッダ・各サブチャンクの元のバイト列を 16 進ダンプで添える (`sfdump.php -h`)

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_SoundFont/wiki/Design) | クラスの構成、sfbk と pdtaMap の形、レコードのキー、parse / analyze / build の流れ、既知の制限 |
| [利用方](https://github.com/yoya/IO_SoundFont/wiki/Usage) | INFO を読む・プリセットからサンプルをたどる・書き換えて書き戻す・WAV にするコード例 |
| [機能](https://github.com/yoya/IO_SoundFont/wiki/API) | クラスごとのプロパティとメソッドの一覧 |
| [サンプル一覧](https://github.com/yoya/IO_SoundFont/wiki/Samples) | `sample/` のスクリプト (sfdump, sftree, sfextractsample, sfrebuild) の使い方 |
| [SoundFont 2 形式](https://github.com/yoya/IO_SoundFont/wiki/Format) | SoundFont 2 の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_WAV](https://github.com/yoya/IO_WAV/wiki) | 同じ RIFF の形式 |
| [IO_MIDI](https://github.com/yoya/IO_MIDI/wiki) | SoundFont の音色で鳴らす演奏データの形式 |

ほかの音声の形式: [IO_MFi](https://github.com/yoya/IO_MFi/wiki), [IO_SMAF](https://github.com/yoya/IO_SMAF/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

IO_Bit は `vendor/` (composer install した場合) か include_path から読みます。失敗すると終了コード 1 を返します。

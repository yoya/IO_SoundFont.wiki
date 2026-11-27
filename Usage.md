[[Home]] > [[利用方|Usage]]

# 利用方

データの形は [[設計|Design]]、メソッドの一覧は [[機能|API]]、コマンドで使うスクリプトは [[サンプル一覧|Samples]] にあります。

例の `test.sf2` は、プリセット `Piano` (バンク 0, プリセット 0) → インストゥルメント `Piano` → サンプル `Sine` (22050 Hz) だけの SoundFont です。
composer で入れた場合は `require_once 'IO/SoundFont.php';` の代わりに `require 'vendor/autoload.php';` と書きます。

## INFO を読む

```php
require_once 'IO/SoundFont.php';

$sf = new IO_SoundFont();
$sf->parse(file_get_contents('test.sf2'));
foreach ($sf->sfbk['INFO'] as $id => $chunk) {
    $chunk->parseChunkData();
    echo $id.': '.json_encode($chunk->detail).PHP_EOL;
}
```

```
ifil: {"sfVersionMajor":2,"sfVersionMinor":1}
isng: {"sfEngine":"EMU8000\u0000"}
INAM: {"sfName":"Test Bank\u0000"}
```

文字列は末尾の NUL を含んだままです。表示するときは `rtrim($value, "\0")` とします。

## プリセットとサンプルの一覧

```php
$sf = new IO_SoundFont();
$sf->parse(file_get_contents('test.sf2'));
$sf->analyze();
foreach ($sf->pdtaMap['phdr'] as $bank => $presets) {
    foreach ($presets as $preset => $p) {
        echo "bank:$bank preset:$preset name:{$p['PresetName']}".PHP_EOL;
    }
}
foreach ($sf->pdtaMap['shdr'] as $idx => $s) {
    echo "sample[$idx]: {$s['SampleName']} rate:{$s['SampleRate']}".PHP_EOL;
}
```

```
bank:0 preset:0 name:Piano
sample[0]: Sine rate:22050
sample[1]: EOS rate:0
```

`pdtaMap['phdr']` は終端のレコード (EOP) を含みませんが、`shdr` などは終端のレコード (EOS) を含みます。

## プリセットからサンプルをたどる

バンク 0・プリセット 0 が使うインストゥルメントとサンプルを表示する例です。インデックスの終わり (`_...End`) は範囲に含みます。

```php
$sf = new IO_SoundFont();
$sf->parse(file_get_contents('test.sf2'));
$sf->analyze();
$map = $sf->pdtaMap;

$preset = $map['phdr'][0][0];
for ($b = $preset['PresetBagNdx']; $b <= $preset['_PresetBagNdxEnd']; $b++) {
    $bag = $map['pbag'][$b];
    for ($g = $bag['GenNdx']; $g <= $bag['_GenNdxEnd']; $g++) {
        $gen = $map['pgen'][$g];
        if ($gen['sfGenOper'] !== 41) {             // instrument
            continue;
        }
        $inst = $map['inst'][$gen['Amount']];
        echo "instrument: {$inst['InstName']}".PHP_EOL;
        for ($ib = $inst['InstBagNdx']; $ib <= $inst['_InstBagNdxEnd']; $ib++) {
            $ibag = $map['ibag'][$ib];
            for ($ig = $ibag['GenNdx']; $ig <= $ibag['_GenNdxEnd']; $ig++) {
                $igen = $map['igen'][$ig];
                if ($igen['sfGenOper'] === 53) {    // sampleID
                    $s = $map['shdr'][$igen['Amount']];
                    echo "  sample: {$s['SampleName']} {$s['SampleRate']}Hz key:{$s['OriginalPitch']}".PHP_EOL;
                }
            }
        }
    }
}
```

```
instrument: Piano
  sample: Sine 22050Hz key:60
```

全体を表示するだけなら `$sf->tree();` (sftree.php と同じ表示) が使えます。

## 書き換えて書き戻す

```php
$sfdata = file_get_contents('test.sf2');
$sf = new IO_SoundFont();
$sf->parse($sfdata);
var_dump($sf->build() === $sfdata);                 // bool(true): 何も変えなければ同じバイト列

$inam = $sf->sfbk['INFO']['INAM'];
$inam->parseChunkData();
$inam->detail['sfName'] = 'My Bank';                // NUL と偶数長への詰め物は build が付ける
$phdr = $sf->sfbk['pdta']['phdr'];
$phdr->parseChunkData();
$phdr->detail[0]['PresetName'] = 'Grand';
file_put_contents('edited.sf2', $sf->build());
```

```
% php sample/sfdump.php edited.sf2 | grep -e sfName -e 'PresetName: Grand'
      sfName: My Bank
  [0]  PresetName: Grand  Preset: 0  Bank: 0  PresetBagNdx: 0  Library: 0  Genre: 0  MorphologyGenre: 0
```

書き換えた `detail` を持つチャンクだけが作り直され、ほかのチャンクは元のバイト列のまま書かれます。
レコードを足したり消したりするときは、それを指すインデックス (`PresetBagNdx`, `GenNdx` など) も自分で直します。

## サンプルを WAV にする

```php
require_once 'IO/SoundFont.php';
require_once 'IO/SoundFont/WaveData.php';

$sf = new IO_SoundFont();
$sf->parse(file_get_contents('test.sf2'));
$sf->analyze();
$s = $sf->pdtaMap['shdr'][0];
$smpl = $sf->sfbk['sdta']['smpl']->data;            // 16 ビットの PCM
$pcm = substr($smpl, $s['Start'] * 2, ($s['End'] - $s['Start']) * 2);
file_put_contents('sine.wav', IO_SoundFont_WaveData::makeWaveData($pcm, 1, 16, $s['SampleRate']));
```

```
% file sine.wav
sine.wav: RIFF (little-endian) data, WAVE audio, Microsoft PCM, 16 bit, mono 22050 Hz
```

`Start`, `End` などはバイトではなくサンプルの番号なので、2 倍してバイト位置にします。

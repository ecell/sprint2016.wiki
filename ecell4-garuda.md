## 方法

- SBI Nikos Tsorman さん作AlgoBuilder gadget で E-Cell4用PythonスクリプトをラップしたものをGARUDA gadgetとして提供する．
- Input file は下記2種
  1. 各反応を1行とし，これを列挙したテーブルテキスト．各列は「反応前分子名1,2, 反応後分子名1,2, 反応速度係数」

    反応前分子1 | 反応後分子2 | 反応後分子1 | 反応後分子2 | 反応速度係数
    --- | --- | --- | --- | ---
    A | B | C | | 0.01
    C | | A | B | 0.3

  2. 各分子を1行とし，これを列挙したテーブルテキスト．各列は「分子名，分子径，拡散係数，初期投入数」

    分子名 | 分子径 | 拡散係数 | 初期投入数
    --- | --- | --- | ---
    A | 0.005 | 1 | 
    B | 0.005 | 1 | 
    C | 0.005 | 1 | 60

- Output file は時系列の各分子の個数，各行は「時間，分子1の個数，分子2の個数，...」

    time | A | B | C | ...
    --- | --- | --- | --- | ---
    0 | 0 | 0 | 60 | ...
    0.1 | 2 | 2 | 58 | ...
    ... | ... | ... | ...

    [結果例](https://github.com/ecell/sprint2016/blob/master/timeseries.csv)

## 結果
- EGFRDSimulator は 上記の単純な可逆反応1本，0.01秒刻み0.1秒までのシミュレーションでもWindows10ラップトップ corei7 5500U では計算が終わらなかった
- 現状のGARUDAの提供形態ではWindowsローカルのE-Cell4しかシミュレーションを走らせる選択肢がない
  - Excel ガジェットがWindowsしかサポートされていない
  - GARUDAは現状リモートの計算環境を利用するような用途を想定していない
- 代替策として EGFRDSimulator を GillespieSimulator に置換して実行した
  - 結果 ![](https://github.com/ecell/sprint2016/blob/master/ecell-garuda-timeseries.png?raw=true)
- AlgoBuilder gadget がまだExcelフォーマットをサポートしておらずExcel gadget連携は見送った

## 成果, 今後など
- https://github.com/ecell/ecell4-garuda
  - Nikos さんとの直接の会話により，最新のgadget作成法情報を取得 (AlgoBuilderを利用したgadgetの構築)
- Excel gadgetとの連携
- 初心者の期待と EGFRDSimulator の計算時間にどう折り合いをつけるか
- GARUDA公式 gadget としての配布

## メモ
### about Algo builder gadget
- https://github.com/kozo2/keggclient-gadget は大部分のガジェットで共通するソケット通信部分なども自分で書いておりガジェット作成者の重荷となっていた
- SBI Nikos Tsorman さんによる AlgoBuilder を用いると上記のようなソケット通信部分を書くことは不要となり，PythonやRなどのスクリプトとIn-Outのデータフォーマットさえ決まればGARUDA gadgetが作成できる

### Excel gadget
- http://50.112.254.186/node/70
- Windowsのみのサポート

### Links
- [GARUDA GATEWAY beta](50.112.254.186) accountを作成する，など．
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


- 売りであるJupyter統合もここでは捨てる，インストールもgadgetの中で行う(E-Cellアイコンのクリックだけで内部で行う)，とりあえずExcelのスプレッドシートがあればGARUDAからE-Cellを試すことができるようにする
- InputもoutputもExcel

## Abstract
- バイオソフトコネクティングプラットフォームにE-Cell4のGARUDAガジェットを追加する
- E-Cell4はJupyterやRule-based modelingを統合したモデリングプラットフォームであるがガジェットでは「お試し」用途を想定し，機能を非常に限定したものにする．
- マルチアルゴリズム機能を提供せず 1分子粒度のシミュレーション技術のみ提供する

## extremely simple GARUDA gadget
- https://github.com/kozo2/keggclient-gadget

## about Algo builder gadget
- https://github.com/kozo2/keggclient-gadget は大部分のガジェットで共通するソケット通信部分なども自分で書いておりガジェット作成者の重荷となっていた
- SBI Nikos Tsorman さんによる Algo builder では上記のようなソケット通信部分を書くことを不要にしPythonやRなどの

## Input format


## Output format

## about Excel gadget
- http://50.112.254.186/node/70
- Windowsのみのサポート

## E-Cell4 single particle simulation gadget

## Links
- [GARUDA GATEWAY beta](50.112.254.186) accountを作成する，など．
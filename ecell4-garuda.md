## 方法

- SBI Nikos Tsorman さん作AlgoBuilder gadget で E-Cell4用PythonスクリプトをラップしたものをGARUDA gadgetとして提供する．
- Input fileは下記2種
  1. 各反応を1行とし，これを列挙したテーブルテキスト．各列は「反応前分子，反応後分子，分子径(全分子一律)，拡散係数(全分子一律)，反応速度係数」

反応前分子1 | 反応後分子2 | 反応後分子1 | 反応後分子2 | 分子径(全分子一律) | 拡散係数(全分子一律) | 反応速度係数
--- | --- | --- | --- | --- | --- | ---

  2. 各分子の数 (初期条件)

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
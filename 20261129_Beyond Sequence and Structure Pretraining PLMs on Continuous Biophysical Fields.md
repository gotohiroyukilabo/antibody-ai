# Beyond Sequence and Structure: Pretraining PLMs on Continuous Biophysical Fields

[HTMLビジュアルノート](20261129_Beyond%20Sequence%20and%20Structure%20Pretraining%20PLMs%20on%20Continuous%20Biophysical%20Fields.html)

## まず何の論文か

タンパク質の配列だけを読むモデルに、静電ポテンシャルを予測する課題を加える研究である。Biophysical Transformer（BioT）は、配列中の連続3残基を1トークンとして表現を学習する。学習用の教師には、実験構造からPoisson–Boltzmann方程式のソルバーAPBSで計算した局所的な静電場を使う。推論時には構造やAPBS計算を必要とせず、配列から得た表現を下流タスクへ渡す。座標系を変えると場の向きが変わるため、予測と教師は回転に不変な記述子に変換して比較する。主実験では静電場学習の有無だけを変えた2モデルを比べ、ヒトの熱安定性予測で小さいが一貫した改善を報告する。アミノ酸組成の影響や事前学習との重複を除いても、human splitで改善が残る。一方、生物種を混ぜたsplitでは改善が残らない。指定されたv2では天然変性、タンパク質間相互作用、MHC結合の評価が追加された。ただし事前学習は各条件1回で、静電場の物理的内容と補助課題による正則化の効果は分離できていない。抗体を直接設計・評価した論文ではなく、物性を学ばせるタンパク質表現の基盤研究として読む。[1]

## 書誌情報

- URL/DOI: [指定v2全文](https://www.biorxiv.org/content/10.64898/2026.11.09.765464v2.full)／[10.64898/2026.11.09.765464](https://doi.org/10.64898/2026.11.09.765464)。
- 公開日/更新日: v2は2026-11-14公開。DOI文字列の日付と公開日を区別する。
- 著者・所属: Patrick Jiang（Mayo Clinic Comprehensive Cancer Center、ASU Biodesign Institute）、Abhishek Singharoy（ASU Biodesign Institute）。
- 掲載: bioRxiv、査読前プレプリント。今回の対象はv2。
- リサーチ日: 2026-11-29（日本時間）。分類: 新着／モデル起点。

## 背景と問題設定

通常のタンパク質言語モデルは配列の共起関係から、構造や物性を間接的に学ぶ。構造を学習させても、座標だけで電荷モデル・誘電率・溶媒効果が明示されるわけではない。本研究は、物理モデルが計算した静電ポテンシャルを教師にすることで、小型モデルにも有用な帰納バイアスを与えられるかを問う。[1, Sections 1–2]

場は座標と物理計算の設定から決まるため、元の構造に存在しない独立情報が増えるわけではない。追加されるのは、連続体静電気学の仮定と電荷・溶媒モデルを通した「何を学ぶか」の指定である。静電場のボクセルを入力する3D CNNとは異なり、本研究では場を予測対象にする。

## この論文のコアアイデア

学習時は「配列→encoder→局所場decoder」と「構造→APBS→教師場」の2経路を用意する。双方の場を球面調和関数に基づく記述子に変換し、その差を小さくする。encoderの出力は、マスクされた配列の復元と場の予測の両方に有用になるよう学習される。下流ではencoderを固定し、熱安定性などの予測ヘッドだけを学習する。[1, Figure 1]

![配列のencoderを静電場の教師で学習し、推論では配列だけを使うフロー](assets/20261129_BioT/method.svg)

原論文Figure 1を参考にした独自の要約図（原図の転載ではない）。[出典v2](https://www.biorxiv.org/content/10.64898/2026.11.09.765464v2.full#F1)。原論文ライセンス: CC BY-NC 4.0。学習用の構造・APBS経路と、推論時の配列経路を分けて読む。

## 手法の詳細

| 項目 | 設計 |
|---|---|
| 配列入力 | stride 1の重なり合う3-mer。BOSの後にL−2トークン |
| encoder | 5層Transformer、幅64、4 attention heads、RoPE |
| パラメータ | encoder約679K、decoder経路約398K、合計約1.1M trainable |
| 場の出力 | 各トークン33³ボクセルの静電ポテンシャル |
| decoder | BOSで条件付けた固定座標系の4³ seed volumeを、SE(3)等変層で精緻化 |
| 記述子 | 12動径shell、次数l=0の平均とl=1…6のcross-shell power |
| 共通目的 | MLM、DINO、iBOT、表現崩壊を防ぐ仕組み |
| 追加目的 | 場の不変記述子一致、全体レベル、動径energy、過剰total variation、masked field再構成 |
| 学習 | 80 epochs、4×H100、bf16、実効batch 16、AdamW |

encoderの学習率は10⁻⁴、decoderは10倍、warmup 2,000 steps後にcosineで基準値の0.05倍へ減衰する。masked field再構成の実効重み3.0が最大であり、入力から隠した残基の環境を周辺配列から推定させる。[1, Section 3, Appendices A–E]

単純なボクセル単位の誤差では、同じ配列でも教師構造の向きが異なると、平均的で球対称な場を出すことが有利になる。そこで向きに依存しない記述子を比較する。ただし不変性は格子を保つ24回転では厳密、連続回転では近似である。l=0は符号を保存するが、l≥1の二次量は符号を失う。場を全面的に反転しても、完全一致からの距離増加は7ブロック中1つに由来する2/7にとどまる。[1]

「回転不変の損失」と「正しい場を一意に復元すること」は同じではない。残基ごとに別の回転をしても同じ損失になり、残基間の相対的な場の向きを十分拘束できない。構造を場から逆算する構想はFuture Workであり、実証済みの構造予測機能ではない。

## データセットと評価設計

| データ | 規模・分割 | 評価の要点 |
|---|---|---|
| CATH由来の事前学習 | train 21,418、held-out 5,355タンパク質 | MMseqs2とFoldseekで整理。held-outはcheckpoint選択にも使用 |
| FLIP Meltome mixed | train 24,817、test 3,134 | 13生物種、熱安定性Spearman |
| FLIP human | train 8,148、test 1,945 | 主な改善の根拠 |
| FLIP human_cell | train 5,792、test 1,366 | 単一ヒト細胞株。head間で結果が不安定 |
| CAID disorder-PDB | 319タンパク質 | タンパク質単位の5-fold CV、残基ごとのlogistic regression |
| PLM-Interact | cross-species、Bernett、virus–human | frozen表現＋同じcross-attention probe。各件数は未確認 |
| MHC I/II | held-out binding sets | 同じ回帰headを10個ensemble。データ由来・件数・詳細分割は未確認 |

APBS 3.4.1、pdb2pqr 3.7.1、PARSEを使う。本文には150 mM、pH 7の記載がある一方、ソルバー設定全体と前処理コードは未公開である。事前学習のtrain/held-out間には厳密な同一性フィルタがなく、held-outの241件（4.5%）がtrainと3-mer集合を共有する。[1]

主対照は同じ初期値・乱数seed・データ順・batchでfield目的を切るone-flag control。双方のencoderを固定し、ridge、CNN、attentionなどのheadを比較する。学習headは10 paired seedsだが、encoderの事前学習を10回したわけではない。fieldはepoch 75、controlは79の最良validation checkpointを使う。[1, Sections 4–5, Appendix H]

Meltomeでは400次元のジペプチド組成を予測値とラベルからcross-fittingで取り除き、partial Spearmanを計算する。さらに3-mer包含率0.80以上で事前学習との重複を判定し、該当testタンパク質を除外する。これは遠縁相同体・同じfoldの混入を完全に排除する方法ではない。ESMとの露出比較にはUniProt所属など異なる判定法も含まれるため、棒グラフの差をそのまま公平なリーク率差とみなさない。[1, Appendix K]

## 主要結果

### 熱安定性はhumanで最も確かな改善

| humanでの指標 | CNN head | Attention head |
|---|---:|---:|
| 生のSpearmanのfield−control | +0.0243 | +0.0253 |
| 組成調整後のpartial Spearman差 | +0.0330 | +0.0521 |
| その95% bootstrap区間 | [+0.007, +0.059] | [+0.025, +0.079] |
| 重複除外後の調整済み差 | +0.0294 | +0.0518 |

報告値はSections 5.1–5.3とAppendix Kの本文から再構成。組成調整前後は別の指標なので、後者が大きいことを単純な予測精度上昇とは解釈しない。bootstrapはtestタンパク質の標本変動であり、事前学習run間の不確実性は含まない。human_cellでは調整後のattention +0.0927に対しCNN +0.0012、重複除外でattentionが+0.1744へ変わるため、著者は頑健な再現とは数えていない。mixedでは調整後の改善が残らない。[1]

### v2の転移結果

| タスク・指標（高いほどよい） | fieldなし | fieldあり | ESM-2 |
|---|---:|---:|---:|
| CAID AUC-ROC | 0.73 | 0.76 | 0.98 |
| CAID MCC | 0.31 | 0.37 | 0.83 |
| Cross-species PPI AUPRC | 0.304※ | 0.391 | 本ノートでは未採録 |
| Virus–human PPI AUPRC | 0.584※ | 0.666 | 本ノートでは未採録 |
| MHC I Spearman | 未報告 | 0.757 | 0.639 |
| MHC II Spearman | 未報告 | 0.613 | 0.517 |

※control値は本文のfield値と差（+0.087、+0.082）から算出した表示値。原表の精密値を直接転記したものではない。Bernett PPIでは両条件ともchance近傍で差は有意義ではない。MHCはfieldあり対ESM-2の比較であり、fieldなし対照との差は未報告。[1, Sections 5.5–5.7]

![humanの組成調整後の改善とMHCの異なる比較設計](assets/20261129_BioT/results.svg)

原論文Table 2・5の関連本文を参考にした独自の要約図（原図の転載ではない）。[出典v2](https://www.biorxiv.org/content/10.64898/2026.11.09.765464v2.full)。左はfield追加の効果、右は別モデル間の比較であり、因果的な主張の強さが異なる。

CAIDのpaired bootstrap 2,000回では、ΔAUC-ROCの中央値+0.035、95%区間約[+0.007,+0.065]、ΔMCCは+0.054、約[+0.010,+0.102]。丸めた0.76−0.73とbootstrap中央値は同じ数値とは限らない。MHCの改善幅は+0.118と+0.096だが、「600倍小さいモデルがあらゆるタスクでESMを超える」という結論ではない。MeltomeやCAIDの絶対性能には大きな差が残る。[1]

場そのものの再構成はAppendix Jで評価される。400 held-outタンパク質で記述子距離（低いほどよい）はdecoder 0.8937、3-mer lookup 0.9335、window ridge 0.9349。単純な語彙lookupを超えるが、高精細な場を復元したとはいえず、同じheld-out集合をcheckpoint選択にも使っている。

## 重要なFigure/Table

### Figure 1 — 教師としての物理場と対照実験

- 示す内容: 配列・構造・場の関係、および共通encoderとfield専用decoder。
- 読み取り方: field経路は学習時のみ。下流probeは両条件とも同じ種類のencoder出力を読む。
- 主要点: 3-mer、幅64、33³場。fieldの有無を切る設計が主張の根拠となる。
- 重要性: 「推論時も構造を入力するモデル」という誤解を防ぐ。
- Markdown/HTML: 両方とも独自フロー図。公式GitHub掲載のoverview図も目視確認。
- 出典: [Figure 1](https://www.biorxiv.org/content/10.64898/2026.11.09.765464v2.full#F1)。原論文のCC BY-NC 4.0を確認済み。

### Table 2 — 組成を取り除いたfield追加効果

- 示す内容: ジペプチド組成を調整したpartial Spearmanの差と95%区間。
- 読み取り方: 差の区間が0をまたぐか、異なるheadで一致するかを見る。
- 主要点: human attention +0.0521、CNN +0.0330。mixedには頑健な改善なし。
- 重要性: 荷電残基の量など単純な組成だけを覚えた可能性に対する検証。
- Markdown/HTML: 本文の報告値に基づく独自表・区間図。原表画像は未取得。
- 出典: [Table 2とSection 5.2](https://www.biorxiv.org/content/10.64898/2026.11.09.765464v2.full#T2)。原論文ライセンス確認済み、CC BY-NC 4.0。

### Figure 4 — 天然変性とPPIへの転移

- 示す内容: pretraining overlap、CAID性能、PPIの3条件。
- 読み取り方: BioT内のfield有無と、大型モデル・既存専用手法との比較を区別する。
- 主要点: CAID 0.73→0.76 AUC-ROC、PPIは3条件中2条件で改善。Bernettは改善根拠にならない。
- 重要性: 物性表現の転移可能性と、タスク依存性を同時に示す。
- Markdown/HTML: 上記独自要約表と説明、原図リンク。原図自体は未取得。
- 出典: [Figure 4](https://www.biorxiv.org/content/10.64898/2026.11.09.765464v2.full#F4)。原論文ライセンス確認済み、CC BY-NC 4.0。

## Code / License / Weights

- コード公開: あり。実装種別: 公式。GitHub確認: 確認済み。
- GitHub URL: [patjiang/Biophysical-Transformer](https://github.com/patjiang/Biophysical-Transformer)。確認commit `90afc7d6a390f00bf5db558061639e235dfc4804`。
- GitHub以外のコードURL: 見つからず。
- リポジトリのライセンス: MIT。確認元: [LICENSE](https://github.com/patjiang/Biophysical-Transformer/blob/main/LICENSE)。論文のCC BY-NC 4.0とは別。
- Hugging Face URL: BioT自身のmodel/datasetは見つからず。種別: 該当なし。PPIデータの配布元としてREADMEが[danliu1226](https://huggingface.co/danliu1226)を案内しているが、BioT重みの配布先ではない。
- モデル重み・チェックポイント公開: あり。[checkpoints](https://github.com/patjiang/Biophysical-Transformer/tree/main/checkpoints)に`BioT_voxel_s0.safetensors`（epoch 75）と`BioT_novox_s0.safetensors`（epoch 79）。tree上で各11,747,948 bytesを確認。ロードによる検証は未実施。Releasesは空。
- データセット公開: 下流benchmarkは公開、BioT事前学習場コーパスは未公開・準備中。データセットURL: [FLIP](https://github.com/J-SNACKKB/FLIP)、[CAID実行手順](https://github.com/patjiang/Biophysical-Transformer/tree/main/tests/idr_bench)、[PPI実行手順](https://github.com/patjiang/Biophysical-Transformer/tree/main/tests/ppi_bench)。事前学習場の公開URLは未確定。
- 再現性メモ: 重みからの下流評価と、APBS教師を作って最初から学習する再現は別。後者は前処理・設定・コーパス不足で再現できない。MHC専用スクリプトは今回のtreeでは見つからず、本文のデータ記述も不足する。[1–3]

READMEは「checkpoint以降を再現可能」とするが、overlap auditはコーパスを要求する。READMEが同梱とする`overlap_audit/`は確認したtreeには見当たらない。また実行例の`run_all_ppi.sh`と実ファイル`runall_ppi.sh`などの名前の差がある。実行前に現物を確認すべきで、今回は学習・推論を実行していない。[2,3]

## 抗体研究・創薬への意味

**本ノートの考察:** 抗体の表面電荷、安定性、抗原との相補性を、配列のみで扱うモデルに学ばせる設計として参考になる。ただし本論文は抗体のCDR変異、親和性、凝集、発現、ヒト化を直接検証していない。MHC結合も抗体–抗原結合とは別の分子認識である。抗体へ応用するなら、抗体系列・抗原・測定条件を分けた評価で、field有無の同規模対照と比較したい。

## 限界と注意点

**著者の限界:** 事前学習runは各条件1回。field内容と一般的正則化を分けるshuffle教師・原子密度教師の対照がない。human特有の改善にはコーパスのヒト偏重（18.1%）も説明候補となる。場の極性と残基間の相対方向の拘束が弱く、3-mer長も固定。前処理・コーパス未公開で事前学習の完全再現ができない。[1, Section 6]

**本ノートの考察:** MHCの高い性能は興味深いが、データ由来、件数、分割、fieldなし対照が不足し、最も強い因果的証拠にはできない。ESMの事前学習への露出割合だけで性能差の原因を断定することもできない。パラメータ数は小さい一方、場生成と4×H100・80 epochsの負担があるため、計算全体が600倍安いことは示されていない。査読前のv2として、将来の改訂と再現実験を追う価値がある。

## この論文を読む上での前提知識

- Poisson–Boltzmann方程式: 電荷と溶媒・イオンの条件から静電ポテンシャルを求める連続体近似。
- 球面調和関数: 球面上の角度依存性を次数別に表す基底。ここでは向きによらない比較に用いる。
- 不変／等変: 入力を回したとき値が変わらない／出力も対応して回る性質。両者を区別する。
- 補助学習・帰納バイアス: 本来の下流ラベルとは別の課題で、表現が学びやすい性質を指定すること。
- Frozen probe: encoderを更新せず、その表現の上に小さい予測器だけを学習する評価。
- Partial Spearman: 組成などで説明される成分を除いた後の順位相関。通常のSpearmanとは別の指標。

## 今回この1報を選んだ理由

ユーザー指定のv2を、新着のタンパク質表現学習研究として採用した。物理シミュレーションの教師を配列モデルへ移す設計、同規模対照、組成調整、否定的結果を一緒に学べる。本文・考察・図・出典をこの論文専用にまとめた。

## 読む優先度

**High。** 物理的な教師をPLMに与える研究設計を学ぶ価値が高い。すぐに抗体予測へ使える完成モデルというより、再現性と因果的な比較を吟味しながら読む研究である。

## 自分用メモ

- humanのpaired評価を両checkpointで再現し、head seedとpretraining seedを分けて記録する。
- shuffle場・原子密度・静電場の3条件を同じ勾配規模で比べたい。
- MHCデータと実装の公開、事前学習コーパス公開を追う。
- 関連して読む: APBS、SOAP、METL、ESM、FLIP。実装入口は`src/eval_utils.py`と`tests/flip_meltome.py`。

## 関連キーワード

[[タンパク質言語モデル]] / [[静電ポテンシャル]] / [[物理情報学習]] / [[回転不変表現]] / [[熱安定性]] / [[MHC結合予測]]

## 検索ログ

2026-11-29。クエリはDOI、論文名、`"Biophysical Transformer" github Jiang`、`site:huggingface.co "Biophysical-Transformer"`。検索結果にはv1要約があったため、最終的な内容は指定v2本文を優先した。bioRxivの全文HTML、そこに含まれるAppendices A–O、全Figure/Tableのキャプションを確認。独立PDFは取得していない。Table 1/2/5の展開取得は429、Table 4は画像参照が解決せず、本文に記載された数値だけを採録した。原図ファイル取得も失敗したため、公式GitHubのoverview画像を目視確認し、納品図は独自要約とした。未取得の表の全行を確認済みとは扱わない。

公式GitHubのREADME、LICENSE、再帰tree、PPI README、Releasesを確認。checkpoint2個を確認し、Hugging FaceにBioT名の公式model/datasetは見つからなかった。コーパスについては論文とREADMEとも公開準備中であり、架空の配布URLを補わない。候補は指定1報のみ、新着枠として採用。

### 出典

1. [Jiang & Singharoy, bioRxiv v2本文・補足](https://www.biorxiv.org/content/10.64898/2026.11.09.765464v2.full)。2026-11-14公開。
2. [公式README](https://github.com/patjiang/Biophysical-Transformer/blob/main/README.md)／[LICENSE](https://github.com/patjiang/Biophysical-Transformer/blob/main/LICENSE)。
3. [公式repository](https://github.com/patjiang/Biophysical-Transformer)／[checkpoints](https://github.com/patjiang/Biophysical-Transformer/tree/main/checkpoints)／[PPI README](https://github.com/patjiang/Biophysical-Transformer/blob/main/tests/ppi_bench/README.md)／[Releases](https://github.com/patjiang/Biophysical-Transformer/releases)。

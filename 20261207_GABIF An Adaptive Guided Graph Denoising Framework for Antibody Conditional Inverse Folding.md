# GABIF: An Adaptive Guided Graph Denoising Framework for Antibody Conditional Inverse Folding

[HTMLビジュアルノート](20261207_GABIF%20An%20Adaptive%20Guided%20Graph%20Denoising%20Framework%20for%20Antibody%20Conditional%20Inverse%20Folding.html)

## まず何の論文か

GABIFは、抗体-抗原複合体の骨格構造を固定し、CDRのアミノ酸配列を作り直す「抗体逆フォールディング」の論文である。基盤は、残基をノード、空間的接触をエッジとするGraDe-IF由来の離散グラフ拡散モデルである。通常の逆フォールディングが天然配列らしさの再現に寄りやすい問題に対し、外部の親和性予測器ProAffinity-GNNの勾配を生成確率へ掛け、結合親和性の方向へ配列を誘導する。ノイズが大きい初期段階では予測器を信用せず、最後の1段だけ誘導するfinal-step guidanceが中心的な工夫である。SAbDab由来3,377ユニークPDB IDでGraDe-IFを抗体向けにfine-tuneし、IgGMが公開した59複合体のSAb-23H2-Ab benchmarkで6 CDRを個別に再設計した。GABIFの全CDR平均CAARは0.668でAntiFold 0.723を下回る一方、mutation success rateは0.883、RMSDは12.226、TM-scoreは0.753で、配列の新規性と全体構造の両立を狙う結果になった。独立のAlphaBind評価では、HER2 CDR-H3設計群がDMS群やAntiFold群より低いtransformed Kdを示したが、野生型を上回ってはいない。ProAffinity-GNN内の評価ではfinal-step guidanceのΔpKaは-0.005、全step誘導は-0.010だが、全step誘導は構造指標を悪化させる。したがって本論文の「親和性改善」は、主に無誘導モデルやDMS群に対する予測上の改善であり、野生型超えや実測親和性改善を意味しない。wet-lab検証はなく、成果はすべてin silicoである。一方、著者公式GitHubには推論・学習コード、GABIF重み、ProAffinity-GNN重み、splitがあり、実装上の不足まで含めて追跡できる新着研究である。[1-3]

## 書誌情報

- URL/DOI: [arXiv:2611.29935](https://arxiv.org/abs/2611.29935) / [10.48550/arXiv.2611.29935](https://doi.org/10.48550/arXiv.2611.29935)
- 公開日/更新日: 2026-11-23、v1（arXiv公式APIとPDFで確認）
- 著者・所属: Mingwei Liu、Xiao Liu（equal contribution）、Kai Yi、Feng Tan、Yu Guang Wang。Shanghai Jiao Tong University、MRC Laboratory of Molecular Biology、Merck
- 掲載誌/プレプリントサーバー: arXiv、q-bio.QM、査読前
- リサーチ日: 2026-12-07（日本時間）
- 分類: 新着 / モデル起点 / 抗体配列生成・最適化

## 背景と問題設定

逆フォールディングは、与えられた三次元骨格に適合する配列を生成する問題である。抗体ではframeworkの折りたたみを保つだけでなく、CDRの多様性、抗原との界面、親和性、特異性、developabilityまで同時に考える必要がある。AntiFold、DiffAb、IgGMなどは構造条件付きで抗体配列を生成できるが、天然抗体分布の学習やnative sequence recoveryを中心に評価すると、「天然らしいが目的物性は改善しない」候補を大量に作る可能性がある。[1]

通常は生成後に別の予測器で多数をscreenする。GABIFはこの二段階を近づけ、生成の途中に目的物性の勾配を入れる。画像拡散におけるclassifier guidanceを、離散アミノ酸と抗体-抗原親和性へ置き換えた発想である。ただし、親和性予測器自体が誤ると、その誤差を積極的に利用するreward hackingが起こりうる。本論文の評価価値は、生成器の配列回復・構造保持だけでなく、内部guideと独立judgeを分けようとした点にある。

## この論文のコアアイデア

入力はIMGT番号付き抗体-抗原複合体PDBである。各残基をノード、接触関係をエッジとするグラフを作り、抗体の指定領域（H1/H2/H3、L1/L2/L3、全CDR、H/L全体など）のアミノ酸ラベルだけを離散拡散でノイズ化する。D3PM型のforward processではone-hot配列を一様分布へ近づけ、EGNNを使うreverse processでは骨格座標とグラフ特徴を条件に配列確率を復元する。DDIM型のstep skippingにより、500段の学習過程を既定step size 50でsampleする。[1,2]

誘導時にはProAffinity-GNNが抗体-抗原の分子内・分子間グラフとESM-2埋め込みから親和性を予測し、目標親和性との誤差勾配をアミノ酸確率へ戻す。コード上は softmax(-α × gradient) を無誘導の遷移確率へ掛けて正規化する。αは既定300である。全stepにguideをかけると高ノイズ配列に対する予測器の誤差が増幅されるため、著者は最後の低ノイズ段だけguideを有効にする。これがfinal-step guidanceである。[1,2]

**独自フロー（原論文Figure 1・2の転載ではない）**

> 複合体PDB・IMGT番号 → 残基グラフと固定骨格 → CDR配列を離散noise化 → EGNN/GraDe-IFでdenoise → 最終段だけProAffinity-GNN勾配を合成 → 指定CDRの変異配列

## 手法の詳細

- 入力データ: 抗体H/L鎖と抗原鎖を含むIMGT番号付きPDB。骨格座標、残基属性、距離・ペプチド結合などのedge特徴。guideにはProAffinity-GNN用の分子内/分子間graphとH/L/抗原FASTAも必要。
- 出力: 指定領域を再設計した抗体H/L配列、変異数、guide使用時は予測親和性。新規複合体座標そのものは出力の中心ではない。
- モデル/アルゴリズム: GraDe-IF由来EGNN denoiser + D3PM離散拡散 + DDIM sampling + ProAffinity-GNN regressor guidance。
- 特徴量・表現学習: 残基one-hot、3D座標、物理化学属性、距離edge。ProAffinity-GNN側はESM-2 t33 650M表現と分子内/分子間GNN。
- 学習方法: CATHで学習されたGraDe-IFをSAbDab抗体-抗原複合体でfine-tune。READMEの設定はlearning rate 1e-4、weight decay 1e-2、batch 64、200k steps。src/train.shはlr 5e-4、wd 1e-5を指定しており、READMEと実行scriptの設定が一致しない。[2]
- 損失関数・目的関数: denoiserはnative amino acid分布を復元するcross-entropy/離散拡散目的。guideはProAffinity-GNN予測とtargetのMSE勾配を利用。
- 推論方法: 500 timesteps、step size 50、sample数は論文評価で1 CDRあたり10。CLI既定は50でREADME説明の「default 10」と不一致。guidance scale α=300。
- ベースライン: AntiFold、DiffAb、IgGM、元のGraDe-IF、抗体fine-tuneのみ、full-step guidance。
- 評価指標: CAAR、MSR、RMSD、TM-score、lDDT、DockQ、ProAffinity-GNNのΔpKa、AlphaBindのtransformed Kd。
- 実装上の重要点: AlphaFold3で全設計の複合体構造を予測し、WT予測のlDDT >0.8だけを構造評価に残す。何件が残ったかは本文にない。GABIF実行にはGABIF repoだけでなく、ProAffinity-GNN形式の前処理が必要である。[1,2]

## データセットと評価設計

| 段階 | データと規模 | 評価上の意味 |
|---|---|---|
| GABIF fine-tune | SAbDab由来3,377ユニークPDB ID | 抗体のsequence-structure分布を学ぶ |
| guide regressor | SAbDabの抗体-抗原複合体、親和性付き >700 | ProAffinity-GNNを抗体向けに調整 |
| 6 CDR benchmark | IgGMのSAb-23H2-Ab、59複合体 | 各抗体・各CDRにつき10 mutants |
| 構造評価 | AlphaFold3でWTとmutant複合体を予測 | WT lDDT >0.8の対象のみ、残数未記載 |
| 独立親和性judge | AlphaBindのHER2 DMS >36,000値、PDB 1n8z | 各モデルのH3 mutants 50本を評価 |

論文はSAb-23H2-Abの評価対象がGABIF学習データと重ならないことを確認したとする。一方、公開 antibody_split.pt を直接検査すると、list長はtrain 3,416 / valid 197 / test 566、ユニークPDB IDは2,831 / 197 / 507だった。train-testのPDB ID overlapは0だが、train-validは80、valid-testは78で、各list内にも重複がある。1つのPDBに複数complex/chainがある可能性はあるものの、PDB ID単位のvalidation独立性は保たれていない。このsplit artifactと、59件benchmarkの厳密なIDリストは別物であり、後者はrepo内に独立ファイルとして見つからなかった。[2]

比較モデルはそれぞれ別の学習データ・splitを持つ。著者自身もdata leakageの可能性を明記し、GABIFとIgGMだけはbenchmarkとの重複なしを確認したと述べる。AntiFold/DiffAbについて同等の検証結果は示されない。さらに、独立judgeのAlphaBindはHER2 1n8z専用DMSで学習されているため、抗原横断の親和性汎化を評価していない。

## 主要結果

### 6 CDR平均

| 指標 | GABIF | AntiFold | DiffAb | IgGM | 読み方 |
|---|---:|---:|---:|---:|---|
| CAAR ↑ | 0.668 | **0.723** | 0.677 | 0.603 | native配列回復。GABIFは最良でない |
| MSR ↑ | **0.883** | 0.837 | 0.830 | **0.883** | nativeと異なる配列を作れた割合 |
| RMSD ↓ | **12.226** | 12.815 | 12.957 | 12.659 | GABIF最良。ただしWT自体10.043 |
| TM-score ↑ | **0.753** | 0.750 | 0.746 | 0.745 | GABIF最良、差は小さい |
| lDDT ↑ | 0.837 | **0.840** | **0.840** | 0.835 | GABIFは僅差で下 |
| DockQ ↑ | 0.580 | **0.586** | 0.582 | 0.566 | GABIFは僅差で下 |

GABIFはCAAR最高ではなく、「nativeを最もよく再現するモデル」とは言えない。MSRはIgGMと同率最高で、RMSD/TM-scoreは最良、lDDT/DockQは僅差で劣る。この組合せを、著者はfidelityとdiversityのbalanceと解釈する。H3ではCAAR 0.541、MSR 1.000、RMSD 13.601、TM-score 0.721、DockQ 0.518で、RMSD/TM-score/DockQは4モデル中最良だった。[1]

### guidance ablation

| 版 | CAAR ↑ | MSR ↑ | ΔpKa ↓ | RMSD ↓ | TM-score ↑ | DockQ ↑ |
|---|---:|---:|---:|---:|---:|---:|
| 元GraDe-IF | 0.464 | **0.973** | +0.016 | 12.519 | 0.745 | 0.563 |
| antibody fine-tuneのみ | **0.677** | 0.867 | +0.004 | 12.458 | 0.749 | 0.576 |
| final-step guidance | 0.668 | 0.883 | -0.005 | **12.226** | **0.753** | **0.580** |
| full-step guidance | 0.634 | 0.905 | **-0.010** | 12.735 | 0.747 | 0.575 |

fine-tuneでCAARは0.464→0.677へ上がる。guideを強めるほど内部予測上のΔpKaは改善するが、full-stepではRMSDが12.735へ悪化する。final-stepは予測親和性の改善量を半分程度に抑える代わりに、表の構造指標を最もよく保つ。これは「guideは強いほど良い」ではなく、予測器が信頼できる低noise領域だけで使うべきという主張を支える。[1]

### 独立AlphaBind評価

Figure 3のtransformed Kdは低いほどよい。箱ひげ図ではDMS群が最も高く、GABIFはDMSとAntiFoldより低い。IgGMはGABIFより低い一方、DiffAbの多くはnativeと同じ配列を出し、WT線と重なる。最重要の注意は、GABIF・AntiFold・IgGMの分布も大半がWT線より高く、WTより良い親和性を独立judgeが示したわけではない点である。Appendix Figure C1では、無誘導→final-step→full-stepとguideを強めるほどAlphaBind Kdも低下するが、やはりWTを超えない。したがって独立predictorはguideの相対順位を支持するが、therapeutic leadの実改善を証明しない。[1]

## 重要なFigure/Table

### Figure 2 - denoiserと親和性guideの合流

- Figure/Table番号: Figure 2
- 何を示しているか: 上段のGraDe-IF/EGNNが配列確率を出し、下段のProAffinity-GNNが分子内・分子間graphから親和性勾配を返す二枝構造。
- 読み取り方: generatorとoracleを分け、oracleのgradientをreverse transitionに合成する。原論文の図はfull architectureを示すが、採用版では最後のstepだけ合成する。
- 主要な数値・傾向: α=300、denoising step size 50。ProAffinity学習には親和性付き>700 complexes。
- なぜ重要か: 「生成後screen」ではなく「生成中optimization」であることが最も明確に分かる。
- Markdown内での扱い: 独自フロー文。
- HTML内での扱い: 独自の二枝フロー図。
- 出典URL: [arXiv PDF p.8](https://arxiv.org/pdf/2611.29935#page=8)
- ライセンス確認: arXiv APIにCreative Commons license要素がなく、再利用条件を確認できないため原図は転載しない。

### Table 1 - 新規性と構造保持のtrade-off

- Figure/Table番号: Table 1
- 何を示しているか: 59複合体・6 CDR・各10 mutantsについて、配列とAlphaFold3構造の指標を4モデルで比較。
- 読み取り方: CAARとMSRは逆向きになりやすい。構造4指標も同じ順位ではないので、単一の「勝者」にまとめない。
- 主要な数値・傾向: GABIF CAAR 0.668、MSR 0.883、RMSD 12.226、TM-score 0.753、lDDT 0.837、DockQ 0.580。
- なぜ重要か: GABIFの強みがnative recoveryではなく、変異成功率と構造保持のbalanceにあると分かる。
- Markdown内での扱い: 必要列だけ再構成した表。
- HTML内での扱い: metric tableと独自bar chart。
- 出典URL: [arXiv PDF p.9](https://arxiv.org/pdf/2611.29935#page=9)
- ライセンス確認: 未確認。原表を画像として転載しない。

### Figure 3 / Figure C1 / Table 2 - guideは効くがWT超えではない

- Figure/Table番号: Figure 3、Appendix Figure C1、Table 2
- 何を示しているか: AlphaBindによるモデル間・ablation間のHER2 H3親和性予測と、内部guideのΔpKa、構造指標。
- 読み取り方: transformed KdとΔpKaはいずれも低いほどよい。赤破線のWTを基準に読む。
- 主要な数値・傾向: final-step ΔpKa -0.005、full-step -0.010。full-stepのRMSD 12.735はfinal-step 12.226より悪い。AlphaBind図ではGABIF分布はDMSより良いがWTより悪い。
- なぜ重要か: property guidanceの有効範囲と、oracle最適化を実測改善へ読み替えてはいけない境界を同時に示す。
- Markdown内での扱い: 独自要約表と読み解き。
- HTML内での扱い: 独自trade-off図とWT基準の注意box。
- 出典URL: [arXiv PDF p.11-14](https://arxiv.org/pdf/2611.29935#page=11)
- ライセンス確認: 未確認。原図は転載しない。

## Code / License / Weights

- コード公開: あり
- GitHub URL: [Mintanxon/GABIF](https://github.com/Mintanxon/GABIF)
- GitHub以外のコードURL: 見つからず
- 実装種別: 著者公式
- GitHub確認: 確認済み。main e938451、repository tree 74 entries、release 0件
- リポジトリのライセンス: **ライセンス未記載**。LICENSE/COPYINGファイル、README license節、GitHub repository metadataのlicenseはいずれもなし。公開閲覧できても、再利用・改変・商用利用の許諾が明示されたことにはならない
- ライセンス確認元: GitHub tree / README / repository metadata
- Hugging Face URL: 関連する公式GABIF model/datasetは見つからず
- Hugging Face種別: 該当なし。APIのGABIF検索で出た同名文字列は別分野のユーザー/モデル
- モデル重み・チェックポイント公開: あり
- 重み公開URL: [GABIF weights directory](https://github.com/Mintanxon/GABIF/tree/main/diffusion/results/weight)（BLOSUM_3M_small_antibody.pt 約59 MBほか2件）、[ProAffinity-GNN antibody checkpoint](https://github.com/Mintanxon/GABIF/blob/main/diffusion/antibody/model_antibody.pkl)（約27 MB）
- データセット公開: 一部あり
- データセットURL: [固定split](https://github.com/Mintanxon/GABIF/blob/main/antibody_split.pt)、[dataset directory](https://github.com/Mintanxon/GABIF/tree/main/dataset)。全SAbDab構造、>700 affinity dataset、59件benchmark一式はrepoに同梱されず、SAbDabまたはIgGM側の取得・前処理が必要
- 再現性メモ: READMEはenvironment.ymlを指定するが実ファイルはenvironment.yaml。環境はaarch64のconda packageとx86_64用PyG wheel URLを混在させ、移植性に注意が必要。CLI既定model pathは存在しないUNIFORM_3M_small_antibody.ptで、実際の抗体fine-tuned weightはBLOSUM_3M_small_antibody.ptのため-m指定が必要。README設定とsrc/train.shのlr/weight decayも一致しない。推論コードは動作検証まで実施していない。[2,3]

## 抗体研究・創薬への意味

GABIFの価値は、抗体生成器を「天然分布を再現する装置」から「目的関数で方向付ける装置」へ変える設計パターンにある。親和性だけでなく、aggregation、viscosity、polyspecificity、immunogenicityなどのdifferentiable predictorへ交換できる可能性がある。特にCDRを固定骨格上で部分再設計するため、既存leadの局所最適化や、構造仮説を維持したlibrary生成に接続しやすい。

一方、創薬で必要なのはoracleを下げる配列ではなく、発現し、折りたたまれ、実測で結合し、望ましい機能を示す分子である。GABIFの結果は、guideの使い方を比較する計算実験として読むのが適切で、hit rateやaffinity maturationの代替ではない。実用化には、複数oracleのensemble、uncertainty penalty、WT近傍制約、developability filter、wet-lab active learningが必要になる。

## 限界と注意点

**著者が本文で認める点:** 標準化された抗体design splitがなく、他モデルの学習データ重複を完全に排除できない。親和性評価は第三者predictorであり、実験測定ではない。高noise段のclassifier predictionは不安定で、full-step guidanceは構造を壊しうる。将来課題としてmulti-objective protein optimizationを挙げる。[1]

**本ノートで追加した注意:**

- AlphaBind独立評価でもGABIFはWTより良くない。論文のhigher affinityをWT超えと読まない。
- guideとjudgeは別モデルだが、どちらも既存抗体-抗原データに依存する計算予測器であり、真に独立した実験oracleではない。
- HER2 1n8zの1抗原・H3だけの親和性評価で、抗原横断、他CDR、full-length IgG、developabilityは評価しない。
- AlphaFold3評価でWT lDDT >0.8に絞った後のsample数が記載されない。選択後母数が分からず、精度の不確実性も示されない。
- 59 complexes × 10 samplesという規模で、統計的検定やbootstrap confidence intervalはない。
- 全体RMSDがWTでも10.043 Åと大きく、局所CDR品質だけでなく複合体配置の誤差を強く含む可能性がある。
- 公開splitにはPDB IDの重複とtrain-valid / valid-test overlapがある。train-test overlapは0だが、validation利用を含む完全な独立性は弱い。
- repositoryに明示licenseがなく、商用・再配布・派生実装には権利確認が必要。

## この論文を読む上での前提知識

- **逆フォールディング:** 三次元骨格から適合するアミノ酸配列を推定・生成する問題。structure predictionの逆向きに近い。
- **CDR:** 抗体可変領域の6本のloop。特にH3は長さ・配列・構造の多様性が高く、抗原特異性に強く関わる。
- **離散拡散（D3PM）:** 連続Gaussian noiseではなく、カテゴリ変数の遷移行列でアミノ酸labelを壊し、reverse processで戻す。
- **classifier/regressor guidance:** 外部predictorのgradientを生成分布へ足し、目的propertyの方向へsampleを寄せる方法。
- **EGNN:** 回転・並進に対して整合する幾何graph neural network。座標系の置き方に依存しにくい。
- **CAARとMSR:** native CDR配列を回復した割合と、nativeと異なる変異を作れた割合。高CAARと高MSRはtrade-offになりやすい。
- **DockQ / TM-score / lDDT / RMSD:** interface、global fold、local distance、座標偏差を別々に測る構造指標。単一指標だけでは結論を出さない。
- **Kd:** 解離定数。通常は低いほど強い結合。本論文のtransformed Kdも図中矢印に従い低いほどよい。

## 今回この1報を選んだ理由

2026-11-23公開で、前回索引（11月29日）に未収録の新着である。MIMOSAやOFAntibodyなど実験性の強い候補もあったが、GABIFは「生成器へproperty predictorを直接組み込む」という今後の抗体最適化で重要な考え方を、ablation付きで学べる。公式コード、GABIF重み、guide重み、splitが公開され、論文の主張だけでなく実行入口と再現性の穴まで確認できる点を優先した。最近の採用が実験設計・ベンチマーク・物理ベース最適化に寄っていたため、今回は新着の生成モデル枠を補う。

## 読む優先度

**High。** 抗体生成に親和性・developability oracleをどう接続するかを考える人には直接的である。ただし結論は「実験で高親和性抗体を得た」ではなく、「予測器誘導の適用時点が構造とのtrade-offを左右した」と読むべきである。

## 自分用メモ

- まずREADMEの誤ったdefault pathを避け、-m diffusion/results/weight/BLOSUM_3M_small_antibody.ptで無誘導demoを確認する。
- guide実行前にProAffinity-GNN graph生成、ESM-2 650M download、model_antibody.pklの入出力を単独検証する。
- 公開splitはPDB IDで再集計し、chain/complex単位の重複かを調べる。
- AlphaBindの同一1n8z DMSでWTを超える設計が本当に0本か、公開raw predictionsを著者へ確認したい。
- 関連して読む: GraDe-IF、ProAffinity-GNN、DiffAb、AntiFold、IgGM、AlphaBind、MIMOSA。
- Obsidian link候補: [[抗体逆フォールディング]]、[[離散拡散]]、[[property-guided generation]]、[[oracle hacking]]、[[CDR-H3]]。

## 関連キーワード

[[GABIF]] / [[GraDe-IF]] / [[ProAffinity-GNN]] / [[AlphaBind]] / [[SAbDab]] / [[抗体配列生成]] / [[親和性最適化]] / [[EGNN]]

## 検索ログ

2026-12-07 JST実施。前回memoryと00_selected_papers.mdを照合し、11月29日までの既収録論文を除外した。新着検索は site:biorxiv.org antibody artificial intelligence machine learning December 2026、site:arxiv.org antibody design generative model December 2026、site:pubmed.ncbi.nlm.nih.gov antibody machine learning 2026 December、antibody 2026 GitHub generative design を使用した。候補はGABIF、MIMOSA、OFAntibody、TiDE-Ab、SANDAN、MDMADなど。最終的に、11月23日公開の新着性、property-guided discrete diffusionの学習価値、公式code/weights/split公開を理由にGABIF 1報だけを採用した。

arXiv abstract/HTML、公式PDF 19ページを確認し、全ページを120 dpi PNGへrenderした。本文Figure 1-3、Table 1-2、Appendix Algorithm 1、Figure C1とmetric定義を確認した。arXiv APIに明示的Creative Commons license要素がなく、Figure再利用条件を確認できなかったため、原図は保存・転載せず、Markdownは独自表とフロー、HTMLは独自flow/bar/trade-off図を用いる。

コード探索は GABIF antibody conditional inverse folding GitHub、GitHub repository tree/API、README、inverse_folding_antibody.py、gradeif_antibody.py、proaffinity_gnn.py、environment.yaml、src/train.sh、Releasesを確認した。公式repoを一時cloneし、74 entries、重み4件（GABIF系3、ProAffinity 1）、release 0、license metadataなしを確認した。antibody_split.ptは内部pickleを読み、list/unique数とPDB ID overlapを再集計した。Hugging Face公式APIでmodels/datasetsをGABIF検索したが、関連する公式公開は見つからなかった。コードは依存環境を構築せず、推論実行は未実施。

### 出典

1. [arXiv abstract/HTML](https://arxiv.org/abs/2611.29935) / [公式PDF](https://arxiv.org/pdf/2611.29935) - Methods、Experiments、Figure 1-3、Table 1-2、Appendix A-C。
2. [公式GitHub](https://github.com/Mintanxon/GABIF) / [README](https://github.com/Mintanxon/GABIF/blob/main/README.md) / [inference entry](https://github.com/Mintanxon/GABIF/blob/main/diffusion/inverse_folding_antibody.py) / [weights](https://github.com/Mintanxon/GABIF/tree/main/diffusion/results/weight)。
3. [ProAffinity-GNN公式GitHub](https://github.com/legendzzy/ProAffinity-GNN) / [SAbDab](https://opig.stats.ox.ac.uk/webapps/sabdab-sabpred/sabdab) / [IgGM](https://openreview.net/forum?id=zmmfsJpYcq) / [AlphaBind preprint](https://doi.org/10.1101/2024.11.11.622872)。

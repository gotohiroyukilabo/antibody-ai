# Accelerating high-concentration monoclonal antibody development with large-scale viscosity data and ensemble deep learning

[HTMLビジュアルノート](20261228_Accelerating%20high-concentration%20monoclonal%20antibody%20development%20with%20large-scale%20viscosity%20data%20and%20ensemble%20deep%20learning.html)

## まず何の論文か

DeepViscosityは、モノクローナル抗体の重鎖・軽鎖可変領域の配列から、150 mg/mLで粘度が20 cPを超えるかを分類するモデルである。少量の液に多くの抗体を含める製剤では、粘度の上昇が濃縮や投与の実務上の制約になる。著者らはAstraZenecaの229抗体を共通の製剤条件で測定し、教師データを作った。配列をDeepSPで表面電荷・疎水性に関連する30個の記述子へ変換し、それらを102個のニューラルネットワークで評価する。内部検証では可変領域が似た配列をグループ化し、毎回1グループを保留した。論文報告の内部検証正解率は88.2%だった。外部のLai 16件では14件正解したが、高粘度6件のうち2件を見逃した。Apgar 38件では89.5%の正解率を得た一方、低粘度4件をすべて高粘度と判定した。コードと重みは公開されており、社内229件の完全な学習データは非公開である。製剤条件や抗体系列が変わるときは、正解率に加えて各クラスを何件拾えたかを読む必要がある。 [本文 PDF](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf)

## 書誌情報

- 論文 [10.1080/19420862.2025.2483944](https://doi.org/10.1080/19420862.2025.2483944)
- 公開日は2025年4月1日（オンライン）。2025年3月19日受理。
- Lateefat A. Kalejaye、Jia-Min Chu、I-En Wu、Bismark Amofah ほか、全20名。所属はStevens Institute of TechnologyとAstraZeneca。責任著者はNeil ModyとPin-Kuang Lai。 [PubMed](https://pubmed.ncbi.nlm.nih.gov/40170162/)
- 掲載は *mAbs* 17(1), 2483944（査読済み）。
- リサーチ日 2026年12月28日（日本時間）。分類は基盤 / モデル起点。対象は高濃度抗体溶液の粘度。

## 背景と問題設定

皮下投与を想定した高濃度の抗体溶液では、粘度が高いと濃縮・ろ過・送液の負担や、デバイスから押し出す際の抵抗が増える。粘度を早期に実測するには、候補ごとに十分な精製試料を用意して濃縮する必要がある。先行研究は可変領域の電荷や疎水性、MD由来の表面記述子を使っていたが、報告によって測定濃度・製剤条件・候補構成が異なり、小規模な学習例で得た閾値の移植には不確実性がある。DeepSCMは配列から表面の負電荷指標を推定する。今回の研究は、同一条件の測定を229件に揃え、正負の電荷と疎水性の局所指標を組み合わせた。 [本文 Introduction](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=1)

## この論文のコアアイデア

粘度ラベルを学ぶ前に、配列を物理的に解釈できる少数の特徴へ変換する。DeepSPはMDから算出した動的平均の表面特性を教師として学んだ畳み込みネットワークで、VHとVLの配列から、正電荷、負電荷、疎水性の各記述子を10領域ずつ推定する。粘度分類器はこの30値を入力に、複数の領域にまたがる特徴の組み合わせを学ぶ。配列から推論する際は候補ごとの構造生成やMDが不要なので、先に実測候補の優先度を付けられる。分類の出力が対応するのは、150 mg/mLで20 cPを境にした測定結果である。 [本文 Figure 4](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=5) · [DeepSP原著](https://doi.org/10.1016/j.csbj.2024.05.029)

## 手法の詳細

1. **入力と表現**。抗体の重鎖・軽鎖可変領域（VH・VL）をIMGTで番号付けして整列する。DeepSPは六つのCDR、CDR全体、VH、VL、Fv全体に対して、SAP（疎水性の寄与）とSCM（正・負の表面電荷）の記述子を推定する。論文は同じ指標をMDから直接計算した場合との平均相関を0.89と報告した。 [本文 Figure 2](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=3) · [補足 Table S1・Figure S2](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/KMAB_A_2483944_SM3465.docx)
2. **分類器と学習**。各ANNは30入力、全結合隠れ層128 → 64 → 32 → 16（tanh）、sigmoidの1出力。損失は二値交差エントロピー、学習率は0.0001、バッチサイズ16、50エポック。検証正解率を基準に構成を選び、KerasのModelCheckpointで保存した。比較実験ではロジスティック回帰、SVC、決定木、ランダムフォレスト、勾配ブースティング、KNN、ナイーブベイズ2種、XGBoostとANNを見た。 [本文 Methods](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=9)
3. **推論と閾値**。公開PythonコードはDeepSP出力を同梱scalerで変換し、102モデルが返す高粘度確率の平均と標準偏差を計算する。平均0.5以上を高粘度と判定する。Discussionにある多数決という表現よりも、Resultsと実装の確率平均が処理を正確に表す。標準偏差はアンサンブル内の予測のばらつきであり、個々の予測の信頼区間としての校正は未確認。 [公式推論コード](https://github.com/Lailabcode/DeepViscosity/blob/main/deepviscosity_predictor.py)

## データセットと評価設計

| データセット | 用途 | 総数 | 低粘度（≤20 cP） | 高粘度（>20 cP） |
|---|---|---:|---:|---:|
| DV_mAb_229 | 学習・グループ単位内部検証 | 229 | 162 | 67 |
| Lai_mAb_16 | 既報の外部評価 | 16 | 10 | 6 |
| Apgar_mAb_38 | 既報の外部評価 | 38 | 4 | 34 |

DV_mAb_229は150 mg/mL、20 mM histidine-HCl、pH 6.0で、コーンプレート型レオメーターを用いて測定した。軽鎖型別の高粘度割合はκで20/133（15.0%）、λで47/96（49.0%）だった。Apgarはhistidine/sucrose、pH 5.8で測定され、同セット内は配列同一性が高い。濃度は揃っていても、抗体の構成と溶液条件の両方が外部セットで変わる。 [本文 Figures 1・3](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=2) · [補足 Figures S1・S9](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/KMAB_A_2483944_SM3465.docx)

内部検証ではVHとVLを連結した配列を基にレーベンシュタイン距離と完全連結の階層クラスタリングを使い、デンドログラムを距離75で切って102グループを作った。26群に複数抗体が属し、76群は1件ずつ。各回101群で学習し、残り1群を評価する。これはランダム分割より近縁配列が学習側と検証側に分かれるリスクを抑える設計である。抗原や抗体系統のラベルを基準とした分割や、独立した社内の最終テストについては記載を確認できなかった。比較は正解率、クラス別precision・recall・F1、PR曲線で行った。 [本文 Methods](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=9) · [補足クラスタCSV](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/KMAB_A_2483944_SM4906.csv)

## 主要結果

| モデル | Lai（n=16）正解率 | Apgar（n=38）正解率 |
|---|---:|---:|
| DeepViscosity | 87.5%（14/16） | 89.5%（34/38） |
| DeepSCM | 75.0%（12/16） | 86.8%（33/38） |
| Sharma | 68.75%（11/16） | 89.5%（34/38） |
| TAP | 56.25%（9/16） | 78.9%（30/38） |
| 全件を各集合の多数クラスとした場合（再計算） | 62.5%（10/16） | 89.5%（34/38） |

Laiでは低粘度を10/10、高粘度を4/6拾った。Apgarでは高粘度を34/34拾い、低粘度は0/4だった。感度を両クラスで平均するbalanced accuracyをこの内訳から算出するとLaiは83.3%、Apgarは50.0%となる。論文報告の内部検証88.2%と、学習データに対する80.7%は集計・評価の種類が異なる。学習側の80.7%は独立評価の結果として扱えない。 [本文 Figures 3・5](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=4) · [補足 Figure S10](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/KMAB_A_2483944_SM3465.docx)

- **表現の比較**。LaiでDeepSP記述子を使うANNは14/16正解、MD由来の対応する記述子を使うANNは13/16正解した。Figure 2bのone-hot ANNはLaiで正解率約0.69、内部検証約0.58。少数データで物理記述子を圧縮表現に使う利点を示唆するが、MDとの差は1件で、表現一般の優劣を確定する比較規模ではない。 [本文 Figure 2](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=3) · [補足 Figure S8](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/KMAB_A_2483944_SM3465.docx)
- **AUPRCの記載差**。Results本文はLaiのDeepSP ANNが最高の0.90と述べるが、Figure 2cの凡例では0.90は決定木、ANNは0.72である。正解率の比較はFigure 3・5に基づき、ANNのAUPRCが最良という結論は保留する。ApgarのPR曲線も高粘度が34/38と多数を占めることを踏まえて読む。 [本文 Figure 2c](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=3)
- **実測の補助指標と解釈**。拡散相互作用パラメータkDと粘度の相関はr = −0.49で、kDによる閾値分類は社内データで79%正解した。SHAP上位には重鎖CDR2とFv全体のSAP、軽鎖CDR3の正電荷、軽鎖可変領域の負電荷などが挙がる。寄与はこのモデルの予測に対するもので、個々の特徴と粘度の因果関係を検証してはいない。 [本文 Figures 6・7](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=6)

## 重要なFigure/Table

| 図表 | 何を示すか・読み方 | 主要点と読む理由 | ノートでの扱い |
|---|---|---|---|
| [Figure 4](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=5) と [Table S1](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/KMAB_A_2483944_SM3465.docx) | 30特徴の由来と、それを受ける1個のANNの層構成を照合する。 | 物理記述子を予測するDeepSPと、粘度を判定するANNの役割を区別できる。Figure 4の×102は別々の保留グループで学習したANNの数。 | Markdownは手順、HTMLは独自フロー。 |
| [Figure 3](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=4) | 横軸は予測クラス、縦軸は実測粘度。20 cPの線と予測クラスが食い違う点を数える。 | Laiは高粘度2件の見逃し。Apgarは低粘度4件をすべて高と判定。類似抗体だけのセットで正解率が何を隠すか分かる。 | Markdownは内訳、HTMLはFigure S10も使って混同行列を再構成。 |
| [Figure 5](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=5) | 同じ外部集合に対する4手法の予測を比較する。 | LaiではDeepViscosityがDeepSCMより2件多く正解。ApgarではSharmaと同率。小さい分母と多数派基準を併記して差を読む。 | Markdownは比較表、HTMLは分母付きの独自比較図。 |

原論文のライセンスは確認済み（CC BY-NC 4.0）。HTMLの図は報告値と分類内訳から新たに作図した。 [ライセンス記載・本文1ページ](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=1)

## Code / License / Weights

| 項目 | 確認結果 |
|---|---|
| コード公開・種別・GitHub確認 | あり、著者公式、確認済み。 [Lailabcode/DeepViscosity](https://github.com/Lailabcode/DeepViscosity) |
| GitHub以外のコードURL・入口 | 論文掲載の[公式Webデモ](https://devpred.onrender.com/DeepViscosity)。稼働・推論結果は未検証。著者の[予測ノートブック](https://github.com/Lailabcode/DeepViscosity/blob/main/DeepViscosity_Predictor.ipynb)も利用案内あり。 |
| リポジトリのライセンス・確認元 | MIT。 [LICENSE](https://github.com/Lailabcode/DeepViscosity/blob/main/LICENSE) |
| Hugging Face URL・種別 | 固有の公式配布は見つからず。モデル・データセット・SpaceのAPIでDeepViscosityを検索し、いずれも0件。 [Hugging Face 検索](https://huggingface.co/models?search=DeepViscosity) |
| 重み公開 | あり。ANN 102件（HDF5と対応するJSON）、DeepSP CNN 3件（HDF5とJSON）、scalerをmainブランチで確認。 [ANN](https://github.com/Lailabcode/DeepViscosity/tree/main/DeepViscosity_ANN_ensemble_models) · [DeepSP](https://github.com/Lailabcode/DeepViscosity/tree/main/DeepSP_CNN_model) · [scaler](https://github.com/Lailabcode/DeepViscosity/tree/main/DeepViscosity_scaler) |
| データセット公開・URL | 一部公開。学習用DV_mAb_229の完全な配列と実測値の対応は非公開。 [補足のクラスタ別CSV（102行）](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/KMAB_A_2483944_SM4906.csv) · [外部データの出典 Apgar](https://pmc.ncbi.nlm.nih.gov/articles/PMC7205207/) · [Lai 2021](https://pubmed.ncbi.nlm.nih.gov/33450157/) · [Lai 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC8794240/) |
| 再現性メモ | 公開済み重みを使う推論の構成は確認できる。学習パネルが非公開なので、論文と同じ再学習と独立監査には制約がある。READMEはANARCIからANARCIIへの移行に伴う番号付けと予測値の差を指摘。モデルは未実行。 [README](https://github.com/Lailabcode/DeepViscosity/blob/main/README.md) · [Releases](https://github.com/Lailabcode/DeepViscosity/releases) |

## 抗体研究・創薬への意味

この研究は、抗原結合や親和性を評価した後に、製剤上の粘度リスクをどのように初期評価へ加えられるかを示す。効能が似た候補が多い場合、物性予測は限られたレオメーター測定枠を配分する情報の一つになる。その際は、測定条件を揃えた手元のデータで、候補を落とす閾値付近の誤分類を把握する必要がある。特に同一系列を多数比べる場面では、系列内で低粘度候補を拾えるか、高粘度候補を通過させないかを個別に数えると用途に合う。 [本文 Discussion](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=7)

## 限界と注意点

**著者が挙げた限界。** Fvのみを入力にするため、定常領域やアイソタイプ・サブクラスの影響は明示的に扱えない。同一親抗体に由来する近縁変異体の挙動を十分に表せない可能性があり、クラス不均衡も残る。Apgarの溶液条件と配列同一性が訓練パネルと異なることが、失敗の候補として挙げられている。 [本文 Results・Discussion](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=4)

**精読時の評価。** Laiの2件の誤りはいずれも高粘度を低と判定したもので、低リスクと予測しても実測を省く根拠には弱い。Apgarではバッファー、抗体系列、クラス比率が同時に変わったため、どの要因が性能低下を起こしたかは特定できない。κ/λでも基礎比率が異なるため、軽鎖型だけの単純ベースラインと型別・系列別の性能があると、30記述子の追加価値を読みやすい。内部検証はモデル選択にも使用され、外部テストは小標本である。150 mg/mLと20 cPという境界から得た二値出力を、他濃度での粘度値や、製剤・デバイスの適否へ直接外挿する根拠は示されていない。 [本文 Figures 1–5](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf#page=2) · [補足 Figures S1・S10](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/KMAB_A_2483944_SM3465.docx)

## この論文を読む上での前提知識

- **Fv / VH / VL / CDR**。重鎖と軽鎖の可変領域（VH・VL）が対をなす部分がFvで、それぞれ三つのCDRを含む。ここでは配列入力の範囲と特徴の集約領域を指す。
- **粘度（cP）**。流動への抵抗を表す。濃度、溶液組成や測定条件に依存し、1 cP = 1 mPa·sである。
- **SCM / SAP**。SCMは抗体表面における局所的な電荷の分布、SAPは局所的な露出疎水性の集積を反映する記述子。DeepSPはMDから得る指標の近似器である。
- **Leave-one-group-out**。観測をグループ化し、毎回1グループを丸ごと保留する交差検証。配列が近い候補の見かけ上の予測しやすさを抑えることを狙う。
- **Recall・balanced accuracy・AUPRC**。Recallは実測であるクラスに属するものをどれだけ拾ったか。Balanced accuracyはクラス別recallの平均、AUPRCは閾値を動かしたときのprecision–recall曲線下面積で、陽性クラスの比率によって基準も変わる。
- **SHAP**。入力特徴がモデルの出力をどちら向きに動かしたかを推定する。測定粘度を操作した実験の効果量とは区別して読む。

## 今回この1報を選んだ理由

最近の収録には生成モデルと多物性ベンチマークが続いた。今回は2025年の基盤寄りの査読論文を選び、単一物性・共通濃度・外部検証という設定を深掘りした。PROPERMABは物性横断の比較候補、PfAbNetは低データの先行例で、DeepViscosityは公開重みがあり、外部セットの高い見かけの正解率とクラス別の失敗を図表で突き合わせられる点で選んだ。 [PROPERMAB](https://doi.org/10.1080/19420862.2025.2474521) · [PfAbNet](https://pmc.ncbi.nlm.nih.gov/articles/PMC9941094/)

## 読む優先度

**High**。高濃度抗体の初期評価に配列モデルを使う人、または少数・不均衡データで評価指標を選ぶ人にとって、Figure 3と補足Figure S10を合わせて読む価値が高い。DeepSPから物理指標を借りる設計と、Apgarで起きた分類の偏りを同じ評価の中で確認できる。

## 自分用メモ

- 製剤条件を揃えた手元評価では、系列単位の保留、クラス別recall、balanced accuracy、多数派ベースラインを記録する。
- 次にDeepSP原著で30記述子の対象領域、MDとの照合方法、記述子別の誤差を確認する。 [DeepSP](https://doi.org/10.1016/j.csbj.2024.05.029)
- FLAb2の大規模な物性横断評価と対にして読む。 [[20261214_FLAb2 Benchmarking reveals that protein AI models cannot yet consistently predict developability properties]]
- 公開実装の入口はREADME、推論ノートブック、scaler、ANNの重み。結果を比較するときは、番号付けバックエンドと重みの版を記録する。 [公式リポジトリ](https://github.com/Lailabcode/DeepViscosity)

## 関連キーワード

抗体developability、粘度、皮下投与、DeepViscosity、DeepSP、Fv、SCM、SAP、クラス不均衡、系列分割、アンサンブル。

## 検索ログ

- PubMed・PMC・出版社・SciSpaceで高濃度抗体の粘度予測を検索。クエリは「high-concentration monoclonal antibody viscosity machine learning external test」「DeepViscosity PROPERMAB PfAbNet」。DeepViscosity、PROPERMAB、PfAbNetを候補とし、前回との重複をObsidian索引・実行記録で確認した。
- 書誌と公開日を[PubMed](https://pubmed.ncbi.nlm.nih.gov/40170162/)・[出版社](https://doi.org/10.1080/19420862.2025.2483944)で照合。PMC配布の[PDF全12ページ](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.pdf)、[本文XML](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/PMC12128653.1.xml)、本文Figures 1–7、[補足Table S1・Figures S1–S14](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/KMAB_A_2483944_SM3465.docx)、[クラスタ要約CSV](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/KMAB_A_2483944_SM4906.csv)および[比較用の補足テキスト](https://pmc-oa-opendata.s3.amazonaws.com/PMC12128653.1/KMAB_A_2483944_SM4905.txt)の公開を確認。
- 「DeepViscosity GitHub Hugging Face weights」「2483944 supplementary figshare zenodo」とHugging Face APIのモデル・データ・Spaceを検索。[公式実装](https://github.com/Lailabcode/DeepViscosity)のファイル一覧、推論コード、LICENSE、Releases、重みフォルダを確認。最終モデルの配布元はGitHub main。

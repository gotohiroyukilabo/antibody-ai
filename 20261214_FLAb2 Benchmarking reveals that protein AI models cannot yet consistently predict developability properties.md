# FLAb2: Benchmarking reveals that protein AI models cannot yet consistently predict developability properties

[HTMLビジュアルノート](20261214_FLAb2%20Benchmarking%20reveals%20that%20protein%20AI%20models%20cannot%20yet%20consistently%20predict%20developability%20properties.html)

## まず何の論文か

FLAb2は、抗体の「結合するか」だけでなく、医薬品として作れて、保存でき、体内で望ましく振る舞うかというdevelopabilityを横断評価する公開ベンチマークである。著者らは32研究から400万超の抗体測定値を集め、熱安定性、発現、凝集、結合親和性、薬物動態、polyreactivity、免疫原性の7領域をまとめた。30種のタンパク質AIモデルおよび物理・配列ベース指標を、追加学習なしのzero-shotと、実験値で回帰器を学習するfew-shotの両方で比較した。結論はかなり厳しく、zero-shotではモデル–データセット相関の約80%が有意にならず、7物性すべてに一貫して強いモデルはなかった。モデル全体のzero-shot最良はIgFoldでも平均Spearman ρ=0.12にとどまり、上位5%候補の平均precisionも全モデル平均0.06とほぼランダム水準だった。さらに、言語モデルの見かけの予測力の約37%はgermlineからの距離で説明され、物理特性そのものより進化的な「自然らしさ」を手掛かりにしていることが示された。一方、実験ラベルでfew-shot学習すると最良モデル群の平均ρは0.56へ上がり、germline biasも大きく減った。ただし、1,000件規模の学習データがあればone-hot表現が10億パラメータ級モデルに匹敵し、モデルサイズよりラベル付きデータの量・構成が重要だった。FLAb2は「単一の万能developability score」を期待するのではなく、物性ごとに検証済みのoracleを使い分けるべきだと示す。データ、スコアリングスクリプト、事前計算結果はGitHub releaseとZenodoで公開され、今後の抗体生成モデルの評価基盤としてすぐ利用できる。

## 書誌情報

- URL/DOI: [10.1016/j.patter.2026.101713](https://doi.org/10.1016/j.patter.2026.101713) / [PubMed](https://pubmed.ncbi.nlm.nih.gov/43101183/) / [PMC全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC13810281/)
- 公開日/更新日: 2026-11-02 online、2026-11-13 eCollection
- 著者・所属: Michael Chungyoun, Jeffrey J. Gray; Johns Hopkins University, Department of Chemical and Biomolecular Engineeringほか
- 掲載誌/プレプリントサーバー: Patterns 7(11), 101713（査読済み）。前版はbioRxiv DOI [10.64898/2025.12.27.696706](https://doi.org/10.64898/2025.12.27.696706)
- リサーチ日: 2026-12-14（JST）
- 分類: 新着 / ベンチマーク・データセット

## 背景と問題設定

抗体生成モデルの多くは、配列回復率、構造妥当性、言語モデル尤度、計算上の結合スコアなどで候補を選ぶ。しかし治療抗体の失敗原因は親和性だけではない。低発現、凝集、低い熱安定性、速いclearance、非特異的結合、抗薬物抗体誘導などは製造・投与・安全性を左右する。従来のProteinGym、FLIP、TAPEなどは一般タンパク質を主対象とし、抗体を除外していた。一方、AbRank、AbAgym、AbBiBenchなどの抗体ベンチマークは主に結合親和性へ集中していた。

初代FLAbは約3万測定、6物性、6モデルだった。FLAb2は400万超、7領域、30モデルへ拡張し、単にleaderboardを作るのではなく、モデル構造、事前学習データ、表現、パラメータ数、germline biasのどれが性能に効くかを分解した。重要な問題設定は「自然抗体らしい配列を高く評価するモデル尤度は、本当にdevelopabilityを表しているのか」である。

## この論文のコアアイデア

各公開研究の抗体重鎖配列、可能なら軽鎖配列、実験fitness値を共通形式にそろえ、同一の評価パイプラインへ流す。zero-shotでは、重鎖・軽鎖を各モデルで採点し、平均perplexityまたは構造・物理スコアと実験値のSpearman相関を求める。few-shotでは、各鎖の埋め込みを結合・poolingし、2層全結合回帰器を80/10/10分割で学習する。評価はデータセットごとに行い、異なる単位や分布を持つ測定値を無理に一つへ混ぜない。

さらに、モデルscoreとfitnessの相関からgermline edit distanceの影響をpartial correlationで除き、「予測力」のうち自然配列への近さで説明される部分を推定する。この解析により、巨大モデルが物理法則を学んだという解釈と、進化的頻度を近道として使っているという解釈を切り分けた。

## 手法の詳細

- 入力データ: 可変領域の重鎖配列、軽鎖配列（VHHは重鎖のみ）、実験assay値。構造系モデルではChai-1等で予測構造を用意する。
- 出力: zero-shotはperplexity、構造尤度、エネルギー、電荷などのscore。few-shotは実験fitnessの回帰値。
- モデル/アルゴリズム: decoder系IgLM・ProGen2、encoder系AntiBERTy・AbLang-2・ESM-2・ISM、inverse folding系AbMPNN・ESM-IF・ProteinMPNN、構造予測系IgFold・ABodyBuilder2・Boltz-2・Chai-1。物理・単純baselineとしてPyRosetta、DeepSP、BioPython電荷等。
- 特徴量・表現学習: sequence-only、structure-informed embedding、inverse-folding likelihood、one-hot表現を比較。
- 学習方法: zero-shotは追加学習なし。few-shotは重鎖・軽鎖embeddingを連結・poolingし、2層MLP回帰器を学習。
- 損失関数・目的関数: few-shot回帰の詳細損失は本文要約では明示される範囲が限られ、実装スクリプト参照が必要。zero-shotは学習なし。
- 推論方法: dataset単位で全配列を採点。望ましい方向が正の相関になるよう一部assay値の向きを反転。
- ベースライン: one-hot、BioPythonのcharge/aromaticity等、PyRosetta total energy、DeepSP。
- 評価指標: Spearman ρ、p値、Precision@k（k=5%, 10%, 20%）、germline distanceを制御したpartial correlation。
- 実装上の重要点: zero-shotはn<5のdatasetを除外。few-shotは80/10/10、3 random seeds平均、同一配列がtrain/testへ跨らないようにし、test最小10件。抗原情報は全モデルに与えない。

## データセットと評価設計

- 使用データセット名: Fitness Landscape for Antibodies 2（FLAb2）。
- 規模: 32研究、400万超の抗体、論文解析では240 datasets。2026-12-14時点のliving repository READMEは241 datasets・300万超assay pointsと表記しており、論文release v1.0.0との集計定義・更新時点を分けて扱う必要がある。
- 対象内訳: 熱安定性、発現、凝集、結合、薬物動態、polyreactivity、免疫原性の7領域。結合は22研究から集まり、全体の大半を占める。
- 分割: few-shotはdataset内の80/10/10 random split。重複配列のtrain/test跨りは除く。
- リーク対策: 同一配列の重複防止はあるが、配列cluster、germline family、抗原、研究campaign単位の分割ではない。近縁変異体間の情報共有は残る。
- 評価指標: datasetごとのSpearman ρと有意性、Precision@k。モデル比較の主解析では5モデル以上で有意相関が得られたdatasetへ絞る。
- ベースラインや比較対象: 30のAI・biophysical scoring variants、one-hot few-shot、電荷等の単純指標。
- 妥当性: assayごとにrank相関を取る設計は異種単位を扱ううえで妥当で、同一パイプライン比較の価値が高い。一方、p値は多重比較補正なしで、5モデル有意という選別は「評価しやすいdataset」を後から選ぶため、全データへの一般化性能とは異なる。論文自身も閾値感度を解析し、閾値5/10/20/25で最良zero-shotモデルがIgFold/ProGen2 Medium/AntiBERTy/IgLMと入れ替わることを示している。

## 主要結果

1. **zero-shotの大半は失敗**: ISM 650Mが最多の有意相関94件を得たが、全datasetの39%にすぎない。モデル平均の有意相関率は免疫原性51%、発現35%、熱安定性24%、結合20%、凝集17%、polyreactivity 16%、薬物動態14%だった。
2. **万能モデルなし**: 全体最良のIgFoldでも平均ρ=0.12。物性別にはChai-1が熱安定性ρ=0.45、ESM2 150Mが発現ρ=0.44、BioPython charge pH 7.4が凝集ρ=0.29・薬物動態ρ=0.59・polyreactivity ρ=0.18、ProGen2 Mediumが免疫原性ρ=0.34で最良だった。Chai-1は凝集ではρ=-0.17となり、得意物性は転移しない。
3. **top候補濃縮も弱い**: zero-shot Precision@5%は全モデル平均0.06、全物性平均で0.12を超えるモデルなし。k=10%で平均0.10、k=20%で0.18と、ランダム順位の期待値に近かった。
4. **germline shortcut**: germline距離を制御すると言語モデルの見かけの予測力は査読後最終版で約37%低下した（プレプリント解析では平均40%と記載）。物理ベースscoreの影響は小さく、言語モデルほど進化的頻度に依存していた。
5. **few-shotは改善**: 最良全体はESM2 3BとISM 3Bでともに平均ρ=0.56。物性別ではISM uc30 650Mの熱安定性ρ=0.75、ESM2 35M/ISM 3Bの発現ρ=0.56、ISM uc30pdb 650Mの凝集ρ=0.66、ISM 3Bの結合ρ=0.61、ESM2 150Mの免疫原性ρ=0.49だった。
6. **大きさよりデータ**: 1,000件超ならone-hot＋MLPがmillion/billion parameter表現と同等。著者の実務推奨は、<300件なら大規模PLM embedding、>1,000件ならone-hotも有力、である。

## 重要なFigure/Table

### Figure 4: benchmarking pipeline

- 何を示しているか: zero-shotとfew-shotの入力、score/embedding、評価までの流れ。
- 読み取り方: zero-shotは「自然らしさ」と実験値の単調関係、few-shotは実験ラベルを使った回帰後のholdout順位を測る。
- 主要な数値・傾向: 80/10/10分割、3 seed、同一配列のtrain/test重複なし、test≥10、抗原入力なし。
- なぜ重要か: 結合予測も抗原非依存であり、絶対的な抗体–抗原相互作用モデルの評価ではないことが分かる。
- Markdown内での扱い: 独自の要約表
- HTML内での扱い: 原論文Figure 4を参考にした独自フロー図（原図転載ではない）
- 出典URL: [PMC Figure 4を含む全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC13810281/)
- ライセンス確認: 確認済み（論文CC BY 4.0）

### Figure 6 / Table S5: zero-shot performance

- 何を示しているか: 物性別のzero-shot Spearman相関と最良モデル。
- 読み取り方: ρが1に近いほど望ましいが、物性ごとにtop modelが変わり、全体値は低い。
- 主要な数値・傾向: IgFold全体ρ=0.12、Chai-1熱安定性0.45、ESM2 150M発現0.44、単純電荷が薬物動態0.59。
- なぜ重要か: 複雑なfoundation modelが単純物理指標を常に上回るという前提を崩す。
- Markdown内での扱い: 独自の要約表
- HTML内での扱い: 独自横棒チャート
- 出典URL: [論文](https://doi.org/10.1016/j.patter.2026.101713)
- ライセンス確認: 確認済み（論文CC BY 4.0）

### Figure 7 / Figure 9: shortcutとscale

- 何を示しているか: germline distance制御前後の相関、およびfew-shot性能とparameter数。
- 読み取り方: partial correlationの低下が大きいほどgermline signal依存が強い。parameter数に対し性能が単調増加しなければscale則は成立しない。
- 主要な数値・傾向: 言語モデルの見かけの予測力の約37%をgermline距離が説明。1,000件規模ではone-hotが巨大モデルと同等。
- なぜ重要か: 「PLMがdevelopabilityの物理を学んだ」とする解釈に直接ブレーキをかける。
- Markdown内での扱い: 独自の要約表
- HTML内での扱い: 独自比較カードとデータ量別decision chart
- 出典URL: [PubMed](https://pubmed.ncbi.nlm.nih.gov/43101183/)
- ライセンス確認: 確認済み（論文CC BY 4.0）

## Code / License / Weights

- コード公開: あり
- GitHub URL: [Graylab/FLAb](https://github.com/Graylab/FLAb)
- GitHub以外のコードURL: [Zenodo record 21580361](https://zenodo.org/records/21580361)
- 実装種別: 公式 / 著者実装
- GitHub確認: 確認済み（release [v1.0.0](https://github.com/Graylab/FLAb/releases/tag/v1.0.0)）
- リポジトリのライセンス: リポジトリ全体の単一コードライセンスは未記載。root LICENSEは各datasetの個別licenseをdata/READMEで確認するよう記すのみ。再配布データはCC BY 4.0、CC BY-NC 4.0、CC BY-NC-ND 4.0、MIT、Clear BSD等が混在するため、商用・改変利用はファイルごとに確認が必要。
- ライセンス確認元: [GitHubのLICENSEファイル](https://github.com/Graylab/FLAb/blob/main/LICENSE) / [data/README](https://github.com/Graylab/FLAb/blob/main/data/README.md) / 論文Data and code availability
- Hugging Face URL: FLAb2公式Hubは見つからず。再配布不可の解析対象GDPa1は[Hugging Face](https://huggingface.co/datasets/ginkgo-datapoints/GDPa1)から学術利用者が取得する。
- Hugging Face種別: dataset（外部原データ）
- モデル重み・チェックポイント公開: 該当なし（FLAb2固有の学習済み生成モデルはない）。評価対象モデルの重みは各上流projectから別途取得し、一部は`~/models/`への配置を想定。
- 重み公開URL: 該当なし
- データセット公開: あり
- データセットURL: [GitHub data](https://github.com/Graylab/FLAb/tree/main/data) / [Zenodo DOI 10.5281/zenodo.21580361](https://doi.org/10.5281/zenodo.21580361)
- 再現性メモ: CSV、zero-shot/few-shot scripts、事前計算結果、environment yamlがある点は強い。上流モデルごとに環境・重み・GPU要件が異なる。Ginkgo GDPa1とNaturalAntibodyデータはFLAb2 repoへ再配布されず、提供元規約に従い別取得する。rootに汎用コードlicenseがないため、コード再利用条件は明瞭とは言いにくい。

## 抗体研究・創薬への意味

生成抗体の候補選抜で、単一PLM perplexityを「developability score」と呼ぶのは危険である。熱安定性、凝集、薬物動態、免疫原性は入力に必要な文脈も測定機構も違う。FLAb2は、物性ごとに検証し、可能なら対象campaignの少量実験データで校正し、単純電荷・one-hot baselineを必ず含めるべきだと示す。

特に親和性設計では抗原情報なしのscoreが弱いことは当然でもある。抗体–抗原複合体、host cell、投与個体などのcontextを入れる次世代oracleと、sequence-onlyで十分な内在性物性を分けて設計する必要がある。また、生成モデルの「human-likeness」は免疫原性に有用な場合がある一方、他物性の因果的理解と混同してはいけない。

## 限界と注意点

**著者が述べる限界**

- 30モデルの構成が均等でなく、structure-informed modelと抗体特化modelが少ない。
- datasetの一部は2–20配列と極小で、相関が不安定。n=5–20のleave-one-out解析では一部で単一点除外が大きく順位を変えた。
- assay条件・replicate variance・signal-to-noiseの標準化がなく、達成可能な性能上限を推定できない。
- 大規模datasetは近縁変異体中心、小規模datasetは多様という偏りがあり、「大規模かつ配列多様」なdatasetがない。
- batch effectがあり、同じ抗体でもformatやDSF/nanoDSFの違いでTmが7.6–13°Cずれる例がある。

**精読して気づく限界**

- 「400万超」の多くは結合、しかも少数抗原に集中するため、7物性を均等に400万件学べるわけではない。
- few-shotはrandom splitで、同一配列は除くが近縁変異体や同じcampaignを跨ぐ。新規抗原・新規clonotypeへの外挿性能を直接測っていない。
- p<0.05を大量に比較するが主解析のcountは多重比較補正なし。5-model cutoffは結果を安定化する一方、評価容易なdatasetへの選択biasを導入する。
- 結合タスクに抗原情報がなく、抗体単独の自然さと親和性の相関を測っている。抗原条件付きbinding oracleの否定とは区別すべきである。
- repositoryはliving benchmarkで、論文の240 datasets/400万超と現在READMEの241 datasets/300万超assay pointsが一致しない。論文再現にはv1.0.0を固定すべきである。
- J.J.G.はIgLM/IgFoldの発明者で、Rosetta関連の利益相反が開示されている。

## この論文を読む上での前提知識

- **Developability**: 抗体が高親和性であるだけでなく、発現・製造・保存・投与・体内動態・安全性の条件を満たす性質の総称。
- **Zero-shot / few-shot**: zero-shotは対象assayのラベルを使わず採点し、few-shotは少数〜中規模の実験ラベルで下流回帰器を学ぶ。
- **Perplexity**: 言語モデルが配列をどれだけ「ありそう」と見るかの尺度。自然らしさは示すが、目的物性の因果的scoreとは限らない。
- **Spearman相関**: 値の絶対差でなく順位の単調一致を見る。assay単位が異なるfitness landscape比較に向く。
- **Partial correlation**: 第三変数の影響を統計的に除き、残る二変数の関係を見る。ここではgermline distanceを制御する。
- **Germline distance**: 抗体配列が推定生殖細胞系列から何変異離れているか。言語モデルがhuman-likenessの近道として使いやすい。
- **Precision@k**: 上位k%に選んだ候補のうち、本当に高fitnessなものの割合。実際のscreeningで重要。

## 今回この1報を選んだ理由

2026-12-07の前回採用GABIFが生成・最適化側だったため、今回はその出力をどう評価するかという相補的な基盤を選んだ。FLAb2は2026年11月の査読済み新着であり、400万超の公開測定、30モデル、zero/few-shot、germline biasまで含む学習価値の高いベンチマークである。12月9日にRosetta Commonsが実務解説を公開し、公式releaseとZenodoも揃った。大規模モデル優位という直感に反するnegative resultを、単純baselineと実験値で示す点も長期的価値が高い。

## 読む優先度

**High**。抗体生成・最適化論文のdevelopability主張を監査する共通物差しになる。個別モデルの順位より、「物性別評価」「germline shortcut」「data量がscaleより重要」という3点を押さえるだけでも、今後の論文読解と実験計画が変わる。

## 自分用メモ

- 後で深掘りしたい点: v1.0.0の`ft_combined_data.csv`からdataset size、sequence identity、assay別に再集計する。
- 関連して読むべき論文: 初代FLAb、AbBiBench、ProteinGym、Ginkgo GDPa1、PROPHET-Ab。
- 実装を触る場合の入口: `data/README.md`でlicenseとfitness方向を確認し、`models/README.md`のESM2 150M例から開始する。
- Obsidianでリンクしたいキーワード: [[developability]], [[germline bias]], [[zero-shot]], [[few-shot]], [[Protein language model]], [[antibody benchmark]]

## 関連キーワード

- antibody developability
- fitness landscape
- protein language model
- germline distance
- zero-shot prediction
- few-shot regression
- multi-property optimization
- assay heterogeneity

## 検索ログ

- 検索したデータベース/クエリ: PubMed、PMC、bioRxiv、arXiv、Crossref相当検索、GitHub、Hugging Face、Zenodo。`antibody design machine learning December 2026`、`FLAb2 antibody benchmark GitHub`、`FLAb2 dataset Zenodo Hugging Face`、`10.1016/j.patter.2026.101713`。
- 候補にした論文: FLAb2、An antigen-specific protein language model guides CDR optimization、SprintX、OFAntibody、SANDAN、MIMOSA。
- 最終的にこの1報を採用した理由: 査読済み、公開data/code、7物性横断、30モデル、negative resultとshortcut解析があり、前回の生成モデル論文を補完するため。
- 新着論文と基盤論文のバランス: 新着枠。2025年プレプリントの査読後最終版が2026-11-02公開され、Methods・Figure・precision解析が強化された版を対象にした。
- PDF/HTML/Supplementary: PMC最終版HTML/XML、Figure 1–9、Methods S1、Supplementary Table/Figureの本文参照を確認。プレプリント版とのFigure番号・germline寄与値の違いも照合した。
- Figure/Table確認URLとライセンス: [PMC最終版](https://pmc.ncbi.nlm.nih.gov/articles/PMC13810281/)、CC BY 4.0。原図は使わず、報告値と概念から独自図を作成。
- GitHub/コード検索: `Graylab FLAb FLAb2 GitHub`、release、root LICENSE、data README、models READMEを確認。
- 確認したGitHub URL: [repository](https://github.com/Graylab/FLAb)、[v1.0.0](https://github.com/Graylab/FLAb/releases/tag/v1.0.0)
- 確認したHugging Face URL: 公式FLAb2 Hubは見つからず。外部データ[GDPa1](https://huggingface.co/datasets/ginkgo-datapoints/GDPa1)を確認。
- 確認したその他URL: [Zenodo](https://zenodo.org/records/21580361)、[Rosetta Commons解説](https://rosettacommons.org/2026/12/09/benchmarking-antibody-ml-models-how-flab2-evaluates-developability-predictions/)
- リポジトリライセンスの確認元: root LICENSEとdata/README。単一code licenseなし、datasetごとに異なる。
- モデル重み・チェックポイントの確認先: repository README/models README、GitHub release、Zenodo、Hugging Face検索。FLAb2固有checkpointは該当なし。

# Latent-X3: Antibody Design for Frontier Therapeutic Challenges

[HTMLビジュアルノート](20261221_Latent-X3%20Antibody%20Design%20for%20Frontier%20Therapeutic%20Challenges.html)

## まず何の論文か

Latent-X3は、標的結合だけでなく、膜タンパク質の機能制御、1残基差の識別、bispecific化、設計どおりの結合様式までをzero-shotで狙う抗体設計モデルの技術報告である。VHHと通常の重軽鎖Fvを生成し、実験的なaffinity maturationやdisplay選抜を挟まず、計算で選んだ候補を直接合成して評価した。24の治療関連抗原では、各標的・各formatにつき96-well plate 1枚の設計を試し、全標的でKD < 1 µMのbinderを得た。21/24標的ではKD < 100 nM、標的ごとのbest KD中央値は5.21 nMだった。膜標的ではµ-opioid receptor（µOR）agonist、GLP-1R/CCR5 antagonist、Kv1.3 inhibitorを得て、単なる結合から機能へ踏み込んだ。KRAS G12V–HLA-A*11:01に対するFabをT-cell engagerへ組み込み、36設計から得たLL_pmhc_U4はG12V peptide-loaded cellをEC50 2.38 pMで選択的に排除した。独立に設計したbinding armを3種類のbispecific形式へ組み、52 construct中40で両標的のaffinity fit、うち37で抗原添加順序の両方における同時結合を確認した。さらに、X線結晶構造1件とcryo-EM構造2件は設計複合体とCα RMSD 0.9–1.3 Å、DockQ 0.80–0.88で一致した。一方、モデルarchitecture、学習データ、loss、候補選抜、抗体配列、code、weightsは公開されず、結果は全著者が所属するLatent Labsによる非盲検・自社評価である。したがって本論文は、抗体design capabilityの到達点としては重要だが、再現可能なmodel paperや独立benchmarkとして読むべきではない。

## 書誌情報

- URL/DOI: [arXiv:2612.28900](https://arxiv.org/abs/2612.28900) / [10.48550/arXiv.2612.28900](https://doi.org/10.48550/arXiv.2612.28900)
- 公開日/更新日: 2026-12-17（v1、UTC）。原稿表紙の日付は2026-12-10
- 著者・所属: Latent Labs Team（Daniella Pretorius、Simon Mathis、Rebecca Bartke-Croughan、Amir Motmaen、Bridget Li、Rokas Elijošius、James Vuckovic、Jonathan Crabbé、Henry Kenlay、Prasanth Kumar、Akshay Subramanian、Alex Bridgland、David Li、Mária Vlachynská、Oliver Turnbull、Ward Haddadin、Sean Thompson、Jake Vikoren、Alexander W. R. Nelson、Aishaini Puvanendran、Amedra Basgaran、Paul F. Jaeger、Simon A. A. Kohl）; Latent Labs, London / San Francisco
- 掲載誌/プレプリントサーバー: arXiv q-bio.BM（査読前）
- リサーチ日: 2026-12-21（JST）
- 分類: 新着 / モデル起点 / 実験検証
- 論文ライセンス: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## 背景と問題設定

de novo抗体設計は、既知抗体のaffinity maturationから、標的構造とepitopeを与えて新しい結合分子を作る段階へ進んだ。しかし「SPRで結合した」だけでは治療抗体の価値は限定的である。実際のprogramでは、膜上の受容体を望む方向へ作動させること、正常proteinやwild-type peptideを避けること、bispecificなど別formatへ移しても両armが働くこと、設計したepitopeとorientationを本当に再現することが必要になる。

Latent-X1はminibinderとmacrocycle、Latent-X2は高affinity・低いex vivo immunogenicity signalを持つ抗体のzero-shot設計を報告した。Latent-X3はその次段階として、①GPCR/ion channel機能、②KRAS G12V neoantigenの1残基識別、③3種のbispecific format、④近縁human protein間のselectivity、⑤実験構造、⑥24標的での再現性、を一つのmodel familyで検証する。

## この論文のコアアイデア

標的の構造情報、狙うsurface/epitope、抗体format、必要な機能や避けるhomologueを設計条件として与え、VHHまたはFvの配列と複合体構造を同時に提案する。候補はdisplay libraryで選抜せず、計算後に少数を直接CHO発現して、SPR/BLI、cell-surface binding、cAMP assay、patch clamp、T-cell cytotoxicity、X線/cryo-EMへ進める。

ただし、この説明は実験結果とplatform資料から読める操作レベルの像である。Latent-X3固有のnetwork architecture、target/epitope encoding、生成過程、training objective、data composition、parameter数、sampling、ranking/filteringは論文に書かれていない。「zero-shot」は対象標的の実験ラベルで最適化しない意味だが、training cutoff、近縁構造との重複監査、候補selection ruleを第三者が検証できない。

## 手法の詳細

- 入力データ: 少なくとも標的配列/構造、設計epitopeまたはhotspot、抗体format、campaignごとの機能・selectivity条件。DLL3とLRRC15では予測標的構造を使用。正確なinput schemaは未確認。
- 出力: VHHまたはVH/VL配列と、標的に結合した設計複合体model。具体的な出力file形式は未確認。
- モデル/アルゴリズム: Latent-X3。architecture、parameter数、学習data、学習cutoffの詳細は未開示。
- 特徴量・表現学習: atom-levelの結合geometryを扱うことは設計構造と前世代論文から示唆されるが、Latent-X3固有の表現は未確認。
- 学習方法: 未確認。対象campaignで実験的affinity maturationを行わないzero-shot設定。
- 損失関数・目的関数: 未確認。
- 推論方法: 標的と目的を指定してVHH/Fv候補を生成し、計算的に候補選抜後、直接合成。生成数、filter、ranking ruleは未確認。
- ベースライン: 同一標的・同一budgetでのRFantibody、Germinal、Origin-1等の直接比較はなし。機能assayではDAMGO、3F52、maraviroc、dalazatideをreference controlに使用。
- 評価指標: KD、binder hit rate、EC50/IC50、target-level hit rate、homologue非結合率、bispecific dual-binding率、SEC monomer、PAIA-OVA、Cα RMSD、DockQ。
- 実装上の重要点: 抗体はCHO等で発現。benchmark affinityはCarterra HT-SPRで5点濃度系列・1:1 fit、代表subsetをBiacore 8Kで直交確認。binding hitはpositive callかつKD < 1 µM。

## データセットと評価設計

- 使用データセット名: 公開benchmark datasetではなく、Latent Labsが設計した複数のprospective campaign。
- 24標的benchmark: TNFα、UBC9、CD27、14-3-3ε、CD20、GLP-1R、SAE1、CTLA-4、14-3-3β、TIGIT、PD-L1、IL-19、COL6A3、SOMA、B7-H3、LAG-3、TfR1、CD16A、LOXL2、DLL3、leptin、4-1BB、CD19、LRRC15。
- 規模: 各標的・各format（VHH/IgG）につき96-well plate 1枚。全体の合成・成功発現数は表として未提示。binder-level hit rateは標的別1.6–56%。
- 構造precedent: antibody–target complex既知、protein–target complexはあるが抗体complexなし、protein complex自体なし、epitope precedentなし、の4群。protein complexなしのDLL3/LRRC15は予測構造から設計。
- 膜標的: CXCR4 183、µOR 223、CCR5 92、GLP-1R 94、Kv1.3 92、SGLT1 188設計をprimary screen。機能assayへは強いbinderのsubsetを進めた。
- pMHC: KRAS G12V 9-mer–HLA-A*11:01に36 Fabを設計し、anti-CD3を持つ2+2 TCEとして直接評価。
- bispecific: TIGIT、CTLA-4、PD-L1、CD27 armを独立設計し、KiH、arm-swap IgG、IgG–scFvの52 constructを組み立てた。
- specificity: 7標的×VHH/IgG各48設計を、近縁human protein panelに対してSPR評価。on-target KD < 1 µMとなった123 binderをselectivity解析。
- train/validation/test: model学習splitは未開示。24標的panelも事前登録・blind testではなく、selection criteriaと失敗campaignの有無を監査できない。
- リーク対策: COL6A3 complexがtraining cutoff後に公開され、campaign開始時にも未認識だったとの個別説明はある。全標的のsequence/structure similarity auditはなし。
- 妥当性: 多様なwet-lab readoutと直交SPR・実験構造は強い。一方、同一組織による非盲検評価、baselineなし、配列/score非公開のため、model間の優劣や外部再現性を定量評価する設計ではない。

## 主要結果

1. **24/24標的でsub-µM binder**: 全標的でKD < 1 µM、21/24でKD < 100 nM。best KDの中央値5.21 nM。6標的でsub-nMを得た。UBC9 156 pM、GLP-1R 788 pM、TNFα 109 pM、CD27 293 pM、CD20 658 pM。ただし後3つはoligomer/avidity影響の可能性が明記される。
2. **構造precedentがなくても結合**: antibody complexなしのUBC9で156 pM、protein complex自体なしのDLL3/LRRC15で26 nM/561 nM、epitope precedentなしのIL-19/COL6A3/LOXL2で5/5/22 nM。
3. **膜proteinの機能制御**: µOR agonist LL_mem_R6/K2はEC50 18.9/20.8 nMで、DAMGO 6.0 nMの約4倍以内、最大応答の約80%。GLP-1R antagonist LL_mem_W3/P4はIC50 4.7/6.0 nMでreference 3F52の5.9 nMと同等。CCR5 antagonistはIC50 87.9 nMだが最大阻害はmaravirocの約30%。Kv1.3 inhibitorはIC50 270–380 nMで、dalazatide 0.189 nMより約1,400倍弱い。
4. **pMHC 1残基差を機能で識別**: 36 Fab中3 binder。LL_pmhc_U4はG12V-loaded cellをEC50 2.38 pMでkillし、WT-loaded cellはno-engager controlと同様に増殖。LL_pmhc_E9はEC50 183 pMだが、WT条件でもunrelated influenza peptideと同程度の非特異的activityを示した。
5. **bispecificへのformat transfer**: 52 construct中40で両標的のaffinity fit（KiH 14/16、ASB 16/16、IgG–scFv 10/20）。40中37は抗原添加の両順序、3は片順序でsimultaneous engagement。36/40はSEC monomer ≥90%、37/40はPAIA-OVA基準を通過。
6. **近縁human proteinに95% selectivity**: on-target binder 123件中117件はtested homologueへのconfirmed bindingなし。PD-L1、CEACAM6、EGFR、EphA2、CEACAM5は完全、IL-17Aは33/34、TGF-β1は64/69。
7. **3構造が設計を再現**: 14-3-3β–VHH、TIGIT–Fab、SOMA–FabでCα RMSD 1.3/0.9/1.1 Å、DockQ 0.80/0.88/0.81。KDは7/2.3/0.4 nMで、CDRH3 conformationも一致した。

## 重要なFigure/Table

### Figure 2: KRAS G12V pMHC–TCE

![Figure 2: KRAS G12V pMHCを識別するT-cell engager](assets/20261221_Latent-X3/figure2_pmhc.jpg)

出典: Latent Labs Team, *Latent-X3* Figure 2, [arXiv:2612.28900v1](https://arxiv.org/html/2612.28900v1)。CC BY-NC-SA 4.0。表示用に公式TeX sourceのPDF figureをJPEG変換。

- 何を示しているか: G12VとWTの1残基差、TCE format、dextramer binding、48 h cytotoxicity、E:T比別dose response、alanine scan。
- 読み取り方: binding signalだけでなく、G12V presenterのcell index低下とWT sparingを同じ図で追う。
- 主要な数値・傾向: LL_pmhc_U4 EC50 2.38 pM、10 pMでG12VをkillしWTをspare。G12V valineのalanine置換でactivity消失。
- なぜ重要か: 「1残基を見分けるbinder」が実際にT-cell killingへ接続した、本論文で最も治療機能に近い結果。
- Markdown/HTML内での扱い: 原図を埋め込み。
- ライセンス確認: 確認済み（CC BY-NC-SA 4.0）。

### Figure 5: 設計と実験構造の一致

![Figure 5: 設計複合体とX線・cryo-EM構造の一致](assets/20261221_Latent-X3/figure5_structures.jpg)

出典: Latent Labs Team, *Latent-X3* Figure 5, [arXiv:2612.28900v1](https://arxiv.org/html/2612.28900v1)。CC BY-NC-SA 4.0。表示用に公式TeX sourceのPDF figureをJPEG変換。

- 何を示しているか: VHH/Fabの設計modelをX線/cryo-EM構造へ重ねたfull complex、interface、CDRH3。
- 主要な数値・傾向: Cα RMSD 0.9–1.3 Å、DockQ 0.80–0.88。cryo-EM map 2.82/3.33 Å、X線2.80 Å。
- なぜ重要か: affinityだけでは判別できないepitopeとorientationの正しさを直接検証する。
- Markdown/HTML内での扱い: 原図を埋め込み。
- ライセンス確認: 確認済み（CC BY-NC-SA 4.0）。

### Figure 6: 24標的benchmark

![Figure 6: 24標的のaffinity benchmark](assets/20261221_Latent-X3/figure6_benchmark.jpg)

出典: Latent Labs Team, *Latent-X3* Figure 6, [arXiv:2612.28900v1](https://arxiv.org/html/2612.28900v1)。CC BY-NC-SA 4.0。表示用に公式TeX sourceのPDF figureをJPEG変換。

- 何を示しているか: 全confirmed binderのKDと、標的ごとのbest VHH/IgG complex。
- 読み取り方: 上ほど低KDで良い。黒枠は標的best、点線はbest KD中央値5.21 nM。asteriskはavidity影響の可能性。
- 主要な数値・傾向: 24/24 sub-µM、21/24 sub-100 nM、hit rate 1.6–56%。LRRC15は561 nMで最も弱いがhit基準内。
- なぜ重要か: 1–2標的の成功例ではなく、標的横断のreliabilityを主張する根拠。
- Markdown/HTML内での扱い: 原図を埋め込み。
- ライセンス確認: 確認済み（CC BY-NC-SA 4.0）。

## Code / License / Weights

- コード公開: 見つからず
- GitHub URL: Latent-X3公式repositoryは見つからず
- GitHub以外のコードURL: 該当なし
- 実装種別: 公式platform提供（closed service）
- GitHub確認: GitHub repository search APIで`Latent-X3`を確認、関連公式repoなし
- リポジトリのライセンス: 該当なし
- ライセンス確認元: [Latent Labs Platform EULA](https://docs.latentlabs.com/docs/user-license-agreement-1)（2026年7月改定）
- Hugging Face URL: 公式model/datasetは見つからず
- Hugging Face種別: 該当なし
- モデル重み・チェックポイント公開: 見つからず
- 重み公開URL: 該当なし
- データセット公開: 見つからず。design sequence、raw screening table、PDB/EMDB accessionも論文内で未確認
- データセットURL: 該当なし
- 利用入口: [Latent Labs Platform](https://platform.latentlabs.com/)（application reviewあり）
- 再現性メモ: 論文のTeX sourceとFigureはarXivから取得可能だが、model artifactとdesign dataは非公開。Platform EULAではplatform/modelの知財はLatent Labsに属し、研究・内部業務目的の利用、Latent Labsのacknowledgement、競合product開発禁止等が定められる。利用者はoutputsを所有するとされるが、Latent-X3固有のdownloadable licenseではない。

## 抗体研究・創薬への意味

最も重要なのは、de novo抗体設計の評価軸が「binderが出たか」から「望む作用・選択性・format・構造を同時に満たすか」へ移ったことである。特にµOR agonismとGLP-1R antagonismは、同じ膜proteinへ結合してもepitope/orientationで機能が変わるため、target structureを超えてfunctional stateを設計条件に入れる必要性を示す。

KRAS G12V TCEは、細胞内oncogeneをpMHC経由で狙い、1残基差をcell killingで識別した。今後はendogenous processing、physiological antigen density、正常tissue cross-reactivityを越えれば、抗体設計が細胞内targetへ広がる。bispecificの結果は、各armを独立設計してからformatを選べるmodule性を示すが、IgG–scFvの成功率10/20はformat依存のengineeringが消えたわけではない。

一方、closed platformのため、抗体researcherが学べるのはnetwork実装よりも評価designである。SPR、cell function、homologue panel、SEC/polyreactivity、構造決定を一つのcampaignへ接続し、negative resultも含めてformat別に報告することが次の標準になる。

## 限界と注意点

**著者が述べる限界**

- efficacyとsafetyはliving systemで未検証。全結果はpreclinical。
- pMHCはpeptide-loaded cellであり、endogenous processingと生理的抗原密度のtumour cell killingは未実証。
- pharmacokinetics、より広いcross-reactivity、in vivo activityは未評価。
- toxicityとimmunogenicityを設計時に直接制御できず、特に免疫原性には信頼できる計算proxyがない。

**精読して気づく限界**

- model architecture、training data、loss、sampling、ranking、設計配列を非開示。第三者が再現・auditできない。
- 24標的は事前登録されたblind benchmarkではなく、標的選定過程や未報告campaignの有無が不明。100% target-level hit rateを一般的成功確率とみなせない。
- 直接baselineがない。同一target・epitope・budgetで他modelやlibrary screeningより優れるかは測っていない。
- 「各標的・各format 96-well plate 1枚」は低throughputとして有用だが、24標的で最大約4,608 designのscreenであり、one-shot 1配列の成功ではない。
- TNFα、CD27、CD20、14-3-3εなど一部KDはoligomer/avidityの影響を受けるapparent affinity。絶対値比較に注意。
- primary cell-surface screenはsingle replicateからselected hitだけをtriplicate再測定しており、全候補の不確実性は不明。
- pMHCのbinding titrationはn=1 experiment、cytotoxicityの多くはtechnical replicate中心。LL_pmhc_E9はWTでも非特異的activityを示す。
- CCR5 antagonistの最大阻害はreferenceの約30%、Kv1.3 inhibitorはreference peptideより約1,400倍弱い。「functional hit」と「drug-like potency」を分ける必要がある。
- 著者全員がLatent Labsのemployee/contractor/advisor。独立prospective validationが必要。
- 配列、raw data、構造accessionがないため、novelty、developability、off-target、構造fitの再解析ができない。

## この論文を読む上での前提知識

- **Zero-shot antibody design**: 対象標的の実験結果で反復最適化せず、計算候補を直接合成する設計。modelが過去に見た類似標的との独立性とは別問題。
- **KD**: 解離定数。低いほど強い結合だが、多価結合やoligomerではavidityにより見かけ上低くなる。
- **EC50 / IC50**: 最大応答または阻害の50%を与える濃度。potencyと最大効果は別なので両方を見る。
- **pMHC / T-cell engager**: 細胞内protein由来peptideをMHCが提示し、antibody armがpMHC、anti-CD3 armがT cellを結ぶ。
- **VHH / Fv / Fab / IgG**: VHHは単一可変domain、FvはVH/VL、Fabは定常domainを含む抗原結合断片、IgGは全長抗体。
- **Bispecific antibody**: 2標的を同時に認識する抗体。armの組合せでsteric clash、mis-pairing、凝集が生じ得る。
- **DockQ / RMSD**: DockQはinterfaceと複合体配置の総合品質、RMSDは座標差。高DockQ・低RMSDが設計再現を示す。
- **Avidity**: 多価相互作用の総合効果。monovalent affinityより強く見えることがある。

## 今回この1報を選んだ理由

2026-12-17公開で、前回FLAb2（12月14日）以後の最重要新着である。候補にはMIMOSA、OFAntibody、kitAb、Latent-Y、MMDesign、`Can agents reliably design therapeutic antibodies?`があった。MIMOSAは難標的を既知interaction fingerprintで救済する明確な手法、OFAntibodyはbispecific joint generationが魅力だが、Latent-X3は膜protein機能、pMHC 1残基識別、3 bispecific format、3実験構造、24標的benchmarkを同一報告で結んだ点で学習範囲が最も広い。closed modelで方法詳細が乏しい弱点も、frontier resultの再現性をどう監査するかという重要な教材になる。

## 読む優先度

**High**。de novo antibody designが「結合予測」から「機能・選択性・format・構造」の統合問題へ移ったことを一望できる。ただしmodel実装を学ぶ論文ではなく、capability claimとevidence boundaryを読む論文である。

## 自分用メモ

- 後で深掘りしたい点: design sequenceとraw sensorgram、24標的panelの事前選定、Latent-X2からX3へのalgorithmic差分、structure accessionの公開。
- 関連して読むべき論文: Latent-X1、Latent-X2、Latent-Y、RFantibody、Germinal、Origin-1、MIMOSA、AIntibody prospective benchmark。
- 実装を触る場合の入口: Platform access申請前にEULAとProhibited Use Policyを確認し、公開標的でVHH/Fv各96 designの小規模比較を設計する。
- Obsidianでリンクしたいキーワード: [[de novo antibody design]], [[pMHC]], [[T-cell engager]], [[GPCR antibody]], [[bispecific antibody]], [[cryo-EM]], [[zero-shot]]

## 関連キーワード

- Latent-X3
- antibody foundation model
- therapeutic antibody design
- pMHC specificity
- GPCR agonist antibody
- ion-channel inhibitor
- bispecific format transfer
- atomically accurate design

## 検索ログ

- 検索した情報源: SciSpace、arXiv、bioRxiv、Web検索、GitHub Search API、Hugging Face model/dataset API、Latent Labs documentation。
- クエリ: `2026 newest AI antibody design`、`generative antibody nanobody therapeutic`、`Latent-X3 methods experimental validation`、`Latent-X3 GitHub weights Hugging Face`。
- 候補: Latent-X3、MIMOSA、OFAntibody、kitAb、Latent-Y、MMDesign、Can agents reliably design therapeutic antibodies?。
- 採用理由: 2026-12-17の新着性と、bindingを越えた機能・selectivity・format・実験構造・24標的reliabilityの広さ。
- 新着/基盤balance: 前回は査読済みbenchmark FLAb2。今回は直近4日の新着preprintを選び、次回はMIMOSA/OFAntibodyまたは基盤modelを優先候補とする。
- PDF/HTML/Supplementary: arXiv PDF 40ページ、experimental HTML、TeX source、Supplementary Figure S1–S15、Table S1–S4相当を確認。
- Figure/Table確認: Figure 1–6、Supplementary Figure S1–S15、X-ray/cryo-EM statistics、commercial antigen tableを確認。Figure 2/5/6を採用。
- Figure license: arXiv表示とsourceのCC BY-NC-SA 4.0を確認。公式TeX sourceのfigureを表示用JPEGへ変換し、出典・licenseを併記。
- GitHub検索: `Latent-X3` repository search。公式repoなし。
- Hugging Face検索: models/datasets APIで`Latent-X3`。公式artifactなし。
- その他URL: [Platform](https://platform.latentlabs.com/)、[EULA](https://docs.latentlabs.com/docs/user-license-agreement-1)、[Prohibited Use Policy](https://docs.latentlabs.com/docs/prohibited-use-policy)。
- model weights/checkpoint: GitHub、Hugging Face、論文Code/Data availability、Platform docsを確認したがdownloadable artifactは見つからず。

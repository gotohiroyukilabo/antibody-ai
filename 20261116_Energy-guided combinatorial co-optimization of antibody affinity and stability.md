# Energy-guided combinatorial co-optimization of antibody affinity and stability

> HTMLビジュアルノート: [同名HTML版](20261116_Energy-guided%20combinatorial%20co-optimization%20of%20antibody%20affinity%20and%20stability.html)

## まず何の論文か

本論文は、抗体の親和性を上げると安定性・特異性・凝集耐性が悪化しうるという、抗体工学の多目的最適化問題に対する構造・エネルギーベースの解法を提案する。手法名はLAffAb（Libraries of Affined Antibodies）で、抗体–抗原共結晶構造を入力し、CDRの各位置を「変えてよいか」「どのアミノ酸なら許容されるか」の順に絞り込む。中心はRosettaの全原子エネルギー計算であり、深層生成モデルそのものではない。D44.1–HEWLを用いた検証では、59 CDR位置のうち設計可能と判断されたのは18位置だけだったが、そこから6,912種の多点変異ライブラリを一度に設計した。選抜された設計は4–8変異を持ち、親抗体が消失しても多様な配列が残った。精製IgGで最良のDes2はKD 45.5 pMで、親の1.31 nMから約29倍改善し、同時にTm1は64.64から71.52 °Cへ上昇した。別系の6G08では、10設計のうち8つがFcγRIIbへ結合し、Des8は26.1 nMから0.81 nMへ約32倍改善しつつ、近縁オフターゲットFcγRIIaへの選択性とdevelopabilityを概ね維持した。Urelumabでは親和性を2倍以内に保った24設計、全developability試験を通過した17設計、その両方を満たす6設計を得た。一方、Cetuximabでは12設計すべての親和性が低下し、明示的な水分子を扱わない計算の弱点も示した。したがって本論文の価値は「万能なAI設計器」ではなく、構造が十分に正確な局所配列空間で、負のエピスタシスを抑えながら多点変異を一回で組み合わせる実証にある。

## 書誌情報

- URL/DOI: [Nature Communications](https://www.nature.com/articles/s41467-026-78946-3) / [10.1038/s41467-026-78946-3](https://doi.org/10.1038/s41467-026-78946-3)
- 公開日/更新日: 2026-11-05（Article in Press、受理 2026-10-07）
- 著者・所属: Ariel Tennenhouse, Adva Mechaly, Tony Pham, Robert J. Oldham, Jake Y. Henry ほか。Weizmann Institute of Science、Israel Institute for Biological Research、AstraZeneca、University of Southampton、Garvan Institute of Medical Research
- 掲載誌/プレプリントサーバー: Nature Communications
- リサーチ日: 2026-11-16（JST）
- 分類: 新着 / 抗体最適化 / 構造ベース設計 / 実験検証
- 論文ライセンス: [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)

## 背景と問題設定

抗体のin vitro affinity maturationは、単点変異の作製・測定・組合せを反復して高親和性化する。ところが、結合を強くする変異がCDRの構造安定性を下げたり、自己会合や非特異結合を増やしたりするため、親和性だけを順に最適化すると開発可能性を失うことがある。CDRは規則的な二次構造を持たず、抗原との直接接触だけでなく、CDR同士やframeworkとの内部相互作用によって結合可能な構造を保っている。このため「界面の相互作用を増やす」だけでは不十分で、未結合時にも折りたためる局所構造を壊さない制約が必要になる。

著者らは、公開親和性データの量では汎用AI予測器の学習に不足し、言語モデルを使った既報も多数の単点変異を実験スクリーニングしてから組合せへ進む例が多いと論じる。LAffAbは、抗体–抗原複合体のnative-state energyを下げつつ、進化的頻度と水素結合・骨格保持を制約として用い、実験前に「滑らかな局所配列空間」を定義する。狙いは最高スコアの1配列を当てることではなく、複数の変異を組み合わせても破綻しにくい多様な候補集合を作ることである。

## この論文のコアアイデア

入力は抗体–抗原共結晶構造で、出力はCDR内の多点変異設計または小型コンビナトリアルライブラリである。処理は次のように理解するとよい。

1. CDRの全位置を抽出し、各位置をAlaへ置換したRosetta計算で、系全体のエネルギーを大きく悪化させる位置を固定する。
2. 埋もれた極性相互作用を守るため、水素結合エネルギーへの寄与が大きい位置も固定する。
3. H3以外は重鎖・軽鎖別MSA由来PSSM、H3は位置別残基頻度で、自然界で稀な置換を除く。
4. 許容された単点変異を抗原結合構造上でmodelingし、高エネルギー化や骨格変形を起こすものを除く。
5. CDR単位で許容変異の組合せをenumerateし、side-chain packingと拘束付き最小化で低エネルギー多点変異を選ぶ。
6. D44.1のライブラリ設計だけでは、one-hot配列から「親より低エネルギーか」を学習する一層MLPのEpiNNetを使い、組合せ空間を圧縮する。

重要なのは、EpiNNetが親和性を直接予測する主役ではない点である。D44.1ではRosettaで計算した低エネルギー判定を近似し、ライブラリに入れる変異を選ぶ補助器である。6G08とUrelumabの設計にはEpiNNetを使わず、Urelumabでは実験後の変異寄与解析にのみ用いた。

## 手法の詳細

- 入力データ: 抗体–抗原複合体構造（D44.1–HEWL: PDB 1MLC、6G08–FcγRIIb: 5OCC、Urelumab–4-1BB: 6MHR、失敗例Cetuximab–EGFR: 6ARU/比較に1YY9）
- 出力: 許容CDR変異、低エネルギー多点変異、D44.1では6,912種のscFv library、6G08では10 IgG設計、Urelumabでは低エネルギー38＋高エネルギー対照14設計
- モデル/アルゴリズム: RosettaScripts、ref2015全原子energy、alanine scan、hydrogen-bond scan、PSSM/位置別H3頻度、組合せenumeration、EpiNNet（単一hidden layerのMLP）
- 特徴量・表現学習: Rosetta energy、骨格Cα変位、one-hot配列、pI、MHC-II peptide prediction。H3以外は抗体MSA、H3は長さ・位置別の残基頻度
- 学習方法: D44.1のEpiNNet classifierは各CDR（L2/H3は併合）の全計算結果を20,000 iteration学習。Urelumabの実験後解析は一層MLP regressorを20,000 iteration学習
- 損失関数・目的関数: EpiNNetの詳細損失は本文では未確認。設計目的は親より低いRosetta system energyで、折りたたみと結合状態の両方を暗黙に保つ
- 推論方法: 変異を低エネルギー確率または全原子energyでrankし、変異数・配列間距離・pIなどを加味して実験候補を選ぶ
- ベースライン: 親抗体、D44.1の既報計算設計、Urelumabではフィルター通過後に組合せenergyが高いnegative-control designs
- 評価指標: KD/ka/kd（SPR）、Tm1（nanoDSF）、発現収量、SEC monomer、SLS、AC-SINS/CSI-BLI、BSA/ovalbumin nonspecific binding、accelerated stability、phage enrichment、配列多様性、normalized mutual information
- 実装上の重要点: 親構造を15回relaxして最低energy構造を採用。Rosetta database pathの設定が必要。設計の一部に目視追加変異があり、完全自動ではない。Rosetta自体は別ライセンスである

## データセットと評価設計

本研究は一般的なtrain/validation/test分割の予測benchmarkではなく、4つの抗体系を独立campaignとして評価した。

| Campaign | 目的 | 設計・実験規模 | 主な判定 |
|---|---|---:|---|
| D44.1–HEWL | 手法の信頼性と多様な多点変異の確認 | 59 CDR位置→18設計可能位置→6,912 variants、4回panning、4 IgG精製 | library残存率、KD、Tm、発現、epistasis |
| 6G08–FcγRIIb | 親和性を上げつつFcγRIIa選択性を維持 | 10設計（各6変異） | SPR、PBMC B-cell binding、FcγRIIa-CHO、developability |
| Urelumab–4-1BB | 親和性を維持しdevelopability改善 | 38 low-energy＋14 high-energy control | KD、Tm、自己会合、非特異結合、加速安定性 |
| Cetuximab–EGFR | 追加適用例 | 12設計 | 全設計の親和性低下 |

D44.1では、6,912配列の全組合せを作れるよう設計されたlibraryをphage displayで選抜し、nanopore deep sequencingでselection roundごとの頻度を追跡した。一般化性能の検証というより、「energy・構造フィルターを通した変異は組合せても負のepistasisが少ないか」を検証する設計である。6G08は標的FcγRIIbと93%配列同一性のFcγRIIaをオフターゲットとして用いるため、選択性の評価が強い。一方、Fig. 4BのSPRは単一測定で、最良値の不確実性は限定的にしか評価できない。Urelumabは高energy designsを対照に含めるが、実験候補は無作為化された独立test setではなく、同じ構造と設計規則から選ばれている。3成功系と1失敗系を含む点は有益だが、「未知の抗体に何%成功するか」を推定する標本数ではない。

## 主要結果

### 1. D44.1: 多点変異を一回で組み合わせても多様性が残った

- 59 CDR位置のうち18位置のみを設計可能と判定し、抗原から5 Å以内は3位置だった。
- 115回のCDR内組合せ計算から6,912 variantsを構成し、99%以上が親より良いRosetta energyを示した。
- 4回panning後に22 colonyを読んで19 unique designを得た。親D44.1は含まれず、選抜配列は4–8変異を持った。
- 全4 IgG設計で発現収量が改善し、最大はDes3の0.234 mg/mL（親0.0576 mg/mL、約4.1倍）。
- Tm1は親64.64 °Cに対しDes1–4で69.79–71.65 °C。最良affinityのDes2は71.52 °Cだった。
- KDは親1.31 nM、Des1 396 pM、Des2 45.5 pM、Des3 145.5 pM、Des4 301 pM。Des2は約28.8倍改善した。
- 4 round後にも設計libraryの約30%が1 read以上残り、3 round後の残存率は変異数が増えても低下しなかった。位置間mutual informationもH98–H101を除き低く、強い負のepistasisが広範には生じていないと解釈された。
- ただし16設計単点変異のうち3変異は強くcounter-selectionされた。事後解析では骨格変位、抗原側conformation変化、内部水素結合の弱化が原因候補だった。

### 2. 6G08: 10設計の小規模screenから選択性を保った高親和性variant

- 10設計中8設計がFcγRIIbへ結合し、著者が成功例としたDes4/Des8のapparent KDは1.80/0.81 nM。親6G08は26.06 nMで、Des8は約32倍改善した。
- Des4とDes8は互いに4変異異なり、単一の配列解へ収束していない。
- PBMC中のCD19+ B cellへの結合は親より大きく改善し、1 μg/mLでほぼ飽和した。同濃度でFcγRIIa過剰発現CHO-K1への結合は弱く、標的/オフターゲット間の実用的な濃度windowを維持した。
- 発現は親0.593 mg/mLに対してDes4 0.760、Des8 0.690 mg/mL。SEC monomerは92%から94/96%、Tm1も69.24から69.71/69.38 °Cで、主要developabilityを損なわなかった。

### 3. Urelumab: affinity最大化ではなくdevelopability rescue

- UrelumabはKD 8.41 nM、Tm1 66.5 °C、Fv pI 5.89で、reversible self-associationが課題だった。設計ではpI 6.5–8.5を狙った。
- 38 low-energy designsと14 high-energy controlsを測定し、24 low-energy designsが親の2倍以内のaffinity、36がTm改善、17が全developability assay通過、6が「高親和性＋全試験通過」を同時に満たした。
- 6設計は親から4–6変異で、互いにも2変異以上離れていた。例えばDes5はKD 4.12 nM、Tm1 70.9 °Cで、親より強く安定だった。
- H100BのAsp→Asnはdevelopabilityと安定性を改善するがaffinityを落とし、Asp→Tyrはaffinityを維持して安定性を改善した。H30 Ser→Lysはaggregation resistanceを上げる一方、自己会合と非特異結合を悪化させたが、他変異との組合せで補償された。

### 4. Cetuximab: 明示的水分子を欠くと失敗した

Cetuximabでは12設計すべてが親和性低下した。設計に使った6ARUではCDR H3周辺のordered water networkが見えず、高解像度の1YY9で初めて重要な水媒介相互作用が明確だった。LAffAbのenergy計算は明示的水分子を扱わなかったため、局所foldabilityに必要な相互作用を壊した可能性が高い。成功例だけでなく、入力構造の解像度と水の表現が適用限界を決めることを示す重要なnegative resultである。

## 重要なFigure/Table

### Figure 1

- Figure/Table番号: Figure 1
- 何を示しているか: 共結晶構造から、Ala scan、水素結合保護、自然頻度、Rosetta filteringを経て設計可能位置を絞る6段階workflow
- 読み取り方: 59位置→hydrophobic interactionで25固定→hydrogen bondでさらに11固定→最終18位置という「変えない判断」が主役
- 主要な数値・傾向: 設計可能18位置のうち抗原5 Å以内は3位置だけ
- なぜ重要か: LAffAbが単純な界面mutation generatorではなく、CDRの内部構造を守る安全域探索であることを示す
- Markdown内での扱い: 独自の再構成フロー（上記手順）
- HTML内での扱い: 独自の6段階flow図
- 出典URL: [原論文Figure 1](https://www.nature.com/articles/s41467-026-78946-3)
- ライセンス確認: CC BY-NC-ND 4.0。改変禁止のため原図は転載せず、事実関係のみ独自構成で可視化

### Figure 2

- Figure/Table番号: Figure 2
- 何を示しているか: D44.1 libraryのenergy、選抜配列、発現、Tm、KD、selection残存率、変異数、位置間相関
- 読み取り方: 個々のbest designだけでなく、library全体が高変異数でも崩壊せず多様性を保つかを見る
- 主要な数値・傾向: 6,912 variants、99%以上が親より低energy、Des2 KD 45.5 pM、Tm1 71.52 °C、4 round後も約30%の設計が観測
- なぜ重要か: 「多点変異は負のepistasisで失敗しやすい」という前提に対する中心実証
- Markdown内での扱い: 独自の要約表
- HTML内での扱い: affinity/Tm比較barとlibrary funnel
- 出典URL: [原論文Figure 2](https://www.nature.com/articles/s41467-026-78946-3)
- ライセンス確認: CC BY-NC-ND 4.0。原図非転載

### Figures 4–5

- Figure/Table番号: Figures 4–5
- 何を示しているか: 6G08の標的選択性を保った親和性改善と、Urelumabのaffinity/developability多目的trade-off
- 読み取り方: KDだけでなく、細胞結合、オフターゲット、Tm、自己会合、非特異結合を同時に見る
- 主要な数値・傾向: 6G08 26.1→0.81 nM、Urelumabで24 affinity-maintained / 17 developability-pass / 6両立
- なぜ重要か: LAffAbの用途が「親和性最大化」と「臨床leadの物性救済」で異なることを示す
- Markdown内での扱い: 独自の要約表
- HTML内での扱い: campaign outcome cardsとtrade-off diagram
- 出典URL: [原論文Figures 4–5](https://www.nature.com/articles/s41467-026-78946-3)
- ライセンス確認: CC BY-NC-ND 4.0。原図非転載

## Code / License / Weights

- コード公開: あり（ただし完全pipelineではなくRosettaScripts XML、example、flags、H3頻度表が中心）
- GitHub URL: [Fleishman-Lab/LAffAb_public](https://github.com/Fleishman-Lab/LAffAb_public)
- GitHub以外のコードURL: [Zenodo software record](https://doi.org/10.5281/zenodo.21374713)
- 実装種別: 公式・著者実装
- GitHub確認: 確認済み（35 commits、`xmls/`, `examples/`, `H3_per_res_AA_freqs_data.csv`, `flags`, `README.md`）
- リポジトリのライセンス: READMEにNon-Profit Open Software License 3.0と記載。独立LICENSEファイルはrepository file listで見つからず。Rosettaは別途RosettaCommonsの条件に従う
- ライセンス確認元: GitHub README / repository file list
- EpiNNet notebook: [Fleishman-Lab/htFuncLib-web-server](https://github.com/Fleishman-Lab/htFuncLib-web-server) の`htFuncLib.ipynb`。このrepositoryにはライセンス記載が見つからない
- Hugging Face URL: 見つからず
- Hugging Face種別: 該当なし
- モデル重み・チェックポイント公開: 該当なし。固定weightを配布するタイプではなく、対象ごとにRosetta計算と小型MLPを学習する
- 重み公開URL: 該当なし
- データセット公開: あり
- データセットURL: 論文Supplementary Data 1–19、Source Data、[D44.1 nanopore BAM (Figshare)](https://doi.org/10.6084/m9.figshare.32000151)、PDB [1MLC](https://www.rcsb.org/structure/1MLC) / [5OCC](https://www.rcsb.org/structure/5OCC) / [6MHR](https://www.rcsb.org/structure/6MHR)
- 再現性メモ: 4 D44.1、10 6G08、59 Urelumab designのFv配列、主要assay raw/source data、deep-sequencing BAM、設計XMLとexampleが公開される。一方、Rosettaの準備、抗体MSA/PSSM生成、目視採用変異、全campaignを一括再実行するscript、実験工程は完全自動化されていない。READMEに`CADAbRe uses git version...`と残る記述があり、documentationのcopy/pasteミスにも注意が必要

## 抗体研究・創薬への意味

LAffAbが示した最も重要な点は、抗原と直接接触しないCDR周辺残基でも、結合可能なloop conformationを安定化することで親和性に寄与できることだ。界面残基は保存制約が強く、そこだけを変えると特異性やfoldabilityを壊しやすい。周辺の「構造を支える変異」を含めて局所配列空間を作れば、親和性、発現、Tmを同時に改善できる余地が広がる。

創薬実務では、単一best sequenceより、異なる変異組合せを持つ複数leadを得る価値が大きい。後段でaggregation、polyspecificity、免疫原性、製造性のどれかが失敗しても代替経路を残せるからである。Urelumabの例は、既に高親和性の臨床分子に対しても、affinityを保つ設計空間から物性を救済できる可能性を示す。また、LAffAbのenergy/structure filterは生成モデルのpost-filterやlab-in-the-loopのpriorとして使える。生成AIと対立する手法ではなく、自由度の高い生成器に「骨格を壊さない局所制約」を与える部品として接続価値が高い。

## 限界と注意点

### 著者が述べている限界

- 正確な抗体–抗原bound structureが必要で、構造誤差がそのまま変異許容性判断へ伝播する。
- 明示的なordered waterを扱えず、Cetuximabでは水媒介networkを壊して12/12設計が失敗した。
- 抗体系によって可変な位置と設計余地が大きく異なり、強く成熟・最適化済みの抗体は難しい。
- 目視で一部変異を追加しており、完全自動workflowではない。

### 読者側で注意すべき限界

- 4 campaign中、明確なaffinity成功はD44.1と6G08、developability成功はUrelumab、Cetuximabは失敗で、一般成功率を推定できる規模ではない。
- 6G08のSPR KDは単一測定で、Des4/Des8の不確実性評価が弱い。Source Dataには低Rmaxなど解釈に注意を要する他designもあり、単純なKD順位だけでは成功判定できない。
- D44.1の「低epistasis」はselection後の頻度相関に基づく。全配列の個別物性を測定したわけではない。
- energyはnative state中心で、misfolded/aggregated/off-target statesを明示的に最適化していない。developabilityは最終的に実験選別が必要である。
- EpiNNetは小型surrogateで、独立抗体への汎化性能を評価したfoundation modelではない。「AIがaffinityを予測した」と要約すると誤解を招く。
- MHC-II peptide predictionはin silicoであり、免疫原性を実証していない。
- 論文はCC BY-NC-ND、codeはnon-profit license、Rosettaも別条件で、商用利用時は法務・ライセンス確認が必要である。
- 複数著者がAstraZeneca所属で、著者2名は抗体設計関連patentのinventorである。

## この論文を読む上での前提知識

- **CDRとframework**: 抗体可変領域の6本のCDRが抗原認識を担うが、その形はframeworkや他CDRとの相互作用にも支えられる。
- **AffinityとKD**: KDが小さいほど結合が強い。KDはassociation rateとdissociation rateの比で、同じKDでも速度論が異なりうる。
- **Developability**: 発現、熱安定性、凝集、自己会合、非特異結合など、薬として作りやすく扱いやすい性質の集合。
- **Rosetta energy**: 分子内・分子間の物理化学的相互作用を近似する経験的energy。絶対自由エネルギーではなく、候補の相対rankingに使う。
- **PSSM/MSA**: homologous sequenceで各位置に現れる残基頻度を表し、進化的に不自然な変異を除く制約として使う。
- **Epistasis**: 変異効果が独立加算にならず、組合せで良くも悪くも変わる現象。負のepistasisは多点変異設計の主要失敗要因。
- **Phage displayとdeep sequencing**: libraryを結合で選抜し、roundごとの配列頻度からenrichmentを測る。frequencyはaffinityだけでなく発現・display効率にも影響される。

## 今回この1報を選んだ理由

前回のCHADが生成priorとsurrogateを結ぶin silico最適化だったのに対し、LAffAbは2026-11-05公開の査読済み論文で、wet-labによる多面的な検証まで備える。新着性に加え、D44.1、6G08、Urelumabという異なる目的の3成功campaignとCetuximab失敗例を同じ設計原理で比較でき、Figure/Tableから学べる量が多い。公式RosettaScripts、全設計配列、Source Data、deep-sequencing BAMが公開され、再現性とライセンスを具体的に検討できる点も大きい。

候補のSANDANはde novo CDR-H3設計とphage displayを結ぶ重要な新着で、`Can agents reliably design therapeutic antibodies?`はLLM agent評価として新規性が高い。一方、今回のLAffAbは「親和性向上」「特異性維持」「developability rescue」「失敗原因」という抗体工学の主要論点を1報で横断し、査読済み・一次データ公開・実験検証のバランスが最も良かった。

## 読む優先度

**High**。生成AI中心の論文ではないが、抗体設計で必要な「どの変異を生成するか」より前の「どこを変えてはいけないか」を定量化している。生成モデル、affinity predictor、lab-in-the-loop最適化の候補選別を現実的なdevelopability制約へ接続するうえで重要である。

## 自分用メモ

- 後で深掘りしたい点: Source DataからD44.1のenergy、骨格Cα変位、enrichmentを再解析し、3 deleterious mutationの分離可能性を確認する
- 関連して読むべき論文: FuncLib、htFuncLib、PROSS、CUMAb、Lippow et al. 2007、Hie et al. 2024、AIntibody challenge 2026
- 実装を触る場合の入口: `LAffAb_public/examples/example_pdb`→15回relax→PSSM→`alascan*.xml`→`filterscan*.xml`→`combinatorial_enumeration.xml`
- Obsidianでリンクしたいキーワード: [[Rosetta]], [[FuncLib]], [[antibody developability]], [[negative epistasis]], [[affinity maturation]], [[ordered water]], [[Urelumab]], [[FcγRIIb]]

## 関連キーワード

- antibody affinity maturation
- structure-based antibody design
- RosettaScripts
- multi-point mutation
- negative epistasis
- developability
- self-association
- FcγRIIb / FcγRIIa
- Urelumab / 4-1BB
- EpiNNet

## 検索ログ

- 検索したデータベース/クエリ: Nature Communications、bioRxiv、arXiv、Oxford Academic、GitHub、Hugging Face、Zenodo、Figshare。`antibody artificial intelligence design November 2026`、`antibody design machine learning November 2026`、`LAffAb antibody GitHub`、`s41467-026-78946-3 code data`、`site:huggingface.co LAffAb`
- 候補にした論文: LAffAb、本論文; SANDAN (`10.1093/abt/tbag054`); `Can agents reliably design therapeutic antibodies?` (`arXiv:2611.00558`); `Multi-Objective Amortized CDRH3 Sequence Sampling` (`arXiv:2610.16920`); MIMOSA; OFAntibody
- 最終的にこの1報を採用した理由: 2026-11-05の査読済み新着、複数のwet-lab campaign、成功と失敗の両方、公式code/source data/sequence公開を同時に満たしたため
- 新着論文と基盤論文のバランス: 前回に続き新着を採用。ただしRosetta/FuncLib系の基盤手法を学べるため、基盤学習の役割も兼ねる
- PDF/HTML/Supplementaryを確認できたか: Nature公式本文PDF 16ページを全ページrender確認。Supplementary Information 9ページも全ページrender確認。Supplementary Data 1–19とSource Data workbookを確認
- Figure/Table確認: Figure 1–5、Supplementary Figure 1–10を確認。主要Figureは1、2、4、5。論文ライセンスCC BY-NC-ND 4.0のため原図を保存せず、独自の図解のみ作成
- GitHub/コード検索で使ったクエリ: `Energy-guided combinatorial co-optimization GitHub`, `LAffAb_public`, `EpiNNet htFuncLib`
- 確認したGitHub URL: https://github.com/Fleishman-Lab/LAffAb_public ; https://github.com/Fleishman-Lab/htFuncLib-web-server
- 確認したHugging Face URL: 該当なし。Hub検索で公式model/datasetは見つからず
- 確認したその他コード/重み/データURL: https://doi.org/10.5281/zenodo.21374713 ; https://doi.org/10.6084/m9.figshare.32000151 ; Nature Supplementary Data/Source Data
- リポジトリライセンスの確認元: `LAffAb_public` README。standalone LICENSEはfile listに見つからず。`htFuncLib-web-server`はREADME/file listでライセンス記載を確認できず
- モデル重み・チェックポイントの確認先: GitHub Releases、Zenodo、Hugging Face。固定checkpointは該当なし

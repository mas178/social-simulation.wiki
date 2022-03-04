* Title: Social physics (5. Cooperation)
* Author: Jusup, Marko, et al. 
* Journal: Physics Reports 948 (2022): 1-148.
* DOI: https://doi-org.ezproxy.tulips.tsukuba.ac.jp/10.1016/j.physrep.2021.10.005

# 概要

- 社会物理学に関するレビュー論文。
- 協力の進化に関する部分だけまとめる。
- 以下の様な構成。
  - [5.1. Social dilemmas](https://github.com/mas178/social-simulation/wiki/Jusup2022#51-social-dilemmas): 社会的ジレンマの概説。
  - [5.2. Cooperation in networks with pairwise interactions](https://github.com/mas178/social-simulation/wiki/Jusup2022#52-cooperation-in-networks-with-pairwise-interactions): 普通のネットワーク (複雑ネットワークを含む) 上の協力の進化について。
  - [5.3. Cooperation in multilayer networks](https://github.com/mas178/social-simulation/wiki/Jusup2022#53-cooperation-in-multilayer-networks): マルチレイヤーネットワーク上の協力の進化について。
  - [5.4. Cooperation in temporal networks](https://github.com/mas178/social-simulation/wiki/Jusup2022#54-cooperation-in-temporal-networks): 動的なネットワーク上の協力の進化について。
  - [5.5. Cooperation in networks with higher-order interactions](https://github.com/mas178/social-simulation/wiki/Jusup2022#wip-55-cooperation-in-networks-with-higher-order-interactions): ハイパーグラフ上の協力の進化について。
  - [5.6. Empirical facts about human cooperation](https://github.com/mas178/social-simulation/wiki/Jusup2022#56-empirical-facts-about-human-cooperation): 実証実験の結果について。
  - [5.7. Future outlook](https://github.com/mas178/social-simulation/wiki/Jusup2022#57-future-outlook): 今後の研究の方向性。

# 5.1. Social dilemmas
- 社会的ジレンマは (R / S / T / P) のペイオフマトリクスで表現できる。
- このマトリクスによって、囚人のジレンマ・スタグハントゲーム・スノードリフトゲーム・ジレンマの不在を表現することができる。
- そして、このマトリクスは Dg, Dr の2つの変数だけで表現することもできる。つまり、(1 / -Dr / 1 + Dg / 0)。

# 5.2. Cooperation in networks with pairwise interactions
- ネットワークゲームにおける更新アルゴリズムはいくつか提案されている。
	- 生殖: 各タイムステップでランダムに選ばれたプレイヤーが死に、その後に隣接する子孫たちが、その適応度に応じて空いた場所を奪い合う。
	- 誕生-死亡: 各タイプステップで適応度に応じて繁殖を行うプレイヤーが選択され、その後にランダムに選ばれたプレイヤーが死ぬ。
	- 模倣: 各タイムステップでランダムに選ばれたプレイヤーが、隣人と適応度を比較して、その差に応じて現在の戦略を維持するか隣人の戦略を模倣するかを決定する。
- ネットワークゲームでは、協力者がクラスターを形成することによって、協力行動が全体に広がるという発見 ([Santos2005: Scale-free networks provide a unifying framework for the emergence of cooperation](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.95.098104)) は多くの注目を集めたが、その後、理論モデルの仮定に対する頑強性に欠けることが分かった([Szolnoki2008: Towards effective payoffs in the Prisoner’s Dilemma game on scale-free networks](https://www.sciencedirect.com/science/article/pii/S0378437107012198?casa_token=fNR6wbjXbcQAAAAA:7Fo8SB2f6mXH7Wq2D-UGRS-0Jsv431jpWZkKXWCeVuyh7UPFlfP8BvnH5shAEhxa674SwuoM1Qxw), [Yamauchi2010: What controls network reciprocity in the Prisoner's Dilemma game?](https://www.sciencedirect.com/science/article/pii/S0303264710001255?casa_token=yww83r06XV0AAAAA:gmjFrT9t4M4K-FhxUv4KOYd1nKH4fiz9F7y7Kn3G-YjI-ZfR7Sv7vNzkXgqz_ml8SqfY9OUi-jUK))。
- その後、ネットワーク上の進化ゲームの研究は更に活発になり、様々なネットワークにおける協力の進化を説明する一般的なルールが模索されるようになった。その代表的な研究である [Ohtsuki2006: A simple rule for the evolution of cooperation on graphs and social networks](https://www.nature.com/articles/nature04605) では、b / c > k という協力が進化する条件が示された。但し、k はネットワークの平均次数。
- また、この研究では「弱い選択」についても言及されている。「弱い選択」とは、多くの異なる要因がプレイヤーの全体的な適応度に影響を与え、モデルにおけるゲームのペイオフは多くの要因の中の一つの要因に過ぎないという考え方を指す。
- b / c > k という単純な法則は、ハミルトン則 (b / c > 1 / r : r は個体間の遺伝的近縁度係数) によく似ているが、[Nowak2010: Evolutionary dynamics in structured populations](https://royalsocietypublishing.org/doi/full/10.1098/rstb.2009.0215) で両者は基本的に異なることが論じられている。
- [Nowak2017: Evolutionary dynamics on any population structure](https://www.nature.com/articles/nature21723?sf67591313=1) は、前述の研究を発展させ、「弱い選択」のもとであらゆるネットワークにおける協力の進化に関する一般的な条件を示した。
- 上述のモデルの拡張として、ノードではなくリンクに着目して戦略を決定するモデルや、協力と非協力の2値モデルではなく、じゃんけんの様な循環的優位性を持つ3つの戦略を導入するモデルも提案されている。

# 5.3. Cooperation in multilayer networks
- 多くの複雑なシステムは、「ネットワークのネットワーク」として見ることができる。
  - 生物は、細胞内スケールの遺伝子制御ネットワーク、細胞内スケールの神経細胞ネットワーク、細胞集合体スケールの血管ネットワークから構成されている。
  - 生態系は、個体がアクセス可能な生息地パッチにおける栄養ネットワークと宿主-寄生虫ネットワークから構成されている。
  - 社会的インフラストラクチャーは、電力、通信、輸送など、多くの相互依存的なネットワークから構成されている。
  - 人々はオンラインのソーシャルネットワーク内とソーシャルネットワーク間の両方で相互に影響し合い、情報を伝達する。
- したがって、「ネットワークのネットワーク」における協力の進化を研究することは自然なことである。
- 「ネットワークのネットワーク」を表現する厳密な方法として、マルチレイヤー・ネットワーク・モデルがある。プレイヤー間のゲームや学習に関する相互依存に焦点が当てられているが、他の提案もなされている。一人のプレイヤーは一つの層だけに存在し、ゲームプレイと学習は同じ層のプレイヤー間でしか行われないというモデルが一般的だが、そうでないモデルも提案されている。
- 最もシンプルなモデルの例としては、 [Wang2012 (Evolution of public cooperation on interdependent networks: The impact of biased utility functions)](https://iopscience.iop.org/article/10.1209/0295-5075/97/48001/meta?casa_token=E2a-d5S2e6UAAAAA:OpAYqC7Pavpw1esp19o1XtJ36loCLcrPfzYTS6FoentrHcZJzX8LyUqNRPZYQufuEyYUhFjdNZJd) がある。
- これを拡張したものに、[Shen2018 (Coevolutionary resolution of the public goods dilemma in interdependent structured populations)](https://iopscience.iop.org/article/10.1209/0295-5075/124/48003/meta?casa_token=_8kczW6CSI4AAAAA:_M7ZOsEYYHGwStiUJ0h8L3S-K3wVSGYHqfzeJFLPEEEUboMeQkLESDuYqO4dfi90_kSWHnOtia69) がある。
- マルチレイヤー・ネットワーク上での協力の進化に関する、全体的なレビュー論文としては、[Wang2015 (Evolutionary games on multilayer networks: a colloquium)](https://link.springer.com/article/10.1140/epjb/e2015-60270-7) がある。

# 5.4. Cooperation in temporal networks
- これまでのネットワーク上での協力の進化に関する研究は、静的ネットワークを前提としてきた。これは多くの状況で合理的な近似だが、人間関係は時間的に変化するのも事実だ。
- これまで、時間的に変化するネットワークは共進化モデルで表現されてきた。共進化とは、協力行動の進化と同時に、別の形質が並行して進化することを言う。例えば、協力行動とネットワーク構造の共進化など。([Perc2010: Coevolutionary games—A mini review](https://www.sciencedirect.com/science/article/abs/pii/S0303264709001646))
- しかし、現実世界におけるネットワークの時間的変化は、もっと偶発的に起こる。この様な前提のもとに、ネットワーク・トポロジーの変化を外生的に与えるモデルもある。
- [Li2020: Evolution of cooperation on temporal networks](https://www.nature.com/articles/s41467-020-16088-w) では、進化のダイナミクスとネットワーク構造のダイナミクスの速さの差 (g) と協力行動の進化の関係が明らかになった。すなわち、進化がネットワーク構造の変化と比べて早ければ、協力行動は進化しやすくなる。さらに重要な結果として、テンポラル・ネットワークは集約期間Δtの中間値において最も離反に強いことが示された。しかし、これらの正の効果は、時間性の2つの側面であるgとΔtが不利な場合、人間関係のバースト性によって無効化される可能性がある。

# 5.5. Cooperation in networks with higher-order interactions
- ハイパーグラフ上での協力の進化に関する研究は最近まで未解決のままだった。通常のペアワイズリンクによるネットワーク上での公共財ゲームで、部分的に検討はされていたものの、明示的にハイパーグラフ上の協力の進化を取り扱ったのは [Alvarez-Rodriguez2021: Evolutionary dynamics of higher-order interactions in social networks](https://www.nature.com/articles/s41562-020-01024-1) が初めてと言ってよいだろう。
- ハイパーグラフは、各個人が複数のグループに属する可能性がある状況において、個人のグループにおける協調性を研究するための理想的な設定である。
- ハイパーグラフ自体に関する説明は [Battiston2020: Networks beyond pairwise interactions: structure and dynamics](https://www.sciencedirect.com/science/article/pii/S0370157320302489) が参考になる。

# 5.6. Empirical facts about human cooperation
- 協力の進化に関する研究、特にモデリングに基づく研究は、過去20年間に急増している。にもかかわらず、(一般的な生物間、特に人間の間で) 協力が進化するのかについての最終的な言葉はまだ発せられない。なぜだろう？(あまり明確に書いていないが、要するに) 以下の様な理由で、実証実験が理論モデル開発の舵取りに失敗しているから。
- モデル研究は様々な仮定を伴う。空間構造、ゲームルール、適応ルールなど。文脈的に似たような設定であっても、これらの仮定を変えれば大きく異る結論が出る。
- また、モデル研究が前提とする仮定はザックリとしすぎていて、実証的に精査するのが難しい。例えば、罰やネットワーク互恵はモデルでは明らかに協力を促進するが、実験結果はそんなに単純ではない。
- 人間の被験者による実験が、例えば素粒子や重力波による実験よりもはるかに曖昧である。つまり、人間の行動はペイオフ以外にも、個人特性やバイアスなど様々な要因によって左右される。
- 実証実験が理論モデル開発の舵取りに成功している例としては、以下がある。静的なネットワークはモデル研究では協力を促進するが、実証研究ではその効果が限定的であることが分かっている。その結果、モデル研究の焦点は動的ネットワークに移った。

# 5.7. Future outlook
- 理論と実験を結びつけることが重要だ。しかし、心理学実験は、深い再現性の危機に苦しんでいる。今後、益々実験を行うことのハードルは上がっていくだろう。そのためにも、学際的な協力関係を拡げる必要があるだろう。
- また、心理学実験の困難さは、方法論によるものだけでなく、そのバックボーンとなる理論の欠如にもある。理論が観察を可能にするというのは物理学でよく知られている。理論的な期待がなければ、経験的行動科学者は、実験的検証にかけられる可能性のある仮説のほぼ無限のセットに直面する。
- そうなると、仲間内で何がおもしろい (ホット) と思われているかについての直感や推測に基づいて実験が計画される。その結果、たとえ非の打ちどころのない実験方法であっても、断片的な知識しか得られないことになる。
- 進化的ゲーム理論では、モデル構築のための雛形が規定されており、それは常に、協力を強化するためのさらに別の微調整によって拡張することができる。ニュアンスの異なる社会的ジレンマのシナリオが魅力的なダイナミクスをもたらすことは事実であり、それ自体が大きな関心事であるが、人間は本当にモデルが予測するように振る舞うのだろうか？
- したがって、2種類のモデルが必要だろう。
- 一つは、汚職撲滅やワクチン接種の奨励など、<u>社会的に関心のある特定の状況における協力的行動に対するインセンティブを分析することを目的としたモデルである。</u>
- もう一つは、互恵的利他主義の強固なパラダイムや強固な社会規範など、<u>できるだけ一般原則に基づいて人類の協調的形質の進化を説明することを目的としたモデルである。</u>
- 全体として、これは実験仮説の範囲を狭め、実質的な経験的証拠に裏付けられた協力の理論モデル、そして最終的には人間がいつ（状況）、なぜ（力）協力するのかについてのより決定的な答えにつながるはずである。
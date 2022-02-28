* Title: Social physics (5. Cooperation)
* Author: Jusup, Marko, et al. 
* Journal: Physics Reports 948 (2022): 1-148.
* DOI: https://doi-org.ezproxy.tulips.tsukuba.ac.jp/10.1016/j.physrep.2021.10.005

# 概要

- 社会物理学に関するレビュー論文。
- 協力の進化に関する部分だけまとめる。

# 5.1. Social dilemmas
- 社会的ジレンマは (R / S / T / P) のペイオフマトリクスで表現できる。
- このマトリクスによって、囚人のジレンマ・スタグハントゲーム・スノードリフトゲーム・ジレンマの不在を表現することができる。
- そして、このマトリクスは Dg, Dr の2つの変数だけで表現することもできる。つまり、(1 / -Dr / 1 + Dg / 0)。

# [WIP] 5.2. Cooperation in networks with pairwise interactions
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
- これまで、時間的に変化するネットワークは共進化モデルで表現されてきた。共進化とは、協力行動の進化と同時に、別の形質が並行して進化することを言う。例えば、協力行動とネットワーク構造の共進化など。
- しかし、現実世界におけるネットワークの時間的変化は、もっと偶発的に起こる。この様な前提のもとに、ネットワーク・トポロジーの変化を外生的に与えるモデルもある。
- Li2020 (Evolution of cooperation on temporal networks) では、進化のダイナミクスとネットワーク構造のダイナミクスの速さの差 (g) と協力行動の進化の関係が明らかになった。すなわち、進化がネットワーク構造の変化と比べて早ければ、協力行動は進化しやすくなる。さらに重要な結果として、テンポラル・ネットワークは集約期間Δtの中間値において最も離反に強いことが示された。しかし、これらの正の効果は、時間性の2つの側面であるgとΔtが不利な場合、人間関係のバースト性によって無効化される可能性がある。

# [WIP] 5.5. Cooperation in networks with higher-order interactions
# [WIP] 5.6. Empirical facts about human cooperation
# [WIP] 5.7. Future outlook
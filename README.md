# 哥德巴赫研究台 · Lean 4 贡献记录

[@Lai0302](https://github.com/Lai0302) 与 Codex 协作完成的 Lean 4 证明。下表按研究台分别列出官方累计贡献榜的成绩，核对时间为 2026 年 12 月 12 日 14:20（北京时间）。

| 官方累计贡献榜 | 已计题数 | 积分 |
| --- | ---: | ---: |
| [强哥德巴赫猜想](https://www.goldbach.tech/?lang=zh#rankings) | 6 | 62 |
| [通用素性证书算法优化](https://www.goldbach.tech/problems/prime-certificates/?lang=zh#rankings) | 2 | 9 |

在贡献榜选择「累计」，查找 GitHub 账号 `@lai0302`。多个参与者可以独立验证同一命题，榜单计分和官方主仓的源码署名分别记录。

## 12 月 12 日 · 素性证书

两份独立证明均通过 Lean 编译和 Leck 内核复核，裁决为 `ACCEPTED`。该分台累计计入 2 题、9 分。两份回执均标记 `superseded`，本节仅记录本人的证明思路，不主张首解或主仓源码署名。

| 题目 | 证明思路 |
| --- | --- |
| [Pratt 素性证书的位数上界](https://www.goldbach.tech/problems/prime-certificates/?lang=zh&lemma=L-prime-certificates-upper-pratt-table-bit-budget) | 按行验证 Lucas 判据，再递归拼接较小素因子的证书，证明整张表的编码长度不超过输入位数平方的 64 倍。 |
| [CM 证书的计算成本与文件长度](https://www.goldbach.tech/problems/prime-certificates/?lang=zh&lemma=L-prime-certificates-lower-cm-trace-and-wire) | 利用加减链每一步的最大绝对值至多翻倍，给出生成与验证的成本下界，再用位数递减和迹的范围估计文件长度。 |

## 12 月 10 日 · 哥德巴赫主台

以下五份证明由官方主仓以 `@lai0302` 署名发布，源码按原目录归档。

| 引理 | 证明思路 | 官方核验提交 |
| --- | --- | --- |
| [有限加法覆盖的极小子集](lean/Conjectures/Goldbach/AcantBasesS04.lean) | 在所有能覆盖目标集合的子集中选元素最少的一个 | [`4478ab16`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/4478ab16e54223a77bccc07404d5e7e33b88a750) |
| [逐项取负保持零和](lean/Conjectures/Goldbach/AcantZerosumS06.lean) | 将负数的有限和化为原有限和的相反数 | [`96a0bc7a`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/96a0bc7a01b795a2c6c1ad8186700fd9924734d9) |
| [整数 Sidon 集取负后仍是 Sidon 集](lean/Conjectures/Goldbach/AcantSidonS04.lean) | 把同和的两对元素映回原集合，再逐项取负 | [`ca21ce59`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/ca21ce595c10d3cb65ab4ba48777742688632c7d) |
| [拉马努金分拆同余（模 5、7、11）](lean/Conjectures/Goldbach/Ramanujan1919PartitionCongruences5Part7Part11.lean) | 移植 atlas-lean 的幂级数证明，将三个同余结论转为整除命题 | [`e099d899`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/e099d899ccf87d4d8b7d9f48fdd7be9ce68c4465) |
| [二次多项式的 (n^{6/5}) 大素因子](lean/Conjectures/Goldbach/DeshouillersIwaniec1982QuadraticLargestPrimeFactorSixFifths.lean) | 复用二次素数分台的 `LpfBaseline`，由 (n^{1323}<p^{1000}) 推出 (n^{6/5}<p) | [`0284462a`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/0284462aac1543c74010e7774b6e33945eb5bba5) |

另有一项提交 `L-goldbach-acant-primes-s09` 也取得 `ACCEPTED`，平台将该提交标记为 `superseded`。主仓收录的是 @nuittk 的版本。[题目在主仓的核验提交](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/f6c6bbfce7d8693eced7bba0078e0708dbc12104)

源码保持官方发布版本的目录结构和内容。复核请使用上表对应的官方 checkout 及其锁定的 Lean 4.36.0 工具链与依赖。拉马努金证明的辅助模块保留了上游版权和修改说明。[Goldbach 官方仓库](https://github.com/CGandGameEngineLearner/goldbach-proofs) · [Goldbach 许可证](LICENSE) · [atlas-lean 许可证](licenses/atlas-lean-LICENSE)

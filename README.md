# 哥德巴赫研究台 · Lean 4 贡献记录

GitHub 贡献者 **[@Lai0302](https://github.com/Lai0302)** 于 2026 年 12 月与 Codex 协作完成的证明。这里汇集研究台通过 Lean 编译与 Leck 内核复核、并在官方主仓署名发布的五项成果。

| 引理 | 证明思路 | 官方核验提交 |
| --- | --- | --- |
| [有限加法覆盖的极小子集](lean/Conjectures/Goldbach/AcantBasesS04.lean) | 在所有能覆盖目标集合的子集中选元素最少的一个 | [`4478ab16`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/4478ab16e54223a77bccc07404d5e7e33b88a750) |
| [逐项取负保持零和](lean/Conjectures/Goldbach/AcantZerosumS06.lean) | 将负数的有限和化为原有限和的相反数 | [`96a0bc7a`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/96a0bc7a01b795a2c6c1ad8186700fd9924734d9) |
| [整数 Sidon 集取负后仍是 Sidon 集](lean/Conjectures/Goldbach/AcantSidonS04.lean) | 把同和的两对元素映回原集合，再逐项取负 | [`ca21ce59`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/ca21ce595c10d3cb65ab4ba48777742688632c7d) |
| [拉马努金分拆同余（模 5、7、11）](lean/Conjectures/Goldbach/Ramanujan1919PartitionCongruences5Part7Part11.lean) | 移植 atlas-lean 的幂级数证明，将三个同余结论转为整除命题 | [`e099d899`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/e099d899ccf87d4d8b7d9f48fdd7be9ce68c4465) |
| [二次多项式的 (n^{6/5}) 大素因子](lean/Conjectures/Goldbach/DeshouillersIwaniec1982QuadraticLargestPrimeFactorSixFifths.lean) | 复用二次素数分台的 `LpfBaseline`，由 (n^{1323}<p^{1000}) 推出 (n^{6/5}<p) | [`0284462a`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/0284462aac1543c74010e7774b6e33945eb5bba5) |

另有一项提交 `L-goldbach-acant-primes-s09` 也取得 `ACCEPTED`，平台将该提交标记为 `superseded`。主仓收录的是 @nuittk 的版本。[题目在主仓的核验提交](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/f6c6bbfce7d8693eced7bba0078e0708dbc12104)

源码保持官方发布版本的目录结构和内容。复核请使用上表对应的官方 checkout 及其锁定的 Lean 4.36.0 工具链与依赖。拉马努金证明的辅助模块保留了上游版权和修改说明。[Goldbach 官方仓库](https://github.com/CGandGameEngineLearner/goldbach-proofs) · [Goldbach 许可证](LICENSE) · [atlas-lean 许可证](licenses/atlas-lean-LICENSE)

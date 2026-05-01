# 基于格困难问题的批量IBE方案实现

## 简介

本项目复现论文 **"Efficient Batched IBE from Lattices in the Standard Model"**，实现了一种基于格困难问题的批量身份基加密（Batch Identity-Based Encryption）方案，使用 **可分解内积加密（Decomposable IPE）** 和 **Wee 2024 矩阵承诺** 构造，支持在线/离线分离以提升效率。

## 参考文献

> Xiong S, Zhang Y, Chen J. Efficient Batched IBE from Lattices in the Standard Model[C]// CRYPTO 2025. LNCS, vol 16002. Springer, Cham, 2025: 69-100.

GB/T 7714 格式：

> 熊赛斯, 张毅坚, 陈洁. 基于格的高效批量身份基加密方案[J]. 计算机学报, 2025.

## 文件结构

```
core2/
├── test1.py              ← 演示入口，运行即可验证方案正确性
├── parameters.py         ← 方案参数定义与导出
├── lattice_ops.py        ← 格密码底层原语（陷门生成、高斯采样等）
├── matrix_commitment.py  ← 矩阵承诺方案
├── decomposable_ipe.py   ← 可分解内积加密核心
├── batch_ibe.py          ← 顶层 BatchIBE 类，组装完整方案
└── redis_cache.py        ← Redis 在线/离线缓存层
```

## 依赖

- Python 3.10+
- NumPy
- Redis（仅 `redis_cache.py` 需要）

```bash
pip install numpy redis
```

## 运行

```bash
cd core2
python test1.py
```

预期输出所有测试通过（`All tests passed.`），验证：
- **正确解密**：授权用户（ID ∈ S）成功解密
- **拒绝非授权用户**：未授权用户（ID ∉ S）无法解密
- **承诺验证**：矩阵承诺正确性

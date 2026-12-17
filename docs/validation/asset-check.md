# 模型离线验证

- TRON2A DACH 的 URDF 与装配使用的 25 个网格在 v1.4.0 和 2026-12-17 核对的 `main`（`6c01fc07eb0d004bc9c79a3466bb0542fbe0daf7`）中逐文件一致。 [LimX 发布](https://github.com/limxdynamics/tron2-robot-description/releases/tag/v1.4.0)
- 逐项比较了 179 个上游连杆和关节。相对网格路径换算后，连杆惯量、视觉与碰撞定义、关节轴、原点和限位与官方 URDF 一致。79 个上游 STL 的 Git blob 哈希与各自锁定提交一致，原转接件 STL 的 SHA-256 与回放清单一致。 [回放清单](https://github.com/zengxiong111/tron2-wuji-bag-replay/blob/2d8746c04ebfb5b66954e8425cbdc19af0b8b034/release_manifest.json)
- 原转接件相对于 TRON2A 两侧腕部的固定变换与当前官方夹爪安装变换数值一致。Wuji 手掌安装接口的左右 STEP 文件分别与旧 Beta2 官方文件逐字节一致。整机模型沿用原转接件的两个连杆和四个固定关节。 [Wuji 2.2 安装接口](https://github.com/wuji-technology/wuji-description/tree/9d718e1f9cec3f2916094d2a53d4abc2240505d9/hand2/hand2_2/attachment)
- `urdf_parser_py` 成功解析根连杆 `base_Link`、93 个连杆、56 个转动关节和 36 个固定关节。MuJoCo 4.2.0 从仓库外的工作目录加载成功，识别的 56 个转动关节名称与回放提取版一致。

# TRON2 + Wuji Hand 2 URDF

TRON2 DACH 双臂与 Wuji Hand 2 Beta2 双手的整机模型，含左右手腕转接件。模型以 `base_Link` 为根，包含 89 个连杆和 56 个转动关节。

## 使用

克隆仓库后，将 [tron2_wuji_hand2.urdf](tron2_wuji_hand2.urdf) 传给支持相对网格路径的 URDF 加载器。网格路径以 URDF 所在目录为基准，全部随仓库提供。

已安装 MuJoCo 的环境可从仓库根目录直接加载模型：

```bash
python -c 'import mujoco; model = mujoco.MjModel.from_xml_path("tron2_wuji_hand2.urdf"); print(model.nv)'
```

输出应为 `56`。离线检查结果见 [验证记录](docs/validation/asset-check.md)。

## 来源与许可

模型取自 `bag-20261027-5x-validated-20261028` 的 `robot-assets-20261027-5x.tar.gz`，对应源提交 `2d8746c04ebfb5b66954e8425cbdc19af0b8b034`。独立化修改仅涉及 URDF 的网格查找路径。 [源 Release](https://github.com/zengxiong111/tron2-wuji-bag-replay/releases/tag/bag-20261027-5x-validated-20261028)

- TRON2 上游提交 `f547f5bc949f2a4c98e076e61cf6d3ca73d179a0`，采用 Apache 2.0。 [LICENSE](licenses/tron2-robot-description.LICENSE) · [NOTICE](licenses/tron2-robot-description.NOTICE)
- Wuji 上游提交 `c2cd7f8d1ef8b6dc8cb907c17daa5a88b4442d95`，采用 MIT。 [LICENSE](licenses/wuji-description.LICENSE)
- 转接件沿用源 Release 提供的 STL。其授权以原权利人的条款为准。

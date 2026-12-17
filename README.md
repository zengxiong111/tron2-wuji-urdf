# TRON2 + Wuji Hand 2 URDF

**中文** | [English](README.en.md)

TRON2A DACH 双臂与 Wuji Hand 2.2 Bare 双手的整机模型，含左右手腕转接件。模型以 `base_Link` 为根，包含 93 个连杆和 56 个转动关节。

## 使用

克隆仓库后，将 [tron2_wuji_hand2.urdf](tron2_wuji_hand2.urdf) 传给支持相对网格路径的 URDF 加载器。网格路径以 URDF 所在目录为基准，全部随仓库提供。

已安装 MuJoCo 的环境可从仓库根目录直接加载模型：

```bash
python -c 'import mujoco; model = mujoco.MjModel.from_xml_path("tron2_wuji_hand2.urdf"); print(model.nv)'
```

输出应为 `56`。离线检查结果见 [验证记录](docs/validation/asset-check.md)。

## 来源与许可

以下版本为 2026-12-17 核对时两家厂商最新公开发布的对应型号 URDF。Wuji Hand 2.3 的模型仍待公开发布。 [Wuji 官方发布状态](https://docs.wuji.tech/docs/en/wuji-hand2/v2.3/load-model)

- TRON2A DACH 使用 v1.4.0 的 `tron2a/DACH_TRON2A/urdf/robot.urdf`，提交 `a99cc68640173393c071702f221cda12d7227d94`。 [官方 URDF](https://github.com/limxdynamics/tron2-robot-description/blob/a99cc68640173393c071702f221cda12d7227d94/tron2a/DACH_TRON2A/urdf/robot.urdf) · [Apache 2.0](licenses/tron2-robot-description.LICENSE) · [NOTICE](licenses/tron2-robot-description.NOTICE)
- Wuji Hand 2.2 Bare 使用 v2026.12.7 的 `hand2/hand2_2/body/urdf/{left,right}.urdf`，提交 `9d718e1f9cec3f2916094d2a53d4abc2240505d9`。 [官方 URDF](https://github.com/wuji-technology/wuji-description/tree/9d718e1f9cec3f2916094d2a53d4abc2240505d9/hand2/hand2_2/body/urdf) · [MIT](licenses/wuji-description.LICENSE)
- 装配时移除 TRON2A 原厂左右夹爪，以回放模型中的转接件和固定关节安装 Wuji 双手，并将网格路径改为相对路径。其余连杆和关节数据来自上述官方 URDF。转接件沿用源 Release 的 STL，授权以原权利人的条款为准。 [转接件来源](https://github.com/zengxiong111/tron2-wuji-bag-replay/releases/tag/bag-20261027-5x-validated-20261028)

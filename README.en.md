# TRON2 + Wuji Hand 2 URDF

[中文](README.md) | **English**

A complete robot model combining the TRON2A DACH dual-arm platform with two Wuji Hand 2.2 Bare hands and their wrist adapters. The model has 93 links and 56 revolute joints, with `base_Link` as the root link.

## Usage

Clone this repository and open [tron2_wuji_hand2.urdf](tron2_wuji_hand2.urdf) with a URDF loader that supports relative mesh paths. All meshes are included, and their paths resolve relative to the URDF file.

With MuJoCo installed, run this command from the repository root.

```bash
python -c 'import mujoco; model = mujoco.MjModel.from_xml_path("tron2_wuji_hand2.urdf"); print(model.nv)'
```

The command should print `56`. See the [offline validation report (Chinese)](docs/validation/asset-check.md) for the model checks.

## Sources and licenses

These were the latest public URDF releases for the selected hardware variants as of December 17, 2026. The Wuji Hand 2.3 model was still awaiting public release. [Wuji model release status](https://docs.wuji.tech/docs/en/wuji-hand2/v2.3/load-model)

- TRON2A DACH uses `tron2a/DACH_TRON2A/urdf/robot.urdf` from v1.4.0, commit `a99cc68640173393c071702f221cda12d7227d94`. [Upstream URDF](https://github.com/limxdynamics/tron2-robot-description/blob/a99cc68640173393c071702f221cda12d7227d94/tron2a/DACH_TRON2A/urdf/robot.urdf) · [Apache 2.0](licenses/tron2-robot-description.LICENSE) · [NOTICE](licenses/tron2-robot-description.NOTICE)
- Wuji Hand 2.2 Bare uses `hand2/hand2_2/body/urdf/{left,right}.urdf` from v2026.12.7, commit `9d718e1f9cec3f2916094d2a53d4abc2240505d9`. [Upstream URDFs](https://github.com/wuji-technology/wuji-description/tree/9d718e1f9cec3f2916094d2a53d4abc2240505d9/hand2/hand2_2/body/urdf) · [MIT](licenses/wuji-description.LICENSE)
- The assembly replaces the stock TRON2A grippers with Wuji hands using the wrist adapters and fixed joints from the replay model, and uses relative mesh paths. The remaining links and joints come from the upstream URDFs above. The adapter STL comes from the replay release and remains subject to its original rights holder’s terms. [Adapter source release](https://github.com/zengxiong111/tron2-wuji-bag-replay/releases/tag/bag-20261027-5x-validated-20261028)

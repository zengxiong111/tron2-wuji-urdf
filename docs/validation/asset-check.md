# 模型离线验证

- 源模型归档的 SHA-256 为 `0ffb2090f12ed4054c207bde089af516dbf976e8b6909b7d94231f61002223e0`，与源 Release 清单一致。 [源清单](https://github.com/zengxiong111/tron2-wuji-bag-replay/blob/2d8746c04ebfb5b66954e8425cbdc19af0b8b034/release_manifest.json)
- 150 处网格引用均解析到仓库内的 79 个 STL。每个 STL 和 3 份许可证及声明文件均与源清单的 SHA-256 一致。
- 逆向恢复网格路径和 MuJoCo 网格查找设置、移除导出注释后，URDF 与源文件一致。该比较忽略文件末尾的换行。
- `urdf_parser_py` 成功解析根连杆 `base_Link`、89 个连杆、56 个转动关节和 32 个固定关节。MuJoCo 4.2.0 从仓库外的工作目录加载成功，报告 56 个自由度。

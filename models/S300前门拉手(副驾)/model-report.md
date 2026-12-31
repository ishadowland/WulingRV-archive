# 模型体检报告 — S300副驾.3MF

生成时间：2026-12-31
检测工具：Python 3.9 + trimesh 4.12.2 / ezdxf 无关，直接解析 3MF 内 `3D/3dmodel.model`

## 1. 容器结构

```
S300副驾.3MF  (83,375 bytes, ZIP/OPC)
├── [Content_Types].xml          354 bytes
├── _rels/.rels                  390 bytes
├── 3D/3dmodel.model          99,169 bytes   ← 几何主体
└── Metadata/thumbnail.png    67,545 bytes   ← 预览图（已另存为 preview.png）
```

包内文件时间戳均为 `2026-04-20 13:41`。

## 2. 声明元数据

| 字段 | 值 |
| --- | --- |
| 单位 `unit` | `millimeter` |
| 根节点 `name` | 未声明 |
| `xml:lang` | 未声明 |
| `metadata` 子元素 | 无（未写入名称、单位、材料、作者等自定义元数据） |

> 建议：若继续在 CAD 中编辑该模型，补齐 `name` 与单位元数据，便于后续检索与追溯。

## 3. 对象与几何

| 对象 ID | 类型 | 顶点 | 三角面 |
| --- | --- | --- | --- |
| 2 | `model` | 722 | 1448 |

包内共 2 个 `<object>`，其中一个为装配引用（`build` 指向实际几何），实际网格对象仅 1 个。

### 包围盒与体积

| 项目 | 数值 |
| --- | --- |
| X 范围 | −42.60 … 0.00 mm（跨度 42.60） |
| Y 范围 | 0.00 … 34.80 mm（跨度 34.80） |
| Z 范围 | −1.00 … 15.30 mm（跨度 16.30） |
| 质心 | (−26.90, 10.77, 5.97) mm |
| 体积 | 3312.8 mm³ = 3.31 cm³ |
| 表面积 | 2814.5 mm² |

## 4. 网格质量

| 检查项 | 结果 | 判定 |
| --- | --- | --- |
| watertight（封闭） | True | ✅ |
| is_volume（体积守恒） | True | ✅ |
| 法线绕向一致 | True | ✅ |
| 连通分量数 | 1 | ✅ 单一实体，无散点 |
| 欧拉数 | −2 | ℝ genus = 2，含 2 个通孔特征 |
| 退化面 | 0 | ✅ |
| 重复面 | 0 | ✅ |
| 非流形边 | 0 | ✅ |

## 5. 打印可行性结论

模型为**单一完整封闭的流形实体**，可直接进入切片软件，无需网格修复（无需 MeshLab「修复」或 Cura「修复模型」）。

- 满实体体积 3.31 cm³：按不锈钢（ρ ≈ 7.9 g/cm³）满密度计约 **26 g**；按铝合金约 9 g。若走金属增材工艺，此体积属小件、成本可控。
- 若改用树脂或 PLA 打印，建议先做掏空与加强筋（社区现有替换件做法为 3D 打印不锈钢）。
- 最小特征尺寸未做单独检查；若需金属打印，建议在切片时设定适当壁厚与桥接支撑策略。

## 6. 复现方法

```bash
# 解包并解析
unzip -o S300副驾.3MF -d extracted
python3 - <<'PY'
import numpy as np, xml.etree.ElementTree as ET, trimesh
ns = {'c': 'http://schemas.microsoft.com/3dmanufacturing/core/2015/02'}
r = ET.parse('extracted/3D/3dmodel.model').getroot()
for o in r.findall('.//c:object', ns):
    me = o.find('c:mesh', ns)
    if me is None:
        continue
    V = np.array([[float(v.get('x')), float(v.get('y')), float(v.get('z'))]
                  for v in me.findall('c:vertices/c:vertex', ns)])
    T = np.array([[int(t.get('v1')), int(t.get('v2')), int(t.get('v3'))]
                  for t in me.findall('c:triangles/c:triangle', ns)])
    m = trimesh.Trimesh(vertices=V, faces=T, process=True)
    print(m.is_watertight, m.is_volume, m.volume, m.extents)
PY
```

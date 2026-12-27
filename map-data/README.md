# 沧海校区建模底图

[© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) · 整理与修订 [Andy](https://github.com/Andy-Huang-SZU)

[下载 campus.json](campus.json) 即可独立使用这份数据库。它保留了用于复刻的平面轮廓、中心线和几何修订，供对照模型或重做道路、桥梁时参考。整个文件按 ODbL 1.0 提供，包括其中整理加入的数据。模型原创表达的非商用条件不适用于本数据库。

## 如何和模型对齐

沿用校园模型的局部坐标，单位为米。平面点为 `[x, y]`，立体点为 `[x, y, z]`，高度朝 +Z。与 Blender 编辑版同轴。转换到 GLB 使用 `[x, z, -y]`。这里没有地理配准参数，`campus.json` 是本地几何数据，不应当作经纬度 GeoJSON 导入地图软件。

## 数据结构

| 路径 | 条数 | 内容 |
| --- | ---: | --- |
| `features` | 188 | 1 个范围、24 组建筑轮廓、10 个建筑分部、127 条道路及步行线、26 个场地轮廓 |
| `trial` | 6 | 早期连廊试建的路径片段，来源已经计入上面的 127 条 |
| `model.lines` | 125 | 依照建模步骤修订的线网，按 way 编号索引，保留分段及裁切结果 |
| `model.removedWays` | 2 | 在模型里关闭的支路，原线仍在 `features` |
| `model.areaUpdates` | 1 | 转角圆滑后的草地轮廓，可按 way 匹配原形 |
| `model.buildings` | 24 | 建模编号、参考中心、层数和采用的高度 |
| `model.bridges`、`model.paths` | 20、47 | 桥面和地面通行参考线，坐标来自模型 |
| `model.stairs` | 320 | 梯段端点、级数和横向偏移，同一楼梯可以包含多段 |
| `model.viaduct` | 1 组 | 高架道路断面、桥墩和衔接步道 |

核心轮廓来自 2026-12-12 的 OSM 快照，后续另纳入 24 处草地和 2 处活动场地。对象引用以 `features[].osm` 的类型和编号为准，`way` 用于与建模表关联。建筑中有一条 [relation](https://www.openstreetmap.org/relation/13233284)，因此不能一律把编号当成 way。`tags` 只保留有关的上游属性，`uid`、`floors`、`z0`、`z1` 等是项目组织或估算值。

修订包括道路转角平滑、交叉口衔接、支路截短、按建模范围裁切、草地转角重算，以及根据建筑与现场参考校正高度和通行路线。`model.viaduct.road` 每项为里程、X、Y、高度、横向单位向量的两个分量，`piers` 每项为里程、X、Y。导出的三维表面还包含倒角、坡口、台阶等造型，中心线不能逐面重建这些结构。

## 复用

复用时保留贡献者署名、版权页和许可链接，分发衍生数据库时遵守 ODbL 的相同方式共享和提供数据要求。用于公开图像或视频时，请在靠近画面或演职员表等便于查看的位置标明地图来源。查阅 [OSMF 署名指南](https://osmfoundation.org/wiki/Licence/Attribution_Guidelines) 和 [ODbL 第 4 节](https://opendatacommons.org/licenses/odbl/1-0/)。

[返回说明](../README.md) · [模型与数据许可](../LICENSE.md)

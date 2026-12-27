# 深圳大学 · 沧海校区三维模型

**V44**　[下载整校模型](https://github.com/Andy-Huang-SZU/szu-canghai-models/releases)　·　[浏览 50 个分组](COMPONENTS.md)　·　[许可与署名](LICENSE.md)　·　[请我喝杯咖啡](#请我喝杯咖啡)

![深圳大学沧海校区全景，建筑、二层连廊和林荫路](preview/campus.jpg)

*模型预览 · Andy　地图数据 [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright)*

从致理楼的白色楼梯走上二层，几条连廊把楼与楼接在了一起。把周围的树和楼隐藏，就能看清这张悬在路面上方的步行网。

我把制作沧海校区影片和漫游时搭建的校园，整理成了可以拆开、重新组合的三维模型。你可以只拿走一座桥，给熟悉的楼换一套材质，也可以从整座校园开始做自己的短片。

## 选一份开始

| 想做什么 | 取哪个文件 | 怎么打开 |
| --- | --- | --- |
| 在 Blender 里直接改 | [发行附件](https://github.com/Andy-Huang-SZU/szu-canghai-models/releases) 中的 `Canghai-V44-Blender.zip` | 解压后打开 `Canghai.blend`。已用 Blender 5.2.1 LTS 验证 |
| 把整校带到别的 3D 工具 | [发行附件](https://github.com/Andy-Huang-SZU/szu-canghai-models/releases) 中的 `Canghai-V44-GLB.zip` | 解压后导入 `Canghai.glb`，保留顶点色 |
| 只用一栋楼或一段路 | [模型目录](COMPONENTS.md) | 打开对应 GLB 文件，点击 **Download raw file** |
| 研究道路、楼体和桥位 | [建模底图与字段说明](map-data/README.md) | 下载独立的 [campus.json](map-data/campus.json)，按局部米制坐标读取 |

也可以用 **Code → Download ZIP** 下载全部分组。把 [models](models/) 下 50 个 GLB 一起导入空场景即可还原整校。整校文件与分组覆盖同一套几何，叠加导入会重影。

## 试试拆开致理楼

只需约 6.6 MB，就能看到跨廊如何接到三栋楼上。

| 致理楼与白梯 | 同一角度，突出三条跨廊 |
| :---: | :---: |
| ![致理楼 A、B、C 区](preview/zhili.jpg) | ![跨廊相对位置，高亮仅用于说明](preview/bridge-focus.jpg) |

1. 下载 [C06 · A 区](models/C06.glb)、[C07 · B 区与白梯](models/C07.glb)、[C08 · C 区](models/C08.glb) 和 [B03 · 跨廊](models/B03.glb)。
2. 在 Blender 空场景选择 **文件 → 导入 → glTF 2.0**，选中四个文件，保留原位置和比例。
3. 在大纲里隐藏外侧补件 `B03-926`。选中楼体和 `B03-443`、`B03-444`、`B03-445`，用 **视图 → 框显所选** 聚焦。逐一隐藏、显示三条跨廊，观察两端落在第几层。

## 看看其他地方

| [致艺楼](preview/zhiyi.jpg) | [召南桥](preview/zhaonan.jpg) | [致腾楼](preview/zhiteng.jpg) |
| :---: | :---: | :---: |
| ![致艺楼双翼与开窗](preview/zhiyi.jpg) | ![召南桥的长廊与雨棚](preview/zhaonan.jpg) | ![致腾楼裙房与塔楼](preview/zhiteng.jpg) |

| [隐藏树层](preview/bare.jpg) | [桥廊与楼体](preview/layers.jpg) | [单看桥廊](preview/bridges.jpg) |
| :---: | :---: | :---: |
| ![无树校园](preview/bare.jpg) | ![校园各层空间关系](preview/layers.jpg) | ![桥廊独立视图](preview/bridges.jpg) |

### 编辑时有用的几个细节

- **分层**　25 组建筑、8 组桥廊、15 组场地、2 组植被。组号用于找构件，25 组建筑包含跨栋共用件和拆分的单栋。只看结构时，可以隐藏 `V01` 与 `V02`。
- **比例**　所有分组共用原点，以米为单位。GLB 采用右手系，Y 向上。Blender 编辑版 Z 向上。先组装再整体移动，避免分别居中。
- **颜色**　模型使用顶点色 `COLOR_0`，无需外置贴图。画面变灰时，切到材质预览，或在实体视图的着色设置里选择顶点颜色。
- **性能**　共 2,699 个对象，共享 521 份网格。按网格统计 5,000,685 个三角面，展开所有实例为 9,022,832 个。只改一个重复件时，先把它的网格设为单用户。用于实时场景时建议按需加载分组。
- **核对**　[index.json](index.json) 记录每组的对象数、大小和 SHA-256。[SHA256SUMS](SHA256SUMS) 对应仓库文件。整校压缩包另附校验值。

这份个人复刻侧重沧海校区室外空间和部分内院。桥梁延伸至当前建模边界，室内未完整复原。这里提供静态模型，游戏代码、角色车辆、实拍、原始贴图和影片工程不随附。位置与高度有估算成分，不能用于导航、测绘或施工。

## 如何署名

[Andy（GitHub @Andy-Huang-SZU）](https://github.com/Andy-Huang-SZU) 的原创部分采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)，允许署名后非商业分享和改编，请注明修改。

地图数据 [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，[建模数据库](map-data/README.md) 另按 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 提供。部分树木参考 [Poly Haven](https://polyhaven.com/license) 的 CC0 素材。可直接复制[署名示例](LICENSE.md)，或查看[素材来源和版本差异](SOURCES.md)。

如果发现哪段连廊没接上，欢迎在 [Issues](https://github.com/Andy-Huang-SZU/szu-canghai-models/issues) 留下分组编号和截图。请先遮住照片中的人脸、车牌与个人信息。

## 请我喝杯咖啡

如果这座校园让你想起了一段在深大的日子，或者帮你做出了自己的作品，欢迎请我喝杯咖啡。模型免费下载，赞赏完全自愿。

| 微信支付 | 支付宝 |
| :---: | :---: |
| ![微信支付收款码](support/wechat.png) | ![支付宝收款码](support/alipay.png) |
| [打开微信原图](support/wechat.png) | [打开支付宝原图](support/alipay.png) |

手机上可以点开原图保存，再用相应 App 的「扫一扫」从相册选择。请确认收款方和金额。[单独打开赞赏页](SUPPORT.md)

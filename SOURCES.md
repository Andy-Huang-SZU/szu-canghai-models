# 来源与改动

## 从影片场景到可编辑模型

[Andy](https://github.com/Andy-Huang-SZU) 在深圳大学沧海校区复刻项目中用 Blender 建模，结合现场观察、拍摄资料与公开参考调整立面、体量和公共空间。V44 的这份静态版本保留室外建筑、部分架空层和内院、桥廊、坡道及校园场地。重复构件采用共享网格，颜色写入顶点。为了方便按区域编辑，各组沿用相同的局部坐标和比例。

分发版本去掉了已识别的校徽、楼铭、商家标志、店招字形及照片贴图，也未打包车辆与号牌、角色、独立艺术装置或校外背景。文字与墙体共用材质时，按几何位置和连通部件分离。个别招牌底板、门头和立面可能因此留白。建筑名称仅用于识别模型。学校及商家没有为本项目背书。

## 地图与场地

[© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)

建模采用 [校园范围](https://www.openstreetmap.org/way/1037951940)、建筑轮廓和局部层高、道路、步行线、桥廊关系与场地轮廓。另根据现场参考修订转角、出入口、跨层通行和高度。原始编号、建模用轮廓和修订后的线网可从[独立数据库](map-data/campus.json)取得，见[字段与修改说明](map-data/README.md)。数据库按 ODbL 1.0 单独提供，模型的署名非商用条款只涉及作者有权许可的原创表达。

楼层、坡度和桥位包含推断。此模型用于创作与空间研究，不能作为测绘成果、出行指引或施工依据。召南桥等连接处止于本次建模范围。

## 树木

阔叶树参考 Poly Haven 的 [Island Tree 01](https://polyhaven.com/a/island_tree_01) 与 [Island Tree 02](https://polyhaven.com/a/island_tree_02)，原始资产为 [CC0](https://polyhaven.com/license)。保留简化树干，按叶片分布重新生成低面数树冠。棕榈使用项目简化造型。两组共 1,382 个树位，经地面和平台支撑范围筛选，位置与树种用于场景表现。

## 参考资料

[校园导览图](https://www.szu.edu.cn/info/1007/1221.htm)、[楼名资料](https://hqb.szu.edu.cn/info/1032/2817.htm)、[校园风光](https://www.szu.edu.cn/xxgk/xyfg/xyfg.htm)、[艺术学部介绍](https://art.szu.edu.cn/xbgk/xbjj.htm)等用于比对名称、形体与空间关系。项目也参考过设计资料和公开航拍报道。参考图片、原始视频、个人定位记录及研究索引不随模型分发。

[使用说明](README.md) · [许可与署名](LICENSE.md)

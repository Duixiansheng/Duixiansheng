![Duixiansheng · 遥感、空间分析与桌面工具](https://raw.githubusercontent.com/Duixiansheng/Duixiansheng/main/assets/ridges.svg)

我把地理分析方法做成桌面软件和 QGIS 插件。写工具时，我尤其在意那些容易被忽略的细节，比如两期影像的像元有没有对齐，模型在离样本更远的地方还能不能用。

## 代表作品　<sub>Selected work</sub>

**[TerraFrames](https://github.com/Duixiansheng/terraframes)**　·　多时相遥感影像　[下载 Windows 版](https://github.com/Duixiansheng/terraframes/releases/latest)  
把一批 GeoTIFF 排成缩略图，一眼找出异常影像。选定参考格网后，批量对齐并按月合成。

**[TerraFactor](https://github.com/Duixiansheng/feature-screening-toolkit)**　·　因子筛选　[下载 Windows 版](https://github.com/Duixiansheng/feature-screening-toolkit/releases/latest)  
在同一份二分类数据上比较七种筛选方法，再用留出的样本检验筛选效果。

**[栖语 QiYu](https://github.com/Duixiansheng/qiyu)**　·　本地 AI  
让 Windows 和 Android 通过局域网加密配对。两端共享记忆，也可以各自选择 Ollama 模型。

## 地理分析　<sub>QGIS plugins</sub>

| 分析问题 | 工具 |
| :--- | :--- |
| 植被变化是季节波动，还是持续扰动？ | [EWMACD](https://github.com/Duixiansheng/ewmacd-monitor-qgis) 季节变化监测 · [LandTrendr](https://github.com/Duixiansheng/landtrendr-events-qgis) 年际轨迹分段 |
| 验证样本与训练样本的距离，能代表实际预测距离吗？ | [kNNDM](https://github.com/Duixiansheng/geocv-knndm-qgis-release) 空间交叉验证 |
| 坡面径流向哪里汇集？ | [D∞](https://github.com/Duixiansheng/dinf-terrain-qgis-release) 流向与汇流面积 |
| 禁止转弯或增加转弯代价后，路线怎么变？ | [Turn-aware Routing](https://github.com/Duixiansheng/turn-aware-routing-qgis-release) 路径分析 |
| 服务半径因地而异时，如何衡量设施可达性？ | [Variable 2SFCA](https://github.com/Duixiansheng/variable-catchment-access-qgis-release) 可变搜索半径两步移动搜索法 |

地理之外，我还写了 [HeadphoneEQ](https://github.com/Duixiansheng/HeadphoneEQ)，把 Windows 的耳机音量、左右平衡和十段均衡放在一个面板里。

<details>
<summary>English · About my work</summary>

I build desktop tools and QGIS plugins for remote sensing and spatial analysis. [TerraFrames](https://github.com/Duixiansheng/terraframes) helps you inspect and align satellite images before compositing them. [TerraFactor](https://github.com/Duixiansheng/feature-screening-toolkit) compares seven feature selection methods using held-out data.

My QGIS plugins cover landscape change, spatial validation, terrain, routing and access to services. I also build [QiYu](https://github.com/Duixiansheng/qiyu), a local AI companion for Windows and Android, and [HeadphoneEQ](https://github.com/Duixiansheng/HeadphoneEQ), a Windows audio control panel.

</details>

# Luma Craft Blender

面向 **Blender 4.2 ~ 5.4**（Windows x64）的专业级交互式影棚布光与 HDR 球面打光工作台，支持 **Cycles / EEVEE / Octane / Redshift** 多渲染器实时协同。

## 核心功能亮点

- **视口交互布光（Light Paint）**：高光反射 / 法线直射 / 轮廓光 / 阴影挡光 4 种物理打光模式，支持 11 套 3D 表面贴合准星（6 线框 + 5 填充）与 3 种指针模式、独立缩放实时预览、4K HiDPI 交互 HUD、高光锁点、镜像灯与环形阵。
- **HDR 画布（HDR Canvas）**：实时球面 HDRI 绘制、14 种灯片形态、手绘曲线与笔刷光、多天空与多环境槽独立管理、灯片与远场 3D 区域光 1:1 双向无损互转、原生区域光拖线接入与剪刀断线、4K EXR/HDR 导出，并支持 Light Studio（HDR Light Studio / Blender Light Studio 场景及 .hdi/.hdri/.c4d/.blend）与 KeyShot .hdz/.bip 一键转换。
- **光型屏（Scrim）与路径光型屏**：内置 35 套影棚柔光箱与条形光型预设、贝塞尔曲线衰减编辑、自定义钢笔/笔刷路径光带与多图层混合，最高支持 4K 线性 EXR 输出。
- **穹顶光（Dome）与 GSG / 光域网（IES）素材库**：3D 轨迹球三轴旋转、无缝球面模糊、外部 HDR/GSG/Gobo/IES 资产一键加载与收藏管理。
- **背景工作台（Backdrop）与 3D 物理收束（Spread）**：160 套影棚渐变预设、文字/光带/Gobo/程序特效多图层海报合成、自动贴合相机与纯相机背景；物理 3D 锥形遮光罩支持 0° 完全闭合与视口发光手柄实时调节。
- **全模块原生关键帧动画与多向同步**：支持 HDR 画布、3D 灯光、穹顶光、3D 收束、光型屏、背景板全参数关键帧与时间轴/动画渲染自动求值，内置 3D 视口区域光角标纹理可视化、大纲双向同步与 8 国语言实时热切换。

## 安装方式

1. 在 [Releases 页面](https://github.com/JayceLI12138/Luma_Craft_Blender/releases) 下载最新版本的 `Luma_Craft_Blender_vX.Y.Z.zip`（无需解压）。
2. 打开 Blender 4.2 ~ 5.4，进入 **编辑 → 偏好设置 → 获取扩展（或 插件）**，点击右上角下拉菜单选择 **从磁盘安装...**，选中下载的 `.zip` 文件并勾选启用。
3. 在 3D 视口右侧 N 面板切换至 **Luma Craft** 标签页即可启动工作台或视口布光 HUD。
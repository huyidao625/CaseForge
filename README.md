<p align="center">
  <a href="https://caseforge.cn"><img src="images/icon.png" width="96" alt="壳匠 CaseForge"></a>
</p>

<h1 align="center">壳匠 CaseForge</h1>

<p align="center"><b>打开 PCB 模型，外壳自己长出来</b></p>

<p align="center">
  <a href="https://github.com/huyidao625/CaseForge/releases/latest"><img src="https://img.shields.io/github/v/release/huyidao625/CaseForge?label=%E7%89%88%E6%9C%AC" alt="版本"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078d4" alt="Windows 10 / 11">
  <img src="https://img.shields.io/badge/%E5%85%8D%E8%B4%B9-free-2e7d32" alt="免费">
  <a href="https://caseforge.cn"><img src="https://img.shields.io/badge/%E5%AE%98%E7%BD%91-caseforge.cn-1e88e5" alt="官网"></a>
</p>

<p align="center">
  中文 | <a href="README.en.md">English</a>
</p>

壳匠是一个免费的 Windows 软件：从 PCB 的 STEP 模型自动识别板子、安装孔和接口，生成可以直接 3D 打印的**两件式卡扣外壳**。参数可调，步骤可回滚，导出 STL、3MF、STEP。不用会 CAD，也不用从零画壳子。

✅ **免费全功能使用** · 无广告免登录 · 无弹窗无后门

支持嘉立创 EDA 导出的 STEP 格式 PCB，KiCad、Altium、Allegro / OrCAD、PADS、EAGLE 等导出的也可以。

![壳匠主界面](images/main-1200.webp)

## 下载

| 地址 | 说明 |
|---|---|
| [**GitHub Releases**](https://github.com/huyidao625/CaseForge/releases/latest) | Windows、macOS、Linux 安装包，附更新说明；海外推荐 |
| [**官网下载页**](https://caseforge.cn/download/) | 另有百度网盘地址，国内下载更快 |

系统要求：Windows 10（1809 及以后）/ 11；macOS（Apple 芯片）；Linux（x86-64，Ubuntu 22.04、Debian 12、Fedora 35、RHEL 9 及以后）。不知道下载哪个，看[安装包怎么选](https://caseforge.cn/docs/install/)。

## 三步得到一个外壳

1. **导入 STEP**：从嘉立创 EDA（或 KiCad、Altium 等）导出带元件的 PCB 三维模型，拖进窗口即可。
2. **自动识别**：板子轮廓、厚度、安装孔、USB、排针等接口自动找出来，开孔方向也帮你定好。
3. **调整并导出**：在时间线上逐步调参数、看尺寸、查干涉，满意后导出给切片软件。

## 主要功能

- **接口识别**：自带 4 万多个型号的开孔包，先按型号认；查不到再按位号、封装名和外形判断类别和开孔面（USB、RJ45、HDMI、TF 卡、FPC 等）。认错的可以记到「我的开孔包」。
- **直排针、弯排针**：直的开顶面（或底面），弯的开它朝向的侧面，孔按整个塑料座开。
- **安装孔与支撑柱**：找出 M3 安装孔，长出支撑柱、定位销和压柱；没有安装孔的板子用托台和压筋固定。
- **止口卡扣两件式外壳**：上下壳靠止口对位、卡扣扣合；壁厚、间隙、分割面高度都能调。
- **螺丝固定式外壳**：螺丝从底下穿过安装孔拧紧上下壳，M2～M4 自动选，支持自攻、热熔铜螺母和六角螺母。
- **接口开孔与插头沉台**：开孔跟着接口外形走，每个孔可单独设公差、多让和沉台。
- **轻触按键**：顶盖上做弹片，按下去正好压到按键；放不下弹片时改成单独打印的按键柱。
- **散热孔与表面花纹**：竖条、斜条、圆孔、六角孔自动避开接口；顶面底面刻浅纹，减少翘边、遮住层纹。
- **时间线与回滚**：每一步单独计算、单独缓存，改哪一步只重算后面的，双击回到任意一步。
- **尺寸、剖切与爆炸图**：一键标出外形和壁厚；任意位置剖开看内部；上壳、元件、下壳拉开看每一层。
- **干涉检查**：找出外壳和元件碰到的地方和太近的间隙，双击跳到造成它的步骤和参数。
- **导出展示图**：一键生成爆炸图（PNG）和转圈、逐层生长的动画（GIF）。
- **中英文界面**：工具栏一键切换。

| 接口开孔 | 爆炸图 | 干涉检查 |
|---|---|---|
| ![接口开孔](images/cutouts-800.webp) | ![爆炸图](images/explode-800.webp) | ![干涉检查](images/check-800.webp) |

## 文档

- [功能介绍](https://caseforge.cn/features/)
- [使用文档](https://caseforge.cn/docs/)
- [兼容列表](https://caseforge.cn/compat/)：在真实 PCB 上实测的结果和能识别的接口
- [常见问题](https://caseforge.cn/faq/)
- [更新说明](https://caseforge.cn/changelog/)

## 反馈

用着有问题、有建议，或者哪块板子识别不对，请到 [Issues](https://github.com/huyidao625/CaseForge/issues) 提出来，最好附上 STEP 文件和截图。

觉得好用，欢迎点个 ⭐ Star，让更多做硬件的人看到壳匠。

## 许可

[MIT](LICENSE)

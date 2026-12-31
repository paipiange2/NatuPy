# NatuPy

**Natural Breast Motion Physics in Python**

用科学的方式,再现自然的胸部晃动。NatuPy 是一个 Python 库,基于有限变形有限元分析(FEM)的结果,
用轻量的数学公式再现 3D 角色自然的胸部运动。

![以彩色云图显示跑步时 FEM 的位移,白点为 NatuPy 的 19 个点](docs/banner.png)

输入胸廓的运动,它返回胸部表面 19 个点的位移。FEM 需要几分钟的计算,它每帧只要约 1 毫秒。仅适用于成年人体型。

[English](README.md) · [日本語の説明](README.ja.md) · **[在线主页](https://paipiange2.github.io/NatuPy/)** · [使用指南(英文)](docs/USAGE.md) · [公式说明(英文)](docs/MODEL.md) · **[论文 PDF(英文)](paper/NatuPy_paper_en.pdf)**([日文版](paper/NatuPy_paper_ja.pdf))

> 说明:主 [README.md](README.md) 已同时包含英文与中文两套完整说明。

- 纯 Python(3.9+),只用标准库,无需图形界面
- 单侧从 100 mL 到 **984.55 mL(最大尺寸)** 共 9 种尺寸 × 4 种条件(`none` 无、`bra` 文胸、`sports` 运动文胸、`bikini` 比基尼)
- 提供 `softness`(柔软度)和 `damping`(阻尼)参数,可以让晃动更大、持续更久
- 因果式计算:每帧调用一次,可以边播放边运行

> **状态:实验版(0.1.0)。** 模型对比的对象是 FEM,**不是真人实测数据**。
> 请勿用于医疗判断,也不要用它来证明某件衣物的性能。

## 安装

```bash
pip install git+https://github.com/mino-minomushi/NatuPy
```

要运行示例和验证,请克隆仓库后在其中执行 `pip install .`。

## 使用

```python
from natupy import SwayModel, drive_from_poses

drives = drive_from_poses(positions, rotations, fps=60, loop=True)   # 胸廓的动画
model = SwayModel(400, "sports", adult=True, side="L")
for d in drives:
    moved = model.step(1 / 60, d, arm=0.0)      # 单位为米,胸廓坐标系
    print(moved["N3"])                          # 顶端:(左, 上, 前)
```

`python examples/character.py` 演示了从胸部骨骼到移动顶点的完整流程。**[docs/USAGE.md](docs/USAGE.md)**
对每一步都有说明:Blender、Unity、Unreal 和 glTF 的坐标轴、骨骼偏移、循环动画、结果的应用方式,以及常见问题。
在命令行中,输入 CSV,输出 CSV:

```bash
natupy validation/run_unseen.csv --volume 400 --condition bra --adult -o out.csv
```

### 输入

| 值 | 含义 |
|---|---|
| `drive[0:3]` | 重力减去胸廓的加速度,m/s²。静止站立时为 `(0, -9.80665, 0)` |
| `drive[3:6]` | 角速度,rad/s |
| `drive[6:9]` | 角加速度,rad/s² |
| `arm` | 手臂摆动,−1 到 1。`arm_swing(left_deg, right_deg)` 可由上臂角度算出 |

均在胸廓坐标系中:x = 身体的左侧,y = 上,z = 前。把原点放在躯干中线上,
使静止站立时的顶端落在 `model.rest["N3"]`。每一侧、每段动作使用一个独立实例,或调用 `reset()`。
输入中含有二阶导数,动捕数据请先做平滑处理。

### 尺寸

单侧体积(mL):100、200、300、400、534.21、635.07、743.54、859.93、**984.55(最大)**。其他数值会报错。

作为参考,下表列出了各单侧体积对应的 FEM 组织质量(按 0.935 g/mL 计算),以及按常见单侧罩杯容积表
(70A ≈ 240 mL 至 70H ≈ 1,000 mL)估算的日系/欧系单字母罩杯(E ≈ 美码 DD,F ≈ 美码 DDD)。
同样的体积,下胸围每增加一档,罩杯字母大致小一码(75 码约小一个字母),且品牌与胸型差异很大,
因此字母仅供定位——模型本身只认体积。所有尺寸都支持全部 4 种条件(`none`、`bra`、`sports`、`bikini`)。

| 单侧体积(mL) | FEM 单侧质量(g) | 罩杯参考(下胸围 70 / US 32) | 罩杯参考(下胸围 65 / US 30) |
|---|---|---|---|
| 100 | 94 | ≤ A | AA–A |
| 200 | 187 | A | A–B |
| 300 | 281 | B | C |
| 400 | 374 | C | D |
| 534.21 | 499 | D–E | E–F |
| 635.07 | 594 | E | F |
| 743.54 | 695 | F | G |
| 859.93 | 804 | G | H |
| **984.55(最大)** | 921 | H | I |

### 加大晃动

```python
SwayModel(400, "bra", adult=True, softness=1.5, damping=0.5)
```

| 参数 | 范围 | 效果 |
|---|---|---|
| `softness`(柔软度) | 1(标准)到 2 | 越大晃动幅度越宽,幅度大致按相同倍数增加 |
| `damping`(阻尼) | 1(标准)到 0.25 | 越小,停止后晃动持续越久 |

它们只用于调整观感:只有标准值与 FEM 做过对比。[效果变化有多大(英文)](docs/USAGE.md#6-make-the-sway-stronger)

## 与 FEM 有多接近?

一个跑步周期中顶端的垂直幅度(mm,FEM → 模型)。只有"未见过的跑步"能说明模型在新动作上的表现。

| 体积 | 条件 | 未见过的跑步 | 用于拟合的跑步 |
|---|---|---|---|
| 400 mL | 无 | 57.4 → 61.1(+6%) | 52.7 → 54.4 |
| 400 mL | 文胸 | 37.1 → 33.3(−10%) | 22.4 → 22.5 |
| 400 mL | 比基尼 | 49.4 → 42.9(−13%) | 37.7 → 34.5 |
| 400 mL | 运动文胸 | 30.2 → 18.5(−39%)* | 18.9 → 13.9 * |
| 743.54 mL | 无 | 84.8 → 97.2(+15%)* | 84.8 → 84.2 |
| 743.54 mL | 文胸 | 73.7 → 60.3(−18%) | 51.8 → 50.8 |
| 743.54 mL | 比基尼 | 73.8 → 74.4(+1%)* | 65.9 → 66.5 |
| 743.54 mL | 运动文胸 | 54.8 → 46.5(−15%)* | 39.7 → 38.1 * |

\* 该组 FEM 计算本身存疑(单元压溃,或布料自相穿透)。

在一段舒缓的舞蹈中,对比了全部 9 种尺寸。在此前从未在拟合之外的动作上评估过的 21 组尺寸与条件组合中,
平均误差为 0.61 mm(19 个点的 RMSE)和 0.59 mm(顶端幅度)。

`python validation/validate.py` 可以用 `validation/fem/` 中的 FEM 位移重新计算全部 52 组对比
([结果](validation/results.csv))。

### 局限

- **运动文胸的结果目前还不可靠。** 在跑步中,模型的晃动偏小。
- 不支持超过 984.55 mL 的尺寸,也没有中间尺寸。最大的两个尺寸只在舞蹈中与 FEM 对比过。
- 右侧是左侧的精确镜像,没有为右侧单独运行 FEM。
- 抬起手臂、触碰、躺下和倒立的动作未建模。
- 大幅旋转跳跃以及比跑步更强的冲击,不在本包所含的验证范围内。
- 帧率会影响结果。与 167 fps 的输入相比,跑步中顶端幅度在 60 fps 时小 1 到 4%,在 30 fps 时小 4 到 12%。请使用 60 fps 或更高。
- FEM 只使用了一种成年人体型、一组材料参数和较粗的网格。实际人体存在个体差异。

## 论文

推导过程、拟合方法和完整验证写在一篇三页的报告中,有英文版和日文版:

> るー, "Nonlinear Reduced-Order Fitting and Verification of FEM-Based Breast Surface Displacement for 3D Avatars",
> 2026 年 12 月 29 日。[英文版](paper/NatuPy_paper_en.pdf) · [日文版](paper/NatuPy_paper_ja.pdf)

| 论文中的说法 | 在 NatuPy 中 |
|---|---|
| 个别式(個別式) | `SwayModel` 的标准设置(`softness=1`、`damping=1`) |
| 新 / 旧跑步输入 | `validation/run_unseen.csv` / `run_fitted.csv` |
| 首次评估;调参;追加及已评估(舞蹈) | `validation/results.csv` 中的 `unseen`、`fitted`、`development` |
| 裸露、文胸、运动文胸、比基尼 | `none`、`bra`、`sports`、`bikini` |

论文中九种尺寸之间的插值计算(`coeff_root`)不包含在 NatuPy 中。

## 仅限成年角色

该模型描述的是成年人的身体。构造函数要求传入 `adult=True`;请只将它用于成年角色。
这是作者的请求,并不是对许可证附加的条件。

## 开发

```bash
pip install pytest
pytest
python validation/validate.py --check
```

测试会将全部 36 组与原始研究代码的输出对比(误差在 1e-6 mm 以内)。

## 许可证

代码、系数和 FEM 位移均采用 [MIT](LICENSE) 许可。
Copyright (c) 2026 るー(X:[@ru__ru__ru__ru](https://x.com/ru__ru__ru__ru))

其中一段验证动作基于另一个 MIT 项目:见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

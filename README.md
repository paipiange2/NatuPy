# NatuPy

**Natural Breast Motion Physics in Python**

**English** · [简体中文](#中文说明) · [日本語](README.ja.md) · **[Online site](https://paipiange2.github.io/NatuPy/)**

The science of natural breast motion. NatuPy is a Python library that reproduces the natural breast motion of 3D avatars
with lightweight equations, based on finite-deformation finite element analysis (FEM).

![FEM displacement in running as a colour contour, with the 19 points of NatuPy as white dots](docs/banner.png)

Give it the motion of the thorax; it returns the displacement of 19 points on the breast surface. It replaces minutes of
FEM with about 1 ms per frame. For adult bodies only.

[日本語の説明](README.ja.md) · [简体中文说明](README.zh-CN.md) · **[How to use it](docs/USAGE.md)** · [Equations](docs/MODEL.md) · **[Paper (PDF)](paper/NatuPy_paper_en.pdf)** ([Japanese](paper/NatuPy_paper_ja.pdf))

- Pure Python (3.9+), standard library only, no display needed
- 9 sizes from 100 mL to **984.55 mL per breast (the largest size)** x 4 conditions (`none`, `bra`, `sports`, `bikini`)
- `softness` and `damping` parameters for a stronger, longer sway
- Causal: one call per frame, so it can run during playback

> **Status: experimental (0.1.0).** The model was compared with FEM, **not with measurements on people**.
> Do not use it for medical decisions or to claim the performance of a garment.

## Install

```bash
pip install git+https://github.com/mino-minomushi/NatuPy
```

To run the examples and the validation, clone the repository and run `pip install .` in it.

## Use

```python
from natupy import SwayModel, drive_from_poses

drives = drive_from_poses(positions, rotations, fps=60, loop=True)   # animated thorax
model = SwayModel(400, "sports", adult=True, side="L")
for d in drives:
    moved = model.step(1 / 60, d, arm=0.0)      # metres, thorax frame
    print(moved["N3"])                          # tip: (left, up, forward)
```

`python examples/character.py` runs the whole path from a chest bone to moved vertices. **[docs/USAGE.md](docs/USAGE.md)**
explains every step: axes for Blender, Unity, Unreal and glTF, bone offsets, loops, applying the result, and
troubleshooting. From the command line, a CSV goes in and a CSV comes out:

```bash
natupy validation/run_unseen.csv --volume 400 --condition bra --adult -o out.csv
```

### Input

| Value | Meaning |
|---|---|
| `drive[0:3]` | gravity minus acceleration of the thorax, m/s². Standing still is `(0, -9.80665, 0)` |
| `drive[3:6]` | angular velocity, rad/s |
| `drive[6:9]` | angular acceleration, rad/s² |
| `arm` | arm swing, −1 to 1. `arm_swing(left_deg, right_deg)` computes it from the upper-arm angles |

All in the thorax frame: x = body's left, y = up, z = forward. Put the origin on the midline of the trunk so that the
standing tip lands at `model.rest["N3"]`. Use one instance per side and per motion, or call `reset()`.
Smooth captured motion first: the input contains second derivatives.

### Sizes

One breast, in mL: 100, 200, 300, 400, 534.21, 635.07, 743.54, 859.93, **984.55 (largest)**. Other values raise an error.

As a rough guide, the table below maps each single-breast volume to its FEM tissue mass (at 0.935 g/mL) and
approximate JP/EU single-letter cup sizes (where E ≈ US DD and F ≈ US DDD), based on standard single-breast
cup-volume tables (~240 mL for 70A/32A up to ~1,000 mL for 70H/32H). Cup letters shift by about one letter per
band size (band 75 / US 34 is roughly one letter smaller) and vary by brand and shape, so use them for
orientation only — the model itself knows nothing but the volume. Every size runs in all four conditions
(`none`, `bra`, `sports`, `bikini`).

| Volume of one breast (mL) | FEM mass (g) | ≈ Cup (band 70 / US 32) | ≈ Cup (band 65 / US 30) |
|---|---|---|---|
| 100 | 94 | ≤ A | AA–A |
| 200 | 187 | A | A–B |
| 300 | 281 | B | C |
| 400 | 374 | C | D |
| 534.21 | 499 | D–E | E–F |
| 635.07 | 594 | E | F |
| 743.54 | 695 | F | G |
| 859.93 | 804 | G | H |
| **984.55 (largest)** | 921 | H | I |

### Stronger sway

```python
SwayModel(400, "bra", adult=True, softness=1.5, damping=0.5)
```

| Parameter | Range | Effect |
|---|---|---|
| `softness` | 1 (standard) to 2 | larger = wider sway, by roughly the same factor |
| `damping` | 1 (standard) down to 0.25 | smaller = the sway lasts longer after a stop |

They are for the look: only the standard values were compared with FEM. [How much they change](docs/USAGE.md#6-make-the-sway-stronger)

## How close is it to FEM?

Vertical range of the tip in one running cycle (mm, FEM → model). Only the "unseen" run says how the model does on new motion.

| Volume | Condition | Unseen run | Run used for fitting |
|---|---|---|---|
| 400 mL | none | 57.4 → 61.1 (+6%) | 52.7 → 54.4 |
| 400 mL | bra | 37.1 → 33.3 (−10%) | 22.4 → 22.5 |
| 400 mL | bikini | 49.4 → 42.9 (−13%) | 37.7 → 34.5 |
| 400 mL | sports | 30.2 → 18.5 (−39%) * | 18.9 → 13.9 * |
| 743.54 mL | none | 84.8 → 97.2 (+15%) * | 84.8 → 84.2 |
| 743.54 mL | bra | 73.7 → 60.3 (−18%) | 51.8 → 50.8 |
| 743.54 mL | bikini | 73.8 → 74.4 (+1%) * | 65.9 → 66.5 |
| 743.54 mL | sports | 54.8 → 46.5 (−15%) * | 39.7 → 38.1 * |

\* The FEM run itself is doubtful (crushed elements or cloth passing through itself).

In a gentle dance, all nine sizes were compared. Over the 21 size and condition pairs that had not been evaluated before
on motion outside the fit, the mean error was 0.61 mm (RMSE over 19 points) and 0.59 mm (tip range).

`python validation/validate.py` recomputes all 52 comparisons from the FEM displacements in `validation/fem/`
([results](validation/results.csv)).

### Limits

- **Sports bra results are not reliable yet.** In running, the model moves too little.
- Nothing above 984.55 mL, and no sizes in between. The two largest sizes were compared with FEM in the dance only.
- The right side is an exact mirror image of the left. No separate FEM was run for it.
- Raising the arms, touching, lying down and being upside down are not modelled.
- Large rotation jumps and impacts beyond running are not part of the checks in this package.
- Frame rate matters. Compared with 167 fps input, the tip range in running was 1 to 4% smaller at 60 fps and 4 to 12%
  smaller at 30 fps. Use 60 fps or more.
- The FEM used one adult body shape, one set of material values and a coarse mesh. People differ.

## Paper

The derivation, the fitting procedure and the full validation are described in a three-page report, in English and in Japanese:

> るー, "Nonlinear Reduced-Order Fitting and Verification of FEM-Based Breast Surface Displacement for 3D Avatars",
> 29 December 2026. [English](paper/NatuPy_paper_en.pdf) · [Japanese](paper/NatuPy_paper_ja.pdf)

| In the paper | In NatuPy |
|---|---|
| individual formula (個別式) | `SwayModel` with the standard `softness=1`, `damping=1` |
| new / legacy running input | `validation/run_unseen.csv` / `run_fitted.csv` |
| first-eval; tuned; additional and previously evaluated (dance) | `unseen`; `fitted`; `development` in `validation/results.csv` |
| bare, bra, sports bra, bikini | `none`, `bra`, `sports`, `bikini` |

The interpolation between the nine sizes (`coeff_root`) in the paper is not part of NatuPy.

## Adults only

The model describes an adult body. The constructor requires `adult=True`; please attach it to adult characters only.
This is a request from the authors and not an extra condition on the license.

## Development

```bash
pip install pytest
pytest
python validation/validate.py --check
```

The tests compare all 36 cases with the output of the original research code (agreement within 1e-6 mm).

## License

[MIT](LICENSE), for the code, the coefficients and the FEM displacements.
Copyright (c) 2026 るー ([@ru__ru__ru__ru](https://x.com/ru__ru__ru__ru) on X)

One validation motion is based on another MIT project: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

# 中文说明

**用 Python 计算的胸部自然晃动物理模型**

用科学的方式，再现自然的胸部晃动。NatuPy 是一个 Python 库，基于有限变形有限元分析（FEM）的结果，
用轻量的数学公式再现 3D 角色自然的胸部运动。

![以彩色云图显示跑步时 FEM 的位移，白点为 NatuPy 的 19 个点](docs/banner.png)

输入胸廓的运动，它返回胸部表面 19 个点的位移。FEM 需要几分钟的计算，它每帧只要约 1 毫秒。仅适用于成年人体型。

[English](#natupy) · [日本語の説明](README.ja.md) · **[在线主页](https://paipiange2.github.io/NatuPy/)** · [使用指南（英文）](docs/USAGE.md) · [公式说明（英文）](docs/MODEL.md) · **[论文 PDF（英文）](paper/NatuPy_paper_en.pdf)**（[日文版](paper/NatuPy_paper_ja.pdf)）

- 纯 Python（3.9+），只用标准库，无需图形界面
- 单侧从 100 mL 到 **984.55 mL（最大尺寸）** 共 9 种尺寸 × 4 种条件（`none` 无、`bra` 文胸、`sports` 运动文胸、`bikini` 比基尼）
- 提供 `softness`（柔软度）和 `damping`（阻尼）参数，可以让晃动更大、持续更久
- 因果式计算：每帧调用一次，可以边播放边运行

> **状态：实验版（0.1.0）。** 模型对比的对象是 FEM，**不是真人实测数据**。
> 请勿用于医疗判断，也不要用它来证明某件衣物的性能。

## 安装

```bash
pip install git+https://github.com/mino-minomushi/NatuPy
```

要运行示例和验证，请克隆仓库后在其中执行 `pip install .`。

## 使用

```python
from natupy import SwayModel, drive_from_poses

drives = drive_from_poses(positions, rotations, fps=60, loop=True)   # 胸廓的动画
model = SwayModel(400, "sports", adult=True, side="L")
for d in drives:
    moved = model.step(1 / 60, d, arm=0.0)      # 单位为米，胸廓坐标系
    print(moved["N3"])                          # 顶端：（左, 上, 前）
```

`python examples/character.py` 演示了从胸部骨骼到移动顶点的完整流程。**[docs/USAGE.md](docs/USAGE.md)**
对每一步都有说明：Blender、Unity、Unreal 和 glTF 的坐标轴、骨骼偏移、循环动画、结果的应用方式，以及常见问题。
在命令行中，输入 CSV，输出 CSV：

```bash
natupy validation/run_unseen.csv --volume 400 --condition bra --adult -o out.csv
```

### 输入

| 值 | 含义 |
|---|---|
| `drive[0:3]` | 重力减去胸廓的加速度，m/s²。静止站立时为 `(0, -9.80665, 0)` |
| `drive[3:6]` | 角速度，rad/s |
| `drive[6:9]` | 角加速度，rad/s² |
| `arm` | 手臂摆动，−1 到 1。`arm_swing(left_deg, right_deg)` 可由上臂角度算出 |

均在胸廓坐标系中：x = 身体的左侧，y = 上，z = 前。把原点放在躯干中线上，
使静止站立时的顶端落在 `model.rest["N3"]`。每一侧、每段动作使用一个独立实例，或调用 `reset()`。
输入中含有二阶导数，动捕数据请先做平滑处理。

### 尺寸

单侧体积（mL）：100、200、300、400、534.21、635.07、743.54、859.93、**984.55（最大）**。其他数值会报错。

### 加大晃动

```python
SwayModel(400, "bra", adult=True, softness=1.5, damping=0.5)
```

| 参数 | 范围 | 效果 |
|---|---|---|
| `softness`（柔软度） | 1（标准）到 2 | 越大晃动幅度越宽，幅度大致按相同倍数增加 |
| `damping`（阻尼） | 1（标准）到 0.25 | 越小，停止后晃动持续越久 |

它们只用于调整观感：只有标准值与 FEM 做过对比。[效果变化有多大（英文）](docs/USAGE.md#6-make-the-sway-stronger)

## 与 FEM 有多接近？

一个跑步周期中顶端的垂直幅度（mm，FEM → 模型）。只有“未见过的跑步”能说明模型在新动作上的表现。

| 体积 | 条件 | 未见过的跑步 | 用于拟合的跑步 |
|---|---|---|---|
| 400 mL | 无 | 57.4 → 61.1（+6%） | 52.7 → 54.4 |
| 400 mL | 文胸 | 37.1 → 33.3（−10%） | 22.4 → 22.5 |
| 400 mL | 比基尼 | 49.4 → 42.9（−13%） | 37.7 → 34.5 |
| 400 mL | 运动文胸 | 30.2 → 18.5（−39%）* | 18.9 → 13.9 * |
| 743.54 mL | 无 | 84.8 → 97.2（+15%）* | 84.8 → 84.2 |
| 743.54 mL | 文胸 | 73.7 → 60.3（−18%） | 51.8 → 50.8 |
| 743.54 mL | 比基尼 | 73.8 → 74.4（+1%）* | 65.9 → 66.5 |
| 743.54 mL | 运动文胸 | 54.8 → 46.5（−15%）* | 39.7 → 38.1 * |

\* 该组 FEM 计算本身存疑（单元压溃，或布料自相穿透）。

在一段舒缓的舞蹈中，对比了全部 9 种尺寸。在此前从未在拟合之外的动作上评估过的 21 组尺寸与条件组合中，
平均误差为 0.61 mm（19 个点的 RMSE）和 0.59 mm（顶端幅度）。

`python validation/validate.py` 可以用 `validation/fem/` 中的 FEM 位移重新计算全部 52 组对比
（[结果](validation/results.csv)）。

### 局限

- **运动文胸的结果目前还不可靠。** 在跑步中，模型的晃动偏小。
- 不支持超过 984.55 mL 的尺寸，也没有中间尺寸。最大的两个尺寸只在舞蹈中与 FEM 对比过。
- 右侧是左侧的精确镜像，没有为右侧单独运行 FEM。
- 抬起手臂、触碰、躺下和倒立的动作未建模。
- 大幅旋转跳跃以及比跑步更强的冲击，不在本包所含的验证范围内。
- 帧率会影响结果。与 167 fps 的输入相比，跑步中顶端幅度在 60 fps 时小 1 到 4%，在 30 fps 时小 4 到 12%。请使用 60 fps 或更高。
- FEM 只使用了一种成年人体型、一组材料参数和较粗的网格。实际人体存在个体差异。

## 论文

推导过程、拟合方法和完整验证写在一篇三页的报告中，有英文版和日文版：

> るー, "Nonlinear Reduced-Order Fitting and Verification of FEM-Based Breast Surface Displacement for 3D Avatars",
> 2026 年 12 月 29 日。[英文版](paper/NatuPy_paper_en.pdf) · [日文版](paper/NatuPy_paper_ja.pdf)

| 论文中的说法 | 在 NatuPy 中 |
|---|---|
| 个别式（個別式） | `SwayModel` 的标准设置（`softness=1`、`damping=1`） |
| 新 / 旧跑步输入 | `validation/run_unseen.csv` / `run_fitted.csv` |
| 首次评估；调参；追加及已评估（舞蹈） | `validation/results.csv` 中的 `unseen`、`fitted`、`development` |
| 裸露、文胸、运动文胸、比基尼 | `none`、`bra`、`sports`、`bikini` |

论文中九种尺寸之间的插值计算（`coeff_root`）不包含在 NatuPy 中。

## 仅限成年角色

该模型描述的是成年人的身体。构造函数要求传入 `adult=True`；请只将它用于成年角色。
这是作者的请求，并不是对许可证附加的条件。

## 开发

```bash
pip install pytest
pytest
python validation/validate.py --check
```

测试会将全部 36 组与原始研究代码的输出对比（误差在 1e-6 mm 以内）。

## 许可证

代码、系数和 FEM 位移均采用 [MIT](LICENSE) 许可。
Copyright (c) 2026 るー（X：[@ru__ru__ru__ru](https://x.com/ru__ru__ru__ru)）

其中一段验证动作基于另一个 MIT 项目：见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

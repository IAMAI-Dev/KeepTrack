---
name: keeptrack-playground-locator
description: 面向 KeepTrack 项目的可复用操场数据（WGS-84 经纬度与方位角）自动化查询、测算、FIT 生成与卫星图闭环验证指南。适用于 AI Agent（Antigravity / Claude Code / Cursor / Codex 等）及开发者快速为 playgrounds.json 贡献高精度高校操场数据。
---

# KeepTrack 操场数据自动化获取与验证 Skill（AGENT.md）

本指南将 KeepTrack 项目中 [操场数据获取教程.md](./操场数据获取教程.md) 的人工操作沉淀为**可复用、防误判、可闭环验证**的标准 Agent 工作流，适用于任意中国大陆高校/园区标准田径场数据的采集与校验。

---

## 核心原则与避坑指南（必读）

1. **严禁直接依赖 Google Maps 搜索中文校名定位**：
   - 在中国大陆地区，`google.com/maps` 的**卫星图底图与右键读数为 WGS-84**，但其**矢量路网与 POI 搜索标注存在 GCJ-02（火星坐标系）偏移（约 300–600 米）**，且部分高校 POI 位置陈旧，极易误定位到隔壁学校的操场。
2. **“高德定校界 + WGS-84 精测 + 卫星图闭环”三段式铁律**：
   - **定校界用高德**：高德地图的校园蓝色虚线边界、校门标注、楼宇名称与卫星图同属 GCJ-02，**零相对偏移**，可 100% 锁定目标校区内的真实操场。
   - **测坐标用 WGS-84**：KeepTrack 生成的 Garmin `.fit` 轨迹要求 **WGS-84** 坐标系（同谷歌地球 / GPS 原始坐标）。必须先将高德 GCJ-02 参考点反算为 WGS-84，再到 Google Maps 卫星图（关闭标签）上实测几何中心与方位角。
   - **验精度用真实 FIT + 卫星图叠加**：必须调用项目真实代码生成 `.fit` 文件并解析叠放到 Esri Satellite 卫星图上目视核验，确认两条直道与南北弯道均贴合塑胶跑道后才可入库。
3. **方位角定义（与 [fit_algorithms.py](./fit_algorithms.py) 一致）**：
   - `angle` 为操场长轴相对**正北方向顺时针旋转的角度（度）**：
     - `0`：正南北向；
     - `0 < angle < 90`：东北—西南向（如 `27.5` 表示北端偏东 27.5°）；
     - `90`：正东西向；
     - 负值或 `90 < angle < 180`：西北—东南向。
   - 操场呈中心对称，`angle` 与 `angle ± 180` 等价。

---

## 输入参数

调用本流程前，确认以下信息：

- **学校名称（`school`）**：如 `广西水利电力职业技术学院`
- **校区名称（`campus`）**：如 `里建校区`
- **操场名称（`name`）**：如 `田径场`、`一号运动场`（若校区内有多个操场，需逐一编号/命名）

---

## 标准执行流程（5 步闭环）

### 第 1 步：在高德地图锁定真实校区与操场（GCJ-02）

使用浏览器打开高德地图 `https://ditu.amap.com/`：

1. 搜索 `<学校名称><校区名称>`，点击精确匹配的校区 POI，确认地图上高亮出该校区的**蓝色虚线校园边界**。
2. 切换图层为 **卫星图 + 开启路网/标注**。
3. 在校园边界**内部**识别目标操场，记录 3–4 个显著周边地标（用于第 3 步跨平台核对，防止认错隔壁学校）：
   - 周边主干道名称（如北侧/西侧道路）；
   - 紧邻建筑物外观特征（如东侧蓝顶体育馆、南侧室外篮球场、校内湖泊等）；
   - 操场数量与大致朝向（如近乎南北向 / 东北-西南向）。
4. 在目标操场附近右键选择 **“这是哪儿”**，从浏览器地址栏 URL 或面板获取一个 **GCJ-02 参考坐标** `(gcj_lat, gcj_lon)`。
   - *备选*：也可使用高德坐标拾取器 `https://lbs.amap.com/tools/picker` 直接点选操场读取 GCJ-02 坐标。

---

### 第 2 步：将高德 GCJ-02 参考坐标反算为 WGS-84

运行以下 Python 迭代反算脚本（10 次迭代可达亚毫米级反算精度），得到用于跳转至 Google Maps 的 WGS-84 坐标：

```python
import math


def _transform_lat(x: float, y: float) -> float:
    ret = (
        -100.0 + 2.0 * x + 3.0 * y + 0.2 * y * y
        + 0.1 * x * y + 0.2 * math.sqrt(abs(x))
    )
    ret += (
        20.0 * math.sin(6.0 * x * math.pi)
        + 20.0 * math.sin(2.0 * x * math.pi)
    ) * 2.0 / 3.0
    ret += (
        20.0 * math.sin(y * math.pi)
        + 40.0 * math.sin(y / 3.0 * math.pi)
    ) * 2.0 / 3.0
    ret += (
        160.0 * math.sin(y / 12.0 * math.pi)
        + 320.0 * math.sin(y * math.pi / 30.0)
    ) * 2.0 / 3.0
    return ret


def _transform_lon(x: float, y: float) -> float:
    ret = (
        300.0 + x + 2.0 * y + 0.1 * x * x
        + 0.1 * x * y + 0.1 * math.sqrt(abs(x))
    )
    ret += (
        20.0 * math.sin(6.0 * x * math.pi)
        + 20.0 * math.sin(2.0 * x * math.pi)
    ) * 2.0 / 3.0
    ret += (
        20.0 * math.sin(x * math.pi)
        + 40.0 * math.sin(x / 3.0 * math.pi)
    ) * 2.0 / 3.0
    ret += (
        150.0 * math.sin(x / 12.0 * math.pi)
        + 300.0 * math.sin(x / 30.0 * math.pi)
    ) * 2.0 / 3.0
    return ret


def wgs84_to_gcj02(lat: float, lon: float):
    a = 6378245.0
    ee = 0.00669342162296594323
    dlat = _transform_lat(lon - 105.0, lat - 35.0)
    dlon = _transform_lon(lon - 105.0, lat - 35.0)
    radlat = math.radians(lat)
    magic = 1.0 - ee * math.sin(radlat) ** 2
    sqrtmagic = math.sqrt(magic)
    dlat = (dlat * 180.0) / ((a * (1.0 - ee)) / (magic * sqrtmagic) * math.pi)
    dlon = (dlon * 180.0) / (a / sqrtmagic * math.cos(radlat) * math.pi)
    return lat + dlat, lon + dlon


def gcj02_to_wgs84(gcj_lat: float, gcj_lon: float):
    lat, lon = gcj_lat, gcj_lon
    for _ in range(10):
        t_lat, t_lon = wgs84_to_gcj02(lat, lon)
        lat += gcj_lat - t_lat
        lon += gcj_lon - t_lon
    return lat, lon
```

---

### 第 3 步：在 Google Maps 卫星图（WGS-84）精测中心与方位角

打开 `https://www.google.com/maps`（确保非 `.cn` 域名）：

1. 在搜索框直接输入第 2 步得到的 WGS-84 坐标 `lat, lon`。
2. 切换至 **卫星图层**，并**关闭地图标签（Labels OFF）**，消除错位的 GCJ-02 道路文字干扰。
3. **地标交叉核对**：确认周围体育馆屋顶颜色、湖泊、篮球场、道路夹角与第 1 步高德卫星图完全吻合。
4. 放大至操场占满视口（比例尺约 `20 m`），通过**右键菜单**依次读取以下 WGS-84 坐标：
   - **几何中心**：足球场中圈中心点 `(center_lat, center_lon)`；
   - **长轴端点（至少采集 2 组交叉验证）**：
     - 球门中点对（南端球门中心 → 北端球门中心）；
     - 跑道内沿弯道顶点对（南弯道最南内沿 → 北弯道最北内沿）；
     - 一侧直道内沿两端点（南直道起点 → 北直道终点）。
5. 用球面方位角公式计算精确 `angle` 并校验中点一致性（实测中心与端点中点误差应 `< 1 m`，各组方位角偏差应 `< 0.5°`）：

```python
import math


def calc_bearing(lat1: float, lon1: float, lat2: float, lon2: float) -> float:
    """计算从点 1 指向点 2 的正北顺时针方位角（-180° ~ 180°）。"""
    phi1, phi2 = math.radians(lat1), math.radians(lat2)
    dlon = math.radians(lon2 - lon1)
    y = math.sin(dlon) * math.cos(phi2)
    x = (
        math.cos(phi1) * math.sin(phi2)
        - math.sin(phi1) * math.cos(phi2) * math.cos(dlon)
    )
    bearing = (math.degrees(math.atan2(y, x)) + 360.0) % 360.0
    return bearing if bearing <= 180.0 else bearing - 360.0
```

> **坐标系自检（可选）**：如怀疑当前地图环境坐标基准异常，可在同一图层搜索 [playgrounds.json](./playgrounds.json) 中已有基准点（如 `30.5800521, 114.3307788` 湖北大学武昌校区一号运动场），确认图钉是否精确落在跑道几何中心。

---

### 第 4 步：调用 KeepTrack 生成真实 `.fit` 并做卫星图闭环验证

使用项目自身的 `uv` 环境，直接调用 `FITGeneratorGUI._generate_fit_file` 生成 1 km（约 2.5 圈）测试 `.fit` 文件，再用 `fit-tool` 解析回读并导出 `.gpx` 叠加到真实卫星图检查贴合度：

```python
import os
from datetime import datetime, timezone

from fit_tool.fit_file import FitFile
from fit_tool.profile.messages.record_message import RecordMessage
from fit_tool.profile.messages.session_message import SessionMessage

from fit_algorithms import calculate_base_params, track_point
from main import FITGeneratorGUI

# 替换为第 3 步实测结果
LAT_CENTER = 23.209020
LON_CENTER = 108.177355
ANGLE = 0

OUT_DIR = "./tmp_fit_verify"
os.makedirs(OUT_DIR, exist_ok=True)

# 1. 调用 KeepTrack 真实逻辑生成 .fit（跳过 Tk 窗口初始化）
gen = object.__new__(FITGeneratorGUI)
gen._track_point = staticmethod(track_point).__get__(gen, FITGeneratorGUI)
params = calculate_base_params(dist_km=1.0, dur_min=3.9)
gen._generate_fit_file(
    index=1,
    dist_km=1.0,
    dur_min=3.9,  # 3 分 54 秒 = 234 秒
    start_time=datetime(2026, 11, 24, 10, 0, 0),
    lat_center=LAT_CENTER,
    lon_center=LON_CENTER,
    playground_angle=ANGLE,
    out_dir=OUT_DIR,
    params=params,
)

# 2. 用 fit-tool 反向解析校验并导出 .gpx（用于卫星图叠放检验）
fit_name = [f for f in os.listdir(OUT_DIR) if f.endswith(".fit")][0]
fit_file = FitFile.from_file(os.path.join(OUT_DIR, fit_name))

gpx_lines = [
    '<?xml version="1.0" encoding="UTF-8"?>',
    '<gpx version="1.1" creator="KeepTrack Verify" '
    'xmlns="http://www.topografix.com/GPX/1/1">',
    "  <trk><name>KeepTrack Verify</name><trkseg>",
]
for rec in fit_file.records:
    msg = rec.message
    if isinstance(msg, SessionMessage):
        print(
            f"Session: dist={msg.total_distance:.1f}m, "
            f"time={msg.total_elapsed_time:.1f}s"
        )
    elif (
        isinstance(msg, RecordMessage)
        and msg.position_lat is not None
        and msg.position_long is not None
    ):
        dt = datetime.fromtimestamp(
            msg.timestamp / 1000.0, tz=timezone.utc
        ).strftime("%Y-%m-%dT%H:%M:%SZ")
        gpx_lines.append(
            f'    <trkpt lat="{msg.position_lat:.7f}" '
            f'lon="{msg.position_long:.7f}"><time>{dt}</time></trkpt>'
        )
gpx_lines.append("  </trkseg></trk></gpx>")

with open(os.path.join(OUT_DIR, "verify.gpx"), "w", encoding="utf-8") as fh:
    fh.write("\n".join(gpx_lines))
```

#### 卫星图视觉验收与微调

1. **协议级解析检验（可选）**：将 `.fit` 上传至 `https://www.fitfileviewer.com/`，确认 `Session`、`Lap`、`Record` 字段全部正常解析无报错。
2. **卫星实景对齐检验（必做）**：打开 `https://gpx.studio/app`，导入 `verify.gpx`，右侧图层切换为 **Esri Satellite（World Imagery）** 并截图检查：
   - **通过标准**：2.5 圈轨迹的两条直道与南北弯道均压在红色塑胶跑道内，不切入草坪/辅助区，不冲出跑道外沿。
   - **若存在轻微倾斜或平移偏差**：
     - 旋转微调：轨迹相对跑道逆时针偏斜则增大 `angle`，顺时针偏斜则减小 `angle`。
     - 平移微调：根据偏移米数 `(dx_east_m, dy_north_m)` 按下式修正中心点并复测：
       ```python
       lat_new = lat_old + dy_north_m / 111000.0
       lon_new = lon_old + dx_east_m / (111000.0 * math.cos(math.radians(lat_old)))
       ```
3. 验证完成后**务必删除** `tmp_fit_verify/` 临时目录，避免污染仓库。

---

### 第 5 步：写入 `playgrounds.json` 与提交规范

确认验证通过后，按 [playground_repository.py](./playground_repository.py) 的校验规则将新记录追加至 [playgrounds.json](./playgrounds.json) 的 `playgrounds` 数组末尾：

```json
{
    "school": "广西水利电力职业技术学院",
    "campus": "里建校区",
    "name": "田径场",
    "latitude": 23.209020,
    "longitude": 108.177355,
    "angle": 0
}
```

#### 入库前检查清单（Checklist）

- [ ] `school`、`campus`、`name` 均为非空字符串。
- [ ] `latitude` 在 `[-90, 90]`、`longitude` 在 `[-180, 180]`，均为 WGS-84 十进制度数（禁止填入度分秒或 GCJ-02/BD-09 坐标）。
- [ ] `angle` 为有限数值（`int` 或 `float`，非字符串/布尔值）。
- [ ] 已运行项目测试确认仓库校验通过：
  ```bash
  uv run python -m unittest discover -s tests
  ```
- [ ] 未将本地生成的 `.fit`、`.gpx`、截图或临时脚本纳入 Git 跟踪。
- [ ] 提交信息遵循 [CONTRIBUTING.md](./CONTRIBUTING.md) 规范（带 `-s` 签名）：
  ```text
  feat(playground): 新增<学校名><校区名>操场数据

  通过高德地图确认校区边界，在 Google Maps WGS-84 卫星图
  实测操场几何中心与方位角，并生成 FIT 轨迹在卫星图层
  完成对齐验证。

  Signed-off-by: Name <email>
  ```

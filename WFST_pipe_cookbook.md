# WFST Pipeline 使用手册｜用 LSST Science Pipelines 处理一夜观测

**从一夜的 g 波段数据，到同一片天空的叠加图与差分图**

打开一张 WFST 图像，任选一颗星。它在天空的什么位置？两次曝光的亮度是否一致？两幅图相减后，它会消失吗？这三个问题分别用到天测、测光和图像差分。我们将从 5 次暮光平场和 10 次科学曝光出发，使用 `butler` 管理数据，用 `pipetask` 运行 LSST Science Pipelines，再用 Python 读回产品。

本手册参考 [LSST Getting Started](https://pipelines.lsst.io/getting-started/index.html) 的练习顺序，命令采用服务器的 WFST 仪器包和项目配置。第 1–14 节按顺序在 **Linux 的 Bash** 中执行，标有“选做”的小节可跳过。每次运行后先看检查项，再继续下一节。第 15 节供批量提交和排错时查阅。

| 学习路线 | 要解决的问题 | 最后拿到什么 |
| --- | --- | --- |
| [1–3 认识数据、准备环境和仓库](#start) | 哪些文件属于这次练习，管线怎样找到它们？ | 个人 Butler 仓库、相机、天区网格 |
| [4–5 建参考星表、导入曝光](#inputs) | 怎样把目录里的文件变成可查询的数据？ | Gaia DR3、PS1、135 条 raw 记录、10 个 visit |
| [6–8 平场、单幅定标和读图](#single) | 怎样从 CCD 计数得到位置和星等？ | flat、calexp、src、单星测量和预览 |
| [9–10 联合定标](#joint) | 如何让两次曝光共用一致的天测和测光基准？ | 联合解、finalVisitSummary、源表和曝光表 |
| [11–12 叠加与源测量](#coadd) | 怎样把两幅图投到同一个网格，再测量天体？ | deepCoadd、输入次数图、叠加源表 |
| [13–14 图减与检查](#difference) | 怎样找出两次拍摄之间的变化？ | 独立模板、差分图、差分源表和对照图 |
| [15 迁移、续跑与排错](#run) | 换一批数据或中途失败时改哪里？ | 运行记录、脚本对照表、排错路径 |

<a id="start"></a>

## 1　认清手里的数据

本次数据根目录为 `/path/to/WFST_quick_start`。先找出下列三个文件。最后一位 `_4` 表示 CCD4。

```text
WFST_quick_start/
├── list_img_260810ugr.csv
├── list_flat_260810ugr.csv
├── raw_img/preprocessed_img_260810/
│   ├── SCI260810_21_57_40/WFC03642534_4.fits
│   ├── SCI260810_22_00_47/WFC03642574_4.fits
│   └── … 其余曝光和 CCD
└── raw_flat/flat_hdu_260810/
    ├── SCI260810_21_03_57/flat_WFC03642334_4.fits
    └── … 其余平场和 CCD
```

| 数据 | 曝光编号 | 每次曝光 | 本次用途 |
| --- | --- | --- | --- |
| g 暮光平场 | 364233–364237 | 0.36–0.45 s | 五次合成一套平场，每块 CCD 一张 |
| g 科学帧 | 364253、364257 | 30 s | 同一星场 MPS_S00402，主线使用这两次曝光 |
| g 科学帧 | 364254–364256 | 30 s | 相邻的三个 MPS 星场，供扩展单幅练习 |
| g 科学帧 | 364502–364506 | 75 s | 五个不同的 DHugr 指向，供扩展单幅练习 |

每次曝光有 9 块 CCD。磁盘上共 90 个科学 FITS、45 个平场 FITS，图像在主 HDU，数组形状为 `(9232, 9216)`，读取顺序为 `图像[y, x]`。日志名带有 `ugr`，还记录了同夜其他曝光。**用目录名匹配 CSV 的 ID 列**，即可将范围限制在实际提供的 g 波段文件。凌晨的五次曝光与前一晚属于同一观测夜。

这些图像已完成过扫描区（overscan）和偏置（bias）扣除，以及每块 CCD 内部的通道拼接。这里从拼好的 CCD 开始，跳过项目的 `00a` 和 `00b`。输入保持原有像素单位，后续关闭重复的偏置、过扫描、通道拼接和增益乘法。科学图仍需做平场校正。头里的 `RA2000/DEC2000` 提供初始指向，最终位置需要用恒星定标。

> **先做个预测**　两次 MPS_S00402 曝光相隔 187 秒。用它们一起叠加能提高信噪比。做图减时则要把它们分开，否则可能把想找的变化一起减掉。

## 2　进入计算环境

### 2.1 哪些路径要改？

| 变量 | 本例取值或含义 | 读者要做的事 |
| --- | --- | --- |
| `WORK` | `$HOME/wfst_lesson_260810` | **换成个人可写的大容量目录**，首次使用空目录。需在运行作业的节点可访问 |
| `DATA` | `/path/to/WFST_quick_start` | 填写练习数据根目录。换数据时同步修改日志、子目录和时间约定 |
| `MAIN` | `/path/to/WFST_main` | 只读的 WFST 脚本、YAML 和配置目录 |
| `STACK`、`OBS` | `/path/to/lsstsw`、`/path/to/obs_wfst` | 填写 LSST 环境和仪器包的安装目录。示例环境为 `lsst-scipipe-10.0.0`（Linux64），确认 Python 能导入 `wfst` |
| `REF` | `/path/to/ref_cats` | 确认索引和索引内指向的 FITS 均可读 |
| `REPO`、`TAG` | 个人仓库和输出集合前缀 | 从 `WORK`、用户名和练习版本派生。换配置时另取版本号 |
| `J` | 一个 `pipetask` 启动的工作进程数 | 本例使用串行 SQLite。并行方案见第 15 节 |

135 个浮点图像仅工作副本就约占 43 GiB，平场中间文件、掩膜、方差和重采样图还需额外空间。先用 `df -h` 确认容量。下面的 Slurm 命令启动交互会话。将 `YOUR_PARTITION` 换成集群可用的分区名，按需调整时间和内存。

```bash
srun -p YOUR_PARTITION --nodes=1 --ntasks=1 --cpus-per-task=4 --mem=64G --time=08:00:00 --pty bash -l
```

### 2.2 把公共设置写进个人目录

先把下方五个 `/path/to/…` 占位路径换成自己的目录，再在计算节点执行本段。后面所有代码沿用同一个环境。换终端后，先进入个人工作目录，再执行 `source ./env.sh`。各节的 Bash 参数数组需重新执行相应的定义语句。

```bash
export WORK="$HOME/wfst_lesson_260810"     # 先按上表选择个人目录
mkdir -p "$WORK"/{config,logs,plots,graphs}
cd "$WORK"
df -h .

cat > "$WORK/env.sh" <<'ENV'
export WORK="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
export DATA=/path/to/WFST_quick_start
export MAIN=/path/to/WFST_main
export STACK=/path/to/lsstsw
export OBS="/path/to/obs_wfst"
export REF=/path/to/ref_cats
source "$STACK/bin/envconfig"
setup lsst_distrib
setup -j -r "$OBS"
export OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1
export MPLBACKEND=Agg
export J=1
export REPO="$WORK/repo"
export DRP="$MAIN/pipelines/DRP_v29_refcat_ps1_griz.yaml"
export COADD="$MAIN/coadd_test2/DRP_v29_coadd.yaml"
export CP="$CP_PIPE_DIR/pipelines/_ingredients/cpFlat.yaml"
export SKY=wfst_rings_v1
export TAG="u/$USER/wfst_260810/v01"
export FLAT="$TAG/flat" SF="$TAG/single" JC="$TAG/joint"
export FINAL="$TAG/final" TAB="$TAG/tables"
export WARP="$TAG/warp" STACKED="$TAG/coadd" MB="$TAG/measure"
export ONLY="$TAG/input_364253" TMPL="$TAG/template" DIA="$TAG/diff"
export BASE="WFST/raw/all,WFST/calib,refcats,skymaps"
export PAIR="instrument='WFST' AND band='g' AND visit IN (364253,364257)"
export FSEL="instrument='WFST' AND band='g' AND exposure.observation_type='flat' AND exposure IN (364233,364234,364235,364236,364237)"
export SSEL="instrument='WFST' AND band='g' AND exposure.observation_type='science' AND exposure IN (364253,364257)"
export MBLABELS="detection,mergeDetections,deconvolve,deblend,measure,mergeMeasurements,forcedPhotCoadd"
ENV
source "$WORK/env.sh"
command -v butler pipetask python
eups list -s | grep -E 'lsst_distrib|obs_wfst|drp_pipe|cp_pipe'
eups list -s > "$WORK/logs/eups.txt"
python -c 'import wfst, lsst.daf.butler, lsst.ip.diffim; print(wfst.__file__)'
ls -l "$DRP" "$COADD" "$CP" "$MAIN/config/makeSkyMap.py"
```

**检查配置文件中的绝对路径。** `DRP` 内引用了绝对路径，`config/calibrateImage_ps1_griz.py` 也通过绝对路径加载 `wfst_ps1_colorterms.py`。将这些文件复制到个人配置目录后，连同内部路径一起修改，再令 `DRP` 指向副本。用 `grep -n '/' "$DRP" "$MAIN/config/calibrateImage_ps1_griz.py"` 列出含斜杠的行，逐一检查绝对路径。环境里的 `CP_PIPE_DIR`、`DRP_PIPE_DIR`、`PIPE_TASKS_DIR` 由 `setup` 提供。

## 3　建立 Butler 仓库和天区网格

[Butler](https://pipelines.lsst.io/getting-started/data-setup.html) 负责把“第 364253 次曝光的第 4 块 CCD”翻译成可读取的文件。先记住四个概念。

| 术语 | 用这个例子理解 |
| --- | --- |
| Dataset type，数据类型 | `raw` 是入库的 CCD 图，`calexp` 是定标图，`src` 是单幅源表 |
| Data ID，数据标识 | 单幅图用 `instrument=WFST, visit=364253, detector=4` 定位，叠加图用 `skymap, tract, patch, band` 定位 |
| Collection，集合 | `RUN` 保存一次运行的结果，`CHAINED` 按顺序查找多个集合，`TAGGED` 给选中的已有数据打标签，`CALIBRATION` 按有效时间提供标定文件 |
| Registry 与 Datastore | 前者记录数据类型、编号、集合和对应关系，后者管理实际文件。使用 Butler 查询路径，避免手工猜文件名 |

以下初始化命令在**全新的个人仓库**中执行一次。注册相机让管线认识 9 块 CCD 的位置、尺寸和滤光片。SkyMap 将天空划为大区（tract），再细分成小块（patch）。同一天区的多次曝光将投影到同一个像素网格。

```bash
butler create "$REPO"
butler register-instrument "$REPO" wfst._instrument.WFSTCamera
butler write-curated-calibrations "$REPO" WFST --collection WFST/calib
butler register-skymap "$REPO" -C "$MAIN/config/makeSkyMap.py" -c name="$SKY"

butler query-dimension-records "$REPO" detector --where "instrument='WFST'"
butler query-datasets "$REPO" camera --collections WFST/calib
butler query-datasets "$REPO" skyMap --collections skymaps
```

**检查**　找到 CCD 编号 0–8、相机 `camera` 和 `wfst_rings_v1`。本项目选择 rings 分区，120 个环，TAN 投影，像素尺度 0.33 角秒，tract 之间重叠 1 角分。改变 SkyMap 后必须重新求 tract 与 patch 编号。

**记住这两个动作**　`butler query-datasets` 列出仓库中能找到的产品，`butler query-dimension-records` 查看曝光、探测器等观测信息。以后每完成一步，先查产品，再读一份实物。

<a id="inputs"></a>

## 4　建立参考星表集合

### 4.1 选出这批数据附近的星表分片

Gaia DR3 提供恒星位置，Pan-STARRS1（PS1）提供测光基准。服务器已把这两套星表按 HTM 七级天空三角网格分片。每份 ECSV 索引内，`filename` 给出一个星表 FITS 文件，`htm7` 给出对应的天区编号。

先按 10 次科学曝光的日志指向，各取半径 3° 的圆，再合并相交网格。这个半径为本例的视场和边缘留出余量。这样只登记附近分片，免去把全天星表都装入个人仓库的时间。

```bash
python - <<'PY'
import csv, os
from pathlib import Path
from astropy.table import Table
from lsst.sphgeom import HtmPixelization, Circle, UnitVector3d, LonLat, Angle

data, work, ref = [Path(os.environ[k]) for k in ("DATA", "WORK", "REF")]
ids = {d.name for d in (data / "raw_img/preprocessed_img_260810").glob("SCI*") if d.is_dir()}
with (data / "list_img_260810ugr.csv").open(encoding="utf-8-sig") as f:
    rows = [r for r in csv.DictReader(f) if r["ID"] in ids]
assert len(rows) == len(ids) == 10 and {r["ID"] for r in rows} == ids
tiles = set()
for r in rows:
    center = UnitVector3d(LonLat.fromDegrees(float(r["ra_deg"]), float(r["dec_deg"])))
    region = Circle(center, Angle.fromDegrees(3.0))
    for lo, hi in HtmPixelization(7).envelope(region):
        tiles.update(range(lo, hi))
for name in ("gaia_dr3", "ps1_pv3_3pi_20170110"):
    table = Table.read(ref / f"{name}.ecsv")
    keep = table[[int(i) in tiles for i in table["htm7"]]]
    missing = tiles - set(keep["htm7"])
    print(name, "分片数", len(keep), "缺少", len(missing))
    assert not missing and len(keep) == len(tiles)
    assert all(os.access(str(p), os.R_OK) for p in keep["filename"])
    keep.write(work / "config" / f"{name}.ecsv", overwrite=True)
PY
```

**本批核对值**　按上述半径筛选，两份原始索引各匹配 655 个分片。换指向时分片数也会变化。若文件迁移过，先修改个人 ECSV 中的 `filename`，让计算节点也能读取。

### 4.2 注册并导入 Gaia 与 PS1

```bash
for cat in gaia_dr3 ps1_pv3_3pi_20170110
do
  butler register-dataset-type "$REPO" "$cat" SimpleCatalog htm7
  butler ingest-files -t direct "$REPO" "$cat" refcats "$WORK/config/$cat.ecsv"
  butler query-datasets "$REPO" "$cat" --collections refcats --limit 3 --show-uri
done
```

`-t direct` 让仓库直接引用原路径。保留分片文件的可读权限。WFST 的 `WFST-G` 对应 `g`，位置匹配使用 Gaia 的 `phot_g_mean`。测光时用 PS1 的 g 和 r 计算颜色项，修正两架望远镜滤光片响应的差异。后面的叠加测量也显式指定 PS1 全名。

### 4.3 选做　从普通 CSV 生成一套自己的星表

已有上面的两套星表即可进入第 5 节。要练习从零建表，准备 `$WORK/my_csv/`，每个 CSV 含表头 `id,ra,dec,g,r,g_err,r_err`。使用全表唯一的整数 ID、ICRS 十进制度坐标、AB 星等和星等误差。以下命令把普通 CSV 转成 Butler 可读的分片和索引。

```bash
mkdir -p "$WORK/demo_ref"
cat > "$WORK/config/demo_ref.py" <<'PY'
config.dataset_config.ref_dataset_name = "demo_ref"
config.dataset_config.indexer["HTM"].depth = 7
config.id_name = "id"
config.ra_name = "ra"
config.dec_name = "dec"
config.mag_column_list = ["g", "r"]
config.mag_err_column_map = {"g": "g_err", "r": "r_err"}
PY
convertReferenceCatalog "$WORK/demo_ref" "$WORK/config/demo_ref.py" "$WORK/my_csv/*.csv"
butler register-dataset-type "$REPO" demo_ref SimpleCatalog htm7
butler ingest-files -t direct "$REPO" demo_ref "$TAG/my_ref" "$WORK/demo_ref/filename_to_htm.ecsv"
butler query-datasets "$REPO" demo_ref --collections "$TAG/my_ref" --limit 3
```

这个练习生成自己的测光表。换成 Gaia 等带自行的星表时，还要配置坐标误差、参考历元、自行、视差及其单位。详见 [LSST 参考星表制作指南](https://pipelines.lsst.io/modules/lsst.meas.algorithms/creating-a-reference-catalog.html)。要在定标中使用新表，需同时修改输入集合、任务连接、波段映射和对应的颜色项。

## 5　把曝光交给 Butler

### 5.1 先处理时间，再登记文件

**这一步只适用于本批北京时间数据。** 当前 WFST 读取器把 `DATE-OBS` 与 `UT-STR/UT-END` 组合后按 UTC 解释。这批教学文件在这些字段中记录了北京时间，部分头还写有 `TIMESYS=UTC`。如果直接入库，时间会偏晚 8 小时，影响恒星位置预测和时间序列。

在个人目录生成校时副本。代码用日志 ID 验证原始开始时间，每个文件只改副本中的时间关键字，保存原时间和来源。用普通文件复制，避免通过链接更改源文件。已有正确 UTC 的新数据可直接把下一节的两个输入目录换成实际目录，跳过本段。

```bash
cat > "$WORK/config/prepare_utc.py" <<'PY'
from pathlib import Path
from datetime import datetime, timedelta
import csv, os, shutil
from astropy.io import fits

data = Path(os.environ["DATA"])
out = Path(os.environ["WORK"]) / "utc"
offset = timedelta(hours=8)
for tag, folder, total in [("flat", "raw_flat/flat_hdu_260810", 5),
                           ("img", "raw_img/preprocessed_img_260810", 10)]:
    with (data / f"list_{tag}_260810ugr.csv").open(encoding="utf-8-sig") as f:
        log = {r["ID"]: r for r in csv.DictReader(f)}
    dirs = sorted((data / folder).glob("SCI*"))
    assert len(dirs) == total
    for d in dirs:
        visit = int(log[d.name]["visit"])
        files = sorted(d.glob("*.fits"))
        assert len(files) == 9
        seen = set()
        for src in files:
            h = fits.getheader(src, 0)
            ccd = int(h["CCDNUM"])
            assert ccd not in seen and h["FILTER"] == "WFST-G"
            assert h["EXP-ID"].strip() == f"WFC{visit:07d}{ccd}"
            seen.add(ccd)
            start = datetime.fromisoformat(h["DATE-OBS"] + "T" + h["UT-STR"])
            stop = datetime.fromisoformat(h["DATE-OBS"] + "T" + h["UT-END"])
            assert start.strftime("SCI%y%m%d_%H_%M_%S") == d.name
            if stop < start:
                stop += timedelta(days=1)
            a, b = start - offset, stop - offset
            assert a.date() == b.date()  # 本例读取器用同一个日期解释起止时刻
            dest = out / tag / d.name / src.name
            dest.parent.mkdir(parents=True, exist_ok=True)
            if dest.exists():
                raise FileExistsError(dest)
            tmp = dest.with_suffix(".part")
            with src.open("rb") as fin, tmp.open("xb") as fout:
                shutil.copyfileobj(fin, fout, 8 * 1024**2)
            with fits.open(tmp, mode="update", memmap=True) as hdus:
                hdr = hdus[0].header
                hdr["BJSTART"] = start.isoformat()
                hdr["BJEND"] = stop.isoformat()
                hdr["DATE-OBS"] = a.date().isoformat()
                hdr["UT-STR"] = a.time().isoformat()
                hdr["UT-END"] = b.time().isoformat()
                hdr["TIMESYS"] = "UTC"
                hdr.add_history("WFST lesson: Beijing to UTC (-8h), from " + d.name)
                if "CHECKSUM" in hdr:
                    hdus[0].add_checksum()
            tmp.rename(dest)
        assert seen == set(range(9))
        print(tag, visit, d.name, a.isoformat(), "UTC", len(seen), "CCD")
PY
python "$WORK/config/prepare_utc.py"
```

**检查**　364253 的开始时间应为 `2026-08-10T13:57:40 UTC`。364502 的北京时间为 8 月 11 日 01:41:58，对应 UTC 的 **8 月 10 日 17:41:58**。曝光时长使用 `EXPTIME`，保留原值。若副本已生成，下一次直接从 5.2 开始。

### 5.2 摄取 raw，定义 visit

```bash
butler ingest-raws "$REPO" "$WORK/utc/flat" --transfer direct --fail-fast
butler ingest-raws "$REPO" "$WORK/utc/img"  --transfer direct --fail-fast
butler query-dimension-records "$REPO" exposure --where "instrument='WFST'"
butler define-visits "$REPO" WFST --collections WFST/raw/all --incremental
butler query-dimension-records "$REPO" visit --where "instrument='WFST'"
butler query-datasets "$REPO" raw --collections WFST/raw/all \
  --where "instrument='WFST' AND exposure=364253 AND detector=4" --show-uri
```

`exposure` 标识一次相机曝光，包括暮光平场。这里每次科学曝光对应一个 `visit`，其编号相同。定义 visit 时，管线按相机模型和指向估计天区覆盖，用于后续的空间匹配。平场只参与标定。入库后请保留 `$WORK/utc`，因为 `direct` 记录了这些路径。

```bash
python - <<'PY'
from collections import Counter
import os
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=["WFST/raw/all"])
refs = b.query_datasets("raw", limit=None)
counts = Counter(r.dataId["exposure"] for r in refs)
print(sorted(counts.items()))
assert len(counts) == 15 and set(counts.values()) == {9}
PY
```

<a id="single"></a>

## 6　从五次暮光曝光制作 master flat

### 6.1 认识 pipetask

`pipetask` 从 YAML 读取处理任务，再从仓库挑出输入。**任务图**（QuantumGraph）列出实际要运行的工作单元。例如，同一个 ISR 校正任务在五次平场、每次九块 CCD 上会有 45 个工作单元。

| 选项 | 作用 |
| --- | --- |
| `-b` | 指定 Butler 仓库 |
| `-i` | 逗号分隔的输入集合，按从左到右的顺序找数据 |
| `--output-run` | 指定写入的 RUN。下文给每个阶段一个独立名字 |
| `-p "文件.yaml#名称"` | 选一个任务、一组任务或命名子集。多个任务标签用逗号分隔 |
| `-d` | 限制曝光、波段或空间范围，语法类似 SQL 的筛选条件 |
| `-c 任务:字段=值` | 仅为这次执行覆盖一项配置 |
| `--register-dataset-types` | 登记新产生的产品类型 |
| `-j` | 当前节点的并行工作进程数 |

`pipetask build` 查看任务之间如何连接，`pipetask qgraph` 根据仓库查看可执行的工作单元，`pipetask run` 才计算和写产品。后面用 Bash 数组保存较长的参数，展开时使用双引号，保留 `-d` 中的空格。

### 6.2 制作平场

平场反映像素对均匀照明的相对响应。本批平场日志亮度为 35,000–37,000 ADU。先抽查是否有云影、饱和、明显亮星或异常通道。对照 `03a_buildFlat.sh`，选取原生 `cpFlat` 中生成平场的四个任务。

| 顺序 | 任务 | 作用与输出 |
| --- | --- | --- |
| 1 | cpFlatIsr | 读取已拼好的平场，生成 `cpFlatIsrExp` |
| 2 | cpFlatMeasure | 统计每幅图的有效信号，得到 `cpFlatStatistics` |
| 3 | cpFlatNormalize | 估计不同曝光的照明比例，得到 `cpFlatNormalizeScales` |
| 4 | cpFlatCombine | 合并同一滤光片、同一 CCD 的多次曝光，生成 `flat` |

```bash
flat_args=(
  -b "$REPO" -i WFST/raw/all,WFST/calib --output-run "$FLAT"
  -p "$CP#cpFlatIsr,cpFlatMeasure,cpFlatNormalize,cpFlatCombine" -d "$FSEL"
  -c cpFlatIsr:doOverscan=False -c cpFlatIsr:doBias=False
  -c cpFlatIsr:doAssembleCcd=False -c cpFlatIsr:doApplyGains=False
  -c cpFlatIsr:doDark=False -c cpFlatIsr:doDefect=False
  -c cpFlatIsr:doCrosstalk=False -c cpFlatIsr:doVignette=False
  -c cpFlatIsr:doLinearize=False
)
pipetask qgraph "${flat_args[@]}" --show graph
pipetask run "${flat_args[@]}" --register-dataset-types -j "$J"
butler query-datasets "$REPO" flat --collections "$FLAT"
```

**检查**　核对 `WFST-G` 有 9 张平场，每个 detector 一张。用下面的代码看 CCD4 的响应分布。抽样只用于快速查看，主平场仍使用全分辨率。

```bash
python - <<'PY'
import os, numpy as np
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["FLAT"]])
refs = b.query_datasets("flat")
assert {r.dataId["detector"] for r in refs} == set(range(9)) and len(refs) == 9
ref = next(r for r in refs if r.dataId["detector"] == 4)
f = b.get(ref)
a = f.image.array[::16, ::16]
print("CCD4 响应分位数", np.nanpercentile(a, [5, 50, 95]))
print("非正或无效像素抽样比例", np.mean(~np.isfinite(a) | (a <= 0)))
PY
```

这里沿用项目原生 `cpFlat` 的归一化和合并。另一个研究流程用 CCD4 有效区的同一个标量归一化整次曝光，两种做法应配套使用各自的预处理和标定文件。

### 6.3 给平场指定有效期

`certify-calibrations` 把已生成的平场关联到标定集合。ISR 按观测时间、探测器和物理滤光片选择对应的平场。这个命令的边界采用 **TAI（国际原子时）**，区间左闭右开。下面取覆盖本批数据的教学窗口，起止为 UTC 8 月 10 日 13:00 和 18:00，由 Astropy 转换为 TAI。

```bash
read -r BEGIN END < <(python - <<'PY'
from astropy.time import Time
print(*Time(["2026-08-10T13:00:00", "2026-08-10T18:00:00"], scale="utc").tai.isot)
PY
)
echo "$BEGIN $END"
butler certify-calibrations "$REPO" "$FLAT" WFST/calib \
  --begin-date "$BEGIN" --end-date "$END" flat
butler query-datasets "$REPO" flat --collections WFST/calib
```

**检查**　两端应分别为 `13:00:37`、`18:00:37` TAI。换观测夜时，根据实际平场稳定期、读出模式、波段和预处理版本重新确定有效期。同一套平场只认证一次。

## 7　单幅处理（single-frame processing）

[单幅处理](https://pipelines.lsst.io/getting-started/singleframe.html) 的目标是让每一块 CCD 都有可用于测量的图像、掩膜、方差、坐标解和光度标尺。先用同一星场的两次曝光，各取完整九块 CCD。这样第 9 节可以直接做联合定标。

```bash
pipetask build -p "$DRP#single" --show pipeline-graph
single_args=(
  -b "$REPO" -i "$BASE" --output-run "$SF"
  -p "$DRP#single" -d "$SSEL"
  -c isr:doOverscan=False -c isr:doBias=False
  -c isr:doAssembleCcd=False -c isr:doApplyGains=False
  -c isr:doDark=False -c isr:doDefect=False
  -c isr:doLinearize=False -c isr:doFringe=False -c isr:doFlat=True
)
pipetask qgraph "${single_args[@]}" --show graph
pipetask run "${single_args[@]}" --register-dataset-types -j "$J"
butler query-datasets "$REPO" calexp src --collections "$SF" --where "$PAIR"
butler query-datasets "$REPO" visitSummary preSourceTable_visit --collections "$SF"
```

**如何读任务图**

1. `isr` 做仪器信号校正，除以匹配的平场，建立掩膜和方差，输出 `postISRCCD`。掩膜记录异常像素，方差描述像素噪声的平方。
2. `calibrateImage` 估计天空背景，挑选恒星，拟合随位置变化的点扩散函数（PSF），再检测、去混叠和测量。当前配置中，初始背景网格为 128 像素，PSF 候选检测和恒星检测的阈值分别为 10σ 和 5σ。去混叠把相互重叠的天体分成单独的测量对象。
3. 同一个任务用 Gaia DR3 解出 WCS（像素到天球坐标的映射），用 PS1 和 WFST 颜色项求出 PhotoCalib（仪器通量到物理通量或星等的转换）。单幅配置对 PS1 参考星采用 `g ≤ 21` 的星等上限。
4. `transformPreSourceTable` 把 `preSource` 整理为 `preSourceTable`，`consolidatePreSourceTable` 按曝光合成 `preSourceTable_visit`。`consolidateVisitSummary` 从每块 `calexp` 提取定标信息，汇总为 `visitSummary`。当前 `#single` 已包含这三步。

**检查**　两次曝光的目标是 18 对 `calexp/src`，每次曝光各一份 `preSourceTable_visit` 和 `visitSummary`。对照 detector 编号查缺片。单独存在一份汇总表时，仍要检查表中有哪些 CCD。

| 产品 | 怎样使用 |
| --- | --- |
| `calexp` | 扣过背景的单幅图，带 mask、variance、WCS、PSF 和 PhotoCalib。本配置保留仪器像素单位 |
| `calexpBackground` | 本次单幅处理中估计的背景模型 |
| `src` | 带源足迹的标准单幅测量表。足迹表示天体占据的像素区域。天测前的全检测清单属于另一类中间结果 |
| `preSource`、`preSourceTable_visit` | 从定标阶段的星源生成，供跨曝光关联和联合定标使用 |
| `initial_astrometry_match_detector`、`initial_photometry_match_detector` | 追查位置和测光的参考星匹配 |

### 选做　把其余八次曝光也做完

在第 7 节的同一终端中执行。下面复制原来的单幅参数，只替换选取曝光的条件。后面仍只选择 364253、364257。

```bash
REST="instrument='WFST' AND band='g' AND exposure.observation_type='science' AND exposure IN (364254,364255,364256,364502,364503,364504,364505,364506)"
rest_args=("${single_args[@]}")
for i in "${!rest_args[@]}"
do
  if [[ "${rest_args[i]}" == "$SSEL" ]]; then rest_args[i]="$REST"; fi
done
pipetask run "${rest_args[@]}" --extend-run --skip-existing --register-dataset-types -j "$J"
butler query-data-ids "$REPO" visit --datasets calexp --collections "$SF"
```

## 8　打开一幅图，量一颗星

先读回 364253 的 CCD4。用 PSF 通量除以误差估算信噪比（S/N），再用源所在位置的 PhotoCalib 求 AB 星等。选取条件仅用于练习读表。

```bash
python - <<'PY'
import os, numpy as np
import matplotlib.pyplot as plt
from lsst.daf.butler import Butler
from lsst.geom import Point2D
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["SF"]])
did = dict(instrument="WFST", visit=364253, detector=4)
im, src = (b.get(name, **did) for name in ("calexp", "src"))
print(im.getBBox(), "源数", len(src), "WCS", im.hasWcs(), "PSF", im.hasPsf())
assert im.hasWcs() and im.hasPsf() and im.getPhotoCalib() is not None
a = im.image.array[::8, ::8]
lo, hi = np.nanpercentile(a, [10, 99.5])
fig, ax = plt.subplots(figsize=(7, 7))
ax.imshow(a, origin="lower", cmap="gray", vmin=lo, vmax=hi)
ax.set_title("WFST g   364253   (8 px / display pixel)")
fig.savefig(os.path.join(os.environ["WORK"], "plots/single.png"), dpi=160)
for rec in src:
    f, e = rec.getPsfInstFlux(), rec.getPsfInstFluxErr()
    if rec.getPsfFluxFlag() or not (np.isfinite(f) and e > 0 and f/e > 50):
        continue
    p = Point2D(rec.getX(), rec.getY())
    if not np.isfinite([p.x, p.y]).all():
        continue
    sky = im.getWcs().pixelToSky(p)
    mag = im.getPhotoCalib().instFluxToMagnitude(f, p)
    print("ID", rec.getId(), "RA, Dec (deg)", sky.getRa().asDegrees(),
          sky.getDec().asDegrees(), "g (AB)", mag, "S/N", f/e)
    break
else:
    print("没有通过示例条件的源，请检查源表标志和定标日志")
PY
```

打开 `plots/single.png`。灰度上下限只影响显示。制作九 CCD 总览时，从上到下按 `6 7 8 / 3 4 5 / 0 1 2` 排列，仅对 1、3、5 的显示副本用 `np.rot90(a, 1)` 逆时针转 90°。保留原生科学像素和 WCS。

**想一想**　用同样的方法读 364257，能直接用 364253 的源 ID 找到同一颗星吗？一次曝光内的 ID 只标识该次检测。跨曝光匹配要比较天球坐标。参阅 [LSST 读图与读表练习](https://pipelines.lsst.io/getting-started/display.html)。

<a id="joint"></a>

## 9　关联同一批恒星，进行联合定标（joint calibration）

单幅定标分别估计各张图的 WCS 和亮度标尺。[联合定标](https://pipelines.lsst.io/getting-started/uber-cal.html) 同时利用多次观测中的共同恒星和外部星表，约束相对位置和相对亮度。这里的两个 visit 指向相同，适合练习重复测量。要进一步分离焦平面不同位置的响应，还需要有明显指向偏移、相互重叠的曝光。

### 9.1 确认共同输入

```bash
butler query-datasets "$REPO" preSourceTable_visit visitSummary \
  --collections "$SF" --where "$PAIR"
pipetask build -p "$DRP#jcal" --show tasks
```

两个 visit 都要有以上两项输入。`#jcal` 包含两个并列使用前级源表的任务。

- `isolatedStarAssociation` 把多次曝光中的孤立星关联起来，生成 `isolated_star_presources` 和 `isolated_star_presource_associations`。第 10 节会用它们重新选 PSF 星。
- `jointcal` 读取 `preSourceTable_visit`、`visitSummary`、相机、Gaia 和 PS1，进行联合天测与联合测光。WFST 配置开启测光和颜色项。结果按天区和 visit 保存，每份表含若干 CCD。

### 9.2 运行并核对两套解

```bash
joint_args=(
  -b "$REPO" -i "$SF,refcats,skymaps,WFST/calib" --output-run "$JC"
  -p "$DRP#jcal" -d "$PAIR AND skymap='$SKY'"
)
pipetask qgraph "${joint_args[@]}" --show graph
pipetask run "${joint_args[@]}" --register-dataset-types -j "$J"
butler query-datasets "$REPO" jointcalSkyWcsCatalog jointcalPhotoCalibCatalog \
  --collections "$JC" --where "$PAIR"
butler query-datasets "$REPO" isolated_star_presources isolated_star_presource_associations \
  --collections "$JC" --limit 6
```

**检查**　同一曝光可能覆盖多个 tract，所以结果行数可以大于 2。比较两个联合解中的 `tract, visit` 组合，查看目标 CCD 是否同时具有 WCS 和 PhotoCalib。若只有单幅解，先检查前级星源、重叠范围和参考星分片。

## 10　把联合解传到图像叠加与最终源表

### 10.1 最终 PSF、曝光汇总和重新定标的源表

**这一步决定后续叠加使用哪套定标。** 项目 griz YAML 中的 `updateVisitSummary` 默认从 `input_summary` 取单幅 WCS 和 PhotoCalib。这里把两项来源明确设为 `tract`，并将两个名称前缀指向 `jointcal`。背景仍沿用单幅结果。当前安装的上游配置与 WFST 配置对重新定标表使用了两个名字，下面将写、读两端统一成 `source`。

```bash
final_cfg=(
  -c updateVisitSummary:wcs_provider=tract
  -c updateVisitSummary:photo_calib_provider=tract
  -c updateVisitSummary:connections.skyWcsName=jointcal
  -c updateVisitSummary:connections.photoCalibName=jointcal
  -c updateVisitSummary:background_provider=input_summary
  -c writeRecalibratedSourceTable:connections.outputCatalog=source
  -c transformSourceTable:connections.inputCatalog=source
)
pipetask build -p "$DRP#sourceTable" "${final_cfg[@]}" --show pipeline-graph
pipetask run -b "$REPO" -i "$JC,$SF,skymaps,WFST/calib,refcats" \
  --output-run "$FINAL" -p "$DRP#sourceTable" "${final_cfg[@]}" \
  -d "$PAIR" --register-dataset-types -j "$J"
butler query-datasets "$REPO" finalVisitSummary sourceTable_visit --collections "$FINAL"
```

读任务图时沿下面的方向追踪。

| 任务 | 产物与用途 |
| --- | --- |
| `finalizeCharacterizationDetector` | 用关联的孤立星和原生像素重新估计各 CCD 的 PSF 及孔径改正。孔径改正把不同通量测法放到同一标尺上 |
| `consolidateFinalizeCharacterization` | 按曝光汇总为 `finalized_psf_ap_corr_catalog`、`finalized_src_table` |
| `updateVisitSummary` | 将新的 PSF、孔径改正和两个联合解汇入 `finalVisitSummary` |
| `writeRecalibratedSourceTable` | 结合 `src` 和最终汇总生成 `source` |
| `transformSourceTable`、`consolidateSourceTable` | 形成单 CCD 的 `sourceTable` 和按曝光汇总的 `sourceTable_visit` |

原来的 `calexp` 仍保留单幅解。后面直接重采样会读取 `finalVisitSummary` 中的 WCS、PhotoCalib、PSF 和孔径改正。下面检查 CCD4，并比较同一个像素在两套 WCS 下的坐标差。

```bash
python - <<'PY'
import os
from lsst.daf.butler import Butler
from lsst.geom import Point2D
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["FINAL"], os.environ["SF"]])
p = Point2D(4607.5, 4615.5)
for v in (364253, 364257):
    key = dict(instrument="WFST", visit=v)
    old = b.get("visitSummary", **key).find(4)
    tab = b.get("finalVisitSummary", **key)
    row = tab.find(4)
    assert row is not None and old is not None
    assert all(x is not None for x in (row.getWcs(), row.getPhotoCalib(),
                                       row.getPsf(), row.getApCorrMap()))
    a, z = old.getWcs().pixelToSky(p), row.getWcs().pixelToSky(p)
    print(v, "CCD4 中心坐标变化 (mas)", 1000*a.separation(z).asArcseconds())
    print("同一仪器通量的星等", [r.getPhotoCalib().instFluxToMagnitude(1e4, p)
                                   for r in (old, row)])
    print("来源列", {k: row.get(k) for k in tab.schema.getNames() if "tract" in k.lower()})
PY
```

查阅任务图中的两个 `jointcal…Catalog` 输入及汇总表里的来源字段。若关联到的 tract 为负值或定标对象为空，检查相应 CCD 和该 tract 的联合解。上面的坐标变化反映两套解的差别，评估绝对精度还需独立参考星。

### 10.2 汇总 visit 表

```bash
pipetask run -b "$REPO" -i "$FINAL" --output-run "$TAB" \
  -p "$DRP#step2e" --register-dataset-types -j "$J"
butler query-datasets "$REPO" visitTable ccdVisitTable --collections "$TAB"
butler collection-chain "$REPO" "$TAG/ready" "$TAB" "$FINAL" "$JC" "$SF" skymaps WFST/calib refcats
```

`visitTable` 每行概括一次曝光，`ccdVisitTable` 每行对应一次曝光的一块 CCD。`#step2e` 汇总整个输入集合，因此单独运行，省去 `-d`。如需限制汇总范围，先选好输入集合。最后一条命令把本次各阶段结果串成可查询的链。

<a id="coadd"></a>

## 11　把两次曝光叠到同一张天图上

### 11.1 从坐标求 tract 和 patch

一张 CCD 可以跨越多个 patch，甚至多个 tract。先用日志中的名义指向说明编号，再用两幅图的实际 WCS 选择共同覆盖的区域。对本机的 `wfst_rings_v1`，名义指向 `(263.6541667°, −6.125°)` 对应 **tract 8436、patch 24**。邻近的坐标 `(263.62799677°, −6.11932897°)` 则落在 **8435、20**。因此不能把一个中心编号套给整块 CCD。

下面的脚本找出第一张图的 CCD4 覆盖范围，并按两幅图共同覆盖的采样点数选取练习 patch。覆盖计算使用 `Box2D` 和天球坐标，索引采用 Butler 的整数 patch 编号。模板范围单独按待减图的原始 `calexp` WCS 和外扩边界计算。

```bash
cat > "$WORK/config/fields.py" <<'PY'
import os, shlex
from pathlib import Path
import numpy as np
from lsst.daf.butler import Butler
from lsst.geom import Box2D, Point2D, SpherePoint, degrees
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["FINAL"], os.environ["SF"], "skymaps"])
sm = b.get("skyMap", skymap=os.environ["SKY"])
q = SpherePoint(263.6541666667, -6.125, degrees)
t = sm.findTract(q)
print("名义指向", t.getId(), t.findPatch(q).getSequentialIndex())
wcs, boxes = [], []
for visit in (364253, 364257):
    rec = b.get("finalVisitSummary", instrument="WFST", visit=visit).find(4)
    wcs.append(rec.getWcs())
    boxes.append(Box2D(rec.getBBox()))

def fields(w, box):
    # 在 CCD 内和边界上采样，涵盖跨 tract 的情形
    points = [w.pixelToSky(Point2D(float(x), float(y)))
              for x in np.linspace(box.getMinX(), box.getMaxX(), 9)
              for y in np.linspace(box.getMinY(), box.getMaxY(), 9)]
    return {(tract.getId(), patch.getSequentialIndex())
            for tract, patches in sm.findTractPatchList(points) for patch in patches}

hits = {}
for tr, pa in fields(wcs[0], boxes[0]):
    tract = sm[tr]
    box = Box2D(tract.getPatchInfo(pa).getInnerBBox())
    n = 0
    for x in np.linspace(box.getMinX()+1, box.getMaxX()-1, 7):
        for y in np.linspace(box.getMinY()+1, box.getMaxY()-1, 7):
            sky = tract.getWcs().pixelToSky(Point2D(float(x), float(y)))
            n += int(all(bx.contains(w.skyToPixel(sky)) for w, bx in zip(wcs, boxes)))
    if n:
        hits[tr, pa] = n
assert hits, "请检查两次曝光的 WCS 和覆盖范围"
tr, pa = max(sorted(hits), key=hits.get)
print("练习区域", tr, pa, "共同覆盖采样点", hits[tr, pa], "/ 49")
key = dict(instrument="WFST", visit=364257, detector=4)
bbox = Box2D(b.get("calexp.bbox", **key))
bbox.grow(40)
tiles = sorted(fields(b.get("calexp.wcs", **key), bbox))
assert tiles
print("差分模板候选块", tiles)
clause = " OR ".join(f"(tract={t} AND patch={p})" for t, p in tiles)
with (Path(os.environ["WORK"]) / "fields.sh").open("w") as f:
    print(f"export TRACT={tr} PATCH={pa}", file=f)
    print("export TEMPLATE_TILES=" + shlex.quote("(" + clause + ")"), file=f)
PY
python "$WORK/config/fields.py"
source "$WORK/fields.sh"
export CELL="skymap='$SKY' AND tract=$TRACT AND patch=$PATCH AND band='g'"
echo "$CELL"
```

优先检查共同覆盖点数接近 49 的块，实际覆盖以掩膜和输入次数图为准。若要换练习块，改 `TRACT` 和 `PATCH` 后重新定义 `CELL`。换终端时按顺序加载 `env.sh`、`fields.sh` 和上面的 `CELL` 定义。

### 11.2 生成两类重采样图（warp）

[图像叠加](https://pipelines.lsst.io/getting-started/coaddition.html) 要先解决“同一颗星落在不同像素”这个问题。沿用 `09_coadd_demo.sh` 引用的 `coadd_test2/DRP_v29_coadd.yaml`。当前环境中直接重采样、PSF 匹配和最终合并已经分成独立任务。

```bash
pipetask build -p "$COADD#coadd" --show pipeline-graph
pipetask run -b "$REPO" -i "$FINAL,$SF,skymaps,WFST/calib" \
  --output-run "$WARP" -p "$COADD#makeDirectWarp,makePsfMatchedWarp" \
  -d "$CELL AND $PAIR" --register-dataset-types -j "$J"
butler query-datasets "$REPO" deepCoadd_directWarp deepCoadd_psfMatchedWarp \
  --collections "$WARP" --where "$CELL"
```

- `makeDirectWarp` 读取 `calexp` 和 `finalVisitSummary`，在内存中应用定标，按相同天球网格重采样，产生 `deepCoadd_directWarp`。当前实现将像素定标为 nJy。
- `makePsfMatchedWarp` 从直接重采样图出发，把星像匹配到共同的 PSF，产生 `deepCoadd_psfMatchedWarp`。比较星像相同的多次观测，更容易认出瞬时伪影。

**检查**　同一块上确认两个 visit 都有两种 warp。同一 visit 的多块 CCD 可以共同贡献一张 warp。若只有一个 visit 有效，换一个共同覆盖块，或检查丢失的 CCD、PSF 与定标信息。

### 11.3 挑选曝光并合并

```bash
pipetask run -b "$REPO" -i "$WARP,$FINAL,skymaps" \
  --output-run "$STACKED" -p "$COADD#selectDeepCoaddVisits,assembleCoadd" \
  -c selectDeepCoaddVisits:connections.visitSummaries=finalVisitSummary \
  -c assembleCoadd:doSelectVisits=True -c assembleCoadd:doInputMap=True \
  -c assembleCoadd:doNImage=True \
  -d "$CELL AND instrument='WFST'" --register-dataset-types -j "$J"
butler query-datasets "$REPO" deepCoaddVisits deepCoadd deepCoadd_nImage deepCoadd_inputMap \
  --collections "$STACKED" --where "$CELL" --show-uri
```

`selectDeepCoaddVisits` 从最终汇总中选择覆盖该区域的曝光。示例 YAML 的平均 PSF 半高全宽（FWHM）上限为 2 角秒，`nVisitsMax=-1` 保留全部合格曝光。它还放宽了若干重采样前的 PSF 形状筛选项，换到巡天数据时要复查 `makeDirectWarp.select` 的设置。

`assembleCoadd` 使用 CompareWarp 方法。在 PSF 匹配图上建立静态天空模型，识别异常区域，再利用标记合并直接重采样图。两次曝光对偶发异常的区分能力有限，查看亮星、坏列和拼接边缘时请同时打开输入图。输入清单、实际参与合并的 visit 和逐像素次数可以这样读。

```bash
python - <<'PY'
import os, numpy as np
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["STACKED"]])
key = dict(skymap=os.environ["SKY"], tract=int(os.environ["TRACT"]),
           patch=int(os.environ["PATCH"]), band="g")
co = b.get("deepCoadd", **key)
n = b.get("deepCoadd_nImage", **key).array
print("实际合并的 visit", [r.getId() for r in co.getInfo().getCoaddInputs().visits])
print("输入次数与像素数", dict(zip(*np.unique(n, return_counts=True))))
print("双曝光覆盖比例", np.mean(n == 2))
PY
```

**检查**　`nImage=0` 表示无有效输入，1 表示只有一幅图贡献，2 表示两幅都有贡献。`deepCoadd_inputMap` 进一步给出输入在天空上的覆盖。比较深度时把 1 次和 2 次覆盖分开。

## 12　在叠加图上检测、去混叠和测光

继续使用 [LSST 的叠加源测量流程](https://pipelines.lsst.io/getting-started/photometry.html)。本批只有 g 波段，也能练习从检测到强制测光的完整操作。将来加入其他波段时，各波段共享同一个天体列表。

```bash
mb_cfg=(
  -c measure:doMatchSources=True
  -c measure:connections.refCat=ps1_pv3_3pi_20170110
)
pipetask build -p "$DRP#$MBLABELS" "${mb_cfg[@]}" --show pipeline-graph
pipetask run -b "$REPO" -i "$STACKED,$FINAL,$SF,refcats,skymaps,WFST/calib" \
  --output-run "$MB" -p "$DRP#$MBLABELS" "${mb_cfg[@]}" \
  -d "$CELL" --register-dataset-types -j "$J"
butler query-datasets "$REPO" deepCoadd_calexp deepCoadd_meas deepCoadd_forced_src \
  --collections "$MB" --where "$CELL"
butler query-datasets "$REPO" deepCoadd_ref --collections "$MB" \
  --where "skymap='$SKY' AND tract=$TRACT AND patch=$PATCH"
```

| 任务 | 在做什么 | 主要输出 |
| --- | --- | --- |
| detection | 估计叠加背景，检测显著的亮斑 | `deepCoadd_det`、`deepCoadd_calexp`、`deepCoadd_calexp_background` |
| mergeDetections | 合并相同天区的检测足迹和峰 | `deepCoadd_mergeDet` |
| deconvolve | 估计受 PSF 模糊前的图像结构，辅助分离邻近源 | `deconvolved_deep_coadd` |
| deblend | 用 Scarlet 分解重叠天体，建立各自的模型 | `deepCoadd_deblendedCatalog`、`deepCoadd_scarletModelData` |
| measure | 在各波段测量位置、形状和亮度，并匹配 PS1 | `deepCoadd_meas` |
| mergeMeasurements | 为每个对象选定基准位置和形状 | `deepCoadd_ref`，按 tract 和 patch 存放 |
| forcedPhotCoadd | 固定基准位置等参数，在每个波段测通量 | `deepCoadd_forced_src` |

**为什么列出七个任务？** 本机 griz YAML 的 `#multiband` 缺少当前去混叠需要的 `deconvolve`。另外，仪器配置开启了完整匹配表输出，相应地要开启 `doMatchSources`。这里沿用已登记的 PS1 全名，省去重复登记 `ps1` 别名。需要做颜色分析时，先为同一 patch 准备多个波段的叠加图，再一起运行这七步，去掉只选 g 的限制。

### 在叠加图上标出检测到的源

把 `deepCoadd_meas` 的质心叠加到测量所用的图像上。左图核查星像与源位置是否一致，右图核查每个像素的有效输入次数。patch 内数组从零开始，而源表记录的是整块 tract 中的像素坐标，画图时要减去图像原点。

```bash
python - <<'PY'
import os, numpy as np
import matplotlib.pyplot as plt
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["MB"], os.environ["STACKED"]])
key = dict(skymap=os.environ["SKY"], tract=int(os.environ["TRACT"]),
           patch=int(os.environ["PATCH"]), band="g")
im = b.get("deepCoadd_calexp", **key)
cat = b.get("deepCoadd_meas", **key)
n = b.get("deepCoadd_nImage", **key).array
a = im.image.array
x = np.asarray(cat.getX()) - im.getX0()
y = np.asarray(cat.getY()) - im.getY0()
ok = np.isfinite(x) & np.isfinite(y)
if "detect_isPrimary" in cat.schema.getNames():
    ok &= cat["detect_isPrimary"]
print("全部测量行、选中行", len(cat), ok.sum())
lo, hi = np.nanpercentile(a[n > 0], [10, 99.5])
fig, ax = plt.subplots(1, 2, figsize=(12, 6), layout="constrained")
ax[0].imshow(a, origin="lower", cmap="gray", vmin=lo, vmax=hi)
ax[0].scatter(x[ok], y[ok], s=9, facecolors="none", edgecolors="orange", linewidths=0.4)
ax[0].set_title("Coadd and source positions")
m = ax[1].imshow(n, origin="lower", cmap="viridis", vmin=0, vmax=2, interpolation="nearest")
ax[1].set_title("Contributing visits")
fig.colorbar(m, ax=ax[1], ticks=[0, 1, 2], shrink=0.7)
fig.savefig(os.path.join(os.environ["WORK"], "plots/coadd.png"), dpi=180)
PY
```

`detect_isPrimary` 用于选出主要测量记录，减少相邻 patch 重叠和去混叠父源引起的重复计数。打开 `plots/coadd.png`，放大几颗孤立星，查看圆圈是否落在星像中心。

<a id="difference"></a>

## 13　图像差分（image differencing）

目标是让不变的恒星尽量相消，保留亮度变化。设 364253 为较早的模板曝光，364257 为待测曝光，在 **364257 的 CCD4 像素网格** 上计算差分。这里用一帧构造模板来练习操作。科研中的深模板通常由多次质量良好、与待测历元分开的曝光组成。

```text
364253 + 364257 → 联合定标 → 两帧 deepCoadd → 叠加源表        （第 11–12 节）

364253 的 calexp + visitSummary → 独立模板 deepCoadd ┐
                                                      ├→ 对齐 → PSF 匹配 → 差分图 → 候选源
364257 的 calexp + src ──────────────────────────────┘
```

### 13.1 把模板输入隔离出来

前面用于深图的两帧叠加包含待测曝光。若一颗星只在第二次曝光变亮，两帧等权平均会把一半增亮写进深图。此时再相减，信号只剩一半。这里用 `butler associate` 创建一个只包含 364253 的标签集合，复用它的单幅产品，无需重新处理单幅。模板和科学图均采用各自的单幅解，避免在模板中引入共同拟合的待测历元。

```bash
butler associate "$REPO" "$ONLY" --collections "$SF" \
  -d calexp -d visitSummary --where "instrument='WFST' AND visit=364253"
butler query-datasets "$REPO" calexp visitSummary --collections "$ONLY"
```

**检查**　所有行的 visit 均为 364253。确认有 `visitSummary` 和目标区域的 `calexp`。以下模板输入集合只含该标签、天区网格和相机标定。使用 11.1 计算的一组候选 patch，覆盖整个待测 CCD 及其边缘。

```bash
source "$WORK/fields.sh"
template_args=(
  -b "$REPO" -i "$ONLY,skymaps,WFST/calib" --output-run "$TMPL"
  -p "$COADD#coadd"
  -c makeDirectWarp:connections.visit_summary=visitSummary
  -c selectDeepCoaddVisits:connections.visitSummaries=visitSummary
  -c assembleCoadd:doNImage=True
  -c assembleCoadd:assembleStaticSkyModel.calcErrorFromInputVariance=True
  -d "instrument='WFST' AND skymap='$SKY' AND band='g' AND $TEMPLATE_TILES"
)
pipetask qgraph "${template_args[@]}" --show graph
pipetask run "${template_args[@]}" --register-dataset-types -j "$J"
butler query-datasets "$REPO" deepCoadd --collections "$TMPL"
```

单帧静态模型用输入方差估计误差。只有一次观测时，跨曝光比较无法可靠区分伪影。图像边缘的少量候选块可能没有有效覆盖。检查每块模板的真实输入，并在第 14 节确认 CCD4 中心附近有有效像素。

```bash
python - <<'PY'
import os, numpy as np
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["TMPL"]])
refs = b.query_datasets("deepCoadd", where="band='g'")
assert refs, "没有模板图，请查看重采样与合并日志"
for ref in refs:
    im = b.get(ref)
    visits = {int(r.getId()) for r in im.getInfo().getCoaddInputs().visits}
    n = b.get("deepCoadd_nImage", dataId=ref.dataId).array
    print(ref.dataId["tract"], ref.dataId["patch"], visits, "有效覆盖", np.mean(n > 0))
    assert visits == {364253} and n.max() == 1
PY
```

### 13.2 写一个最小差分管线

参考服务器安装的 `$DRP_PIPE_DIR/pipelines/_ingredients/DRP-minimal-calibration.yaml` 中的差分任务，以及 [LSST ip_diffim 说明](https://pipelines.lsst.io/modules/lsst.ip.diffim/index.html)。该公共配置使用 `pvi` 和 `goodSeeingCoadd`。本例的单幅图叫 `calexp`，专用模板集合中存的图叫 `deepCoadd`。因此在个人目录显式连好这三个任务，统一使用 `deep` 前缀。

```bash
cat > "$WORK/config/difference.yaml" <<'YAML'
description: WFST g single-visit difference using a disjoint deep template
instrument: wfst._instrument.WFSTCamera
tasks:
  getTemplate:
    class: lsst.ip.diffim.getTemplate.GetTemplateTask
    config:
      connections.coaddName: deep
      connections.bbox: calexp.bbox
      connections.wcs: calexp.wcs
      connections.coaddExposures: deepCoadd
  subtractImages:
    class: lsst.ip.diffim.subtractImages.AlardLuptonSubtractTask
    config:
      connections.coaddName: deep
      connections.science: calexp
      connections.sources: src
      mode: auto
      doSubtractBackground: true
      allowKernelSourceDetection: true
  detectAndMeasureDiaSource:
    class: lsst.ip.diffim.detectAndMeasure.DetectAndMeasureTask
    config:
      connections.coaddName: deep
      connections.science: calexp
      doSkySources: false
YAML
pipetask build -p "$WORK/config/difference.yaml" --show pipeline-graph
```

1. `getTemplate` 选择与 CCD4 相交的叠加块，按科学图 WCS 重投影，拼成 `deepDiff_templateExp`。
2. `subtractImages` 用恒星求 Alard–Lupton 卷积核，匹配两图的星像和通量尺度，并拟合差异背景。`mode: auto` 按实际 PSF 决定卷积方向。保留匹配图 `deepDiff_matchedExp`、核 `deepDiff_psfMatchKernel`、核星 `deepDiff_psfMatchSources` 和检测前的 `deepDiff_differenceTempExp`。
3. `detectAndMeasureDiaSource` 在差分图上找正、负残差，测量位置和通量，输出 `deepDiff_differenceExp` 和 `deepDiff_diaSrc`。DIA 是差分图像分析。这里的终点是单个历元的差分源表，跨夜关联与警报发布是后续工作。

### 13.3 对 364257 的 CCD4 做图减

```bash
export TARGET="instrument='WFST' AND visit=364257 AND detector=4 AND band='g'"
diff_args=(
  -b "$REPO" -i "$TMPL,$SF,skymaps,WFST/calib" --output-run "$DIA"
  -p "$WORK/config/difference.yaml" -d "$TARGET"
)
pipetask qgraph "${diff_args[@]}" --show graph
pipetask run "${diff_args[@]}" --register-dataset-types -j "$J"
butler query-datasets "$REPO" deepDiff_templateExp deepDiff_matchedExp \
  deepDiff_differenceTempExp deepDiff_differenceExp deepDiff_diaSrc \
  --collections "$DIA" --where "$TARGET" --show-uri
```

**检查**　输入集合中有 `$TMPL`，没有 `$STACKED` 或包含双帧叠加的链。预期每个差分任务各处理一次 CCD4。目标范围的限定只针对待测图。模板已经由上一步的集合单独确定。

## 14　把结果摆在一起看

### 14.1 看同一位置的三幅图

下面取 CCD4 中央 800 × 800 像素，左、中两图按各自背景噪声显示，右图以零为中心，蓝色表示负残差，红色表示正残差。模板像素和单幅像素的物理标尺可能不同。下面只做显示变换，差值使用管线已经匹配好的结果。

```bash
python - <<'PY'
import os, numpy as np
import matplotlib.pyplot as plt
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["DIA"], os.environ["SF"]])
key = dict(instrument="WFST", visit=364257, detector=4)
sci = b.get("calexp", **key)
tpl = b.get("deepDiff_templateExp", **key)
dif = b.get("deepDiff_differenceExp", **key)
cat = b.get("deepDiff_diaSrc", **key)
print("差分源数", len(cat))
x, y = sci.getBBox().getCenterX(), sci.getBBox().getCenterY()
fig, axes = plt.subplots(1, 3, figsize=(13, 4.5), layout="constrained")
for ax, exp, title in zip(axes, (sci, tpl, dif), ("Science", "Template", "Difference")):
    x0, y0 = exp.getXY0()
    i, j = int(x)-x0, int(y)-y0
    sl = np.s_[j-400:j+400, i-400:i+400]
    a = exp.image.array[sl].astype(float)
    bits = exp.mask.getPlaneBitMask(["NO_DATA", "BAD", "SAT"])
    a[(exp.mask.array[sl] & bits) != 0] = np.nan
    m = np.nanmedian(a)
    sigma = 1.4826 * np.nanmedian(np.abs(a-m))
    assert np.isfinite(sigma) and sigma > 0, "请选取有覆盖的区域"
    if title == "Difference":
        ax.imshow(a/sigma, cmap="RdBu_r", origin="lower", vmin=-5, vmax=5)
    else:
        ax.imshow((a-m)/sigma, cmap="gray", origin="lower", vmin=-2, vmax=12)
    ax.set_title(title)
    print(title, "中位数", m, "稳健散布", sigma, "有效比例", np.isfinite(a).mean())
fig.savefig(os.path.join(os.environ["WORK"], "plots/difference.png"), dpi=170)
PY
```

打开 `plots/difference.png`。把 `x, y` 换成差分源表中某一行的 `getX(), getY()`，即可查看具体候选体。靠边的候选要缩小切图半径，保证三幅图都覆盖该区域。

| 看到的现象 | 优先检查什么 |
| --- | --- |
| 普通恒星消失，局部剩下单个正或负的星状点 | 待测图相对模板增亮或变暗。检查原图、掩膜、邻星和其他历元 |
| 一批亮星呈并排的正负双斑 | 比较两图相同恒星的位置，检查局部 WCS 和配准 |
| 一批恒星有亮芯暗环或暗芯亮环 | 查看 PSF、匹配核样本和卷积方向 |
| 大块连续起伏或条带 | 比较平场、背景模型和差异背景，查看是否沿通道或 CCD 边界出现 |
| 边缘密集残差 | 查看模板覆盖、`NO_DATA`、饱和星和坏像素掩膜 |

### 14.2 量化两次曝光的一致性

从第 8 节的单幅 `src` 选高信噪比、未饱和且相对孤立的恒星。下面给出可直接运行的起点。用双向最近邻匹配避免一颗星重复配对，用最终汇总的 WCS 和 PhotoCalib 为同一批源计算两次位置和星等。这里保留原来量出的 PSF 通量，用来检查更新后的标尺。

```bash
python - <<'PY'
import os, numpy as np
from astropy.coordinates import SkyCoord
from lsst.daf.butler import Butler
from lsst.geom import Point2D
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["FINAL"], os.environ["SF"]])
def sample(v):
    key = dict(instrument="WFST", visit=v)
    r = b.get("finalVisitSummary", **key).find(4)
    cat = b.get("src", detector=4, **key)
    names = cat.schema.getNames()
    data = []
    for s in cat:
        if s.getPsfFluxFlag() or s.getParent() != 0:
            continue
        if any(s[k] for k in ("base_PixelFlags_flag_saturatedCenter", "base_PixelFlags_flag_edge",
                              "base_PixelFlags_flag_bad", "sky_source", "deblend_nChild") if k in names):
            continue
        f, e = s.getPsfInstFlux(), s.getPsfInstFluxErr()
        if not (e > 0 and f/e >= 50 and np.isfinite([f, e, s.getX(), s.getY()]).all()):
            continue
        p = Point2D(s.getX(), s.getY())
        q = r.getWcs().pixelToSky(p)
        mag = r.getPhotoCalib().instFluxToMagnitude(f, p)
        data.append((q.getRa().asDegrees(), q.getDec().asDegrees(), mag))
    assert len(data) >= 2, (v, "可用源太少")
    ra, dec, mag = np.array(data).T
    pos = SkyCoord(ra, dec, unit="deg")
    isolated = pos.match_to_catalog_sky(pos, nthneighbor=2)[1].arcsec > 3
    return pos[isolated], mag[isolated]
a, ma = sample(364253)
z, mz = sample(364257)
j, sep, _ = a.match_to_catalog_sky(z)
i = z.match_to_catalog_sky(a)[0]
ok = (sep.arcsec < 0.5) & (i[j] == np.arange(len(a))) & np.isfinite(mz[j] - ma)
dm = (mz[j] - ma)[ok]
assert dm.size, "没有双向匹配，请检查天区、单位和 WCS"
med = np.median(dm)
print("两表样本数与匹配数", len(a), len(z), len(dm))
print("Δg 中位数、σMAD (mag)", med, 1.4826*np.median(abs(dm-med)))
print("位置差 P68 (mas)", np.percentile(sep.mas[ok], 68))
PY
```

- `Δg = g(364257) − g(364253)`。正值表示第二次测得更暗。中位数描述整体偏移，`σMAD = 1.4826 × median(|Δg − median(Δg)|)` 描述重复测量散布。P68 是 68% 的匹配星位置差小于的角距离。
- 这些星参与同一场的联合解，结果用于评价两次曝光的内部一致性。测绝对精度时，另选未参与拟合的参考星，Gaia 坐标传播到观测历元，PS1 星等按相同颜色项变换。记录筛选前后数量，按亮度、位置和拥挤程度分组。
- 评估叠加深度时，在 `deepCoadd_nImage` 相同的区域避开源和坏像素，放置等半径的空白孔径，用孔径总通量的稳健散布估计噪声。若已换为 nJy，孔径 5σ 深度为 `31.4 − 2.5 log10(5 × σ孔径 / nJy)` AB 等。报告孔径半径、包围能量改正和覆盖次数。重采样会使邻近像素的噪声相关。

**练习产出**　保留 `plots/single.png`、`plots/coadd.png` 和 `plots/difference.png`，记录单幅和叠加源表、差分图与候选表的 Butler 标识或 URI。选一颗在图减后消失的普通恒星和一个有残差的位置，说明判断依据。若没有可信变化源，可以展示一处典型伪影。

<a id="run"></a>

## 15　换数据、提交长任务和排错

### 15.1 在 SLURM 中运行

交互练习适合查看任务图。批量处理时，把已检查过的命令按阶段放入 Bash 脚本，长任务交由 SLURM。下面演示如何将第 7、9、10 节作为三个阶段依次提交。**已经跑完的阶段请跳过。** 在登录节点进入个人目录，加载 `env.sh`，按表准备脚本。批作业不会继承交互终端的 Bash 数组，需要同时复制参数定义。

| 文件 | 从本手册复制的内容 |
| --- | --- |
| `single.sh` | 第 7 节的 `single_args=(...)` 整段和相应的 `pipetask run` 一行 |
| `joint.sh` | 第 9.2 节的 `joint_args=(...)` 和相应的 `pipetask run` 一行 |
| `final.sh` | 第 10.1 节的 `final_cfg=(...)`、完整的 `pipetask run` 命令，以及第 10.2 节生成两张表的命令 |

请将 `#SBATCH` 行中的 `YOUR_PARTITION` 直接换成批处理作业使用的分区名。Slurm 会在 Bash 运行前读取这一行。

```bash
cd "$WORK"
cat > run_stage.sbatch <<'BASH'
#!/bin/bash -l
#SBATCH --partition=YOUR_PARTITION
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=64G
#SBATCH --time=08:00:00
#SBATCH --output=logs/%x-%j.out
set -e
source "$SLURM_SUBMIT_DIR/env.sh"
cd "$WORK"
set -o pipefail
source "$1"
BASH
```

每个脚本末尾应检查预期产品，缺失时通过 `raise` 或 `exit 1` 返回失败。先把下面的逐片检查追加到 `single.sh` 末尾。联合定标阶段可同样检查两套联合解以及覆盖的 visit。

```bash
cat >> "$WORK/single.sh" <<'CHECK'
python - <<'PY'
import os
from lsst.daf.butler import Butler
b = Butler.from_config(os.environ["REPO"], collections=[os.environ["SF"]])
want = {(v, d) for v in (364253, 364257) for d in range(9)}
for name in ("calexp", "src"):
    have = {(r.dataId["visit"], r.dataId["detector"]) for r in b.query_datasets(name)}
    if want - have:
        raise RuntimeError((name, "缺少", sorted(want-have)))
PY
CHECK
```

最后检查脚本语法并依次提交。`afterok` 要求前一个作业成功退出，前面的产品检查可避免缺片时直接开始下一步。

```bash
for f in run_stage.sbatch single.sh joint.sh final.sh
do
  bash -n "$f" || break
done
# 确认四个脚本均无语法错误后，再执行以下提交命令
jid=$(sbatch --parsable --job-name=wfst_single run_stage.sbatch single.sh)
j2=$(sbatch --parsable --dependency=afterok:"$jid" --job-name=wfst_joint run_stage.sbatch joint.sh)
j3=$(sbatch --parsable --dependency=afterok:"$j2" --job-name=wfst_final run_stage.sbatch final.sh)
squeue -u "$USER"
sacct -j "$jid,$j2,$j3" --format=JobID,JobName,State,Elapsed,ExitCode
```

本例用默认 SQLite，保持一个写入作业、`J=1`。较大项目可在空目录使用机房提供的**个人 PostgreSQL schema** 配置，例如将第 3 节的建库命令换成 `butler create "$REPO" --seed-config "$HOME/config/my-butler-seed.yaml"`。先确认配置指向自己的空 schema，认证由集群环境提供。不同并行练习用不同仓库和 schema。

使用 PostgreSQL 时，可在批脚本加载环境后按分配的 CPU、内存和任务图大小设置 `J`。例如两次曝光的单幅阶段最多同时展开 18 个 CCD 工作单元，单节点申请 8 核时可先用 `J=8` 并留足每进程内存。同一仓库的写入作业依次运行。`-j` 只控制本节点。要同时用两台机器，可让两个独立仓库各跑一组练习。正式合并数据时须使用一致的仓库、星表和标定版本。

### 15.2 续跑与查找产品

同一输入、同一配置、同一 RUN 中途停止时，重新加载环境并恢复原来的参数数组。例如第 7 节可执行下列命令。先确认没有其他作业在写同一个仓库。

```bash
butler query-collections "$REPO" "$TAG/*"
butler query-datasets "$REPO" calexp src --collections "$SF" --where "$PAIR"
pipetask run "${single_args[@]}" --extend-run --skip-existing --register-dataset-types -j "$J"
```

`--skip-existing` 按任务工作单元跳过输出已齐全的部分。若同一单元留下部分输出，先查日志并另设修复 RUN，成功后用集合链把修复结果排在旧结果前。改变参考星表、平场、波段或任务配置时，建立新版本输出，并从第一个受影响的阶段向后生成产品。

```bash
butler query-datasets "$REPO" calexp src --collections "$SF" \
  --where "instrument='WFST' AND visit=364253 AND detector=4" --show-uri
butler query-datasets "$REPO" deepCoadd deepCoadd_nImage --collections "$STACKED" --show-uri
butler query-datasets "$REPO" deepCoadd_meas deepCoadd_forced_src --collections "$MB" --show-uri
butler query-datasets "$REPO" deepDiff_differenceExp deepDiff_diaSrc --collections "$DIA" --show-uri
```

### 15.3 常见问题

| 现象 | 下一步 |
| --- | --- |
| `No module named wfst` 或不认识 `WFC03642534` | 在执行任务的节点重新加载环境，检查 `wfst.__file__` 和 WFST 元数据读取器。这个 EXP-ID 对应 exposure 364253、detector 4 |
| 入库时平场缺指向或转角 | 区分平场和科学帧。先查平场是否已按 `flat` 登记、滤片与 CCD 是否正确。科学帧须有有效的初始指向和相机转角 |
| 任务图为空或查不到 flat | 按 `raw → exposure → visit` 查询。检查 `WFST-G`、`WFST/calib`、有效期、时间系统和输入集合。平场用 exposure 筛选 |
| 缺 `skypix`、`gaia_dr3` 或 PS1 | 查第 4 节中的注册类型、`htm7` 和路径。确认计算节点可读分片，且 `-i` 有 `refcats` |
| jointcal 成功却仍用单幅解 | 查第 10 节的两个 provider、两个连接前缀、`finalVisitSummary` 对应行和 warp 的 `visit_summary` |
| `recalibrated_star_unstandardized` 缺失 | 用第 10 节的 `final_cfg` 统一 `source` 的写入和读取连接 |
| 找不到 `lsst.pipe.tasks.assembleCoadd` | 使用第 11 节的 `$COADD`。该环境已将组装叠加图的任务移到 `lsst.drp.tasks.assemble_coadd` |
| `doWriteMatchesDenormalized` 冲突或缺反卷积图 | 使用第 12 节的 `mb_cfg` 和完整的七个标签，查看 `deconvolved_deep_coadd` 是否产生 |
| 模板为空、核星太少或图减 `NoWorkFound` | 比较两次曝光覆盖，检查 `$ONLY`、模板中的 visit、有效像素、`src` 和 PSF。优先选择重叠充分、有足够恒星的 CCD |
| 差分图有候选，但集中在坏列和亮星周围 | 叠加显示掩膜和模板覆盖，检查饱和、配准与核拟合。记录被排除候选的原因 |

### 15.4 对照服务器原流程

以下路径均相对于 `$MAIN/`。项目中的脚本包含不同项目的仓库、日期、集合和天区编号。本手册提取其 LSST 命令并统一到一个个人仓库中，省去生产数据复制、数据库同步和旧项目的固定目标列表。

| 在原目录查什么 | 在本手册怎样做 |
| --- | --- |
| `00a_log_to_raw.sh`、`00b_raw_preprocess_slurm.sh`、`pipe_raw_preprocess_v4.py` | 根据日志匹配原始数据，做通道级预处理、拼接及头信息整理。本批从预处理后的 FITS 开始 |
| `01_ingestRaws.sh`、`config/makeSkyMap.py` | 第 3–5 节的注册相机、建星表、登记网格、摄取 raw、定义 visit |
| `03a_buildFlat.sh`、`03b_certFlat.sh` | 第 6 节的 cpFlat 与有效期认证 |
| `04_singleFrame.sh`、`05_preSrcTable.sh`、`01-04_ingest_flat_single_v2.sh` | 第 7 节的 griz `#single` 已生成预定标表和第一次曝光汇总 |
| `06_jointcal_griz.sh`、`config/wfst_ps1_colorterms.py` | 第 9 节的 Gaia DR3 天测、PS1 颜色项和联合定标 |
| `07_sourceTable.sh`、`07_sourceVisitTable_demo.sh` | 第 10 节的 `#sourceTable`、显式应用联合解和 `#step2e` |
| `09_coadd.sh`、`09_coadd_demo.sh`、`coadd_test2/DRP_v29_coadd.yaml` | 第 11 节使用当前任务类，分别做两类 warp、筛选、CompareWarp 和输入次数图 |
| `10_multiband.sh`、`10_multiband_demo.sh` | 第 12 节的叠加检测、反卷积、去混叠、测量和强制测光 |
| 已安装的 `$DRP_PIPE_DIR/pipelines/_ingredients/DRP-minimal-calibration.yaml` 与 `lsst.ip.diffim` | 第 13 节补充单独的模板和三任务差分 YAML，输出到个人 RUN |

**换数据时的最后检查**　重新核对观测日志、原始时间约定、预处理阶段、平场有效期、滤光片与颜色项。随后更新 `FSEL`、`SSEL`、`PAIR`、`TARGET` 和 Python 示例里的 visit 与 detector，按新指向重算参考星表范围和 patch。若换到 u 或 w，使用相应波段的单幅和联合定标配置及配套合成星表。最后把软件环境、所用 YAML、命令、日志和产品查询结果随自己的练习记录一起保存。

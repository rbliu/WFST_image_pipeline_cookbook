# WFST Fast-track 快速处理管线

[English version](./WFST_fast_track_en.md) · [返回首页](./README.md)

Fast-track 是 WFST 的逐批次、近实时图像处理流程。它利用 LSST Science Pipelines 和 Slurm，在观测数据回传后尽快完成科学曝光的单帧处理，将处理状态及结果同步至 MongoDB，供后续查询和分析。它与本仓库的叠加、联合定标及图像差分教程相互补充，而不是对完整深度处理流程的替代。

## 1. 每日工作流程

以下日期均指观测夜的起始日期（北京时间）。以 2026 年 12 月 29 日为例，前一观测夜为 `261228`，当晚为 `261229`。

1. **检查前一晚数据。** 通过观测数据监控页面核对观测总量、原始数据回传状态及处理进度（`progress`），并检查 Slurm 中的 `ftSingle` 作业。原始数据可能一直回传到第二天傍晚；一时没有新数据或队列为空不代表整夜处理已完成。确认前一晚数据全部回传、处理完成且相关作业结束后，才能进入下一步。
2. **整理并预处理数据。** 读取观测日志与质量检查（QC）日志，整理正式数据及清单；按照清单从原始数据存储复制所需文件，完成 overscan 和 bias 扣除、读出通道拼合等原始图像预处理。按顺序执行，每个阶段成功完成后才开始下一阶段。
3. **更新主平场。** 根据前一晚有效平场曝光的波段分布，构建新的 master flat 或沿用最近有效的 master flat。将确认有效的平场注册到 Butler 的 CALIBRATION collection，覆盖当晚观测所需的有效时间段。
4. **启动当晚 fast-track。** 前述阶段全部成功且冷湖入夜后，启动后台控制程序。若前一晚数据仍未处理完成，即使已入夜也继续等待。

## 2. 主平场选择

WFST 使用 `u`、`g`、`r`、`i`、`z` 和 `w` 六个波段，每个波段的 master flat 应覆盖全部 9 个 CCD。原则是尽量使用最近的有效主平场。

| 前一晚有效平场 | 处理方式 |
| --- | --- |
| `u,g,r` 齐备 | 合并构建和注册 ugr 平场，collection 名通常不带波段后缀。 |
| 含 `w`、`i` 或 `z` | 按实际 flat visit 范围和波段分别构建所需的主平场，collection 名带对应波段后缀；如果 ugr 也齐备，则一并更新 ugr 组。 |
| 仅有 `u`、`g`、`r` 中的一或两个波段，或没有有效平场 | 不生成新的 ugr 主平场，沿用最近有效的 ugr 组及各其他波段平场。 |

未观测到或不具备有效新主平场的波段沿用原有效版本，不以不完整的平场替换整个 ugr 组。认证前核查对应 collection、波段和探测器；注册后回读核实六波段共 54 个 CCD 平场及有效期（通常为当日 09:00 至翌日 09:00，北京时间）。

## 3. 当晚逐批处理

后台控制程序定期查询 MongoDB，找到已经回传且尚未处理的科学曝光，生成批次 CSV 清单并提交 Slurm 作业：

```text
原始数据回传完成
  → 生成批次清单（pulled）
  → 复制原始数据和初始 WCS 解算（ftCopyWcs）
  → 原始数据预处理（ftPrep）
  → Butler 导入及单帧处理（ftSingle）
  → 单帧图像、天测/测光定标和源表
  → 处理结果同步至 MongoDB
```

同一批次各作业通过 Slurm 的成功依赖（`afterok`）衔接；不同批次的单帧处理按依赖有序执行。控制程序持续轮询新数据，直到满足该夜处理结束条件。单帧处理的具体算法与基础操作可参考[主 cookbook](./WFST_pipe_cookbook.md)。

## 4. 运行命令示例

以下为服务器上已有的 WFST 运维脚本调用示例，仓库不包含这些脚本或生产环境配置。请使用本地实际安装的 LSST Science Pipelines、WFST instrument package、数据路径和 Slurm 配置。`sbatch --wait` 等待作业结束，仍须核对退出状态、日志和输出产品。以下分阶段示意，不应作为一个无条件连续执行的脚本整体运行。

```bash
# 日期示例：前一观测夜及当晚
PREV=261228
TODAY=261229

# 前一晚数据全部完成后，逐步执行（不要忽略上一步失败）
cd /path/to/WFST_data
python pipe_ft_remove_prep.py "$PREV"
sbatch --wait 00a_log_to_raw.sh "$PREV"
sbatch --wait 00b_raw_preprocess_slurm.sh "$PREV"

cd /path/to/WFST_fast_track
# 仅在满足新主平场构建条件时执行
sbatch --wait ft_0103_ingest_build_flat.sh "$PREV"
# 如需要，按波段及 flat visit 范围配置并运行 ft_03a_buildFlat.sh。
# 更新 ft_03b_certFlat.sh 中的 collection 与有效期，核实平场后执行：
sbatch --wait ft_03b_certFlat.sh

```

所有准备步骤成功且确认台址入夜后，单独执行：

```bash
nohup python ft_pipe_v2b.py "$TODAY" > /dev/null 2>&1 &
```

## 5. 运行检查与恢复

- 缺少前一晚的观测日志或 QC 日志时，暂停并等待补齐；日志缺失不等同于无观测。
- 通过监控页面、Slurm 作业状态、管线日志和 Butler 输出共同判断运行结果。不能仅凭作业提交成功或退出队列认为处理成功。
- 每日各阶段记录日期、作业 ID 和结果。出现异常时从已确认完成的阶段继续，避免重复提交、重复认证、重复启动或误删未完成的数据。

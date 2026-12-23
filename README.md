# WFST Image Pipeline Cookbook

**[中文手册](./WFST_pipe_cookbook.md) · [English cookbook](./WFST_pipe_cookbook_en.md)**

用 LSST Science Pipelines 处理 WFST 一夜的 g 波段观测。先用 5 次暮光曝光制作主平场，再从 10 次科学曝光中选取同一天区的两次观测。叠加时合并两次曝光，图像差分时只用较早的 364253 制作模板，在 364257 中寻找亮度变化。

Process one night of WFST g-band observations with the LSST Science Pipelines. Build master flats from five twilight exposures, then select two of the ten science exposures that cover the same field. Combine both visits for a deeper image. To look for changes in visit 364257, build a separate template from the earlier visit, 364253.

## 学习路线 · Learning path

| 章节 · Sections | 中文 | English |
| --- | --- | --- |
| 1–3 | [认识数据、配置环境、创建 Butler 仓库](./WFST_pipe_cookbook.md#start) | [Explore the data, set up the environment, and create a Butler repository](./WFST_pipe_cookbook_en.md#start) |
| 4–5 | [准备参考星表、导入曝光](./WFST_pipe_cookbook.md#inputs) | [Prepare reference catalogs and ingest exposures](./WFST_pipe_cookbook_en.md#inputs) |
| 6–8 | [制作主平场、处理单幅图像、测量一颗星](./WFST_pipe_cookbook.md#single) | [Build master flats, process individual exposures, and measure a star](./WFST_pipe_cookbook_en.md#single) |
| 9–10 | [联合天测与测光定标](./WFST_pipe_cookbook.md#joint) | [Run joint astrometric and photometric calibration](./WFST_pipe_cookbook_en.md#joint) |
| 11–12 | [重采样、叠加、源探测与测量](./WFST_pipe_cookbook.md#coadd) | [Warp and coadd images, then detect and measure sources](./WFST_pipe_cookbook_en.md#coadd) |
| 13–14 | [制作独立模板、图像差分与质量检查](./WFST_pipe_cookbook.md#difference) | [Build an independent template, subtract images, and assess quality](./WFST_pipe_cookbook_en.md#difference) |
| 15 | [提交 Slurm 作业、断点续跑与排错](./WFST_pipe_cookbook.md#run) | [Submit Slurm jobs, resume a run, and troubleshoot](./WFST_pipe_cookbook_en.md#run) |

## 开始前 · Before you begin

本仓库提供手册和命令示例。练习数据、参考星表和 WFST 配置文件存放在教学服务器上。请在 Linux 的 Bash 中操作，先将第 2 节的 `/path/to/…` 换成实际目录，并将第 2 和第 15 节的 `YOUR_PARTITION` 换成可用的 Slurm 分区名，再在个人工作目录中创建 Butler 仓库。示例图像已做过 overscan 和 bias 扣除，并已拼合各 CCD 的读出通道。

This repository contains the guides and command examples. The teaching server hosts the images, reference catalogs, and WFST configuration files. Use Bash on Linux and replace the `/path/to/…` paths in Section 2 and `YOUR_PARTITION` in Sections 2 and 15 with your local paths and Slurm partition before creating a Butler repository in your own working directory. The example images have already undergone overscan and bias subtraction, and the readout channels of each CCD have been assembled.

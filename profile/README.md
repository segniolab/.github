# Segnio Lab

**Open-source tools for medical imaging research.**

Segnio Lab builds low-barrier software for researchers, students, and hospital teams who work with medical images. Our flagship project, **[Segnio](https://github.com/segniolab/Segnio)**, is an open-source, web-based tool for coarse medical image annotation in natural language.

## What we are building

**Describe it. Mark it. Refine it.**

Segnio lets you upload an image, roughly sweep or box the area of interest with your mouse, and describe the target structure in plain language — color, shape, density, location. The tool proposes a coarse mask, you refine it with a brush and eraser, and export the result in standard formats.

- **Human in the loop** — AI provides a first draft; the researcher stays in control of the final mask.
- **No task-specific pretrained model required** — working with replaceable backends; no need to train a dedicated model for every structure.
- **Low barrier** — browser-based, no plugins or complex toolbars, Chinese-first interaction.
- **Built for research** — designed for annotation workflows that produce data for papers, teaching, and downstream analysis.
- **Open and self-hostable** — source code released under BSD-3-Clause; backends and compute can be configured.

## Roadmap

Only **v0.1** is the current iteration commitment. Later versions are planned directions and will be separately reviewed and scheduled after the previous stage meets its exit criteria.

| Version | Focus | Status |
| --- | --- | --- |
| **v0.1** | First usable release (MVP): 2D JPG/PNG annotation loop — upload & quality hints → mouse-sweep/box selection + natural language → coarse mask → brush/eraser refinement → export overlay image, mask PNG, annotation JSON (optional derived single-slice NIfTI). Low-resource deployment, no local GPU required. | In development (SGN-IT1, target 2027-02-28) |
| **v0.2** | 3D research edition: NIfTI upload and multi-planar viewing, 3D coarse annotation, slice-by-slice refinement, multi-label support, NIfTI label map + JSON export, 3D Slicer round-trip. | Planned |
| **v0.3** | DICOM single-series import with de-identification, 3D surface model display, advanced refinement tools, `.seg.nrrd` / STL / GLB export. | Planned |
| **v0.4** | Dual-scenario collaboration: WeChat mini-program patient collection, video keyframe annotation, team accounts, sharing and review. | Planned |
| **v1.0** | Mature open-source coarse annotation workbench: PACS/DICOMweb integration, conditional DICOM SEG support, model/compute operations, governance and multi-tenant capabilities. | Planned |

## Principles

1. **Not a diagnostic tool** — Segnio provides reference annotation results only. It does not constitute diagnostic advice, does not generate diagnostic reports, and does not promise diagnostic-grade accuracy.
2. **Coarse annotation + human refinement** — the goal is to save the first pass of manual tracing, not to replace the researcher or clinician.
3. **Open and reproducible** — annotation runs keep prompts, regions, backend/model settings, refinements, and exports traceable.
4. **Replaceable backends** — models and algorithms are not the product identity; users can choose backends that fit their data and compute.

## Repositories

- **[Segnio](https://github.com/segniolab/Segnio)** — open-source web-based medical image coarse annotation tool (BSD-3-Clause).
- **[.github](https://github.com/segniolab/.github)** — organization profile and shared GitHub configuration.

## Status & disclaimer

Early development. Segnio is research and pre-consultation tooling only — **not for clinical diagnosis or treatment**, and not a medical device.

---

<details>
<summary>中文</summary>

# Segnio Lab

**面向医学科研的开源工具。**

Segnio Lab 致力于为医学科研人员、学生和院内团队打造低门槛的影像处理软件。我们的核心项目 **[Segnio](https://github.com/segniolab/Segnio)** 是一个开源的网页端医学影像粗标助手：用自然语言描述目标，先得到可修改的粗略标记，再由人来把关。

## 我们在做什么

**描述它，标出它，修准它。**

上传一张影像，用鼠标大致「晃选」或框选目标区域，再说一句自然语言描述目标（颜色、形状、密度、位置），Segnio 先给出一版可叠显、可修正的粗标记，人工用画笔/橡皮精修后导出通用格式。

- **人在回路** —— AI 先画初稿，最终结果由研究者确认。
- **无需针对目标结构预训练专用模型** —— 分割后端可替换，不必为每种结构训练模型。
- **低门槛** —— 浏览器打开即用，不装插件、不学复杂工具栏，中文优先。
- **为科研而做** —— 面向论文、教学与下游分析所需的影像标注工作流。
- **开源、可自托管** —— 代码以 BSD-3-Clause 开源，模型与算力可按需配置。

## 版本路线

当前迭代只承诺 **v0.1**；后续版本为规划方向，需在前一阶段达到门控条件后另行评审与排期。

| 版本 | 重点 | 状态 |
| --- | --- | --- |
| **v0.1** | 首版可用（MVP）：2D JPG/PNG 标注闭环 —— 上传与质量提示 → 鼠标晃选/框选 + 自然语言 → 粗标蒙版 → 画笔/橡皮修正 → 导出叠显图、掩膜 PNG、标注 JSON（可选派生单层 NIfTI）。低资源部署，不依赖本地 GPU。 | 开发中（SGN-IT1，目标 2027-02-28） |
| **v0.2** | 3D 科研版：NIfTI 上传与多平面查看、3D 粗标、逐层修正、多标签、NIfTI 标签图 + JSON 导出、3D Slicer 往返。 | 规划中 |
| **v0.3** | DICOM 单序列导入与去标识化、3D 表面模型展示、高级修正、`.seg.nrrd` / STL / GLB 导出。 | 规划中 |
| **v0.4** | 双场景协作版：微信小程序采集、视频关键帧标注、团队账号、分享与审核。 | 规划中 |
| **v1.0** | 相对完善的开源粗标工作台：PACS/DICOMweb 集成、按需 DICOM SEG 支持、模型/算力运营、治理与多租户能力。 | 规划中 |

## 原则

1. **不是诊断工具** —— 只提供参考性标记结果，不构成诊疗建议，不生成诊断报告，不承诺诊断级精度。
2. **粗标 + 人工精修** —— 目标是省下第一遍手工勾画的时间，不替代研究者或医生。
3. **开放、可复现** —— 保留提示、区域、后端/模型参数、修正与导出记录，便于追溯。
4. **后端可替换** —— 模型与算法不是产品身份，用户可按数据与算力条件选择后端。

## 仓库

- **[Segnio](https://github.com/segniolab/Segnio)** —— 开源网页端医学影像粗标助手（BSD-3-Clause）。
- **[.github](https://github.com/segniolab/.github)** —— 组织主页与共享 GitHub 配置。

## 状态与声明

早期开发中。Segnio 仅用于医学科研与院内预沟通，**不用于临床诊断或治疗**，不是医疗器械。

</details>

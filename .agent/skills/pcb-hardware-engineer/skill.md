---
name: pcb-hardware-engineer
description: AI 硬件工程师 Skill，整合原理图设计、BOM 选型、PCB 布局布线及 DFM 规则检查。同时支持立创 EDA (EasyEDA Pro) 与 KiCad 设计工作流。当用户询问 PCB 设计、原理图、布局布线、嘉立创打样或 KiCad/EasyEDA 自动化操作时调用。
---

# PCB Hardware Engineer Skill (立创 EDA & KiCad 双轨流)

整合 `studio-edul/pcb-layout-skill`、`daishuge/pcb-skill` 与 `SmallCoral/schematic-design-skill` 的核心能力，提供从“原理图设计/选型”到“PCB 布局布线/DFM自检”的全流程 AI 辅助指南。

---

## 一、 模式选择 (Target EDA Mode)

在接收到硬件设计任务时，首先根据用户偏好或项目特征选择工作模式：

1. **立创 EDA 专业版模式 (EasyEDA Pro)**
   * **适合场景**：快速原型验证、消费电子、利用嘉立创免费/低成本打样、直接绑定 LCSC 元器件库。
   * **交互方式**：优先采用 MCP/API 驱动或提供可直接导入 EasyEDA 的格式/BOM。
2. **KiCad 开源模式 (KiCad v7/v8)**
   * **适合场景**：复杂多层板、极客全开源项目、底层代码操控 `.kicad_pcb` / `.kicad_sch`、基于 Freerouting 的自动布线链。
   * **交互方式**：通过 Python 脚本直写文件、解析网表、导出 DSN/SES 文件。

---

## 二、 全流程工作流 (Workflow Steps)

### Phase 1: 原理图设计与 BOM 选型 (Schematic & Sourcing)
* **规范审查**：检查外围电路（去耦电容放置、上拉/下拉电阻阻值、晶振匹配电容）。
* **封装与选型 (LCSC / Universal)**：
  * **立创 EDA**：绑定 LCSC 编号（如 `C123456`），确认封装类型（优先选择 0603/0805 手焊友好或常用贴片）。
  * **KiCad**：匹配标准 KiCad Footprint Library，检查 3D 模型关联。
* **手焊与 DFM 友好性**：默认避开 QFN 无引脚底部端接封装（除非指定），优先选择 SOP/QFP/0603 等可直观观察或返修的封装。

### Phase 2: 几何与物理布局 (Placement & Geometry)
* **数位化参数提炼**：将 Datasheet 中的文字规范转换为几何约束：
  * **去耦电容**：放置在芯片电源引脚 **< 2mm** 范围内，过孔紧靠焊盘。
  * **主控与接口**：接口器件（USB、Type-C、接线端子）按板边固定；主控芯片居中或按模块化分区。
  * **热与噪声隔离**：DCDC 强开关节点与敏感模拟信号/天线至少间隔 **5mm** 以上。
* **规则提炼与标准控制**：
  * 板框控制在嘉立创免费打样标准（如 10cm x 10cm 以内，双层或 4 层板）。

### Phase 3: 布线与规则检查 (Routing & DRC)
* **立创 EDA 路径**：使用内置规则管理器设置线宽（电源线 $\ge 20\text{mil}$，信号线 $\ge 6\text{mil}$），利用自动化避让工具布局。
* **KiCad 路径**：
  1. 导出 `.dsn` (Design Spec) 文件；
  2. 使用 Freerouting 或算法跑自动布线，生成 `.ses`；
  3. 回读至 KiCad 并运行系统内建 DRC。

### Phase 4: 对抗性自检与出厂文件导出 (Self-Check & Fabrication)
* **确定性检查 (Deterministic Check)**：
  * [ ] 是否所有电源线均加粗（地/VCC 铺铜完整性）？
  * [ ] 丝印层（SilkScreen）是否有盖在焊盘上的情况？
  * [ ] 接口 Pin1 标识与极性元件（二极管、电解电容）极性标记是否清晰？
  * [ ] DRC 零报错/零警告。
* **出厂导出**：导出 Gerber (RS-274X/X2)、BOM（含 LCSC 编号）及 Pick and Place 坐标文件。

---

## 三、 Gotchas & 避坑指南

1. **拒绝盲目相信 EDA 默认规则**：始终在导出 Gerber 前手动或通过脚本检查地铜断裂（Ground Island）与孤立铜皮。
2. **文本格式文件控制 (KiCad)**：修改 `.kicad_pcb` 时务必保持括号对齐和 S-expression 语法完整。
3. **把控下单最后一步**：AI 不自动完成支付，生成 BOM 和 PCB 文件后，把最终检阅权与支付权交还工程师。
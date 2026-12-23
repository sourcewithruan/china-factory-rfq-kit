# Example: spec sheet for 16nx, a real open-source MIDI controller / 填写示例：开源 MIDI 控制器 16nx

[16nx](https://github.com/16n-faderbank/16nx) has 16 faders, a circuit board, two panels and firmware. It was designed by the 16n project, and its hardware is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Ruan is not affiliated with the project.

**We filled this in from the project's public revision C files to test the template. The quantities are ours. It has not been sent to a supplier, and nothing has been ordered. / 本表根据 16nx 公开的 C 版文件填写，用于检验模板。数量为我们自拟。尚未发给供应商，也未下单。**

## What filling it in turned up

The board files are complete enough to build from a parts list. These points would still need an answer before anyone could quote the whole product:

1. **Panel material and thickness aren't stated.** The files give the outline and holes only.
2. **Screw length and spacer height aren't listed.** The board design labels its 2.7 mm mounting holes M2.5, but we found no length, spacer height or quantity.
3. **There's no assembly drawing for the finished unit.**
4. **One jack has two part numbers.** The project README says Schurter 4332.2330. Both parts lists and the board design say 4832.2330, so the README is probably the one to fix, but a supplier should confirm.

If two suppliers each guessed at these, their prices wouldn't be for the same product.

## Spec sheet / 规格确认单

| # | Item / 项目 | Buyer / 买家填写 |
|---|---|---|
| 1 | Project name / 项目名称 | 16nx fader controller / 16nx 推子控制器 |
| 2 | Sheet version and date / 本单版本与日期 | v1, 2026-12-22 |
| 3 | What it is and how it's used / 产品及用途 | Desktop MIDI controller with 16 faders. Outputs: USB, MIDI, CV and I2C / 桌面 MIDI 控制器，16 个推子，输出：USB、MIDI、CV、I2C |
| 4 | Files and revision / 文件名及版本 | Revision C: [16nx-gerbers-revc.zip, bom.csv, positions.csv](https://github.com/16n-faderbank/16nx/releases/tag/revision-c); [16nx-bom.csv](https://github.com/16n-faderbank/16nx/blob/main/16nx-bom.csv); [panel DXF files and top panel drawing](https://github.com/16n-faderbank/16nx/tree/main/panels) / C 版：以上链接中的文件 |
| 5 | If files disagree, which one wins / 文件冲突时以哪份为准 | Parts: 16nx-bom.csv. Panels: DXF. Tell us about any conflict before quoting / 物料以 16nx-bom.csv 为准，面板以 DXF 为准；如有冲突，请在报价前告知 |
| 6 | Quantity now, and possible later quantity / 本次数量及后续可能数量 | 10 now, maybe 100 later. Please quote both / 本次 10 台，后续可能 100 台，请分别报价 |
| 7 | Material and grade / 材料及牌号 | Panels: UNKNOWN. Please quote 3 mm black acrylic as a starting point / 面板：待定，请先按 3 mm 黑色亚克力报价 |
| 8 | Color and surface finish / 颜色与表面处理 | Panels black, no printing. Board color: UNKNOWN / 面板黑色，无丝印；线路板颜色待定 |
| 9 | Critical dimensions and tolerances / 关键尺寸与公差 | Panels 254 × 125.73 mm; 16 jack holes, 6.1 mm; 8 screw holes, 2.7 mm. Tolerance: UNKNOWN, please state yours / 面板 254 × 125.73 mm；16 个插座孔，直径 6.1 mm；8 个螺丝孔，直径 2.7 mm。公差待定，请说明贵方能力 |
| 10 | Parts supplied by buyer / 买家提供的零件 | None / 无 |
| 11 | Assembly scope / 装配范围 | SMT assembly, hand soldering of faders, jacks and switch, then fit both panels / 贴片；手工焊接推子、插座和开关；安装上下面板 |
| 12 | Firmware loading / 固件烧录 | Yes, [version 3.1.1](https://github.com/16n-faderbank/16next_firmware/releases/tag/v3.1.1), file 16next_3_1_1.uf2 / 需要，版本 3.1.1 |
| 13 | Tests before shipping / 出货前测试 | Every unit: connect USB, move each of the 16 faders end to end, and confirm each sends its full MIDI range. Record the result / 每台连接 USB，将 16 个推子逐一从头推到尾，确认各自输出完整 MIDI 范围，并记录结果 |
| 14 | Substitutions allowed? / 是否允许替代料 | Ask first. Faders must be linear taper; the project says 20k works if 10k isn't available / 须事先确认。推子必须为线性；原项目说明 10k 缺货时可用 20k |
| 15 | Packaging / 包装 | Individually wrapped, plain box / 单独包裹，普通纸盒 |
| 16 | Delivery country and postal code / 收货国家与邮编 | USA, postal code UNKNOWN / 美国，邮编待定 |
| 17 | Needed by / 期望到货日期 | No fixed date. Please give your lead time and Chinese New Year closure dates / 无固定日期，请告知交期及春节停工日期 |
| 18 | Who handles duties and customs / 关税与清关由谁负责 | UNKNOWN, please quote both ways / 待定，请分别报价 |
| 19 | If it fails inspection / 验收不合格如何处理 | UNKNOWN, please state your terms / 待定，请说明贵方条件 |
| 20 | Cables and connectors / 线缆与连接器 | No internal cables in the parts list. MIDI and I2C jacks: Schurter 4832.2330, please confirm it fits the board / 物料表中无内部线缆；MIDI 与 I2C 插座：Schurter 4832.2330，请确认与线路板匹配 |
| 21 | Screws and small parts / 螺丝及小零件 | M2.5. Length, spacer height and quantity: UNKNOWN, please propose / M2.5；长度、支柱高度和数量待定，请推荐 |

Every `UNKNOWN` should be settled in writing before paying. / 所有「待定」项应在付款前书面谈妥。

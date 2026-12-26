# How to get a quote from a Chinese factory for 1 to 30 units of an electronics product

This kit has a bilingual English-Chinese RFQ spec sheet, a factory record, a quote comparison table, a sample checklist and a delivery record. It is for small orders that combine a circuit board, a case and assembly, such as a keyboard, a lamp or a MIDI controller.

**Price data and suppliers, read December 23, 2026:**

- [PCB assembly cost at 10, 50 and 100 boards](guides/pcb-assembly-cost-10-50-100.md): one real controller board at JLCPCB's published prices, with every fee listed
- [Electronics box build suppliers for 10 to 100 finished units](guides/box-build-suppliers-10-100-units.md): stated minimums, required files, lead times and failure terms

**Short answer:** send every supplier the same file revision, quantity, materials, critical dimensions, assembly scope, tests, acceptance rules and delivery address. Ask them to answer line by line, and to list what their price leaves out. Settle what happens if the sample fails before you pay.

**Working with an AI assistant?** [run-china-custom-order](https://github.com/sourcewithruan/run-china-custom-order) puts the whole order into five steps, with one form each and the conditions for moving on. It is a target standard and has not been used on a real order yet.

**First time ordering from a factory?** Start with the [free 8-chapter guide](tutorial/README.md). It goes from "should I use a factory in China?" to getting the box delivered, using the templates below. For the whole process on one page, with messages to copy in English and Chinese, read [How to find your own factory in China](guides/find-your-own-factory.md).

| File | Use it to |
|---|---|
| [Spec sheet / 规格确认单](templates/spec-sheet.md) | Ask for quotes in English and Chinese |
| [Factory record / 工厂记录单](templates/factory-record.md) | Record who does each job, who gets paid and what was checked |
| [Quote comparison](templates/quote-comparison.csv) | See what each price includes |
| [Sample checklist / 样品验收清单](templates/sample-checklist.md) | Check the first sample against the spec sheet |
| [Delivery record / 交付记录单](templates/delivery-record.md) | Settle who the importer is and what freight, duties and customs cost |
| [Filled-in example: 16nx](example/16nx-spec-sheet.md) | See the sheet used on a real open-source MIDI controller |
| [Guide: how to find your own factory in China](guides/find-your-own-factory.md) | Follow an order of 1 to 30 custom pieces from idea to delivery, step by step |
| [Guide: how to become a China sourcing agent](guides/become-a-sourcing-agent.md) | Learn the skills, factory checks, inspection, pricing and paperwork |
| [Guide: box build service or sourcing agent?](guides/box-build-service-or-sourcing-agent.md) | Decide who to ask first, with published agent fees |
| [What is Open Agent Manufacturing (OAM)?](guides/open-agent-manufacturing.md) | See the process these templates belong to |
| [Ruan MCP waitlist](guides/mcp-waitlist.md) | Tell us what an AI assistant should help with. Not live yet |

> **v0, draft.** These templates have not been tested on a completed order yet, and the Chinese has not been reviewed by someone who works in manufacturing. The cases below are other people's published accounts, not Ruan projects. Sources last checked on December 22, 2026.

## What should an RFQ to a Chinese factory include?

| Item | 中文 | Why the factory needs it |
|---|---|---|
| Files and revision | 文件及版本 | So everyone quotes the same design |
| Quantity | 数量 | Setup cost is spread across the units |
| Material and finish | 材料与表面处理 | "Black metal" can mean many different parts |
| Critical dimensions and tolerances | 关键尺寸与公差 | Tight tolerances can change the process and the price |
| Assembly and testing | 装配与测试 | Otherwise you may get parts, not a working product |
| Acceptance criteria | 验收标准 | Defines "done" before anyone pays |
| Delivery place and date | 交货地点与日期 | Freight, duties and timing depend on it |

## What goes wrong when the spec leaves something out?

Simon Berens published [an account of making the first 500 units of a lamp in China](https://www.simonberens.com/p/lessons-learned-shipping-500-units). Several of the problems were details that nobody had written down or checked. His summary: "anything not precisely specified and tested would without fail go wrong."

| What happened | What to put in your spec sheet |
|---|---|
| The drawing sent to the knob supplier was missing one spacing label. The gap came out 0.5 mm off. With a thicker white coating on top, some knobs scraped, and 1,000 were remade. | Mark every dimension that affects fit, and say whether it applies after coating (line 9). Ask for the drawing the subcontractor will actually use. |
| Total cable length was specified, but not how much should stick out of the base. Some customers had to unscrew the base to finish assembly. | Give the length outside the case as well as the total (line 20). |
| The labels on two circuit board pins were swapped, so the controls didn't respond. | Ask for a powered test of a fully assembled unit before the rest are made (line 13), and write down the pin order (line 20). |
| A supplier shipped two types of screws, and one type was too short to use. | List screws in the parts list and require approval for substitutes (lines 14 and 21). |

We also filled in the sheet for [16nx, an open-source MIDI controller](example/16nx-spec-sheet.md). Its board files are detailed, but the public files we read don't state the panel material, panel thickness, screw length or spacer height, and one jack has two different part numbers. A supplier would have to ask or guess.

A 2020 [Microsoft Research study](https://www.microsoft.com/en-us/research/publication/beyond-the-prototype-understanding-the-challenge-of-scaling-hardware-device-production/) interviewed 25 people who had taken hardware prototypes into low-volume production. How thoroughly people prepared for manufacturing was one of its four main themes.

## Is it cheaper to make a prototype in China or in the US?

It depends on the part. In one published comparison from 2022, TinyPilot's founder [ordered the same metal case from both](https://mtlynch.io/retrospectives/2022/11/):

| | US shop | Chinese vendor |
|---|---|---|
| Price for one prototype | $857 | $139 |
| Turnaround | 20 days | 31 days |
| Founder's quality grade | D | A |

He had contacted four local sheet metal shops, and one replied. He said much of the 31 days went into arranging logistics, and expected later rounds to take 10 to 20 days.

This is one part, one shop on each side, and 2022 prices. He doesn't say whether $139 included shipping. Import rules have also changed since then.

## What does it cost to import a sample from China to the US?

Ask each supplier to quote freight, duties and customs separately. Two rules changed in 2026:

- **Low-value shipments need customs entry.** The $800 exemption is suspended indefinitely for [all routes except mail](https://www.govinfo.gov/content/pkg/FR-2026-06-24/html/2026-12670.htm) and, in a separate rule, for [international mail](https://www.govinfo.gov/content/pkg/FR-2026-06-24/html/2026-12669.htm). Mail has its own entry process.
- **There is an added 12.5% duty.** It applies to [products of China](https://www.govinfo.gov/content/pkg/FR-2026-07-28/html/2026-15181.htm) entered on or after July 24, 2026, with [listed exceptions](https://content.govdelivery.com/bulletins/gd/USDHSCBP-421d887). Listed aluminum, steel and copper articles are among them and may owe a different duty. The 12.5% comes on top of the base duty. Many products also owe [earlier duties on China](https://www.govinfo.gov/content/pkg/FR-2026-11-10/html/2026-22925.htm), which [generally add up](https://www.cov.com/news-and-insights/insights/2026/08/current-and-forthcoming-section-301-trade-actions-by-the-trump-administration) with it.

Confirm the rate for your product with a customs broker. This isn't legal or tax advice.

## When do Chinese factories close for Chinese New Year 2027?

The official holiday is [February 5 to 13, 2027](https://www.gov.cn/zhengce/zhengceku/202611/content_7085102.htm). Factories may stop for longer: TinyPilot's founder says some of his vendors are [unavailable for up to four weeks](https://mtlynch.io/retrospectives/2023/02/). Ask each supplier for the last day to order and the date work restarts.

## Why are two quotes for the same product so different?

Often they don't cover the same work. Check whether each one includes tooling, assembly, testing, packaging, freight, duties and rework. The [quote comparison](templates/quote-comparison.csv) gives each cost its own column, or a place to list it as not included. Write `UNKNOWN` for a missing cost, never 0.

## What should I agree on before paying?

- Which file revision is being made
- How the sample will be checked, and with what tool
- What happens if it fails: remake, refund, and who pays for shipping
- Who receives the payment, and what each payment is for. The [factory record](templates/factory-record.md) has a table for this
- Who the importer is, and who pays if duties cost more than expected. See the [delivery record](templates/delivery-record.md)

## When should I not use a factory in China?

- **You need it in two or three weeks and it's your first order there.** Try a local shop first.
- **You need one circuit board or one standard part.** An online service that quotes from an uploaded file may be simpler.

This kit is for jobs with several processes, assembly, or details that need discussion. Not sure who to ask? See [box build service or sourcing agent](guides/box-build-service-or-sourcing-agent.md).

## Feedback

If a factory asked you something this kit doesn't cover, [tell us here](../../issues/new/choose). Issues are public, so leave out confidential files, prices and names.

## Who maintains this

[Ruan](https://sourcewithruan.com/) helps US buyers find the right factory in China for a prototype or first batch. We help you choose a sourcing agent to run the order, then compare quotes and check the first sample with you. You can use these templates without us.

Have a real project of 1 to 30 units? [Tell us what you're building](https://sourcewithruan.com/quote?utm_source=github&utm_medium=referral&utm_campaign=rfq_kit).

## License

[CC BY 4.0](LICENSE). You can use, change and share these templates, including for commercial work. If you share them, credit "China Factory RFQ Kit by Ruan", link to this license, and note any changes. No warranty.

One file has a different license: the [parts price list](guides/pcb-assembly-cost-lines.csv) is adapted from the [16nx parts list](https://github.com/16n-faderbank/16nx/blob/main/16nx-bom.csv) by Tom Armitage and is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

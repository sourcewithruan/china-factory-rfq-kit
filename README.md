# China Factory RFQ Kit: bilingual templates for custom prototypes and small batches

Fill in one spec sheet in English and Chinese, compare quotes line by line, and check the first sample against the same sheet.

For makers, students and small teams ordering custom parts or a complete product from a factory or sourcing agent in China.

> **v0, draft.** These templates have not been tested on a completed order yet. We'll note here when they have.

## Start here

1. Copy the [spec sheet](templates/spec-sheet.md) and fill in what you know. Write `UNKNOWN` where you don't.
2. Send the same version to every supplier. Ask them to answer each line.
3. Put the replies in the [quote comparison](templates/quote-comparison.csv). Leave unknown costs as `UNKNOWN`, never as 0.
4. When the sample arrives, go through the [sample checklist](templates/sample-checklist.md).

Not sure how much detail to give? See a [filled-in example](example/spec-sheet.md).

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

## Why are two quotes for the same part so different?

Often they don't cover the same work. Check whether each one includes tooling, assembly, testing, packaging, freight, duties and rework. The [quote comparison](templates/quote-comparison.csv) gives each its own column.

## What should I agree on before paying?

- Which file revision is being made
- How the sample will be checked, and with what tool
- What happens if it fails: remake, refund, and who pays for shipping
- Who receives the payment, and what each payment is for

## When you don't need this

If an online service can quote and make your single part from an uploaded file, that may be simpler. This kit is for jobs with several processes, assembly, or details that need discussion.

## Feedback

If a factory asked you something this kit doesn't cover, [tell us here](../../issues/new/choose). Issues are public, so leave out confidential files, prices and names.

## Who maintains this

[Ruan](https://sourcewithruan.com/) helps US buyers find the right factory in China for a prototype or first batch. We help you choose a sourcing agent to run the order, then compare quotes and check the first sample with you. You can use these templates without us.

Have a real project of 1 to 30 units? [Tell us what you're building](https://sourcewithruan.com/quote?utm_source=github&utm_medium=referral&utm_campaign=rfq_kit).

## License

[CC BY 4.0](LICENSE). You can use, change and share these templates, including for commercial work. If you share them, credit "China Factory RFQ Kit by Ruan", link to this license, and note any changes. No warranty; this isn't legal advice.

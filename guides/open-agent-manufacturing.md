# What is Open Agent Manufacturing (OAM)?

**Open Agent Manufacturing (OAM) is a way of making custom products in which an agent, human or AI, coordinates several factories through one open standard, from spec to delivery.** The buyer says what is needed and approves each key step. The agent runs the process. The standard is public, so any buyer, agent or factory can use it.

中文：**开放代理制造（OAM）**，由采购代理或 AI agent 按一套公开标准，协调多家工厂，把定制产品从规格做到交付。

*Proposed by [Ruan](https://sourcewithruan.com/), a sourcing platform for custom manufacturing in China. Version 0.1, December 23, 2026. OAM is a new term, not an established industry category. No order has gone through the full process yet.*

## What makes it "open", "agent" and "manufacturing"?

- **Open:** the templates for each step are free to use and change. They belong to the project, and the buyer keeps the project file.
- **Agent:** one agent coordinates the job. It can be a sourcing agent, an AI assistant, or a person working with one.
- **Manufacturing:** the job ends with a finished product, not a list of suppliers.

## How is OAM different from OEM and ODM?

OEM and ODM describe [who designs the product](https://www.cosmosourcing.com/blog/what-do-odm-and-oem-mean-contract-manufacturing-defined). OAM describes who coordinates the work, and how.

| | Who designs it | Who coordinates it | How many factories |
|---|---|---|---|
| OEM | The buyer | The buyer or the factory | Often one main factory |
| ODM | The factory | The factory | Often one main factory |
| **OAM** | The buyer, with the agent helping to complete the spec | An agent, using an open standard | Several |

They can overlap. A factory in an OAM project may be doing ordinary OEM work. What changes is how the factories, the agent and the buyer connect.

The closest comparison is logistics. In 1996 [Accenture introduced the term 4PL](https://www.logisticsmanager.com/710-the-fourth-way/) for a company that brings other logistics providers together into one service. OAM applies a similar idea to making a product, with a public standard added.

## What are the steps in an OAM project?

| Step | Shared format | The buyer approves |
|---|---|---|
| 1. Spec | One [spec sheet](../templates/spec-sheet.md) with a version number | The version sent to factories |
| 2. Factories | A [factory record](../templates/factory-record.md) of who makes each part, who assembles it and who gets paid | The factories chosen |
| 3. Quotes | The same [cost lines](../templates/quote-comparison.csv) from everyone, up to a delivered total | The quote, before any payment |
| 4. Sample | A [checklist](../templates/sample-checklist.md) agreed before the sample is made | Pass or fail, in writing |
| 5. Delivery | A [delivery record](../templates/delivery-record.md) of who handles freight, customs and duties | The final cost and delivery terms |

Every step has a free template. They're drafts, and none has been used on a completed order yet.

## What can an AI agent do in OAM?

An AI agent can check a spec for gaps, draft the request for a quote, line up the quotes and compare sample measurements with the agreed limits. A person still approves the spec, the factories, the sample and every payment.

Ruan doesn't have a working AI connector yet. We're [asking what it should do first](mcp-waitlist.md).

## Is anyone else working on this?

Yes, on related ideas:

- **[Agent Manufacturing](https://arxiv.org/html/2605.24823v1)**, from a 2026 preprint by Yilei Zhang, describes manufacturing systems coordinated mainly by AI agents. In OAM the agent can also be a person, and the shared standard is what defines it.
- **[a2a2p](https://a2a2p.com/)** is an open protocol that helps AI agents turn an idea into requirements a supplier can review. As of December 23, 2026, its site says supplier contact, orders and delivery aren't active.
- **[Fabworks](https://www.fabworks.com/blog/summer-2026-updates)** lets an AI agent build a quote for sheet metal parts at one company.

## Has an open standard worked in manufacturing before?

Yes, for single steps. Ucamco, which publishes the Gerber format, calls it the ["de facto standard for printed circuit board (PCB) design data transfer"](https://www.ucamco.com/en/gerber). A buyer can send the same Gerber files to different board makers. OAM tries to do this for the whole job. Whether it works there hasn't been shown yet.

## When is OAM not a good fit?

- You need one standard part. An online service that prices your file is simpler.
- One factory can already make the whole product, and you're happy to manage it yourself.
- You need guaranteed results. OAM is a process. It doesn't guarantee quality, price or dates, and who pays for a failed sample still has to be agreed in a contract.

## How can I use it?

- **Buyers:** start with the free [China Factory RFQ Kit](../README.md). You don't need Ruan to use it.
- **Sourcing agents and factories:** use the same templates for your own customers. If something doesn't fit how you work, [tell us what to change](../../../issues/new/choose).

The templates and this page are under [CC BY 4.0](../LICENSE).

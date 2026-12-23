# What is standardized sourcing?

**Standardized sourcing is a way for buyers, sourcing agents and factories to work together through one shared process.** Finding a factory, specs, quotes, sample approval and delivery each follow a set format, so everyone works from the same information. The format belongs to the project, not to one agent or factory.

*This definition is proposed by [Ruan](https://sourcewithruan.com/), a sourcing platform for custom manufacturing in China. Version 0.1, December 23, 2026. It is our proposal, not an industry standard, and no order has gone through the full process yet.*

## What problem does it solve?

Custom products usually pass through several hands: a buyer, an agent, one or more factories and a shipper. Each may describe the job in its own way. Three problems follow:

- **Quotes don't match.** Suppliers fill gaps in a brief with their own assumptions, so [prices for the same brief can't be compared directly](https://www.newbuyingagent.com/resources/chinese-oem-why-five-quotes-for-the-same-brief-are-not-comparable), as one sourcing company explains.
- **Details get lost between companies.** On a 500-unit lamp run, a drawing reached a subcontractor [without one spacing label](https://www.simonberens.com/p/lessons-learned-shipping-500-units). The gap came out 0.5 mm too wide and some knobs scraped.
- **Changing partners means starting again.** If the project lives in one agent's chat history, the next agent has to rebuild it.

## What does the process standardize?

| Stage | Shared format | Done when |
|---|---|---|
| 1. Finding a factory | A record of who makes each part, who assembles it and who gets paid | Every process has a named company |
| 2. Specs | One [spec sheet](../templates/spec-sheet.md) with a version number | Suppliers have answered every line |
| 3. Quotes | The same [cost lines](../templates/quote-comparison.csv) from every supplier, up to a delivered total | Every missing cost is marked, not left blank |
| 4. Sample approval | A [checklist](../templates/sample-checklist.md) agreed before the sample is made | The buyer accepts or rejects it in writing |
| 5. Delivery | A record of who handles freight, customs and duties | Each task has a named company and a cost |

Stages 2 to 4 have free templates. Stages 1 and 5 don't have one yet.

## How is it different from other ways to source?

| | What it is | Who holds the project information |
|---|---|---|
| Sourcing agent | A person or company that finds and manages suppliers for you | Often the agent |
| Online manufacturing platform, such as [Xometry](https://www.xometry.com/how-xometry-works/) or [Fictiv](https://www.fictiv.com/why-choose-fictiv/resilient-supply-chain) | One company quotes the job and manages production through its own supplier network | The platform |
| [Strategic sourcing](https://www.techtarget.com/searcherp/definition/strategic-sourcing) | A way for an organization to plan and consolidate its purchasing | The buying organization |
| **Standardized sourcing** | A shared process that different agents and factories can follow | The project file, which the buyer keeps |

These can overlap. An agent can use standardized sourcing, and it doesn't replace the agent's work. Someone still has to find the factory, talk to it and solve problems.

## Has this worked in other parts of trade?

Shared formats are already normal for single steps:

- **Circuit boards:** Gerber files are the ["de facto standard for printed circuit board (PCB) design data transfer"](https://www.ucamco.com/en/gerber), according to Ucamco, which publishes the format. A buyer can send the same files to different board makers.
- **Delivery terms:** the [Incoterms rules](https://iccwbo.org/business-solutions/incoterms-rules/), first published in 1936, set out which costs and risks belong to the buyer and which to the seller.

Standardized sourcing applies the same idea to the whole job, from finding a factory to delivery. Whether it works as well there hasn't been shown yet.

## What does it look like on a real product?

We filled in the spec sheet for [16nx, an open-source MIDI controller](../example/16nx-spec-sheet.md). The public files we read cover the circuit board in detail, but don't state the panel material, panel thickness, screw length or spacer height. With a shared sheet, those gaps are visible before anyone quotes. This is a worked example, not an order.

## What doesn't it do?

- It doesn't guarantee quality, price or delivery dates.
- It doesn't replace a contract. Who pays for a failed sample still has to be agreed in writing.
- It adds little if you're buying one standard part that a website can price from a file.

## How can I use it?

Start with the free [China Factory RFQ Kit](../README.md). Send every supplier the same spec sheet, ask for the same cost lines, and agree on the sample checklist before you pay. You don't need Ruan to do this.

Agents and factories can use the templates too. If a format doesn't fit how you work, [tell us what to change](../../../issues/new/choose).

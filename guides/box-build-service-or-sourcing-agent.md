# Box build service or sourcing agent: which one for 10 to 30 units of an electronics product?

**Short answer:** start with a box build service, such as PCBWay or Elecrow, if one company can make the board and the case and your files are complete. Consider a sourcing agent if the product needs several factories, or if someone has to settle open questions between them. For 10 units, ask for both quotes on the same spec sheet, because neither PCBWay nor Elecrow states a minimum or a price for this on the pages we read.

*Written by [Ruan](https://sourcewithruan.com/), which helps buyers choose sourcing agents, so we have an interest in one of these options. No company here paid to be listed, and we haven't tested their services. Sources checked December 23, 2026.*

## How do the two compare?

| | Box build service | Sourcing agent |
|---|---|---|
| What it is | One company makes or buys the parts and assembles the product | A person or company that finds factories and follows the order for you |
| Good fit | Board, case and assembly at one company | Several processes at several factories |
| You need to have | Complete files and assembly instructions | A clear spec sheet, even if some lines are still open |
| How you pay | A quote for the job | A service fee, a margin inside the unit price, or both |
| Main question to ask | What won't you do, and who does it instead? | Who checks that the parts fit together, and who pays if they don't? |

## Which services say they build the whole product?

| Company | What its page says | Not stated on the page we read |
|---|---|---|
| [PCBWay](https://www.pcbway.com/oem/electronics-manufacturing.html) | Enclosures, final assembly and functional testing. [Orders start on the PCB quote page](https://www.pcbway.com/helpcenter/placingorders/How_to_Place_an_OEM_Order_.html) with "Box Build Assembly" set to Yes, then a manual quote | Minimum for box build, who pays if a finished unit fails |
| [Elecrow](https://www.elecrow.com/box-build-and-final-assembly-service.html) | Enclosures, wiring, functional testing and loading firmware. Quote on request | Minimum quantity, who pays if a finished unit fails |
| [JLCPCB](https://jlcpcb.com/pcb-assembly) | Assembled boards, from 2 pieces | Box build or enclosures. Treat it as a board supplier unless they tell you otherwise |

On quantity, PCBWay advertises new-product services with "no limits on quantity", but gives no figure for box build. Ask before you plan around 10 units.

PCBWay asks for the board files, parts list, placement file, enclosure files and assembly instructions. The last one is easy to miss. When we [filled in a spec sheet for the open-source 16nx controller](../example/16nx-spec-sheet.md), its board files were detailed, but there was no assembly drawing for the finished unit.

## What do sourcing agents in China charge?

These are the companies' own published prices, not an independent survey:

| Company | Published fee | On a $2,000 order |
|---|---|---|
| [TinySourcing](https://tinysourcing.com/pricing) | 8% under $5,000, falling to 3% from $100,000 | $160 |
| [Select Trade](https://www.gzstrade.com/pricing/) | 5% of order value. A sourcing request has a $50 minimum, credited to the order | $100 |
| [JingSourcing](https://jingsourcing.com/pricing/) | 5%, minimum $100, if you bring your own supplier. If they find the supplier, the fee is $0 and costs are in the unit price | $100, or inside the price |
| [Kuai Sourcing](https://kuaisourcing.com/en/pricing/) | $19 per order for 1 to 100 units | $19 |

Two things to notice:

- **A $0 fee doesn't mean the work is free.** Ask whether the agent earns anything from the factory or the unit price, and get the answer in writing.
- **$19 to $160 won't buy much engineering time.** That's our reading, not something these companies say. None of the four pricing pages mentions electronics, assembly or engineering. If the board, case and cables have to fit together, ask who checks that and whether it costs extra.

## What can go wrong with 10 units?

In 2021, CNX Software [had 10 open-source boards made through NextPCB](https://www.cnx-software.com/2021/12/24/manufacturing-xassette-asterisk-open-source-hardware-board/). NextPCB covered the cost. The quote was $419.94 before shipping, about $42 a board, with no case. Even for a bare board:

- the order was held because drill data was missing
- the wrong process option had been selected
- some solder pads were too small, so capacitors fell off during soldering

The manufacturer caught the first two before production. A finished product adds a case, cables, screws and a final test, so there's more to settle in advance.

## How do I decide?

1. **Count the companies.** If one company can make every custom part, ask a box build service first.
2. **Count your unknowns.** Fill in the [spec sheet](../templates/spec-sheet.md). If material, fit or testing is still `UNKNOWN`, choose someone who will discuss it, not only price a file.
3. **Ask both for the same thing.** Same files, quantity, tests and delivery address. Put the answers in the [quote comparison](../templates/quote-comparison.csv).
4. **Ask who owns a failure.** If every part is within spec but the product doesn't work, who fixes it, and who pays for shipping?
5. **Compare the delivered total.** Include duties, freight and any agent fee.

## When is neither one right?

- **You only need bare or assembled boards.** Order them online from a board supplier.
- **You need 10 units in two weeks.** Try a local shop, or assemble them yourself.
- **The design still changes every week.** Finish one working prototype first.

---

Part of the [China Factory RFQ Kit](../README.md). Something wrong or out of date? [Tell us](../../../issues/new/choose).

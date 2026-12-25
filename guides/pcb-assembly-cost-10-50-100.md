# PCB assembly cost at 10, 50 and 100 boards: one controller board at JLCPCB prices

*Published by [Ruan](https://sourcewithruan.com/), which helps buyers source custom products. Prices were read on December 23, 2026, and the totals are our calculation. No supplier has quoted this job, and nothing has been ordered.*

**Short answer:** At JLCPCB's published prices, one open-source music controller board with its 115 machine-placed parts is calculated at **$15.44 at 10 boards, $9.46 at 50 and $8.40 at 100**. A quote will be higher, because JLCPCB charges minimum quantities and spare parts. The controls and jacks are not included. The buyer orders them separately, for $32 to $35 per board, and solders them by hand. With them, the total is about **$50, $43 and $41**, before freight, import duty and labor.

## 1. Cost per board

| Cost per board | 10 boards | 50 boards | 100 boards |
|---|---|---|---|
| Bare circuit board | $3.30 | $2.56 | $2.40 |
| Assembly fees | $7.03 | $2.45 | $1.92 |
| Machine-placed parts, 115 | $5.10 | $4.45 | $4.08 |
| **Assembled board** | **$15.44** | **$9.46** | **$8.40** |
| Hand-soldered parts, 35 | $34.55 | $33.49 | $32.33 |
| **Board and all parts** | **$49.99** | **$42.95** | **$40.72** |
| **Board and all parts, full quantity** | **$500** | **$2,147** | **$4,072** |

Between 10 and 100 boards, the assembled board becomes 46% cheaper. The cost with all parts falls by only 19%, because the hand-soldered parts have almost no quantity discount.

**Example product:** [16nx](https://github.com/16n-faderbank/16nx), a MIDI controller (a control surface for music equipment) with 16 sliding controls called faders. The board has 2 layers and measures 248.92 × 120.65 mm. It was designed by Tom Armitage and is based on the 16n by Brian Crabtree, Tom Armitage, Brendon Cassidy and Sean Hellfritsch. The hardware is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Ruan is not affiliated with the project.

**Scope:** JLCPCB makes the board and solders the small parts by machine. The buyer purchases the faders, jacks and switch and solders them by hand, as the project intends.

## 2. Assembly fees per order

Fees are from [JLCPCB's price table](https://jlcpcb.com/help/article/pcb-assembly-price), updated October 22, 2026. Economic and Standard are its two service levels. [Economic covers 2 to 50 boards](https://jlcpcb.com/capabilities/pcb-assembly-capabilities) for a green 1.6 mm board such as this one, and 30 for most other colors and thicknesses. The column for 100 boards therefore uses Standard. A stencil is the metal sheet used to print solder paste onto the board.

| Fee | 10, Economic | 50, Economic | 100, Standard |
|---|---|---|---|
| Setup | $8.18 | $8.18 | $25.56 |
| Stencil | $1.53 | $1.53 | $8.21 |
| Part loading, per part number | $33.77 | $33.77 | $35.19 |
| Machine soldering, 388 joints per board | $6.21 | $31.04 | $62.08 |
| Hand soldering of the USB socket, 4 joints per board | $4.24 | $6.86 | $10.14 |
| X-ray inspection, 1 part per board | $16.40 | $41.00 | $49.00 |
| Packing | $0 | $0 | $1.40 |
| **Total per order** | **$70.32** | **$122.38** | **$191.58** |

**Part loading** is the largest fee at 10 boards. On Economic, JLCPCB charges $3.07 for each Extended part number, meaning a part that is not kept loaded on its machines. This board uses 14 Extended part numbers. Three of them (C1557, C25118 and C25908) are marked Promotional Extended in the [parts search](https://jlcpcb.com/parts/componentSearch?searchTxt=C25118) and are exempt, which leaves 11. Some JLCPCB pages call this class Preferred Extended. On Standard, all 23 part numbers cost $1.53 each.

## 3. Cost drivers

| Driver | 10 boards | 100 boards |
|---|---|---|
| Setup, stencil and part loading, shared by the order | $4.35 per board | $0.69 per board |
| Bare board, soldering, X-ray and packing | $5.98 per board | $3.63 per board |
| Faders | $24.80 per board | $23.20 per board |

The faders account for half of the total at 10 boards and 57% at 100. A fader that costs $0.50 less would save $8.00 per board, which is more than all assembly fees at 10 boards ($7.03).

## 4. Hand-soldered parts

| Part, quantity per board | Unit price at 10 / 50 / 100 boards | Source |
|---|---|---|
| Fader, Alps RS6011SP6003, 16 | $1.55 / $1.51 / $1.45 | [OnlineComponents.com](https://www.onlinecomponents.com/en/productdetail/alps-electric/rs6011sp6003-43543684.html), price dated December 8, 2026 |
| 3.5 mm mono jack, Thonkiconn, 16 | $0.37 / $0.36 / $0.34 | [Thonk](https://www.thonk.co.uk/shop/thonkiconn/), converted at $1.2762 per pound ([ECB rates](https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml), December 23, 2026) |
| 3.5 mm jack, Schurter 4832.2330, 2 | $1.56 / $1.45 / $1.45 | [Sager](https://www.sager.com/product/48322330-schurter/828038) |
| Switch, E-Switch EG2211, 1 | $0.71 / $0.71 / $0.71 | [Findchips](https://www.findchips.com/search/EG2211), Heilind Americas |

**Duty on the faders:** The distributor states that a 46.7% tariff may be added for delivery to the United States. This would add $11.58 per board at 10 boards and $10.83 at 100. Confirm the final price before ordering.

**Price range of the faders:** [Findchips](https://www.findchips.com/search/RS6011SP6003) lists other offers for the same part, and the list changes between page loads. On December 23, 2026, one offer was $0.87 with 4 in stock. Another, with 1,554 in stock, was $4.51 each for 160 faders (10 boards) and $2.16 each from 900 pieces.

## 5. Availability on December 23, 2026

| Part | Finding |
|---|---|
| Push button, [Panasonic EVQP2V02M](https://jlcpcb.com/partdetail/C79162) | No stock at JLCPCB or LCSC. A substitute or a pre-order is needed. The table uses its listed price |
| Faders | 1,554 in stock at the distributor. An order of 100 boards needs 1,600 |
| 1 µF capacitor, [C52923](https://jlcpcb.com/partdetail/C52923) | The project's parts list says X7R (a temperature rating). JLCPCB lists the part as X5R. The designer should confirm that it is acceptable |

Check stock before payment. One missing part can hold the complete order.

## 6. Costs not included

| Item | Published information |
|---|---|
| Freight | JLCPCB's quote page estimated $37.05, $69.56 and $121.69 to the US for the bare boards alone, by UPS Express Saver (DDP). Assembled boards weigh more |
| US import duty | JLCPCB [collects 35% in advance](https://jlcpcb.com/help/article/us-tariff-policy-faq) on US orders of boards and assembled boards shipped DDP (delivered duty paid). It states that it does not refund or charge the difference from the actual duty. The quote page does not say whether its freight estimate includes this charge |
| Hand soldering by the supplier | At the published rate, about $2.40 to $2.62 per board for the remaining 160 joints, if the supplier can obtain the parts |
| Panels | No public price found at this size and quantity. Upload the drawings for a quote |
| Screws and spacers | Standard M2.5 parts with public prices. Not calculated, because the project files do not state the lengths |
| Firmware loading and power-on test | JLCPCB [lists](https://jlcpcb.com/help/article/jlcpcb-supported-personalized-services) engineering fees of $7.86 for loading and $15.70 for testing, plus $7.86 per hour for each. Both are for Standard orders only and need its approval |
| Spare parts, rejected boards and the buyer's own time | Not estimated |

These totals cover the board and its parts, not a finished product. For companies that deliver finished units, see [electronics box build suppliers](box-build-suppliers-10-100-units.md).

## 7. Comparison with a second supplier

| Bare board and assembly, per board | 10 boards | 50 boards | 100 boards |
|---|---|---|---|
| JLCPCB, calculated from its fee table | $10.33 | $5.01 | $4.32 |
| PCBWay, from its online calculators | $28.88 | $11.25 | $7.73 |

PCBWay's figures come from its public [board](https://www.pcbway.com/orderonline.aspx?Layersquote=2&Thicknessquote=1.6&num=10&x=248.92&y=120.65) and [assembly](https://www.pcbway.com/quotesmt.aspx?txtBoardNumq1=10&txtICNumq1=23&txtSMTPadsNumq1=115) calculators and exclude components. The rows are not equivalent. The JLCPCB figures include X-ray inspection and the hand soldering of the USB socket, and these fields were left blank in the PCBWay calculator. The board material and surface finish also differ, and both suppliers review the files before confirming a price.

## 8. Calculation for another board

1. **Count part numbers and joints.** One joint is one soldered pad. In the board design software, count surface-mount pads (machine) and through-hole pads (hand) separately. Count only the parts that the supplier solders. Leave out parts that the buyer solders and parts marked DNP (not fitted).
2. **Look up each part** in the [JLCPCB parts library](https://jlcpcb.com/parts). Record its class, stock and price at the full order quantity.
3. **Select the service level.** Economic accepts parts on one side only, up to 50 boards for common options and 30 for others. Other orders need Standard, with a board of at least 70 × 70 mm.
4. **Calculate the fixed cost per order.** Add $3.58 at either level if any joint is soldered by hand.
   - Economic: $8.18 + $1.53 + $3.07 for each Extended part number that is not exempt.
   - Standard, parts on one side: $25.56 + $8.21 + $1.53 for every part number placed by machine + $0.50 + $0.00003 per cm² of board area in the order for packing.
5. **Calculate the variable cost per board.**
   - Bare board: the order price on the [quote page](https://cart.jlcpcb.com/quote) divided by the quantity.
   - All parts, including those that the buyer solders.
   - $0.0016 per machine-soldered joint and $0.0164 per hand-soldered joint. On Standard bulk orders, machine soldering costs at least $0.48 per board.
   - X-ray, for each part with hidden joints such as a BGA or QFN package: $1.64 for 1 to 10 pieces in the order, $0.82 for 11 to 50, and $0.49 for 51 to 200.
6. **Calculate the total cost per board.** Fixed cost ÷ quantity + variable cost.
7. **Compare the result with a quote.** Upload the Gerber files (board layers), the parts list (BOM) and the placement file (CPL, part positions). Ask about each line that differs.

## 9. Method and limits

- **Data:** The 27 priced parts, with quantities, prices and links, are in [this CSV file](pcb-assembly-cost-lines.csv). It is adapted from the [16nx parts list](https://github.com/16n-faderbank/16nx/blob/main/16nx-bom.csv) by Tom Armitage. Prices, part classes, sources and dates were added, and the board reference numbers were removed. The CSV file is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Bare board:** Read from JLCPCB's public [quote page](https://cart.jlcpcb.com/quote?orderType=1&stencilLayer=2&stencilWidth=248.92&stencilLength=120.65&stencilCounts=10) for a green board with leaded HASL (a solder coating), which Economic accepts. Lead-free HASL adds $0.20 to $0.25 per board. ENIG (a gold coating) adds $2.35 per board at 10 boards and $0.87 at 100.
- **Parts:** The calculation counts only the parts on the boards. JLCPCB charges [minimum quantities and spare parts](https://jlcpcb.com/help/article/pcb-assembly-faqs-part-2) for most machine-placed parts, so the quoted amount will be higher.
- **X-ray:** Calculated for the main processor only. JLCPCB requires X-ray for leadless packages, and the memory chip is also leadless. By the price table, inspecting both would add $0 at 10 boards, $8.00 at 50 and $49.00 at 100 per order, because the price per piece falls with quantity. The assembled board would then cost $8.89 at 100.
- **Fixture:** Not included. In the design file, the USB socket extends about 1 mm past the board edge, and JLCPCB lists [parts that extend past the edge](https://jlcpcb.com/help/article/pcb-assembly-fixtures) as a reason for a fixture on Standard orders. The fee of $41.04 would add $0.41 per board at 100.
- **Edge rails:** JLCPCB lists edge rails and fiducials (alignment marks) as necessary for Standard. Their effect on the price at 100 boards is not included.
- **Large size fee:** Not included. JLCPCB charges $57.46 when the board area is above 650 cm². One board here is 300 cm². The price table does not say whether the limit applies to one board or to the complete order.
- **Joint count:** Counted from the pads in the project's board file. A supplier may count differently.
- **Source conflict:** JLCPCB's [FAQ](https://jlcpcb.com/help/article/pcb-assembly-faqs), updated September 9, 2026, lists slightly different fees, such as $8.00 for setup. This page uses the price table, which is newer. The FAQ also implies a limit of 30 boards for Economic, while the capabilities page gives 50. On Standard, 50 boards would cost about $0.53 more per board.
- **Rounding:** Totals are calculated before rounding, so a column can differ from its total by $0.01.
- **Validity:** Component prices and stock change daily.

To report an error, open a [public issue](https://github.com/sourcewithruan/china-factory-rfq-kit/issues). A GitHub account is required.

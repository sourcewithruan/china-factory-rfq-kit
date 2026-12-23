# What does a Chinese factory need before it can quote?

*Chapter 2 of "Ordering from a Chinese factory yourself, for the first time". Written by [Ruan](https://sourcewithruan.com/). We haven't sent this example to a factory yet. Where we rely on someone else's experience, we link to it.*

**Short answer:** A factory needs three things to quote: files that show the shape, a written spec for what files can't show (quantity, material, finish, assembly and testing), and a list of what you haven't decided. A photo and "how much for 10?" isn't enough.

Imagine a friend texts you: "How much to paint my room?" You can't answer. How big is it? How many coats? Who's buying the paint? You'd either ask ten questions or say a random number.

A factory that gets "How much for 10 of these?" with a photo is in the same spot. So before you write to anyone, get three things ready:

1. **Files** that show the shape
2. **Words** for everything the files can't show
3. **A list of what you don't know yet**

Most people send the first and forget the other two. Let's do all three with a real product: [16nx](https://github.com/16n-faderbank/16nx), an open-source music controller with 16 sliders, one circuit board and two flat panels. Say we want 10.

## Step 1: Which files do I send?

It depends on how the part is made.

| Part | Send | Why |
|---|---|---|
| Circuit board with parts soldered on | Gerber files, a parts list (BOM) and a placement file | The board, what goes on it, and where. [JLCPCB asks for these three](https://jlcpcb.com/help/article/pcb-assembly-faqs), and [PCBWay's list](https://www.pcbway.com/assembly-file-requirements.html) is much the same |
| Machined part (CNC) | A 3D file such as STEP, plus a drawing if it has threads or tight tolerances | [The 3D file runs the machine, and the drawing says what the 3D file can't](https://www.hubs.com/knowledge-base/how-prepare-technical-drawing-cnc-machining/) |
| Flat panel, laser cut | A 2D file such as DXF | It's only an outline and holes |
| The finished product | A photo or drawing with every part labeled | Otherwise nobody knows how it goes together |

16nx is in good shape here. Its public release has all three board files, and the panels have DXF files. We found no drawing of the finished unit, so we'd have to make one. A clear photo with arrows is a good start.

**Before you send anything:** put a version in every file name, such as `panel-top_v1.dxf`. If you send a fix later, call it v2. Otherwise one shop may quote the old file and another the new one.

## Step 2: What can't the files show?

A DXF of a panel is a set of lines. It doesn't say whether the panel is acrylic or aluminum. That's what happened when we went through the 16nx files: the outline and holes were there, but we couldn't find the panel material or thickness.

Go through your product and answer these in words:

- **What is it made of, and how thick?** "3 mm black acrylic", not "black plastic".
- **What should the surface look like?** Glossy or matte? Any printing?
- **Which sizes really matter?** Pick the few that decide whether it fits. For 16nx, the holes in the panel have to line up with the jacks on the board. If the size applies after painting or coating, say so.
- **What does "finished" mean?** Loose parts, or assembled with firmware loaded?
- **How will you know it works?** For 16nx: plug in USB, move all 16 sliders from end to end, and check that each one sends its full range.
- **How many?** Give the number you want now, and a bigger one if it's realistic: "10 now, maybe 100 later. Please quote both."

Small gaps turn into real problems. Simon Berens made 500 lamps in China and [wrote down what went wrong](https://www.simonberens.com/p/lessons-learned-shipping-500-units). He had given the total cable length, but not how much should stick out of the base. Some lamps were built with too much wire left inside.

**Don't make everything tight.** If you mark every size as critical, you may pay for precision you don't need. If you don't mention tolerance at all, the shop will use its own standard, so ask what that is.

## Step 3: What if I don't know the answer?

That's normal, and you can still ask for a quote. What causes trouble is an unknown you don't mention, because each shop fills it in differently.

For each unknown, choose one:

| Choose | Write | 16nx example |
|---|---|---|
| **Suggest a starting point** | "Please quote X first" | Panel material isn't stated, so: "Please quote 3 mm black acrylic first" |
| **Ask them to recommend** | "Please recommend, and tell us why" | Screw length isn't listed, so: "M2.5 screws. Please recommend the length" |
| **Ask what they can do** | "What can you normally hold?" | Panel tolerance isn't stated, so: "Please tell us your normal tolerance" |

If you leave the panel open, shop A may quote acrylic and shop B aluminum. B looks expensive, but you're comparing two different products.

## Step 4: What do I actually send?

A short message, with the files and one spec sheet attached. Here's one you can change:

> Hello, I'd like a quote for a small desktop music controller. It has one circuit board and two flat panels, assembled and tested.
>
> - Quantity: 10 now, maybe 100 later. Please quote both.
> - Files: attached, version 1. The spec sheet lists material, assembly and tests.
> - Not decided yet: panel material and screw length. Please quote 3 mm black acrylic first, and recommend a screw length.
> - Delivery: USA.
>
> Could you tell me:
> 1. Which steps do you do yourself, and which go to another factory?
> 2. What isn't included in your price?
> 3. What would you change to make this easier to produce?

> 您好，我想询价一款小型桌面音乐控制器，包含一块线路板和两块平面面板，需要组装并测试。
>
> - 数量：本次 10 台，后续可能 100 台，请分别报价。
> - 文件：见附件，版本 1。材料、装配和测试要求见规格单。
> - 尚未确定：面板材料和螺丝长度。请先按 3 mm 黑色亚克力报价，并推荐螺丝长度。
> - 收货地：美国。
>
> 请问：
> 1. 哪些工序由贵厂自己完成，哪些外发？
> 2. 报价不包含哪些内容？
> 3. 为便于生产，您建议修改哪里？

Use the free [spec sheet](../templates/spec-sheet.md) for the details. It's in English and Chinese, with a column for the factory to answer each line. You can also see [the whole sheet filled in for 16nx](../example/16nx-spec-sheet.md).

**Read the reply for questions, not only the price.** A shop that asks about your screw length has opened your files. If a price comes back with no questions and your list still has gaps, ask what they assumed.

## Try it: the ten-minute test

Give your files and spec sheet to a friend who has never seen the product. Don't explain anything. Ask them to tell you:

1. What is it made of?
2. How many do you want?
3. How would you check that one works?

Wherever they guess, a factory would have to guess too. Fix those lines, change the version number, and you're ready to ask for a quote.

**Next:** [Chapter 3: How do I find a factory and check it's real?](03-find-and-check-a-factory.md)

*Sources checked December 23, 2026. Something wrong or missing? [Tell us](../../../issues/new/choose).*

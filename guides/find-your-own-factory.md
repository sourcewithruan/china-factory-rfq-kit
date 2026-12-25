# How to find your own factory in China: a step-by-step guide for 1 to 30 custom pieces

*A free guide for people making their first 1 to 30 pieces. Take it one step at a time. You can do this.*

If you've never ordered from a factory, the whole thing can look like a closed world. People throw around words like MOQ (the smallest order a shop will take) and FOB (we'll get to that one), every website shows the same shiny workshop, and nobody tells you what happens between "hello" and a box at your door.

There's an order to it, and you only need to answer one question at a time.

This guide walks through all of it. Most steps have something small to do and a way to tell when you're done. Where a message helps, there's one to copy, in English and Chinese.

**Before we start, three things to know about us.** This guide is by [Ruan](https://sourcewithruan.com/), a standardized sourcing platform for custom manufacturing in China. We help buyers choose sourcing agents, and on some projects we may do that work ourselves, so we have an interest when we talk about hiring one. We haven't completed an order yet, so wherever we can, we link to someone who has done it. The rest is our own suggestion. And the bilingual messages are our own drafts, not yet tested on a real factory.

---

## Part 1. See the whole picture

### Step 0. Meet the people

Seven kinds of people may touch your product:

- **You, the buyer.** You decide what gets made and what counts as good.
- **The factory.** It makes one thing well: circuit boards, or bent metal, or molded plastic. Few make everything.
- **The trading company.** It sells products other people make. It may accept a small order that a factory won't.
- **The sourcing agent.** Should work for you: finds factories, compares quotes, follows the order.
- **The inspector.** Checks the goods before they leave, and writes down what they found.
- **The freight forwarder.** Books the plane, ship or courier.
- **The customs broker.** Files the import papers in your country.

On a small order, one person may do three of these jobs. That's fine. What matters is knowing who's doing each one.

Your product moves along one line:

**idea → spec → factories → first message → checks → quotes → prototype → order → inspection → shipping → customs → your door**

When you feel lost, find your place on that line and ask what the next word needs.

**Do this (5 minutes).** Finish this sentence:

> I want ___ pieces of ___, delivered to ___ by ___, and I can spend ___ in total.

**You're done when** there are no blanks. A guess is fine. You'll correct it as you learn.

### Step 1. Check that this is the right road

Sometimes the best factory is no factory in China at all, and it's cheaper to find out today.

- **Need it within three weeks?** Try a local shop first.
- **It's one standard part?** Upload the file to an online service that quotes from it.
- **The design changes every week?** Finish one that works first. An ugly one counts.
- **Losing the prototype money would really hurt?** Wait a little. First prototypes often need a second round.

Price can still make the trip worthwhile. In 2022, TinyPilot's founder [ordered the same metal case in both countries](https://mtlynch.io/retrospectives/2022/11/). The US shop charged $857 and took 20 days. The Chinese vendor charged $139 and took 31. That's one part, some years ago, so treat it as a story.

[Some guides](https://www.salehoo.com/learn/how-to-find-manufacturers-in-china) tell people who want about 50 pieces to look elsewhere, and many ordinary factories will say no. Prototype shops are set up for exactly this: [PCBWay will machine a single part](https://www.pcbway.com/rapid-prototyping/cnc-faq.html), and [JLCPCB assembles from two boards](https://jlcpcb.com/solutions/pcb-prototype-assembly).

**You're done when** you can say in one sentence why you're not simply using a local shop.

### Step 2. Pick a way of making it that suits ten

A good choice here can save you real money before you've written to anyone.

Every process has a cost to get started and a cost per piece. At ten pieces, the starting cost is nearly everything. So choose processes that are cheap to start:

- **3D printing.** No tooling. Good for finding mistakes. Our rule of thumb is one to ten pieces, or a few dozen if they're small.
- **CNC machining.** Cut from solid metal or plastic. No tooling, higher price per piece.
- **Laser cutting and bending.** Flat sheets, cut and folded. Often the cheapest way to a tidy case.
- **Silicone mold, or "vacuum casting".** Good for tens of plastic parts. One shop publishes [20 to 25 parts per mold, and 10 to 12 if they're clear or complex](https://waykenrm.com/technologies/urethane-vacuum-casting/), and [one product founder's estimate](https://www.youtube.com/watch?v=3l6dvWVpHlk) is 15 to 50, so ask yours for a number. The parts are cast in a resin that imitates the final plastic, so ask how it handles heat and wear too.
- **Aluminum or steel mold.** For hundreds and thousands. At Protolabs, a US company, molds [start at $1,495](https://www.protolabs.com/services/injection-molding/).

Try to design the mold away. Could the case be two flat panels and some spacers? Could it be a box somebody already sells, with your holes cut in it?

**Do this (20 minutes).** List every part. Next to each, write one: *off the shelf*, *cut or machined*, *printed*, *silicone mold*, *metal mold*. Then try to change every "metal mold" to something else.

**Copy this when you start talking to shops:**

> We need 10 pieces now. Which process would you use at this quantity, and at what quantity would you change it?
>
> 本次需要 10 件。这个数量贵司建议用什么工艺？到多少件时建议换工艺？

**You're done when** every part has a process next to it, and you know which one is the hardest. That's the one you'll search for in Step 5.

---

## Part 2. Get ready

### Step 3. Write it down so a stranger could make it

Picture texting a friend: "How much to paint my room?" They can't answer. How big is it? How many coats? Who buys the paint?

A factory that gets a photo and "how much for 10?" is in the same spot. It can ask you ten questions, or it can guess.

A good request has three parts:

1. **Files** that show the shape. STEP for solid parts, DXF for flat ones, and Gerber, parts list and placement file for circuit boards. Most design programs can export these.
2. **Words** for what files can't show. Material, thickness, color, finish, quantity, how it's assembled, how you'll test it.
3. **A list of what you haven't decided.** This part is easy to forget.

**Only have a sketch or a rough model?** Start there. Take a clear photo of it and label every part with an arrow. Write the sizes on, measured from the model if you have one. If it needs a proper 3D file, a freelance designer can draw it. Ask for the editable file as well as the STEP file, so you're never stuck.

**Which sizes matter?** Pick the three to five that decide whether it fits. Mark those on a PDF drawing and give each one a limit, like 40.0 ± 0.1 mm. Mark any screw threads too, because the 3D file often won't show them. For everything else, ask the shop to write down its standard tolerance (how far off a size may be). If you mark everything as critical, you may pay for precision you don't need.

**What happens when a detail goes missing?** Simon Berens [had 500 lamps made](https://www.simonberens.com/p/lessons-learned-shipping-500-units) and wrote it all down, generously. He gave the total cable length but not how much should stick out of the base, so some lamps were built with too much wire left inside. On another part, the drawing the supplier received was missing one spacing label. The factory had to remake 1,000 knobs.

**Do this (an hour).** Fill in our free [spec sheet](https://github.com/sourcewithruan/china-factory-rfq-kit/blob/main/templates/spec-sheet.md). Put a version number on it. For anything undecided, write UNKNOWN, then say what you'd like the factory to do about it:

- "Please quote 3 mm black acrylic first."
- "Please recommend a screw length, and tell us why."
- "What tolerance do you normally hold?"

**You're done when** a friend who's never seen your product can read the sheet and tell you what it's made of, how many you want, and how you'd check that one works. Wherever they guess, a factory would have to guess too.

### Step 4. Give yourself a real budget and a real calendar

The unit price is only one line. Write down all of them, even the ones you can't fill in yet:

- prototype, and a second round of it
- setup or tooling
- parts and assembly
- inspection
- freight and insurance
- duty and customs handling
- a reserve for fixing something

Missing a number? Write UNKNOWN, never 0. A zero looks like good news. For the duty line, read Step 14 now. The bill comes late, but the answer belongs in this budget.

**On time,** plan around Lunar New Year. The official holiday in 2027 is [February 5 to 13](https://www.gov.cn/zhengce/zhengceku/202611/content_7085102.htm), but plan for more. One fulfillment company tells its customers to expect factories to close for [about two weeks](https://www.shipbob.com/blog/chinese-new-year-shutdown/), and catching up takes longer. TinyPilot's founder has seen vendors unavailable for [up to four weeks](https://mtlynch.io/retrospectives/2023/02/). If your first order would have to be rushed to beat the holiday, use the time to finish the spec and order after it.

Then add some room. In a study of Kickstarter technology projects from 2013 to 2015, [no more than about a third were delivered on time](https://www.cambridge.org/core/journals/design-science/article/identifying-challenges-in-crowdfunded-product-development-a-review-of-kickstarter-projects/F2659234936B8349EAF5AFCFBA2199E8).

**Copy this:**

> Please tell us the last day to order before Chinese New Year, and the date work restarts.
>
> 请告知春节前最晚下单日期，以及节后复工日期。

**You're done when** you know the most you're willing to spend in total, every line has a number or UNKNOWN, and your date has some slack in it.

---

## Part 3. Find them

### Step 5. Make a list of ten

It's natural to search for the name of your product. Search for your **hardest process** instead. Not "MIDI controller factory", but "PCB assembly small batch". The shop that can do your hardest part may well know someone for the easy ones.

**Where to look:**

- **Alibaba, Made-in-China, Global Sources.** Made for buyers abroad, in English. Fast for a first list. Many sellers are trading companies.
- **Prototype services** with public prices. Even if you don't use them, they tell you what normal costs.
- **1688.** The wholesale site Chinese buyers use. It's in Chinese and set up for domestic orders, so use it to get a feel for local prices.
- **Referrals.** Ask people who made something similar. Someone who posts their build online is often happy to name who helped.
- **Trade fairs.** The Canton Fair's spring 2027 session is planned in [three phases from April 15 to May 5](https://www.sz.gov.cn/cn/xxgk/zfxxgj/tzgg/content/post_13060859.html). Each phase shows different products, so check which one is yours before you book. A booth doesn't prove there's a factory behind it, so do the checks in Steps 7 and 8 here too.

**Search in Chinese, even if you don't speak it.** Build the phrase like this: *process + small batch + city*.

- 小批量 = small batch
- 打样 = prototyping
- CNC加工 = CNC machining
- 钣金加工 = sheet metal work
- 激光切割 = laser cutting
- PCBA加工 = circuit board assembly (SMT贴片 is the surface-mount step)
- 手板 = prototype model
- 硅胶复模 = silicone mold casting
- 注塑加工 = injection molding
- 整机组装 = full product assembly

So "small-batch sheet metal in Shenzhen" becomes **钣金加工 小批量 深圳**. Paste it into the search box on 1688.com or Baidu.com, let your browser translate the page, and look at the photos of finished work. If one asks you to log in, try the other.

**Place matters too.** Trades in China tend to gather in one area, so suppliers sit close to each other. Guzhen, in Zhongshan, is known for [lighting](https://www.news.cn/fortune/20241122/3504a7f11e53429bab61487802f3b7f2/c.html). Shenzhen is the usual starting point for electronics. A region tells you where to look, not whom to trust.

**Do this (an evening).** Find ten names. A good mix is four from a marketplace, three from a Chinese search, three from people or fairs.

**You're done when** you have ten names, each with a website, a city, and one photo of work like yours.

### Step 6. Say hello

Keep the first message short. Say what it is, how many, and what you'd like to know. Attach the spec sheet. Send the same version to five shops on the same day, so that three or more answer.

If part of the design is secret, leave that file out for now and read "Is the design a secret?" in Step 11 first. A shop can often give a first price without it.

This example is for a small desktop product. Change the English to fit yours, translate it, then translate the Chinese back to check it still says what you meant. Send both languages.

> Hello, I'd like a quote for a small desktop product: one circuit board and two flat panels, assembled and tested.
>
> - Quantity: 2 prototypes first, then 10, maybe 100 later. Please quote each.
> - Files and spec sheet attached, version 1.
> - Not decided yet: panel material. Please quote 3 mm black acrylic first.
> - Delivery: [city, country]. Please quote DAP (to my door, import duty separate).
>
> Could you tell me:
> 1. Which steps do you do yourself?
> 2. What isn't included in your price?
> 3. What would you change to make this easier to produce?

> 您好，我想询价一款小型桌面产品：一块线路板、两块平板面板，需要组装并测试。
>
> - 数量：先打样 2 台，再做 10 台，后续可能 100 台，请分别报价。
> - 文件和规格单见附件，版本 1。
> - 尚未确定：面板材料。请先按 3 mm 黑色亚克力报价。
> - 收货地：[城市，国家]。请按 DAP 报价（送货到门，进口关税另计）。
>
> 请问：
> 1. 哪些工序由贵司自己完成？
> 2. 报价不包含哪些内容？
> 3. 为便于生产，贵司建议修改哪里？
>
> 谢谢！

Question 3 also shows you who opened your files.

**Say "maybe 100 later" only if it's true.** People remember.

**How to read the replies.** Look for questions, not only prices. A shop that asks about your screw length has read your drawing. If a price comes back with no questions and your sheet still has gaps, ask what they assumed.

**About WeChat.** A shop may suggest moving the conversation there, and that's fine. After any call, send a short summary so it's in writing. If you're buying through Alibaba, keep decisions in its own chat. When you get to the one-page agreement in Step 11, post it there too. In a dispute, [its rules](https://rulechannel.alibaba.com/icbu?cId=1286&ruleId=21002060&type=detail#/rule/detail?cId=1286&ruleId=21002060) normally don't count messages or contracts from elsewhere unless both sides agree they're real.

**You're done when** at least three shops have answered the same version of the same sheet.

### Step 7. Check who they are

Do this with the shops that answered you. You need one fact here: which company, exactly, is this?

1. **Ask for the business license.** Every company has one. Note the full Chinese name and the 18-character code. The code stays the same even when a company moves.
2. **Look it up.** The official register is [gsxt.gov.cn](https://www.gsxt.gov.cn/). It shows whether the company is active, its address and its business scope. From outside China it may not load, or may turn you away. If that happens, ask someone in China who isn't the seller, or buy a report. Can't do either yet? Write UNKNOWN, carry on with the other checks, and settle it before you pay for anything, including the prototype.
3. **Read the business scope.** Words like 生产, 制造 or 加工 (produce, manufacture, process) fit a factory. Only 销售 or 贸易 (sales, trade) suggests a trader. It's a clue, not proof, because [many companies work outside their registered scope](https://www.chinajusticeobserver.com/a/china-company-verification-and-due-diligence-business-scope).
4. **Put the address on a map.** An industrial park is a good sign. The 19th floor of an office tower is a question to ask.
5. **Match the names.** The license, the invoice and the bank account should all say the same company.

A trading company isn't a bad answer. A good one can be exactly right for a tiny order. The problem is only when someone says they're the factory and they aren't. So just ask:

> Do you make this yourself, or does a partner factory make it? Either is fine. We'd just like to know.
>
> 这个产品是贵司自己生产，还是由合作工厂生产？两种都可以，我们只是想了解清楚。

**And for the paperwork:**

> Please send a photo of your business license and the full Chinese company name on the bank account.
>
> 麻烦提供营业执照照片，以及收款账户名（公司中文全称）。

**You're done when** you've filled in a [factory record](https://github.com/sourcewithruan/china-factory-rfq-kit/blob/main/templates/factory-record.md) for your best three. If someone won't give you a company name, cross them off.

### Step 8. See the workshop

Ask for a 20-minute video call. It's a reasonable thing to ask. If you don't speak Chinese, ask for someone who speaks English, and send your list the day before.

> Could we have a 20-minute video call to see your workshop? Is there someone who speaks English?
>
> 方便安排一次 20 分钟的视频通话，让我们看看车间吗？是否有会说英语的同事？

**Our list for the call:**

- Start at the sign outside, then walk in without cutting the video.
- Show the machine that would make my part.
- Show me something you're making today.
- Show the tools you measure with.
- Tell me which steps happen somewhere else.

You don't need to be an engineer. You're looking at whether the story and the room agree. Do they make things like yours? Does the person know the answers, or go quiet when you ask about the machine?

A call has limits. Harvard Business School [wrote about a study](https://www.library.hbs.edu/working-knowledge/some-jobs-can-be-done-well-remotely-inspecting-isnt-one-of-them) where remote audits recorded fewer problems than visits in person. If the order is large, visit or send someone.

On Alibaba, "Verified" means [the company had an on-site check](https://seller.alibaba.com/blogs/alibaba-verified-supplier-meaning). Trading companies can have it too, so it doesn't replace your call.

**You're done when** you can say, for each of your three: what they make themselves, what they send out, and whether you'd enjoy working with them.

---

## Part 4. Agree on it

### Step 9. Make the quotes comparable

Two shops quote for ten units (made-up numbers). A wants $62 each, B wants $78. A looks $160 cheaper.

Then you ask what's included:

- **Shop A:** $620, plus $80 setup, $60 testing and $95 freight. **Total $855.**
- **Shop B:** $780, setup and testing included, plus $95 freight. **Total $875.**

Now the gap is $20, before duties, and you can ask a better question: who answered more clearly?

**Five delivery terms to know:**

- **EXW:** you collect it at their door, and the Chinese export papers are your job too.
- **FOB:** they get it onto the ship. It's [a sea freight term](https://www.trade.gov/know-your-incoterms).
- **FCA:** they clear it for export and hand it to your courier or forwarder.
- **DAP:** they deliver to you, and you pay the duty.
- **DDP:** they deliver to you, duties paid.

Ask everyone for the same one, or the prices don't mean the same thing. For a small box by courier, DAP is an easy one to compare.

**If one quote is far below the rest,** it isn't always a trap. It may be what they make every day. Ask:

> Your price is lower than the others. Could you confirm the material, the part brands and what isn't included?
>
> 贵司的报价比其他几家低一些，想跟您确认一下：用的是什么材料、什么品牌的元件？报价不包含哪些内容？

**Want a lower price?** Change the job, not the person. A standard color, a plain box, a part they already make, a looser date. These save real money for both of you. Larger manufacturers in China made [about 5% of revenue as profit](https://www.stats.gov.cn/english/PressRelease/202611/t20261130_1965970.html) from January to October 2026, so there may not be much room in the price itself.

**You're done when** every shop's row in your [comparison sheet](https://github.com/sourcewithruan/china-factory-rfq-kit/blob/main/templates/quote-comparison.csv) has the same boxes filled in, and you know what each remaining UNKNOWN is.

### Step 10. When one product needs several factories

This is where good parts can turn into a product that doesn't close. The board is right. The case is right. The plug doesn't reach the hole. Each factory shows you a drawing and each one is telling the truth.

Settle five things before anyone starts:

1. **One company is responsible for the finished product.** Usually whoever assembles it. Write its name down.
2. **One version of the drawings, for everyone.** When it changes, everyone gets the new one the same day.
3. **Parts are checked when they arrive,** before anyone assembles them.
4. **One full set is put together first,** before the rest are made.
5. **You've agreed who pays** if every part matches its drawing and the set still doesn't fit.

**Copy this:**

> Who checks the parts from the other factory before assembly, and who pays if they don't fit?
>
> 其他工厂的零件在装配前由谁检验？如果装不上，费用由谁承担？

**You're done when** every line of the "who does each job" table in your factory record has a company name in it.

### Step 11. Put it on one page, then pay

If a small order goes wrong, you probably won't go to court. David Wood of IMEX Sourcing, in a guide last updated in 2020, says that [below about $50,000, enforcing a contract in a Chinese court usually costs more than you'd get back](https://empireflippers.com/ultimate-guide-sourcing-china/). So your protection is mostly two simple things: **a clear page, and the order in which you pay.**

**The page,** in both languages:

- both companies, with the factory's exact Chinese name
- spec sheet version
- quantity, price, and what it includes
- delivery term and place
- tests and limits
- dates
- what happens if it fails: fix, remake or refund, and who pays shipping
- the bank account name

Add one more line:

> Nothing changes (material, part, factory) without our written OK.
>
> 未经我方书面同意，不得更改材料、零件或生产工厂。

**The payments.** A common pattern is [30% to start and 70% before shipping](https://harris-sliwoski.com/chinalawblog/china-manufacturing-payment-terms/). Whatever the split, order in two parts, prototypes first and the batch after, and tie each payment to something you can see:

- **Prototype:** pay when the spec is agreed.
- **Deposit:** pay when you've approved the prototype.
- **Balance:** pay when you've seen the inspection results, before the goods leave.

Try not to pay everything upfront on a first order. If a tiny order leaves you no choice, send only what you could afford to lose, or pay through a platform with buyer protection and read its rules first.

**Before you press send, check the name on the account.** It should match the contract. If you're asked to pay a person, or a different company, stop and ask why. If you get a message saying "our bank account has changed", call someone you've already spoken to. Don't reply to the message.

Paying through an agent who runs the whole order? Then get two names in writing: the company you pay, and the factory doing the work.

**Paying for a mold?** Agree first, in writing, that it's yours, where it's kept, and how you get it back. Lawyers at Harris Sliwoski describe [a client who paid $200,000 to recover molds bought for $90,000](https://harris-sliwoski.com/chinalawblog/who-owns-your-molds-how-overseas-factories-hold-tooling-hostage-and-how-to-stop-them/).

**Is the design a secret?** Before you send everything, talk to a lawyer about an NNN agreement written for China. It covers non-disclosure, non-use and non-circumvention (going around you). [A standard US NDA usually isn't enough](https://harris-sliwoski.com/chinalawblog/china-nnn-agreements/).

**One look ahead.** Before you pay for the ten, make sure you know who the importer is, what the duty will be, and whether you're allowed to sell it. That's all in Step 14.

**You're done when** both sides have said OK, in writing, to the same page.

---

## Part 5. Make it and check it

### Step 12. Approve the prototype

Order the prototypes before the ten. Ask for two that match, made the same way and in the same material as the rest will be. A 3D print can prove the shape, but it can't stand in for a cast or machined part.

Then the box arrives. It looks good, you're excited, and you want to say yes. Give yourself one hour first. This is the cheapest moment there will ever be to find a mistake.

Decide what "good" means **before** it arrives. Our free [checklist](https://github.com/sourcewithruan/china-factory-rfq-kit/blob/main/templates/sample-checklist.md) has a line for each check. For each one, write three things:

- **Check:** holes line up with the plugs
- **Limit:** every plug goes in without force
- **Tool:** try a plug in each one

Then go down the list. Write the number you measured, not "fine". Mark each line PASS, FAIL or HOLD. HOLD means you couldn't measure it yet, and that's an honest answer.

**If something's wrong,** say what you see, what you agreed, and what you'd like. Leave blame out of it:

> Slider 7 stops at 90 and should reach 127 (spec sheet v2, line 13). Photo attached. Please check the cause and tell us how you'll fix it before making the rest.
>
> 第 7 个推子只能到 90，应达到 127（规格单 v2 第 13 行）。照片见附件。请查明原因，并在生产其余产品前告知修正方案。

And be fair. If your spec didn't say, that one's yours. Update the sheet, raise the version, ask what the change costs.

When both pass, sign and date them: you keep one, the factory keeps the other. This is called the **golden sample**, and everything after gets compared with it. If you can only afford one, keep it and send the factory dated photos and measurements.

**You're done when** every line has a mark, and there's a dated "approved" in writing.

### Step 13. Follow the build

Once the work starts, a short weekly message is plenty. Ask one question that needs a photo.

> Please send photos and measurements of the first assembled unit, and wait for our OK before making the rest.
>
> 请先提供首件整机的照片和实测数据，待我方确认后再生产其余产品。

**How much to check?**

- **30 or fewer:** we'd check every one. Time the first and multiply. Ten simple parts is an afternoon. Thirty units at 15 minutes each is seven and a half hours, more than one person can check carefully in a day.
- **More than 30:** agree on how many to check and how many faults are allowed. That's a sampling plan. You'll also hear AQL, or acceptance quality limit, which is the fault level the plan is built around. The usual standard is [ISO 2859-1, updated in 2026](https://blog.ansi.org/ansi/iso-2859-1-2026-aql-sampling/). It limits the risk of accepting a bad batch. It doesn't promise zero faults.

**Can't be there?** You can hire an inspector for a day. As one published example, V-Trust [lists $268 to $298](https://www.v-trust.com/en/our-network/quality-control-inspection-services-in-china) in China. Give them your spec sheet and your checklist. They can only check what you wrote down. Book it before the last payment.

On a $780 order that's about a third again. If it's too much for ten pieces, ask the factory to film each unit passing your test, with its number in view, and to send the measurements. It's weaker than an independent check, but you'll have seen something before you pay. Then check them all again when they arrive.

**You're done when** you've seen results for the finished goods, and only then paid the balance.

---

## Part 6. Bring it home

### Step 14. Shipping, duty and customs

Duty can arrive as a separate bill, so work it out early.

Build your delivered cost line by line:

> goods + freight + duty + customs handling + insurance = what it really costs

Ask this before you accept any "shipping and duties included" price:

> Whose name will be on the customs entry as the importer? Does your price include all duties? Who pays if they're higher than expected?
>
> 清关时，进口商写谁的名字？报价是否包含全部关税？如果实际关税更高，由谁承担？

**If you're in the US,** as of December 24, 2026:

- Small packages aren't duty-free anymore. The $800 exemption is suspended for [international mail](https://www.govinfo.gov/content/pkg/FR-2026-06-24/html/2026-12669.htm) and for [everything that comes another way](https://www.govinfo.gov/content/pkg/FR-2026-06-24/html/2026-12670.htm), such as by courier. Mail needs [a customs entry and a bond](https://www.cbp.gov/trade/basic-import-export/e-commerce/faqs) too. From [January 20, 2027](https://www.govinfo.gov/content/pkg/FR-2026-10-22/html/2026-21600.htm), mailed goods that owe one of the added duties can't use the simple mail entry anymore, only a formal entry or a new electronic one. Goods that owe antidumping duty always need a formal entry. If your factory wants to ship by post, ask who will file it and what it costs.
- Most products of China have [an added 12.5% duty](https://www.govinfo.gov/content/pkg/FR-2026-07-28/html/2026-15181.htm), with exceptions. An exception isn't always cheaper: many steel, aluminum and copper goods fall under [a separate tariff](https://www.govinfo.gov/content/pkg/FR-2026-04-09/html/2026-06960.htm) instead, usually 25% or 50% of the full value. The base duty, [an earlier 25% duty on China](https://www.govinfo.gov/content/pkg/FR-2024-09-18/html/2024-21217.htm) and [antidumping duty](https://www.govinfo.gov/content/pkg/FR-2026-08-17/html/2026-16753.htm) can come on top of that. It depends on the tariff code, not just the material. The 12.5% comes on top of the normal duty, and many products also owe [earlier duties](https://www.govinfo.gov/content/pkg/FR-2026-11-10/html/2026-22925.htm). A [further duty was proposed](https://www.govinfo.gov/content/pkg/FR-2026-12-03/html/2026-24549.htm) in December. It could bring the 12.5% up to as much as 20%, or 40% if the US decides its talks with China aren't enough. The notice doesn't list an exemption for metal parts. Because many of them skip the 12.5%, they could owe the whole new duty, up to 20%, on top of the others. It isn't final, so check again just before you ship.
- The importer owes the duty. If you give the money to a broker and [the broker doesn't pay it on, you still owe it](https://www.law.cornell.edu/cfr/text/19/141.1).
- From [January 5, 2027](https://www.bhfs.com/insight/cbp-posts-ifr-to-govern-qualifications-for-foreign-vs-domestic-importers-of-record/), the customs entry has to say whether the importer is a US or a foreign one, or [customs will reject it](https://content.govdelivery.com/accounts/USDHSCBP/bulletins/4376163). If you import in your own name and aren't a US citizen or green card holder, [you count as foreign](https://www.govinfo.gov/content/pkg/FR-2026-11-06/html/2026-22735.htm). A company has to be registered and located in the US, and either be at least 51% owned and controlled by citizens or green card holders, or own a significant amount of US real estate. A foreign importer [has to use a customs broker](https://www.cbp.gov/trade/strengthening-customs-enforcement), so ask the broker if they can file for one.

On $780 of goods, the added 12.5% is $97.50, and that's only one of the lines. To find the rest you need your product's tariff code. A customs broker can confirm it. Ask before you order.

**If you're somewhere else,** the questions are the same and the numbers are different. We've only researched the US rules so far, so check with your own customs office or a broker.

**Will you sell it?** Before you order, ask which safety rules cover your product where it's going. Anything electronic, or made for children, food or skin, deserves a proper look. In the US, for example, the importer can be [the one responsible for the FCC paperwork](https://www.law.cornell.edu/cfr/text/47/2.909), and goods normally need a [country-of-origin mark](https://www.law.cornell.edu/cfr/text/19/134.11). A CE or FCC logo on a prototype doesn't prove anything. Ask for the test report, and check that it names your model. A product with Wi-Fi, Bluetooth or another radio usually [has to be certified](https://www.ecfr.gov/current/title-47/section-15.201) before you [import it to sell](https://www.ecfr.gov/current/title-47/section-2.803), so ask for its FCC ID too, look it up, and ask whether it covers the whole product or only the radio module inside. Prototypes you import only for testing [are treated differently](https://www.ecfr.gov/current/title-47/section-2.1204). If you'll sell something made for children, plan for testing by an outside lab that the CPSC, the US product safety agency, [has accepted](https://www.ecfr.gov/current/title-16/section-1110.3), and [a certificate that you, as the importer, issue](https://www.ecfr.gov/current/title-16/section-1110.7). Its details have to be [filed electronically with the customs entry](https://www.ecfr.gov/current/title-16/section-1110.13), or before arrival if it comes by mail, so have them ready before the goods ship.

**Two rules to keep.** If there's a lithium battery, ask for its [test summary](https://www.law.cornell.edu/cfr/text/49/173.185) before you order, and tell the carrier. And refuse any offer to write a lower value on the invoice. That's a false declaration, and your name is on it.

**You're done when** every line has a number or a named person who'll find it, and you've filled in the first part of the [delivery record](https://github.com/sourcewithruan/china-factory-rfq-kit/blob/main/templates/delivery-record.md). It's written for the US, so change the customs lines if you're elsewhere.

### Step 15. If something goes wrong

If it does, you'll have a spec, photos and a written agreement to work from. Start on the day the box arrives.

**On delivery day:** photograph the box, then film yourself opening it without stopping the video. Count. Test. Compare with your golden sample. Do it that day, because the time to complain is short.

If you bought through Alibaba, [its current rules](https://rulechannel.alibaba.com/icbu?cId=1286&ruleId=21002060&type=detail#/rule/detail?cId=1286&ruleId=21002060) give you 14 days from receiving the goods to report a serious fault. After that, the goods count as having none. For damage, your unboxing video can serve as proof in the first 7 days. So write to them the same day if you can.

**Then write one clear message:**

> We received __ pieces on __. __ of them don't meet line __ of the spec (limit __, measured __). Photos attached. Please confirm by __ whether you'll remake, repair or refund.
>
> 我方于__收到__件，其中__件不符合规格单第__行（要求__，实测__），照片见附件。请于__前告知处理方案：重做、维修还是退款。

**Know what you'd accept.** Shipping ten units back may cost more than fixing them. New parts sent by courier, a partial refund, or a credit on the next order can all be good endings.

**You're done when** the answer is in writing, with a date.

### Step 16. Do it alone, or ask for help?

You've now seen the whole job. So you can judge this one properly.

**Doing it yourself works well** when one factory makes most of it, you've got a few hours a week, and you'd like to learn.

**Help is worth paying for** when parts come from several factories, nobody can visit, or the questions are piling up faster than you can answer them.

Fees vary, and so does what they cover. Two published examples: JingSourcing [charges 5% with a $100 minimum](https://jingsourcing.com/pricing/) if you bring your own supplier. Leeline [charges $100 under $1,000](https://leelinesourcing.com/pricing/), then a percentage that falls as the order grows. If someone says it's free, ask where they earn.

**Ask any agent these four, in writing:**

1. Do you receive money from any factory you recommend?
2. What's the factory's registered name?
3. Can I join a video call from the floor?
4. Can I talk to two customers who made something similar?

A good agent won't mind. They'll probably be glad you asked.

This is also where Ruan fits: helping you choose an agent, or sometimes doing the job ourselves, and keeping everyone on the same spec, the same quote lines and the same prototype check. If you've read this far, you may not need us, and that's a good result.

### Step 17. Write down what you learned

One page, while it's fresh:

- what surprised you
- what cost more than you expected
- what you'd put in the spec next time
- who was good to work with

Keep that page. It will make your next order easier.

---

## The whole thing on one page

1. One sentence: what, how many, where, when, how much. And one more: why not a local shop
2. A process for every part, and no molds if you can help it
3. A spec sheet a friend can explain back to you
4. A budget where unknown is never zero
5. Ten names, found by your hardest process
6. The same message to five shops
7. The exact Chinese company name, checked
8. A look inside the workshop
9. Quotes with the same lines
10. One company responsible for the finished product
11. One page, both languages, then pay in steps
12. Two prototypes, measured and approved in writing
13. Every unit checked if there are 30 or fewer
14. Duty, importer and safety rules settled before you order
15. Unbox on camera, the same day
16. Help, if you want it
17. One page of lessons

Everything you need is in the free [China Factory RFQ Kit](https://github.com/sourcewithruan/china-factory-rfq-kit). Use it with any factory, with or without us.

Pick the first blank you can fill today. You know, there's probably a factory for that.

---

*Thinking about doing this for other people? Read the companion guide: [How to become a China sourcing agent](become-a-sourcing-agent.md).*

*Sources opened December 24, 2026. This isn't legal, tax or customs advice. Two videos by Benji, [part 1](https://www.youtube.com/watch?v=r3b5VowdjmU) and [part 2](https://www.youtube.com/watch?v=3l6dvWVpHlk), gave us a useful starting point. He also sells a community. Something wrong or missing? [Tell us](https://github.com/sourcewithruan/china-factory-rfq-kit/issues/new/choose) (you'll need a free GitHub account, and posts are public).*

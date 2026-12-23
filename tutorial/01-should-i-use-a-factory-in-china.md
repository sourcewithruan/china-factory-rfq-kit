# Should I use a factory in China for a small batch?

*Chapter 1 of "Ordering from a Chinese factory yourself, for the first time". Written by [Ruan](https://sourcewithruan.com/). We use [16nx](https://github.com/16n-faderbank/16nx), an open-source music controller, as the example. We haven't ordered it.*

**Short answer:** Use a Chinese factory for a small batch when your product has several parts, you already have one that works, and you can wait a couple of months. If you need one standard part, or need it within three weeks, a local shop or an instant-quote service is usually easier.

Sometimes the answer is no, and it's cheaper to find that out now. Ask three questions.

## 1. How soon do you need it?

If it's your first order and you need it in two or three weeks, try a local shop. You'll spend time explaining the job, waiting for samples and shipping, before you even get to a problem.

Price can still make the wait worthwhile. In 2022, TinyPilot's founder [ordered the same metal case from both countries](https://mtlynch.io/retrospectives/2022/11/). The US shop charged $857 and took 20 days. The Chinese vendor charged $139 and took 31 days. That's one part and old prices, so treat it as a story, not a rule.

## 2. Is it one part or a whole product?

- **One circuit board or one metal part:** use a service that prices your uploaded file. You may not need this guide.
- **Several parts that must fit and work together:** this is where talking to factories pays off, and where things go wrong.

Microsoft researchers [interviewed 25 people](https://www.microsoft.com/en-us/research/publication/beyond-the-prototype-understanding-the-challenge-of-scaling-hardware-device-production/) who had taken a hardware prototype into low-volume production. They found the step from one working prototype to many copies is still hard for a lot of people.

16nx is the second kind: a board, two panels, 16 sliders, screws, firmware and a test.

## 3. Does it need a mold?

A mold is a metal or silicone tool that shapes plastic. You usually pay for it before you get a single part, so it decides whether a small batch makes sense.

| How many | Ways to make a plastic part | What to know |
|---|---|---|
| 1 to 10 | 3D printing | No mold. Good for finding mistakes |
| Tens | Silicone mold (ask for "vacuum casting") | The mold wears out. [One product founder's estimate](https://www.youtube.com/watch?v=3l6dvWVpHlk) is 15 to 50 parts |
| Hundreds | Aluminum mold | Protolabs [starts at $1,495](https://www.protolabs.com/services/injection-molding/) and guarantees at least 2,000 shots |
| Thousands | Steel mold | Costs more upfront, lasts longer |

**The best trick is to avoid the mold.** 16nx uses two flat panels instead of a molded case. A flat panel can be cut from a sheet, so 10 units don't need any tooling. If you're still designing, ask: could this be flat, bent metal, or a case someone already sells?

## So, yes or no?

Go ahead if you can say yes to all four:

- [ ] I can wait a couple of months, including a sample that may need fixing.
- [ ] It's a product with several parts, not one standard part.
- [ ] I've built at least one that works, even if it's ugly.
- [ ] I could afford to lose the cost of the first sample.

**Next:** [Chapter 2: What does a factory need before it can quote?](02-what-a-factory-needs-to-quote.md)

*Sources checked December 23, 2026.*

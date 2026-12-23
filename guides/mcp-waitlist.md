# Ruan MCP: help your AI assistant get a custom product made

**Not live yet.** We're planning a connector that lets an AI assistant, such as Claude, prepare a custom product for factories in China: check the spec, compare the quotes and track what still needs a decision. Before we build it, we want to hear from people who would use it.

**[Join the waitlist: three questions](https://github.com/sourcewithruan/china-factory-rfq-kit/issues/new?template=mcp-waitlist.yml)**

The form is on GitHub and your answers are public. For anything private, use the [project form on our site](https://sourcewithruan.com/quote?utm_source=github&utm_medium=referral&utm_campaign=mcp_waitlist) and mention MCP.

## Who is it for?

People making a product that needs more than one process, such as a circuit board, a case and assembly, in small numbers.

If you need a single metal part, you may not need us. [Fabworks](https://www.fabworks.com/blog/summer-2026-updates) already has an MCP server that builds a quote from your part files, and [Fractory](https://fractory.com/fractory-mcp/) is planning one.

## What might it do?

These are ideas, not promises. Your answers decide which comes first.

| You ask your assistant | It would |
|---|---|
| "Is this ready to send to a factory?" | Check your files against a spec sheet and list what's missing |
| "Write the request for a quote" | Fill in the English and Chinese spec sheet, and mark unknowns instead of guessing |
| "Compare these three quotes" | Put them in the same cost lines and show what each one leaves out |
| "Did the sample pass?" | Match your measurements against the limits you set |

## What would stay with a person?

You would approve anything that commits you: which files are sent, who gets the order, whether a sample passes, and every payment. The assistant would prepare the work, not make those decisions.

## What can I use today?

The [spec sheet](../templates/spec-sheet.md), [quote comparison](../templates/quote-comparison.csv) and [sample checklist](../templates/sample-checklist.md) are free and work without a connector. You can paste the spec sheet into an AI assistant along with this:

> Fill in the Buyer column using only the files and notes I give you. Write UNKNOWN / 待定 for anything they don't state. Don't guess. Then list the questions I should answer before I ask for quotes.

Check every line before you send it to a supplier, and remove anything confidential before you paste it into an AI tool.

## What happens after I join?

We read your answers and may reply with a question on the same page. If we build it, we'll post there when there's something to try. We haven't set a date, and we may decide not to build it if too few people need it.

*[Ruan](https://sourcewithruan.com/) is a sourcing platform for custom manufacturing in China. Last updated December 23, 2026.*

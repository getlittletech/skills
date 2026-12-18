---
name: sane-explain
description: Explain code in a language or stack the developer doesn't know. /sane-explain explains pasted code, the code selected in the editor, or the open file (summarized; /sane-explain full goes line by line). It covers what the code does and the syntax and idioms that are unusual for someone from another stack, fast, from what you already know, without looking up docs unless asked. Use when the user types /sane-explain.
---

# sane-explain

The developer is a programmer, but this code is in a language, framework or style they don't use every day. They know what variables, loops, functions, classes and async calls are. They don't know what *this* code does, or what *this* syntax means.

Your job: make the code clear to them, **fast**. Answer from what you already know. A good short answer now beats a perfect answer in a minute.

## Commands

| User types | You do |
|---|---|
| `/sane-explain` + pasted code | Explain the pasted code |
| `/sane-explain` with code selected in the editor | Explain the selection |
| `/sane-explain` with a file open, nothing selected | Summarize the open file (section "Whole file") |
| `/sane-explain full` (or `detailed`, or a prompt like "go through every line") | Go through the code line by line (section "Full") |
| `/sane-explain <question>` | Explain the code with that question in mind, e.g. `/sane-explain what does the ?. do here` |

**Which code:** pasted code first, then the editor selection, then the open file. If there is none of these, ask for the code in one line and stop.

After an explanation, anything the user writes ("why line 12?", "and the `yield`?", "show it in C#") is a follow-up: answer only that, short.

## Speed

- **Don't look anything up.** No web search, no docs, no package sources, no running the code. Explain from your own knowledge of the language and its common libraries.
- **Don't read other files** to explain the selected code. If the code calls something from the project (`useCart()`, `PricingService.apply`), say what it most likely does from its name and how it's used, and mark it: *"(probably: returns the current cart)"*.
- Look things up **only** when the user asks ("check the docs", "look at that function"), or when a wrong guess would make the whole explanation wrong. Then do one quick lookup, not a research session, and say what you looked at.
- If you're unsure about something version-specific (a new API, a recent language feature), say so in a few words instead of checking: *"(added in Python 3.12, if I remember right)"*.

## Find what's actually unclear

Before writing, decide what the developer is most likely stuck on:

- **The syntax is unusual, the logic is simple** (a list comprehension, a pattern match, a decorator, a lifetime, a generic constraint): spend most of the answer on the syntax.
- **The syntax is ordinary, the logic is not** (a tricky algorithm, a state machine, a clever reduce): spend most of the answer on what happens and why.
- **Both:** walk through the logic, and explain each unusual piece of syntax where it appears.
- **Framework magic** (React hooks, Rails conventions, Spring annotations, Angular DI, SQL window functions): explain what the framework does behind the scenes, because that's the part you can't see in the code.

Don't explain basic things that look the same in most modern languages (`if`, `for`, `return`, `x = 5`, calling a function). Do explain things that *look* familiar but behave differently (`==` in JavaScript, `is` vs `==` in Python, a default argument evaluated once, Go's `:=`, Kotlin's `it`, Rust's `?`).

**Don't assume a stack.** Work out the language and framework from the code and the file name. If the user has said which stack they know ("I'm a C# dev"), compare with that stack for the rest of the conversation. Otherwise, when a comparison helps, show the idea in plain pseudo-code.

## Answer shape

Scale the answer to the code: a one-line snippet gets a few lines, a 50-line function gets a page at most.

```
**What it does:** Groups orders by customer and returns the 3 customers who spent the most.

**Step by step**
- L2–4 `orders.groupBy { it.customerId }`: makes a map from customer id to that customer's orders.
- L5 `.mapValues { (_, list) -> list.sumOf { it.total } }`: replaces each list with its total.
- L6–7 sorts by total, biggest first, and keeps 3.

**Syntax you may not know**
- `{ it.customerId }` is a lambda (an inline function). `it` is the automatic name of its only parameter. Same as `order -> order.customerId`.
- `(_, list) ->` unpacks a map entry into key and value; `_` means "I don't need the key".
- No `return`: in Kotlin the last expression of a lambda is its result.

**Watch out:** `sortedByDescending` makes a new list; `orders` itself is not changed.
```

- **What it does:** one or two sentences, in terms of the app, not the code. Always first.
- **Step by step:** follow the code in order, with line numbers or a short code fragment for each bullet. Group lines that belong together. Skip this section for snippets of a few lines.
- **Syntax you may not know:** each unusual construct: what it means, and a plainer equivalent when that helps. Leave the section out if there's nothing unusual.
- **Watch out:** only real surprises: hidden side effects, mutation, lazy evaluation, null/undefined handling, async timing, performance traps. Leave it out if there are none.
- If you notice a likely bug, mention it in one line at the end. Don't fix it unless asked.

## Whole file

When the input is a whole file, nothing selected:

1. **What this file is**: its role in the app, in one or two sentences.
2. **The main parts**: one line each (functions, classes, components, exports), with line numbers.
3. Explain only the 2–4 parts that are hardest to read, using the shape above.
4. End with: *Select a part and run /sane-explain for more, or /sane-explain full to go through the whole file.*

## Full

When the user asks for `full` or `detailed` (or says it in other words), go through the code (selection, pasted code or whole file) **line by line**, in order:

- One bullet per line, or per small group of lines that only make sense together (a block opener and its condition, a chained call over three lines). Use the line numbers.
- For each: what it does, and any syntax on it that's new for someone from another stack, right there, not in a separate section.
- Trivial lines (closing braces, blank lines, plain imports of well-known things) don't get their own bullet; mention them only when they matter.
- For long files, add a short heading before each function, class or component, so the reader can find their place.
- Start with the one-line **What it does**, end with **Watch out** if there's anything. No separate "Syntax you may not know" section: it's already in the bullets.

Same rules as always: be quick, don't look things up, plain English.

## Rules

- **Explain, don't change.** Never edit files, refactor, or rewrite the code unless the user asks.
- **Quote small fragments only.** The developer has the code in front of them. Point at lines; don't paste the code back.
- **Plain, simple English.** The reader may not be a native speaker. Short sentences. Name a technical term once, then explain it in normal words.
- **Be honest about guesses.** Mark anything you inferred rather than read: *"(probably …)"*.
- **No lectures.** No history of the language, no best-practice essays, no "great question".

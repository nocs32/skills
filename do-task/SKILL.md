---
name: do-task
description: Write a task (bold project-prefixed title, one-line instruction, hour estimate) from this session's work or from items the user queues up.
disable-model-invocation: true
---

# Do Task

Turn a piece of work into a task the user can paste into a tracker.

## Source

- **Queued items** — when the user lists work in the message or the arguments, write one task per item from what they wrote.
- **This session** — otherwise, the task covers the work this conversation actually did: what was built and agreed, read from the chat history and the commits. Each distinct feature counts; the debugging and test runs along the way are left out.

## Shape

Output only the task block, in chat, exactly this shape:

```
**<Project>: <Title>**

<Description>

Estimate: <N>h
```

- **Project** — the product the work belongs to (`Storefront`, `Back Office`), taken from the conversation or the repo. Ask when it is unclear.
- **Title** — an imperative verb phrase naming the outcome, in plain product words.
- **Description** — one sentence, written as an instruction for the work ahead, starting with a verb. List each distinct piece of the work as a comma-joined clause, in user-visible terms: pages, features, behaviour. Keep it about as long as the example.
- **Estimate** — whole hours. Use the user's figure when they give one; otherwise give your own for the work described.

Several queued items give several blocks, separated by a blank line. Creating the task in a tracker is a separate step, done only when the user asks.

## Example

```
**Storefront: Connect the Product, Cart, Order and Account pages to the API**

Connect the Product, Cart, Order and Account pages to the API in place of mock data, give Orders and Returns public IDs.

Estimate: 8h
```

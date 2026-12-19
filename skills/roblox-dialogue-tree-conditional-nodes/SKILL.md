---
name: roblox-dialogue-tree-conditional-nodes
description: Build dialogue trees with conditional nodes, variables, and server-validated choices.
---

# Roblox Dialogue Tree Conditional Nodes

Dialogue that gates quests and shops is gameplay logic, not just text.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- NPC conversations check items, quests, or reputation
- Choices branch, loop back, or end conversations
- Dialogue grants items or starts quests
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Author nodes as data.** Each node: text, speaker, choices with conditions and effects, next node id.
   Test it with two Studio players so replication gaps show up immediately.
2. **Evaluate conditions server-side.** Item and quest checks run where the truth lives; client only displays offered choices.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Validate chosen option.** Server confirms the choice was actually offered before applying its effects.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Support variables in text.** Interpolate player name, counts, and prices from server values at display time.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Prevent dialogue soft-locks.** Every node has an exit choice; conditions never hide all options.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Localize by key.** Store text keys, not strings, so translation does not fork the tree.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Choices requiring items never appear without the item.
- Forged choice ids grant nothing.
- Every conversation can be exited at every node.
- Quest-starting dialogue cannot be repeated for duplicate rewards.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Trusting the client to report which choice was picked without validation.
- Embedding quest logic inside client dialogue scripts.
- Nodes with no exit when conditions change mid-conversation.
- Hard-coded text that blocks localization later.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

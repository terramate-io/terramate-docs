---
title: terramate experimental run-graph - Command
description: Debug the order of execution by creating a dot graph using the `terramate experimental run-graph` command.
---

# Run Graph

::: warning
This is an experimental command and is likely subject to change in the future.
:::

The `terramate experimental run-graph` command prints a graph describing the [order of execution](../../../orchestration/index.md) of your stacks.

The graph is in the [DOT](https://graphviz.org/doc/info/lang.html) format. Each stack is a node, labeled with its name, or with its path with `--label stack.dir`.
An edge from `a` to `b` means that `a` runs before `b`:

- One edge per stack named in `before` or `after`.
- One edge from the nearest parent stack to each nested stack. A parent stack runs before the stacks nested deeper through the stacks in between, so the graph has no edge for those.

It draws the stacks in the current directory and the stacks that connect to them through `before` and `after`, in either direction.
A cycle of `before` and `after` is drawn in red.

## Usage

`terramate experimental run-graph`

## Examples

Print the graph for all stacks in the current directory recursively:

```bash
terramate experimental run-graph
```

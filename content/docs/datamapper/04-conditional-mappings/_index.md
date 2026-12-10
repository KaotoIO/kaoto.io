---
title: "Conditional Mappings"
description: "Use if, choose-when-otherwise and the automatic optional guard to apply branch logic in your mappings"
date: 2026-04-01
weight: 4
---

## Overview

Conditional mappings execute a mapping only when a specific condition is true. The DataMapper supports two types:

- **`if`** — Execute a mapping only when a condition is met
- **`choose-when-otherwise`** — Branch across multiple conditions and execute the first matching branch, like a switch-case statement

Mapping an optional source field to an optional target field also creates a conditional automatically. See [Optional Guard](#optional-guard).

For iterating over collections, see [Loop Mappings](../05-loop-mappings/).

---

## If Mapping

Use `if` to wrap a target field: the entire field element is included in the output only when the condition is true.

### Steps

1. **Click the `⋮` menu** on the target field and select **"Wrap with Instruction" → "Wrap with if"**
{{< image-sh src="datamapper-if-if.png" text="Select wrap with if" >}}

2. **Configure the condition** — Drag source fields or type manually
{{< image-sh src="datamapper-if-condition.png" text="Define the if condition" >}}

3. **Create the mapping** for when the condition is true
{{< image-sh src="datamapper-if-mapping.png" text="Configure the conditional mapping" >}}

> [!TIP]
> You can drag source fields into the condition input to quickly build expressions like `$sourceField > 100` or `$status = 'active'`.

### Conditional value with Inner "if"

Use **Inner "if"** when the target field is always emitted but its *value* should depend on a condition. The field element appears in the output regardless; only the content written into it is gated.

**When to use Inner "if" instead of Wrap with "if":**

| Scenario | Use |
|---|---|
| Omit the field entirely when the condition is false | **Wrap with "if"** |
| Always emit the field, but write its value conditionally | **Inner "if"** |

#### Steps

1. **Click the `⋮` menu** on the target field and select **"Inner Instruction" → "Inner if"**

{{< image-sh src="datamapper-inner-if-menu.png" text="Inner Instruction flyout — click 'Inner if' to apply" >}}

2. **Set the condition** on the `if` node that appears inside the field row

3. **Map the value** onto the `if` node's child — this is the value written when the condition is true

{{< image-sh src="datamapper-inner-if-result.png" text="Resulting inner-if structure with condition and value mapping" >}}

> [!TIP]
> You can add a second **Inner "if"** on the same field to create an alternative branch: click the `⋮` menu on the existing `if` node and again select **"Inner Instruction" → "Inner if"**. The two `if` nodes become siblings inside the field, each writing its value when its own condition is true.

---

## Optional Guard

When you map an optional source field onto an optional target field, the DataMapper wraps the mapping with an `if` that tests whether the source exists. The target field is written only when the source field is present, so you do not get empty elements in the output when the source is missing. This `if` is called the **optional guard**.

```xml
<xsl:if test="SourceField">
  <TargetField>
    <xsl:value-of select="SourceField"/>
  </TargetField>
</xsl:if>
```

The guard is hidden in the target tree. The field looks like a plain 1-to-1 mapping, and its **Opt** marker is highlighted to show that the guard is active.

{{< image-sh src="datamapper-optional-guard.png" text="Optional target field with the highlighted Opt marker and no if row" >}}

### When a guard is created

A guard is created when you drop a source field onto a target field (or when the DataMapper maps the children of a container for you) and all of these hold:

- The target field is optional (`minOccurs="0"`, or for JSON, not listed as `required`). A bound on a wrapper above the field, such as an optional `xs:sequence` inside an `xs:choice`, counts as well.
- The source field is optional in the same way.
- The source path selects at most one node. A path that passes through a repeating field does not get a guard, because the test would match several nodes. Inside a `for-each` over a repeating parent, an optional child of the current item does get one.
- The target is mapped by a single simple source path, such as a `value-of` or a `copy-of` of one field.

Required source fields, and optional sources mapped to required targets, get no guard. A required target is always written, and `value-of` on a missing source produces an empty value.

Container mappings get the guard too. When you map an optional container onto an optional container, the container is written only when the source container exists. If the container is mapped by auto-mapped children rather than a single `copy-of`, the guard stays visible as a regular `if` node that you can manage like any other.

> [!NOTE]
> A `for-each` over a repeating field already writes nothing when its source is empty, so a collection mapping gets no extra guard. Optional children inside the loop still get their own.

### Reading the guard

Hover over the highlighted **Opt** marker to see which source path the guard tests. The same explanation appears as the **Optional guard** row in the field details popover. If you added a comment to the guard, an indicator appears next to the field; click it to edit the comment.

{{< image-sh src="datamapper-optional-guard-tooltip.png" text="Tooltip on the Opt marker explaining the guard" >}}

### Remove the guard

To write the field even when the source is missing:

1. **Click the `⋮` menu** on the target field and select **"Remove optional guard"**
2. The `if` is removed and the mapping becomes a regular one

{{< image-sh src="datamapper-optional-guard-remove.png" text="Remove optional guard in the mapping menu" >}}

Deleting the mapping of a guarded field removes its guard as well.

### Add the guard back

To guard a mapping that has none:

1. **Click the `⋮` menu** on the target field and select **"Add optional guard"**
2. The mapping is wrapped with an `if` that tests the source path

**"Add optional guard"** is offered only where the guard would be hidden: the target is optional, the source is an optional field, and the field is mapped by a single simple path.

### Editing the XPath of a guarded field

While you type in the field's XPath input, the mapping lines follow your expression, but the tree does not change. The tree is updated when you commit the edit by leaving the input, pressing Enter, or closing the XPath editor.

- If the new expression is another simple path to an optional source, the guard stays hidden and its test follows the new path.
- If it is anything else, such as a function, a concatenation, or a second source, the guard becomes a visible `if` node with the previous test. Edit its condition like any other `if`.
- A visible `if` is hidden again only when the field's XPath equals the `if`'s test, and the shape of the mapping is still a simple optional guard.

### Combining with other instructions

When you wrap a guarded field with another instruction, the guard is folded into it so the output stays the same:

| Wrap with | Result |
|---|---|
| **if** | The guard stays as a visible `exists()` test on the new `if` |
| **choose-when-otherwise** | The guard's test becomes the first `when` condition, and `otherwise` is a real fallback for a missing source |
| **for-each** | The guard is removed, because the loop already writes nothing for an empty source |

The guard is also detected when you load an existing XSLT, so mappings written by hand or created outside the DataMapper show up with the highlighted **Opt** marker when they match the shape above.

---

## Choose-When-Otherwise Mapping

Create branching logic with multiple conditions, similar to switch-case statements. Use `choose-when-otherwise` to wrap a target field: the field is emitted only through the branch whose condition matches.

### Steps

1. **Click the `⋮` menu** and select **"Wrap with Instruction" → "Wrap with choose-when-otherwise"**
{{< image-sh src="datamapper-choose-choose.png" text="Select choose-when-otherwise" >}}

2. **Map the `when` and `otherwise` branches** — set a condition on the `when` node, then add mappings for both branches. The `otherwise` branch runs automatically when no `when` condition matches.
{{< image-sh src="datamapper-choose-otherwise-mapping.png" text="Configure when and otherwise mappings" >}}

3. **Add more when branches** (optional) — Click the `⋮` menu on the `choose` node and select **"Add when"** to create additional `when` branches. Each branch can have its own condition and mappings.
{{< image-sh src="datamapper-choose-add-when.png" text="Add another when branch" >}}

> [!NOTE]
> The `otherwise` branch executes when none of the `when` conditions are satisfied, providing a default fallback.

### Conditional value with Inner "choose-when-otherwise"

Use **Inner "choose-when-otherwise"** when the target field is always emitted but its *value* should come from one of several branches. The field element is always present in the output; the `choose` structure determines which value expression is used.

> [!TIP]
> If the target field already has a value mapping (a `value-of` or dragged source field), the DataMapper automatically moves the existing mapping into the `when` branch and clones it into the `otherwise` branch when you apply Inner "choose-when-otherwise". You can then adjust each branch independently.

#### Steps

1. **Click the `⋮` menu** on the target field and select **"Inner Instruction" → "Inner choose-when-otherwise"**

{{< image-sh src="datamapper-inner-choose-menu.png" text="Inner Instruction flyout — click 'Inner choose-when-otherwise' to apply" >}}

2. **Set the `when` condition** — click the condition input on the `when` node and drag a source field or type an XPath expression

3. **Map the value for `when`** — drag a source field (or enter an XPath expression) onto the `when` node's child row

4. **Map the value for `otherwise`** — drag a source field or expression onto the `otherwise` node's child row

{{< image-sh src="datamapper-inner-choose-result.png" text="Resulting inner-choose-when-otherwise with value mappings on each branch" >}}

5. **Add more when branches** (optional) — click the `⋮` menu on the `choose` node and select **"Add when"**

---

## Next Steps

Now that you understand conditional mappings:

1. **[Loop Mappings](../05-loop-mappings/)** — iterate over collections with for-each and for-each-group
2. **[XPath Editor](../07-xpath-editor/)** — build complex expressions with functions
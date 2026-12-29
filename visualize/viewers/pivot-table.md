---
title: "Pivot table"
description: Aggregate, group, and cross-tabulate data by pivoting column values into rows and columns.
keywords:
  - pivot viewer
  - cross-tabulation
  - group by
  - aggregation
  - data summarization
  - spreadsheet pivot
---

Aggregate and summarize your data using a pivot viewer. 

![Pivot table](img/pivot-table.gif)

To add the pivot viewer, click the **Top Menu**, click the **Add a viewer**
(![Add a viewer](../../uploads/icons/add-viewer-icon.png)) icon and select
**Pivot Table** from the viewer options. The pivot table is added to the view.

To configure your pivot table, use these fields:
* **Group by**: Choose one or more columns to group rows 
* **Aggregate**: Choose both
  * An aggregation function (e.g., `sum`, `count`, `avg`)
  * A column to aggregate (e.g., `avg(AGE)`) 
* **Pivot**: Select one or more columns whose unique values will become columns in the pivot table

## Viewer or trellis plot

A pivot table with viewers in its cells shows each of them on its own or as a [trellis plot](trellis-plot.md), in the
place of the table. Right-click the table and select, under **General**:

* **Show the histogram as a single viewer** (or another viewer of the cells): the viewer over all rows.
* **Show the histogram as a trellis plot**: the same groups with this viewer in the cells and the aggregated values next
  to it. The **Pivot** columns split the trellis horizontally and the **Group by** columns vertically. Without **Pivot**
  columns, the **Group by** columns go to the X and Y axes in turn: one column splits by X, two by X and Y.
  **Show as a pivot table** in the context menu of the trellis plot brings the table back.

A table without viewers in its cells has no such commands. Only categorical columns can split a trellis: others are left
out. A pivot table shows viewers in its cells with up to one **Pivot** column.

For general viewer controls and interactions, see the [Table View](../table-view-1.md) page.

## Properties

| Property | Type | Description |
|----------|------|-------------|
| **General** | | |
| Show Header | boolean |  |
| Show Command Bar | boolean |  |
| Pivot | list |  |
| Group By | list |  |
| Aggregate | list |  |
| Filtering Enabled | boolean | Filters dataframe based on current row. works only if rowSource is set to All. See also "rowSource". |
| Row Source | string | Determines the rows shown on the plot. |
| Allow Dynamic Menus | boolean |  |
| Show Context Menu | boolean | Whether the context menu is shown |
| Title | string |  |
| Description | string | Viewer description that gets shown at the *Descriptor Position*. Markup is supported. |
| Help | string | Help to be shown when user clicks on the '?' icon on top. Could either be in markdown, or a URL (starting with '/' or 'http'). |
| Description Position | flexposition |  |
| Description Visibility Mode | visibilitymode |  |
| **Data** | | |
| Filter | string | Formula that filters out rows to show. Examples: `${AGE}` > 20 or `${WEIGHT / 2)}` > 100, `${SEVERITY}` == 'Medium', `${RACE}`.endsWith('sian') |
| Table | string | A table this viewer is bound to |
| **Style** | | |
| Controls Font | string | Viewer controls elements font. |
| **Description** | | |
| Show Title | boolean |  |

See also:

* [Aggregate rows](../../transform/aggregate-rows.md)
* [Viewers](../viewers/viewers.md)
* [Table view](../table-view-1.md)
* [Community: Visualization-related updates](https://community.datagrok.ai/t/visualization-related-updates/521)

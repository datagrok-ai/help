---
title: "Pie chart"
description: Show numerical proportions across categories as slices of a circle, with segment size, angle, and length options.
keywords:
  - donut chart
  - proportions
  - categorical breakdown
  - segment visualization
  - part-to-whole
---

A pie chart shows numerical proportions across categories. Like a bar chart, it
compares categorical values, but emphasizes the relative size of each category
(a slice of the pie) compared to the whole dataset. Switch **Mode** to `Donut`
(**Style** settings) to draw the chart as a ring; **Center Label** puts text in the
hole (the category column name by default).

:::note developers 

To add the viewer from the console, use:
`grok.shell.tv.addViewer('Pie chart');`

:::

![](img/pie-chart.gif)

Controls:

|               |                     |
|---------------|---------------------|
| Right click   | Context menu        |
| Alt+F         | Show in full screen |
| Segment click | Select segment      |

To order the slices, set **Pie Sort Type** and **Pie Sort Order** in the **Data** section of the
**Context Panel**. With the *custom* sort type, **Category Order** sets the order. For details, see
[Category order](../table-view-1.md#category-order).

## Summaries

To show numbers and small charts under each slice label, right-click the viewer and select
**Summaries**. For details, see [Summaries](../table-view-1.md#summaries).

## Videos

[![Pie Chart](../../uploads/youtube/visualizations2.png "Open on Youtube")](https://www.youtube.com/watch?v=7MBXWzdC0-I&t=1486s)


## Properties

| Property | Type | Description |
|----------|------|-------------|
| **General** | | |
| Category | string |  |
| Segment Angle | string |  |
| Segment Angle Aggr Type | string |  |
| Segment Length | string |  |
| Segment Length Aggr Type | string | Aggregation to be used for determining the length of the segment. See also *Segment Length Column*. |
| On Click | string | Action to be performed when you click on a pie |
| Start Angle | number |  |
| Max Radius | number |  |
| Shift | number |  |
| Outline Line Width | number |  |
| Back Color | number |  |
| Outline Color | number |  |
| Mouse Over Outline Color | number |  |
| Inner Label Color | number |  |
| Missing Value Color | number |  |
| Show Label | boolean | Show the label (text or image) inside the pie. |
| Show Percentage | boolean | Show the percent value inside the pie. |
| Show Value | boolean | Show the number of values inside the pie. |
| Show Column Selector | boolean |  |
| Show Mouse Over Row Group | boolean | Highlight part of the pie that corresponds to the mouse-over rows |
| Margin Left | number |  |
| Margin Top | number |  |
| Margin Right | number |  |
| Margin Bottom | number |  |
| Row Source | string | Determines the rows shown on the plot. |
| Allow Dynamic Menus | boolean |  |
| Show Context Menu | boolean | Whether the context menu is shown |
| Title | string |  |
| Description | string | Viewer description that gets shown at the *Descriptor Position*. Markup is supported. |
| Help | string | Help to be shown when user clicks on the '?' icon on top. Could either be in markdown, or a URL (starting with '/' or 'http'). |
| Description Position | flexposition |  |
| Description Visibility Mode | visibilitymode |  |
| **Data** | | |
| Category Map | string | Category time unit map function (applicable to dates only). |
| Pie Sort Type | string | Determines pie sort type (by value, by category, or in a *custom* order - see *Category Order*). See also *Pie Sort Order* |
| Pie Sort Order | string |  |
| Category Order | string | How the categories are ordered under the *custom* sort type: by name, row count, an aggregated value, or manually; by default, in the column's own order. |
| Include Nulls | boolean |  |
| Filter | string | Formula that filters out rows to show. Examples: `${AGE}` > 20 or `${WEIGHT / 2)}` > 100, `${SEVERITY}` == 'Medium', `${RACE}`.endsWith('sian') |
| Table | string | A table this viewer is bound to |
| **Style** | | |
| Mode | string | Pie or donut |
| Show Center Label | boolean | Show text in the donut hole |
| Center Label | string | Text in the donut hole; the category column name if empty |
| Center Label Font | string | Font of the text in the donut hole |
| Label Position | string |  |
| Auto Layout | boolean |  |
| Controls Font | string | Viewer controls elements font. |
| **Selection** | | |
| Show Selected Rows | boolean | Highlight selected rows |
| **Summaries** | | |
| Label Summary | list | Numbers and small charts of the rows of a slice, shown under its outside label. Each item is an aggregation or a chart of a column, such as *avg(AGE)*, *pie(SEX)*, *hist(AGE)* or *sparkline(STARTED)*. |
| **Legend** | | |
| Legend Visibility | visibilitymode |  |
| Legend Position | flexautoposition |  |
| **Description** | | |
| Show Title | boolean |  |


See also:

* [Column Selectors](column-selectors.md)
* [Viewers](../viewers/viewers.md)
* [Table view](../table-view-1.md)
* [JS API: Pie chart](https://public.datagrok.ai/js/samples/ui/viewers/types/pie-chart)
* [Community: Visualization-related updates](https://community.datagrok.ai/t/visualization-related-updates/521)
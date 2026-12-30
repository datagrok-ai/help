---
title: "Bar chart"
description: Display grouped categorical data as rectangular bars with lengths proportional to their values.
keywords:
  - column chart
  - stacked bars
  - categorical data
  - relative values
  - split by category
  - group by date part
---

A bar chart presents grouped data as rectangular bars with lengths proportional to the values that they represent.
Unlike histograms which you can apply to display the distribution of numerical data, bar charts are primarily designed
for categorical values.

:::note developers

To add the viewer from the console, use:
`grok.shell.tv.addViewer('Bar chart');`

:::

|                |                                   |
|----------------|-----------------------------------|
| Click on a bar | [Select or filter](../viewers/viewers.md) |
| Right click    | Context menu                      |
| Double-click   | Reset View                        |
| Alt+drag       | Zoom                              |
| Alt+F          | Show in full screen               |

## Features

### Stacked bars and relative values

To see how each bar breaks down by the values of another column, stack the bars by a categorical
or an integer column (set the **Stack** setting to the column).

:::note

You can change the stack colors when stacking by a categorical column.

When stacking by an integer column, the colors can be changed only if the column has
**Conditional** [color coding](grid.md#color-code-columns) set in the grid. With other
color-coding types, the bar chart uses its default color scheme.

:::

Use the 'Relative Values' property in combination with the 'Stack' property to analyze the distribution of the stacked
values:

![Stack values in a bar chart](img/bar-chart-stack-value.gif)

### Value axis range

To set the range of the value axis, use **Min** and **Max** in the **Y Axis** section of the
**Context Panel**. To change the range on the fly, hover over the value axis and drag the ends of
the range slider. Bars that don't fit into the range are clipped and marked with a wavy break and
an arrow. To hide the marks, clear **Show Clipped Bar Indicators**.

To mark a value or range of values, right-click the value axis and select **Annotations**, then
choose **Add Line**, **Add Band**, or **Add Region**.
For details, see [Formula lines](scatter-plot.md#formula-lines) and
[Annotation regions](scatter-plot.md#annotation-regions).

![Setting the value axis range and adding a band](img/bar-chart-value-axis-range.gif)

### Error bars

To show the spread of the values in each bar, set **Whiskers Type** in the **Y Axis** section of the
**Context Panel**:

* **Med | Q1, Q3**: the median with the first and third quartiles
* **Avg | Min, Max**: the average with the minimum and maximum
* **Avg | ±StDev**: the average plus and minus the standard deviation
* **Avg | ±StError**: the average plus and minus the standard error

Error bars are drawn when **Value Aggr Type** matches the center the option names (**avg** or **med**).
They are not drawn with **Relative Values** on. To change their look, use **Whisker Color** and **Whisker Width** in the **Style** section.

![Error bars in a bar chart](img/bar-chart-error-bars.gif)

### Bar order

To sort the bars, set **Bar Sort Type** and **Bar Sort Order** in the **Y Axis** section of the
**Context Panel**. With the *custom* sort type, **Category Order** in the **Data** section sets the
order. For details, see [Category order](../table-view-1.md#category-order).

### Dates and years, quarters, months

You can categorize DateTime columns using special functions, such as 'Year', 'Month', 'Quarter', '
Year - Month' and 'Year - Quarter':

![Dates in a bar chart](img/bar-chart-dates.gif "Dates in a bar chart")

### Summaries

To show numbers and small charts next to each bar or category label, right-click the viewer and select
**Summaries**. For details, see [Summaries](../table-view-1.md#summaries).

## Videos

[![Bar Chart](../../uploads/youtube/visualizations2.png "Open on Youtube")](https://www.youtube.com/watch?v=7MBXWzdC0-I&t=684s)


## Properties

| Property | Type | Description |
|----------|------|-------------|
| **Data** | | |
| Row Source | string | Determines the rows shown on the scatter plot. |
| On Click | string | Determines what happens when you click on a bar. |
| Category Order | string | How the categories are ordered under the *custom* sort type: by name, row count, an aggregated value, or manually; by default, in the column's own order. |
| Filter | string | Formula that filters out rows to show. Examples: `${AGE}` > 20 or `${WEIGHT / 2)}` > 100, `${SEVERITY}` == 'Medium', `${RACE}`.endsWith('sian') |
| Table | string | A table this viewer is bound to |
| **X Axis** | | |
| Split | string | A categorical column to split data on (each bar represents a category) |
| Split Map | string | Time unit map function for *Split* (applicable to dates only). |
| Show Category Values | boolean |  |
| Show Values Instead Of Categories | boolean |  |
| Show Category Selector | boolean |  |
| **Y Axis** | | |
| Value | string | Value column. See *Value Aggr Type* for aggregation options. |
| Value Aggr Type | string | Value aggregation. |
| Whiskers Type | string | Error bars on each bar: the median with quartiles, or the average with the min and max, standard deviation, or standard error. Drawn when Value Aggr Type is the center the choice names (Avg or Med), not under Relative Values. |
| Relative Values | boolean | When true, each outermost bar is of the same width. This mode is useful for comparing relative value frequency when the *Stack* column is specified. |
| Include Nulls | boolean | Indicates whether the "no data" bar should appear when the *Split* value is not present. |
| Bar Sort Type | string | Whether to sort bars *by category*, *by value*, or in a *custom* order (see *Category Order*). See also *Bar Sort Order* |
| Bar Sort Order | string | Whether the bars should be sorted in ascending or descending order. See also *Bar Sort Type*. |
| Axis Type | string |  |
| Min | number |  |
| Max | number |  |
| Show Value Axis | boolean |  |
| Show Value Selector | boolean |  |
| **General** | | |
| Orientation | string |  |
| Show Mouse Over Rect | boolean |  |
| Show Filtered Rows | boolean | Show which part is filtered Only works with RowSource = All |
| Show Mouse Over Rows | boolean |  |
| Back Color | number |  |
| Axis Color | number |  |
| Bar Color | number |  |
| Category Color | number |  |
| Value Text Color | number |  |
| Bar Border Line Mouse Over Color | number |  |
| Bar Border Line Color | number |  |
| Outer Margin Left | number |  |
| Outer Margin Right | number |  |
| Outer Margin Top | number |  |
| Outer Margin Bottom | number |  |
| Show Empty Bars | boolean | Indicates whether categories with no matching rows should appear as zero-height bars. |
| Show Labels | string |  |
| Allow Dynamic Menus | boolean |  |
| Show Context Menu | boolean | Whether the context menu is shown |
| Title | string |  |
| Description | string | Viewer description that gets shown at the *Descriptor Position*. Markup is supported. |
| Help | string | Help to be shown when user clicks on the '?' icon on top. Could either be in markdown, or a URL (starting with '/' or 'http'). |
| Description Position | flexposition |  |
| Description Visibility Mode | visibilitymode |  |
| **Color** | | |
| Color | string | Numerical column to be used for color-coding. The values in the bin get aggregated using the *Color Aggr Type* property. |
| Color Aggr Type | string | Color aggregation type. |
| Invert Color Scheme | boolean |  |
| Linear Color Scheme | list |  |
| **Stack** | | |
| Stack | string | A categorical column to further split data on. Each category would become a part of the bar resulting from *Split*. Shows stacked bars only when *Value Aggr Type* is additive. |
| Stack Map | string | Time unit map function for *Stack* (applicable to dates only). |
| Show Stack Selector | boolean |  |
| Show Stack Value | string | Shows, inside each stack segment that fits the label, its share of the bar in percent or its aggregated value. See *Stack Value Format*. |
| Stack Value Format | string | Number format for the stack values. *Auto* keeps two significant digits, so large numbers read as whole (60%) and only small ones get the digits that tell them apart (0.00011%). |
| **Selection** | | |
| Show Selected Rows | boolean | Whether the selected rows are indicated. Only works for cumulative aggregations such as count. |
| **Style** | | |
| Auto Layout | boolean |  |
| Max Category Width | number |  |
| Category Value Width | number |  |
| Show Value Axis Line | boolean |  |
| Show Category Zero Baseline | boolean |  |
| Bar Border Line Mouse Over Width | number |  |
| Bar Border Line Width | number |  |
| Max Bar Height | number |  |
| Bar Corner Radius | number |  |
| Vertical Align | verticalaligntype |  |
| Font | string |  |
| Axis Font | string |  |
| Min Text Height | number |  |
| Show Clipped Bar Indicators | boolean | When enabled, shows hatched areas and arrows on bars that are clipped by the value axis range. |
| Whisker Color | number | Color of the error bars. |
| Whisker Width | number | Line width of the error bars. |
| Controls Font | string | Viewer controls elements font. |
| Annotation Font | string |  |
| Formula Font | string |  |
| **Summaries** | | |
| Category Label Summary | list | Numbers and small charts of the rows of a category, shown by its label. Each item is an aggregation or a chart of a column, such as *avg(AGE)*, *pie(SEX)*, *hist(AGE)* or *sparkline(STARTED)*. |
| After Bar Summary | list | Numbers and small charts of the rows of a category, shown past the end of its bar. Each item is an aggregation or a chart of a column, such as *avg(AGE)*, *pie(SEX)*, *hist(AGE)* or *sparkline(STARTED)*. |
| **Legend** | | |
| Legend Visibility | visibilitymode |  |
| Legend Position | flexautoposition |  |
| **Description** | | |
| Show Title | boolean |  |
| **Annotations** | | |
| Show Viewer Annotation Regions | boolean |  |
| Show Dataframe Annotation Regions | boolean |  |
| Show Viewer Formula Lines | boolean | Control the visibility of viewer-level formula lines. Edit formula lines by right-clicking and selecting "Tools \| Formula Lines" from the popup menu. Requires the PowerPack plugin. |
| Show Dataframe Formula Lines | boolean | Control the visibility of dataframe-originated formula lines. Edit formula lines by right-clicking and selecting "Tools \| Formula Lines" from the popup menu. Requires the PowerPack plugin. |

For **Whiskers Type**, **Whisker Color** and **Whisker Width**, see [Error bars](#error-bars).

See also:

* [Column selectors](column-selectors.md)
* [Table View](../table-view-1.md)
* [Viewers](../viewers/viewers.md)
* [JS API: Bar Chart](https://public.datagrok.ai/js/samples/ui/viewers/types/bar-chart)
* [Community: Visualization-related updates](https://community.datagrok.ai/t/visualization-related-updates/521)


---
title: "Trellis plot"
description: Show a grid of smaller charts split by category, each sharing consistent scales, for comparing subsets of data.
keywords:
  - small multiples
  - facet grid
  - lattice plot
  - panel chart
  - category comparison
---

A trellis plot is useful for finding structure and patterns in complex data. It is a layout of smaller
charts in a grid with consistent scales. Each smaller chart represents rows that belong to a corresponding category. The
grid layout looks similar to a garden trellis, hence the name trellis plot.

There are two ways to add a trellis plot, visualized below. To see an existing chart by category without adding
another viewer, [split it](#split-a-viewer) instead.

* click on the **Trellis plot** icon in the toolbox, and then pick the inner chart with the viewer icon in the top left
  corner
* create a viewer that you want to eventually become an inner chart, customize it the way you like, and then click
  on `Viewer | Use in Trellis`

:::note developers

To add the viewer from the console, use:
`grok.shell.tv.addViewer('Trellis plot');`

:::

![Trellis Plot](img/trellis-plot.gif "Trellis Plot")

![viewers-as-trellis](img/viewers-as-trellis.gif)

Typically, you want the data split by one or two columns. Use the column selectors below and to the left of the cells
for that. Each dimension can be split by several columns: the categories nest, and each level gets its own labels.

To change the inner viewer type, click on the viewer icon in the left top corner. The inner viewer's main settings are
next to it, and all of them are on the inner viewer's tab of the **Context Panel**.

Trellis Plot automatically picks up element renderers for rendering categories. For instance, this is how it looks for
chemical structures after performing [R-Group Analysis](../../datagrok/solutions/domains/chem/chem.md#r-groups-analysis):

![R-Group Analysis](../../uploads/chem/r-group-analysis.png "R-Group Analysis")

## Split a viewer

Any built-in viewer that works inside a trellis plot can show its chart once per category. Drag a categorical column, for
example by its header in the grid, over the viewer and drop it on one of the two areas that appear:

* **Split by X**, at the right end of the bottom edge, puts the charts of the categories side by side
* **Split by Y**, at the bottom of the left edge, puts them one under another

The viewer stays the same viewer. It keeps its place, its title and its settings in the **Context Panel**, and a
setting that you change there, or in the cells, applies to every cell. A layout saves it as that viewer together with
its split.

To split by more columns, drop them on the same areas, or pick them with the **+** selectors next to the split columns.

To remove a split, click its column selector and pick the empty item at the top of the list, or right-click it and
select **Reset X columns** or **Reset Y columns**. When the last split column is gone, the viewer shows its own chart
again, with the settings changed meanwhile.

The cells show the chart the way a trellis plot shows it: a histogram as a line with fewer bins, a line chart with its
first Y column.

## Aggregated values

Each cell can show the number of its rows and the aggregated values of columns, such as `avg(AGE)`. Right-click the plot
and use the **Aggregates** menu, or set **Show Count** and **Aggregate** in the **Context Panel**. The values follow the
filter.

**Aggregates Position** tells where they go: **Corners** puts them over the viewer, **Header** in a strip above it, and
**Auto** uses the corners for one or two values of a viewer that leaves them empty, such as a pie chart. In small cells
the names get shorter, then the last values are left out. The number of rows stays the longest.

## Category labels

The trellis decides for each level of labels whether it reads across or along the axis, and how much room it gets:
the labels of an axis never take more than 30% of the viewer. A level of narrow cells turns vertical while the wider
groups above it stay horizontal, and a long label wraps between words before it turns. A label that still doesn't fit
is shortened, and its tooltip shows the full categories. A missing category reads **(no value)**. Set **X Labels
Orientation** or **Y Labels Orientation** to **Horz** or **Vert** to force one direction for every level.

When the data is split by one column only, **Use Tiled View** lays the cells out in rows of **Tiles Per Row**, and a
title above each tile names its category. Click a title to make its tile current.

Hover over the labels of an axis to show the **+** and **-** icons that show more or fewer categories. When not every
category fits, drag the scroll bar next to the labels or turn the mouse wheel over the cells. Click a label to select
its rows.

To move between cells, click a cell and use the arrow keys. Press **Esc** to clear the cell selection or filter.

## Scatter plot labels

When the inner viewer is a [scatter plot](scatter-plot.md#labels) with **Label Columns** set, each cell labels the
rows you select, up to 20 per cell, in a smaller font. **Show Labels For** starts as **FilteredSelected** and doesn't
apply in cells, and **Display Labels** set to **Never** hides the labels. To see every label, open the cell full screen: it labels its rows as a
standalone scatter plot does. A click on empty space in a cell, or in a cell opened full screen, keeps the
selection.

## Axes

Each inner viewer can have independent axis bounds. Use the **Global Scale** option to synchronize axes across all inner viewers:

- **Unchecked** (default): Each inner viewer has its own axis bounds based on its data. Use the inner axes range sliders to adjust the viewport for individual viewers.
- **Checked**: All inner viewers use the same axis bounds calculated from the selected axis columns. This makes it easier to compare values across categories.

When **Show Range Sliders** is enabled, interactive sliders appear on the inner viewer axes (available when axes are visible). These sliders allow you to:

- Adjust the axis range for viewing specific data intervals
- When **Global Scale** is enabled, moving the range slider on one viewer simultaneously adjusts the visible bounds for all other viewers, providing synchronized navigation across all inner viewers

![](img/trellis-inner-axes.gif)

## Many cells

A trellis builds an inner viewer for each cell only while they fit. Past 250 cells, the trellis paints its cells
itself, up to 250,000 of them:

* A scatter plot, histogram, pie chart, bar chart, box plot, line chart, or density plot inside draws itself in each
  cell, without its axes, selectors, or legend. It follows the inner viewer's settings, such as its colors, marker
  shapes, split, and aggregation. Bar charts, box plots, line charts, and density plots share one scale across the
  cells with **Global Scale** on; with it off, each cell has its own.
* Any other inner viewer, and any cell smaller than 8 pixels, becomes a heat map cell: its color shows the cell's row
  count, and a strip at the foot shows the share of selected rows. So do the cells of a viewer whose settings can't be
  drawn this way, such as a stacked bar chart or a box plot with two category columns.

Painted cells work like inner viewers. Hover over a cell to see what's under the pointer, such as a marker's values, a
bin's range, or a slice's category with its row count. Click it to select those rows. Hover over or click a heat map
cell to see or select all its rows. The arrow keys, filters, and selection work the same way.

## Videos

[![Trellis Plot](../../uploads/youtube/visualizations2.png "Open on Youtube")](https://www.youtube.com/watch?v=7MBXWzdC0-I&t=1560s)


## Properties

| Property | Type | Description |
|----------|------|-------------|
| **General** | | |
| X | list |  |
| Y | list |  |
| Allow Viewer Full Screen | boolean | if false, full screen icon will not be shown on inner viewer hover |
| Category Label Font | string |  |
| Show Gridlines | string |  |
| Show Control Panel | boolean |  |
| Sync Mouse Over Row | boolean |  |
| On Click | string | Action to be performed when you click on a trellis cell |
| Pack Categories | boolean |  |
| Tiles | boolean |  |
| Tiles Per Row | number |  |
| Back Color | number |  |
| Row Source | string | Determines the rows shown on the plot. |
| Allow Dynamic Menus | boolean |  |
| Show Context Menu | boolean | Whether the context menu is shown |
| Title | string |  |
| Description | string | Viewer description that gets shown at the *Descriptor Position*. Markup is supported. |
| Help | string | Help to be shown when user clicks on the '?' icon on top. Could either be in markdown, or a URL (starting with '/' or 'http'). |
| Description Position | flexposition |  |
| Description Visibility Mode | visibilitymode |  |
| **X Axis** | | |
| Show X Axes | visibilitymode | Shows horizontal axis for each inner viewer row. Depending on selected inner viewer, axis may be hidden automatically. |
| Show X Selectors | boolean |  |
| Show X Labels | boolean |  |
| X Labels Orientation | textorientation |  |
| **Y Axis** | | |
| Show Y Axes | visibilitymode | Shows vertical axis for each inner viewer column. Depending on selected inner viewer, axis may be hidden automatically. |
| Show Y Selectors | boolean |  |
| Show Y Labels | boolean |  |
| Y Labels Orientation | textorientation |  |
| **Axes** | | |
| Global Scale | boolean | If checked, all inner viewers use the same axis scales. |
| Show Range Sliders | boolean | Shows range sliders for inner viewer axis. Available only if corresponding axes (X or Y) are shown. |
| **Aggregates** | | |
| Show Count | boolean | Shows the number of rows in every cell. |
| Aggregate | list | Columns whose aggregated values every cell shows, each with its type from *Aggregate Agg Types*. |
| Aggregates Position | string | Where the cells show the aggregated values: in the top corners over the viewer, or in a header above it. Auto puts one or two values in the corners of a viewer that leaves them empty, such as a pie chart. |
| **Style** | | |
| Auto Layout | boolean |  |
| Controls Font | string | Viewer controls elements font. |
| **Legend** | | |
| Legend Visibility | visibilitymode |  |
| Legend Position | flexautoposition |  |
| **Data** | | |
| Filter | string | Formula that filters out rows to show. Examples: `${AGE}` > 20 or `${WEIGHT / 2)}` > 100, `${SEVERITY}` == 'Medium', `${RACE}`.endsWith('sian') |
| Table | string | A table this viewer is bound to |
| **Description** | | |
| Show Title | boolean |  |


See also:

* [Viewers](viewers.md)
* [Table view](../table-view-1.md)
* [R-Group analysis](../../datagrok/solutions/domains/chem/chem.md#r-groups-analysis)
* [JS API: Trellis plot](https://public.datagrok.ai/js/samples/ui/viewers/types/trellis-plot)
* [Community: Visualization-related updates](https://community.datagrok.ai/t/visualization-related-updates/521)
---
documents: [visualize/viewers/3d-scatter-plot]
title: "3D Scatter plot"
description: Plot data points on X, Y, and Z axes to explore relationships between three variables.
keywords:
  - xyz chart
  - three-dimensional plot
  - color coding
  - size coding
  - point labels
  - multivariate relationship
---

Use 3D scatter plot to plot data points on three axes to show the relationship between three variables. Each row in the
data table is represented by a marker whose position depends on its values in the columns set on the X, Y, and Z axes.
Additionally, you can color-code and size-code points, as well as display labels next to markers.

:::note developers

To add the viewer from the console, use:
`grok.shell.tv.addViewer('3DScatterplot');`

:::

Controls:

|                           |              |
|---------------------------|--------------|
| Right click               | Context menu |
| Mouse Wheel Up or Plus    | Zoom in      |
| Mouse Wheel Down or Minus | Zoom out     |
| Click                     | Make current |

![3D Scatter Plot](../../uploads/gifs/3d-scatter-plot.gif "3D scatter plot")

## Properties

| Property | Type | Description |
|----------|------|-------------|
| **Data** | | |
| Show Filtered Out Points | boolean |  |
| X Category Order | string | How the X axis categories are ordered: by name, row count, an aggregated value, or manually. |
| Y Category Order | string | How the Y axis categories are ordered: by name, row count, an aggregated value, or manually. |
| Z Category Order | string | How the Z axis categories are ordered: by name, row count, an aggregated value, or manually. |
| Filter | string | Formula that filters out rows to show. Examples: `${AGE}` > 20 or `${WEIGHT / 2)}` > 100, `${SEVERITY}` == 'Medium', `${RACE}`.endsWith('sian') |
| Table | string | A table this viewer is bound to |
| **X Axis** | | |
| X | string |  |
| X Axis Type | string |  |
| Show X Selector | boolean |  |
| **Y Axis** | | |
| Y | string |  |
| Y Axis Type | string |  |
| Show Y Selector | boolean |  |
| **Z Axis** | | |
| Z | string |  |
| Z Axis Type | string |  |
| Show Z Selector | boolean |  |
| **Color** | | |
| Color | string |  |
| Show Color Selector | boolean |  |
| Linear Color Scheme | list |  |
| Categorical Color Scheme | list | Applies only to columns with 100+ categories; below that, the column's color coding is used. |
| **Size** | | |
| Size | string |  |
| Marker Size Scaling | string | Linear or logarithmic scale for the *Size* column. |
| **General** | | |
| Marker Type | string |  |
| Marker Opacity | number |  |
| Marker Random Rotation | boolean |  |
| Back Color | number |  |
| Filtered Rows Color | number |  |
| Filtered Out Rows Color | number |  |
| Selected Rows Color | number |  |
| Missing Value Color | number |  |
| Axis Line Color | number |  |
| Axis Text Color | number |  |
| Grid Line Color | number |  |
| Row Source | string | Determines the rows shown on the plot. |
| Allow Dynamic Menus | boolean |  |
| Show Context Menu | boolean | Whether the context menu is shown |
| Title | string |  |
| Description | string | Viewer description that gets shown at the *Descriptor Position*. Markup is supported. |
| Help | string | Help to be shown when user clicks on the '?' icon on top. Could either be in markdown, or a URL (starting with '/' or 'http'). |
| Description Position | flexposition |  |
| Description Visibility Mode | visibilitymode |  |
| **Labels** | | |
| Label | string |  |
| **Selection** | | |
| Show Mouse Over Row Group | boolean | Highlight 'mouse-over' rows (such as the ones that fall into a histogram bin that the mouse is currently hovering over). |
| Show Selected Rows | boolean | When checked, selected markers are highlighted using the selected rows color. When unchecked, selected markers use their regular color coding. |
| **Misc** | | |
| Show Axes | boolean |  |
| Show Vertical Grid Lines | boolean |  |
| Show Horizontal Grid Lines | boolean |  |
| Dynamic Camera Movement | boolean |  |
| **Style** | | |
| Axis Font | string |  |
| Controls Font | string | Viewer controls elements font. |
| **Legend** | | |
| Legend Visibility | visibilitymode |  |
| Legend Position | flexautoposition |  |
| **Description** | | |
| Show Title | boolean |  |

## Videos

[![3D Scatter Plot](../../uploads/youtube/visualizations2.png "Open on Youtube")](https://www.youtube.com/watch?v=7MBXWzdC0-I&t=1723s)

See also:

* [2D Scatter plot](scatter-plot.md)
* [Column selectors](column-selectors.md)
* [Table View](../table-view-1.md)
* [Viewers](viewers.md)
* [JS API: 3D Scatter plot](https://public.datagrok.ai/js/samples/ui/viewers/types/scatter-plot-3d)
* [Community: Visualization-related updates](https://community.datagrok.ai/t/visualization-related-updates/521)

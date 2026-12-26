---
title: "Network diagram"
description: Visualize graphs where column values become nodes and rows become edges, with color and size coding.
keywords:
  - node-link graph
  - network visualization
  - graph diagram
  - nodes and edges
  - force-directed layout
---

Network diagram visualizes graphs, where values of the specified two columns become nodes and rows become
edges. You can color-code and size-code nodes and columns by choosing the aggregate function that applies
to the values representing an edge or a node. Hover a node to see its column and value, the number of
rows, and the values behind its size and color, if they are set.

To name the edges, set **Edge Label** to a column, such as the type of a reaction. An edge that groups several rows shows the different values of its filtered rows (empty values aside), up to four, and follows the filter; with more than four, it shows the first four, an ellipsis, and the number of values in a circle, such as ⑥ (⑨+ for more than nine). Values are compared as displayed, so 1.001 and 1.002 in a column formatted as `0.00` are one label, 1.00. The tooltip of such an edge gives the number of values and lists them, up to 20. An edge greyed under **Show Filtered Out Nodes** is read over all its rows. **Node Label Font** and **Edge Label Font** set the font of the labels.

:::note developers

To add the viewer from the console, use:
`grok.shell.tv.addViewer('Network diagram');`

:::

General:

|             |              |
|-------------|--------------|
| Right click | Context menu |

![Network Diagram](../../uploads/viewers/network-diagram.png "Network Diagram")

## Videos

[![Network Diagram](../../uploads/youtube/visualizations2.png "Open on Youtube")](https://www.youtube.com/watch?v=7MBXWzdC0-I&t=2007s)


## Properties

| Property | Type | Description |
|----------|------|-------------|
| **General** | | |
| Node1 | string |  |
| Node2 | string |  |
| Edge Color Column | string |  |
| Edge Color Aggr Type | string |  |
| Edge Width Column | string |  |
| Edge Width Aggr Type | string |  |
| Node1 Size | string |  |
| Node1 Size Aggr Type | string |  |
| Node2 Size | string |  |
| Node2 Size Aggr Type | string |  |
| Node1 Color Column | string |  |
| Node1 Color Aggr Type | string |  |
| Node2 Color Column | string |  |
| Node2 Color Aggr Type | string |  |
| Node1 Image | string |  |
| Node2 Image | string |  |
| Node1 Label | string |  |
| Node2 Label | string |  |
| Edge Label | string | Column whose value is shown on each edge, such as the type of a transformation. An edge whose filtered rows differ in the value lists up to four values; with more, it adds their number in a circle, and its tooltip lists the values. |
| Node1 Shape | shapetype |  |
| Node1 Color | number |  |
| Node1 Img | string | put url, or url with placeholders ... to apply individual img |
| Node1 Physics | boolean |  |
| Node2 Shape | shapetype |  |
| Node2 Color | number |  |
| Node2 Img | string | put url, or url with placeholders ... to apply individual img |
| Node2 Physics | boolean |  |
| Merge Nodes | boolean | Merge same values from different columns into one node |
| Show Filtered Out Nodes | boolean |  |
| Filtered Out Nodes Color | number |  |
| Physics | boolean |  |
| Suspend Simulation | boolean |  |
| Miss Simulation | boolean |  |
| Improved Layout | boolean |  |
| Use Common Properties | boolean |  |
| Use Google Image | boolean |  |
| Node Shape | shapetype |  |
| Node Img | string |  |
| Node Color | number |  |
| Edge Color | number |  |
| Edge Width | number |  |
| Show Arrows | arrowtype |  |
| Edges Physics | boolean |  |
| Selected Color | number |  |
| Hover Color | number |  |
| Show Column Selectors | boolean |  |
| Select Rows On Click | boolean |  |
| Select Edges On Click | boolean |  |
| On Node Expand Function | string | Loads external data; called when you double-click on a node. The specified function gets called with the node value as a single argument. Its signature: `dataframe expand(dynamic nodeId)`. |
| Allow Dynamic Menus | boolean |  |
| Show Context Menu | boolean | Whether the context menu is shown |
| Title | string |  |
| Description | string | Viewer description that gets shown at the *Descriptor Position*. Markup is supported. |
| Help | string | Help to be shown when user clicks on the '?' icon on top. Could either be in markdown, or a URL (starting with '/' or 'http'). |
| Description Position | flexposition |  |
| Description Visibility Mode | visibilitymode |  |
| **Style** | | |
| Auto Layout | boolean |  |
| Node Label Font | string | Font of the node labels. |
| Edge Label Font | string | Font of the edge labels (see **Edge Label**). |
| Edge Linear Color Scheme | list |  |
| Edge Categorical Color Scheme | list |  |
| Node1 Linear Color Scheme | list |  |
| Node1 Categorical Color Scheme | list |  |
| Node2 Linear Color Scheme | list |  |
| Node2 Categorical Color Scheme | list |  |
| **Selection** | | |
| Show Selected Rows | boolean | When checked, selected nodes and edges are highlighted using the selected rows color. When unchecked, they keep their regular color coding. |
| **Description** | | |
| Show Title | boolean |  |
| **Data** | | |
| Table | string | A table this viewer is bound to |


See also:

* [Viewers](../viewers/viewers.md)
* [Table view](../table-view-1.md)
* [JS API: Network diagram](https://public.datagrok.ai/js/samples/ui/viewers/types/network-diagram)
* [Community: Visualization-related updates](https://community.datagrok.ai/t/visualization-related-updates/521)
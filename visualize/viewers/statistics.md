---
documents: [visualize/viewers/statistics]
title: "Statistics"
description: Show descriptive statistics such as mean, median, standard deviation, and min/max for chosen columns.
keywords:
  - descriptive statistics
  - summary statistics
  - mean median
  - standard deviation
  - data summary table
---

Provides specified descriptive statistics for the chosen columns.

Many options are available under the context menu.

|                                     |                                                           |
|-----------------------------------------|-----------------------------------------------------------|
| Alt+F                                   | Show in full screen                                       |
| Rows                                    | Choose which rows to include (All, Filtered, or Selected) |
| Context menu \| Statistics \| Histogram | Show histogram                                            |
| Context menu \| Statistics              | Choose descriptive statistics to show                     |
| Context menu \| Open as table           | Add statistics table to the workspace                     |

## Statistical measures

The results include a set of frequently used statistics, among them the measures of central tendency and dispersion:

* arithmetic mean and median
* standard deviation
* minimum and maximum
* number of unique values
* number of missing values

## Properties

| Property | Type | Description |
|----------|------|-------------|
| **General** | | |
| Column Names | list |  |
| Back Color | number |  |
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
| **Description** | | |
| Show Title | boolean |  |

## Videos

[![Statistics](../../uploads/youtube/visualizations2.png "Open on Youtube")](https://www.youtube.com/watch?v=7MBXWzdC0-I&t=2863s)

See also:

* [Viewers](../viewers/viewers.md)
* [Table view](../table-view-1.md)
* [JS API: Statistics](https://public.datagrok.ai/js/samples/ui/viewers/types/statistics)
* [Community: Visualization-related updates](https://community.datagrok.ai/t/visualization-related-updates/521)

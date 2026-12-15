---
title: "Flow"
description: Build a data pipeline from files, queries, functions, and viewers on a canvas, run it, and check each step's result.
keywords:
  - flow
  - visual pipeline
  - data pipeline
  - workflow builder
  - viewer on a step
  - in-node preview
  - autorun
---

In Flow, you build a data pipeline on a canvas. Each step is a file, a query, a function, a viewer, or another flow,
and wires carry data from one step to the next. You see the result of every step as the flow runs. Save a flow to
rerun the same steps later, use it as a step in other flows, or publish its results as a dashboard.

![A flow that filters a table and draws a scatter plot on a step](img/flow-overview.png)

To open Flow, go to **Browse** > **Apps** > **Flow**. On the start screen, click **Blank canvas** to start from
scratch, or **Workflow demo** or **Interactive viewers** to open a finished flow you can run and change. For the
built-in tutorials, click the graduation cap at the bottom left of the canvas.

## Building a flow

1. To add a step, in the **Toolbox** on the left, double-click an item or drag it onto the canvas.
1. To connect two steps, drag from an output on the right of one step to an input on the left of the other. The letter
   in each input and output is the type of data it carries, such as **t** for a table and **c** for a column.
1. To set up a step, click it, and in the [Context Panel](../datagrok/navigation/panels/panels.md#context-panel), fill
   in its settings. Until a step has all it needs, it says **Requires:** and lists what's missing.

![Add two steps and connect them](img/add-two-steps-and-connect-them.gif)

### Finding steps

The **Toolbox** has tabs for files, spaces, queries, saved flows (**Workflows**), and favorites. Below them, the
function list groups functions by what they do, such as **Data Sources**, **Transform Tables**, or
**Cheminformatics**. To find a step by name, enter it in the search box.

Flow also suggests steps:

* The **Suggestions** pane under the **Toolbox** lists steps that fit the data you have. For a table of molecules, it
  offers chemistry steps.
* To add a step that takes a step's output, drag from the output into an empty area of the canvas. A menu lists the
  steps that accept that output. The one you pick is added already connected.

![The menu of steps that take a table, opened by dragging from an output](img/flow-suggestions.png)

To use a file from your computer, drag it onto the canvas. The flow keeps the file and uploads it to the server when
you save the flow.

### Inputs and outputs

A flow can take parameters and return results, like a function:

* The **Inputs** section of the **Toolbox** has inputs for tables, columns, text, numbers, molecules, and other
  values. Wire an input into the steps that use it, and set its value on the input's card or in its **Value** field
  in the **Context Panel**. When you run the flow, Flow asks only for inputs that have no value.
* To make a step's result an output of the flow, drag from its output onto the **OUTPUTS** strip on the right of the
  canvas.

An output with an arrow, such as **Table →**, passes on the table the step worked on. Chain steps through it to make
them change one table in order.

### Organizing the canvas

* To select several steps, <kbd>Ctrl</kbd>+click them, or hold <kbd>Shift</kbd> and drag a box around them.
* To delete a step, select it and press <kbd>Delete</kbd>. To copy steps, select them and press <kbd>Ctrl+C</kbd>,
  then <kbd>Ctrl+V</kbd>.
* To move around the canvas, drag an empty area. To zoom, scroll.
* To fold a step down to its title, click ▾ in its title.
* To group steps, select them, right-click one of them, and select **Group selected**. A group moves as one and folds
  to a single card.
* To arrange the whole flow from left to right, on the ribbon, click **Tidy up layout**.
* To undo a change, press <kbd>Ctrl+Z</kbd>. To redo it, press <kbd>Ctrl+Shift+Z</kbd>.

## Running a flow

To run the flow, on the ribbon, click **Run the flow** (the play icon). When a step is done, it shows a green check
and the size of its result in rows × columns. Each wire shows the size of the table that passed through it. To see a
step's result, click the step. The result opens in the **PREVIEW** panel under the canvas.

![Run the flow and look at a step's result](img/run-the-flow-and-look-at-a-step-s-result.gif)

When a step fails, it shows the error. Flow skips the steps that depend on it and runs the rest.

### Rerunning steps

When you change a step, that step and every step after it show **Out of date**. Steps that open a file, add a column,
or draw a chart rerun on their own. You can also rerun parts of the flow yourself:

* To rerun the out-of-date steps after every change, on the ribbon, click the lightning icon to turn on autorun. The
  flow saves this setting.
* To rerun a step and everything after it, right-click the step and select **Run from here**.
* To rerun one step with the data from the last run, right-click it and select **Rerun this node only**.
* To check a step's result without running the whole flow, right-click the step and select
  **Run up to here & preview**.

To pause at a step, add a **Breakpoint** step after it, and on the **Run** menu, select **Debug (stop at
breakpoints)**. To go on, select **Continue**. To stop a run, select **Stop**.

## Viewing results

Each output table of the flow gets its own tab next to **Canvas** at the bottom of the view. A green dot on the tab
means the table is up to date. To open the table as a full table view, click its tab. There you can add viewers,
filter, and sort as with any table. The flow saves the layout of each tab.

![An output table of the flow open in its own tab](img/flow-result-tab.png)

To see what a flow does as a script, on the ribbon, click **See the steps (generated script)** (the eye icon). This
script runs when the saved flow is called from **Browse** or from another flow.

## Adding charts

Most [viewers](../visualize/viewers/viewers.md) are steps too. To add a chart, find the viewer in the **Toolbox**, for
example by entering `scatter`, and connect a table to its **Table** input. The chart appears on the step as soon as
the table is ready. The viewer picks the columns to show. To choose them, click the step, and in the
**Context Panel**, set **X** and **Y**. You work with the chart on the step, its in-node preview, as in a table view,
including its right-click menu.

![Add a scatter plot step fed by a file](img/add-a-scatter-plot-step-fed-by-a-file.gif)

### Chart previews

* To hide a chart, click ⊟ in the step's title, or right-click the step and select **Hide preview on node**. To show
  it again, click ⊞. A hidden chart opens in the **PREVIEW** panel when you click the step.
* To resize a chart, drag the grip in its bottom-right corner. The flow saves the size.

Steps that return a widget or an image, such as a molecule drawing, also have the ⊞ button. Their preview starts
hidden.

![Hide, show, and resize the chart on a step](img/hide-show-and-resize-the-chart-on-a-step.gif)

## Saving and sharing

To save the flow, click **SAVE**. To open a saved flow, on the ribbon, click **Open a flow** (the folder icon). You
can [share](../datagrok/navigation/basic-tasks/basic-tasks.md#share) a flow like any other item.

A saved flow is a [function](../datagrok/concepts/functions/functions.md). You can:

* Run it from **Browse**, like a script. It asks for its inputs and returns its outputs.
* Use it as one step in another flow: in the **Toolbox**, open the **Workflows** tab (the sitemap icon) and drag the
  flow onto the canvas.

To share a flow as a file, on the **Flow** menu, select **Export .flow**. To open such a file, select
**Import .flow…**.

### Publishing a dashboard

To publish the flow's output tables as a [dashboard](../datagrok/concepts/project/dashboard.md):

1. Run the flow and click **SAVE**.
1. In the **Dashboard** section, keep **Create dashboard** selected, and click **SAVE & PUBLISH…**.
1. In the **Save project** dialog that opens next, save the dashboard.

![The Save Flow dialog with its Dashboard section](img/flow-save-dialog.png)

People who open the dashboard see the output tables and their layouts, not the canvas.
[Data sync](../datagrok/concepts/project/dashboard.md#data-sync) is on for each table, so the dashboard reruns the
flow each time someone opens it. A flow with a table, column, or file input publishes a snapshot instead. To update the
dashboard after you change the flow, save the flow again with **Create dashboard** selected.

See also:

* [Dashboards](../datagrok/concepts/project/dashboard.md)
* [Functions](../datagrok/concepts/functions/functions.md)
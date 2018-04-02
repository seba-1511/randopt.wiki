**Warning** This tutorial is not complete and there is [an open issue about it](https://github.com/seba-1511/randopt/issues/19).

----------------------------------------------------

# Overview

This tutorial introduces tools to visualize and analyse JSON results generated with randopt.
It is divided in two parts.

1. We'll introduce roviz and see how to use it to create and share standalone Web reports.
2. Using the randopt's programmatic API, we'll create a visualization tool to monitor the state of a hyperparameter search experiment.

# Roviz.py

<div style="text-align:center;">
<p align="center">
<a href="https://cdn.rawgit.com/seba-1511/randopt/78d6c244/assets/html/simple_saved_report.html">
<img src="https://github.com/seba-1511/randopt/blob/master/assets/images/roviz_overview.png" style="max-width:80%;" />
</a>
</p>
</div>


## Generating the Web Interface

Let's expand the simple example from the [package overview](Home) as follows.

~~~python

import randopt as ro
from random import random

f = lambda x, y: x**2 + y**2

experiment = ro.Experiment(name='simple_example',
                           params={
                                'x': ro.Normal(),
                                'y': ro.Normal(),
                           })

experiment.sample_all_params()
result = f(experiment.x, experiment.y)
experiment.add_result(result, data={
    'random_convergence': [random() / n for n in range(1, 21)]
})
~~~

In this case, we're again finding parameters `x` and `y` which minimize a 2-dimensional quadratic, and record their value together with a list of random numbers.

By running this file multiplie times, we record a couple of results as JSON summaries.
We can then generate the web interface by calling 

```shell
roviz.py randopt_results/simple_example
```

which should open your default browser with a web page similar to [this one](https://cdn.rawgit.com/seba-1511/randopt/78d6c244/assets/html/simple_example.html).
To create this file, roviz goes through all saved JSON summaries and concatenates them as a JSON list.
It then parses an HTML template and replaces placeholder values by the ones from the JSON summary.
This means that all results are available in the HTML file and that a new file must be generated whenever new JSON summaries are created.

## Using the Web Interface

The Web interface is divided in two sections: *Plots* and *Table*. 
The Plots sections - initially empty - will contain all the plots we create from the values of the JSON summaries.
The Table section contains a large table whose rows are JSON summaries and columns are the parameters / data values for that particular summary.
The table can be automatically sorted by clicking on its headers.

Let us now populate the Plots section.
To do so, select some results from the table by clicking on their rows or select them all by clicking on the `+/- All` header.
The checkbox in the first row should be checked, and the number of selected results near the top right of the table should be updated.
Then click on the green **Add Plot** button.
You should now see a new empty graph in the Plots section.

To interact with the graph, we can change the values of each axes by selecting them in the drop-down menu.
For example, one could plot the effect of the `x` variable on the recorded result.

<div style="text-align:center;">
<p align="center"><img src="https://github.com/seba-1511/randopt/blob/master/assets/images/vis_tuto_x_vs_result.png" /></p>
</div>

The content of list values (e.g. `random_convergence`) can be plotted individually by selecting `List Indices` on the other axis.
Finally, we can also modify the title of a graph (in this case `Plot 0`) by clicking on its current value.
More graphs can be added by following the same procedure, and they can be removed by clicking on the red *remove* button.

**Note** The graphs are generated using [Plotly.js](https://plot.ly/javascript/) and are interactive. You can also export them to the plotly website, and directly work on them form there.

## Sharing an HTML Report

Once we are satisfied with our Web report, we can export it for future access or sharing.
To do so, click on the blue **Export Plots**.
This will open a new browser tab which contains the code of your report, which you can then save as any HTML file.
Upon opening this HTML file, you should see all your plots restored as they were in the original window.

The way exportation works is the following.
A JavaScript function reads the code of the current page in order to recreate the initial HTML template.
Then, the state of the dynamic Web application (AngularJS) is read and overwritten in the HTML template.
This new HTML template is then opened in the new browser tab.

As an example, we plotted the influence of X and Y on the results, together with the random convergence values and saved this report. You can access [this demonstration here](https://cdn.rawgit.com/seba-1511/randopt/78d6c244/assets/html/simple_saved_report.html).

# Programmatic API

Now that we've seen how to generate HTML reports using roviz, let's have a look at how we can use the programmatic API to build custom visualization.
Our task will be to write a monitoring interface for hyperparameter optimization.
The resulting script is available in [in the example folder](https://github.com/seba-1511/randopt/blob/master/examples/monitor.py) and will look like the following image.

<div style="text-align:center;">
<p align="center"><img src="https://github.com/seba-1511/randopt/blob/master/assets/images/monitor_screenshot.png" /></p>
</div>


1. Use the API to filter some results.
2. Create some visualization using terminaltables/mpl/bashplotlib to monitor the current state of an experiment.

Plotly is a library which draws interactive plots in web. We are using it to draw almost everything that needs to be drawn. 

Plotly is available in many languages (Python, R, Julia, ...), but we are using the Javascript version. The API is slightly different between different languages, so if you are googling for anything Plotly-related, it is important to specify that you are using the Javascript version.

The [official docs](https://plotly.com/javascript/) are, uhm, not great, so the following is an attempt to write down our understanding of Plotly's philosophy.

# How to Plotly

If you're coming from a Matplotlib background, you would expect to have separate functions for different plot types, like scatter plots, histograms or pie charts. You would pass your data to those functions and set the properties of the plots using keyword arguments. 

Things are done differently in Plotly.js. In Plotly, everything revolves around the *arguments* of this function:
```javascript
Plotly.newPlot(div, data, layout, config);
```
To understand the idea behind Plotly, it is important to understand what each of those arguments does. The [docs](https://plotly.com/javascript/plotlyjs-function-reference/) serve as an okayish reference, but for a quick summary:
- `div` - the HTML div into which Plotly will put your plot. This can be either the id of the div as a string, or the result of `document.getElementById`. 
- `data` - an array of objects, where every object corresponds to one line. More on this below. 
- `layout` - an object which specifies the visible properties of the figure and of the axes in the figure. 
- `config` - an object which controls the interactive properties of the figure, like what happens when you zoom or hover over it. 
- (`frames` - a vector of frames, which control the animation. We will leave animations out for now.)

Of these, you will mostly be fiddling with `data` and `layout` to make the plot look like the way you want.

It is easiest to explain on an example. Let's say you want to plot $\cos(x)$ with a blue line and $\sin(x)$ with red markers.

TODO: image

In Matplotlib, this would be something like

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2 * np.pi, 50)
y1 = np.cos(x)
y2 = np.sin(x)

plt.plot(x, y1, color="blue")
plt.scatter(x, y2, color="red")
```

Two separate function calls for two plots. In Plotly, you instead create the `data` vector with two entries. 

```javascript
let x = [];
for (let i = 0; i < 50; i++) {
  x.push(i * 2 * Math.PI / 50);
}

let y1 = x.map(value => Math.cos(value));
let y2 = x.map(value => Math.sin(value));

let data = [
  {x: x, y: y1, type: 'scatter', mode: 'lines', line: {color: 'blue'}},
  {x: x, y: y2, type: 'scatter', mode: 'markers', marker: {color: 'red'}}
];

Plotly.newPlot('myDiv', data);
```

Each entry in the `data` vector corresponds to what would be one invocation of a plotting function in Matplotlib. In Plotly's lingo, those entries are called **traces**. In addition to data, traces also set the properties of the plot, in our case, the color of the line or the markers. The type of the plot is set through the `type` parameter; if you don't specify it, Plotly will make an educated guess. Line plots and scatter plots belong to the same plot type in Plotly called `scatter` ([docs](https://plotly.com/javascript/line-and-scatter/)). The `mode` parameter specifies, that you want only lines or only markers.

Now, say you want to add another orange line to plot $\cos(x) + \sin(x)$. Plotly provides a range of functions to modify existing plots by changing their `data` or `layout`. To add another line, use `addTraces`:
```javascript
let y3 = x.map(value => Math.cos(value) + Math.sin(value));
let orangeTrace =
    {x: x, y: y3, type: 'scatter', mode: 'lines', line: {color: 'orange'}};

Plotly.addTraces('myDiv', orangeTrace);
```

This extends the `data` vector so that it now contains three elements. Important to note: `addTraces` modifies the `data` variable in-place! This is especially important if you have many similar plots which build upon each other by adding or removing lines. We discuss this problem below in known issues. 

On the other side, maybe you want to add data to an existing trace; for example, to draw an animation. This can be done using `extendTraces`:

TODO: example
TODO: explain why we are passing a vector of vectors as data (because it is possible to update multiple traces with this function)
TODO: the index of a trace is important

Similar functions exist to remove traces, change the layout and so on. See the (function reference)[https://plotly.com/javascript/plotlyjs-function-reference] for a full description.

# Known issues & tricky things

## Plotly modifies the objects you give it!
Doing 
```javascript
Plotly.newPlot('test', traces);
```
is not ok and any calls to `addTraces` will modify `traces`, but doing 
```javascript
Plotly.newPlot('test', [trace1, trace2, trace3]);
```
is ok and will not modify anything. Hopefully.

## Animations take O(N^2) memory

## Subplots don't work on mobile
Plotly does support [subplots](https://plotly.com/javascript/subplot-charts/), but the spacing gets messed up on mobile. Instead, you can pass the number of columns you want to the Plotly shortcode like this:
```
{{< plotly id="plotlyDiv" cols=3 >}}
```
and it will automatically create three divs, `plotlyDiv1`, `plotlyDiv2` and `plotlyDiv3`, with 33% of the width. On mobile, those divs will stack vertically. 

If you want to have multiple rows, just use multiple shortcuts.

## Height and width
Plotly can't make the div bigger, so it already has to have the height and width that you need. Use our custom shortcode as described [here](https://github.com/Multiscale-and-Stochastic-Dynamics-TUM/dynamics-explorables/wiki/How-to-add-new-content#how-to-include-a-plotly-plot) to create a div and set its height.

## No streamline plots
The Python version of Plotly does support streamlines, but the Javascript version doesn't. Instead, we implemented our own streamline function which can be found in `./modules/plotly/streamlines`. 


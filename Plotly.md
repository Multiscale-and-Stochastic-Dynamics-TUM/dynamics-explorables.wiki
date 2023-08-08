Plotly is a library which draws interactive plots in web. We are using it to draw almost everything that needs to be drawn. 

Plotly is available in many languages (Python, R, Julia, ...), but we are using the Javascript version. The API is slightly different between different languages, so if you are googling for anything Plotly-related, it is important to specify that you are using the Javascript version.

The [official docs](https://plotly.com/javascript/) are, uhm, not great, so the following is an attempt to write down our understanding of Plotly's philosophy.

# How to Plotly

> 📝 **Note:**
>
> To follow along, create a new post and add a Plotly-shortcode with the id `myDiv`:
>
> ```
> {{< plotly id="myDiv" >}}
> ```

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

<p align="center">
  <img src="https://github.com/Multiscale-and-Stochastic-Dynamics-TUM/dynamics-explorables/blob/main/.github/wiki/plotly_example.png"
       alt="A plot with a blue cos(x) and a red sin(x) lines" />
</p>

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
(`layout` and `config` are optional arguments — we're just using the defaults here).

Each entry in the `data` vector corresponds to what would be one invocation of a plotting function in Matplotlib. In Plotly's lingo, those entries are called **traces**. In addition to data, traces also set the properties of the plot: in our case, the color of the line or the markers. The type of the plot is set through the `type` parameter; if you don't specify it, Plotly will make an educated guess. Line plots and marker plots belong to the same plot type in Plotly called `scatter` ([docs](https://plotly.com/javascript/line-and-scatter/)). The `mode` parameter specifies that you want only lines or only markers.

Now, say you want to add another orange line to plot $\cos(x) + \sin(x)$. Plotly provides a range of functions to modify existing plots by changing their `data` or `layout`. To add another trace, use `addTraces`:
```javascript
let y3 = x.map(value => Math.cos(value) + Math.sin(value));
let orangeTrace =
    {x: x, y: y3, type: 'scatter', mode: 'lines', line: {color: 'orange'}};

Plotly.addTraces('myDiv', orangeTrace);
```

<p align="center">
  <img src="https://github.com/Multiscale-and-Stochastic-Dynamics-TUM/dynamics-explorables/blob/main/.github/wiki/plotly_orange_line.png"
       alt="A plot with a blue cos(x), a red sin(x) line and an orange cos(x) + sin(x) lines." />
</p>

This extends the `data` vector so that it now contains three elements. Important to note: `addTraces` modifies the `data` variable in-place! That is, if you now check the length of the `data` vector, it will consist of three elements

```javascript
console.log(data) // > Array(3) [ {…}, {…}, {…} ]
```

This is especially important to know if you have many similar plots which build upon each other by adding or removing traces. We discuss this problem below in known issues. If you want to keep your original `data` vector with two entries, create a copy of the vector before giving it to Plotly. 

```javascript
Plotly.newPlot(div, structuredClone(data), layout, config);
```

On the other side, maybe you want to add data to an existing trace; for example, to create an animation. This can be done using `extendTraces`. Let's extend the blue and the orange line to the interval $[0, 4\pi]$:

<p align="center">
  <img src="https://github.com/Multiscale-and-Stochastic-Dynamics-TUM/dynamics-explorables/blob/main/.github/wiki/plotly_extended.png"
       alt="The blue and the orange lines now go to 4π." />
</p>

```javascript
let xext = [];
for (let i = 0; i < 50; i++) {
  xext.push(2 * Math.PI + i * 2 * Math.PI / 50);
}

let y1ext = xext.map(value => Math.cos(value));
let y3ext = xext.map(value => Math.cos(value) + Math.sin(value));

Plotly.extendTraces('myDiv', {x: [xext, xext], y: [y1ext, y3ext]}, [0, 2])
```

There are several things to note here. First, `extendTraces` allows extending several traces at once. To do so, you need to know the ids of the traces you want to modify. In our case, we want to modify traces at the indices `0` and `2` which correspond to the blue and the orange lines. In real-world scenarios, you might have many traces, so it might be hard to keep track of ids.

Second, note how funny the second argument to `extendTraces` looks. Instead of passing a vector of objects like we did before, we are passing an object which contains vectors of vectors! Note how the values of `x` and `y` are vectors of vectors, where the outer vector corresponds to the two traces that we want to update, and the inner vector contains the data. You also need to use a vector of vectors if you are only updating a single trace. 

```javascript
let y2ext = xext.map(value => Math.sin(value));
Plotly.extendTraces('myDiv', {x: [xext], y: [y2ext]}, [1])
```

No idea why Plotly does it this way. ¯\\\_(ツ)\_/¯

Third, you only need to give `extendTraces` the information that has changed. Note how we are not specifying the color of the lines or the type of the plot anymore. This is a general theme through most of Plotly's functions which update an existing plot.

Hopefully, by this point, you have a feeling for how Plotly works. We've covered functions to add and extend traces, but similar functions exist to remove traces, change the layout and so on. See the [function reference](https://plotly.com/javascript/plotlyjs-function-reference) for a full description. The key thing to understand about Plotly is that all those functions are agnostic to the plot type you are working with. Be it pie charts, histograms or scatter plots, you will be using the same functions to create the plot and add new traces, while all plot-specific parameters are set through the `data` vector. 

# How to do specific things
## Animations
Animations are a big thing for explorable explanations. There are two main approaches:
1. use native Plotly's animations by setting `frames`
    - do this if you have few datapoints
    - or if you only want to set a few key frames and let Plotly interpolate in between
2. use `extendTraces` or `restyle`
    - do this if you have many datapoints
    - or if you can exactly compute all frames and don't need interpolation
    - or for anything like a point with a long tail moving along a trajectory in phase space

Basically, with `frames`, you are setting key frames (starting state and final state), and Plotly interpolates in between. This is useful if you don't care exactly how a trajectory gets from point A to point B, but you want it to bounce funnily in between. However, each frame has to contain all x- and y-datapoints of the trace; you can't say "remove the first point from the trace, add a new one in the end, but reuse all the middle points". Therefore, if each frame contains $N$ datapoints, and you want to have $M$ frames, the total animation takes $O(NM)$ amount of memory, even if most of the datapoints between the frames are the same.

This makes the second approach vastly more useful for animating trajectories of ODEs. Here, you basically just push new points into the existing trace and redraw the line without any fancy interpolation in between. If you want to push new points, use `extendTraces`, if you want to update all points, use `restyle`.

For the first approach, check out the code of Arnold's cat map; for the second, see the Lorenz attractor. 

# Known issues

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

## It is not possible to create rainbow-colored lines in 2D
Infinite sadness. :((

It is possible to color a single line into different colors in 3D (like in the Lorenz attractor), and it is possible to color markers in 2D, but not lines in 2D. The only solution would be to cut the trace into many small pieces and color them individually. 

## Subplots don't work on mobile
Plotly does support [subplots](https://plotly.com/javascript/subplot-charts/), but the spacing gets messed up on mobile. Instead, you can pass the number of columns you want to the Plotly shortcode like this:
```
{{< plotly id="plotlyDiv" cols=3 >}}
```
and it will automatically create three divs, `plotlyDiv1`, `plotlyDiv2` and `plotlyDiv3`, with 33% of the width. On mobile, those divs will stack vertically and take 100% of the width. 

If you want to have multiple rows, just use multiple shortcuts.

## Height and width
Plotly can't make the div bigger, so it already has to have the height and width that you need. Use our custom shortcode as described [here](https://github.com/Multiscale-and-Stochastic-Dynamics-TUM/dynamics-explorables/wiki/How-to-add-new-content#how-to-include-a-plotly-plot) to create a div and set its height. Do not set the height and width of the plot through Plotly, as will look bad on mobile.

## No streamline plots
The Python version of Plotly does support streamlines, but the Javascript version doesn't. Instead, we implemented our own streamline function which can be found in `./modules/plotly/streamlines`. 


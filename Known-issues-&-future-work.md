# Design
## Mobile
- Set everywhere `config = {responsive: true}` so that the plots scale when the window size is changed
- Multi-line slider labels don't look good (like the slider for the starting position in Poincare map)

## Night mode
- Background of the plots doesn't work on mobile. It is possible to fix it by making the background transparent (setting `paper_bgcolor: '#ffffff00'` and `plot_bgcolor: '#ffffff00'` in the layout), but then it might mess up other colors like the colors of the axes.

## Misc.
- Use theme colors from the `theme-vars.css` file for all Plotly plots

# Individual posts
## Introduction
- Maybe rewrite to make the text less mathy, this should be a gentle introduction

## One dimensional maps
- Add more text?

## Invariant measures
- Replace number input fields by a double slider like [here](https://codingartistweb.com/2021/06/double-range-slider-html-css-javascript/). 
- It is possible to click on "draw interval" and "draw preimage" without setting any input

## Hopf
- Don't use Plotly-based subplots, use the `cols` setting in the Plotly shortcut instead. 

## Poincaré map
- The image with the car doesn't look very good on mobile
- Don't use Plotly-based subplots, use the `cols` setting in the Plotly shortcut instead. 

## Arnold's cat
- Needs more text to become an actual explorable, the widget right now is just for demo purposes
- Maybe take an actual image of a cat and evolve it through the map?

## Lorenz attractor
- Needs more text to become an actual explorable, the widget right now is just for demo purposes
- Set `uirevision` to not change the layout when the plot updates [docs](https://plotly.com/javascript/uirevision/)




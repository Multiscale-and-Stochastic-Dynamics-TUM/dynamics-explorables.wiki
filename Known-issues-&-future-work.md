# Design
## Mobile
- Multi-line slider labels don't look good (like the slider for the starting position in Poincare map)

## Night mode
- If one switches the page from light mode to dark mode (or vice versa), the CSS colors picked by `getCSSColor` in code don't change. They only change on the update of the page. 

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
- Second plot is not working
- Remove old code for the last figure
- The image with the car doesn't look very good on mobile
- Don't use Plotly-based subplots, use the `cols` setting in the Plotly shortcut instead. 

## Arnold's cat
- Needs more text to become an actual explorable, the widget right now is just for demo purposes
- Maybe take an actual image of a cat and evolve it through the map?

## Lorenz attractor
- Needs more text to become an actual explorable, the widget right now is just for demo purposes
- Set `uirevision` to not change the layout when the plot updates [docs](https://plotly.com/javascript/uirevision/)




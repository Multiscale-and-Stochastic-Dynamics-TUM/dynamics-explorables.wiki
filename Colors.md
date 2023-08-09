A lot of effort was put into keeping all color-related definitions in a single place, so please, read the following brief description about how to use colors in your Plotly plots. In particular, if you follow this guideline, the colors will look nice in dark mode. 🌜

# TLDR:
Follow one of those ways when choosing colors for Plotly plots:
1. Don't specify your own colors at all. All theme defaults are already set to match our custom color scheme. This includes the background of the plots, text, annotations, axes, discrete and continuous colormaps. 
2. Use, e.g., `let red = getCSSColor('--red')` to fetch our custom red color.
3. Use a fixed color given by its hex value, but make sure that the color looks good in both light mode and dark mode. To ensure that all plots on the website look nice and consistent, this approach should only be used sparsely for small decor elements. 

# Long guide
Global colors for the website are located in `themes/papermod/assets/css/core/theme-vars.css`. This includes interface colors (used for the background, post cards, fonts, ...), accent colors (used for buttons and links) and rainbow colors (used in plots and for any graphical elements). Most colors come in a light-mode and dark-mode variants. 

Changing the definitions of the colors in this file should update all colors throughout the whole website. This is why it is important to keep all definitions in this file alone. 

When you load a page, the script at `themes/papermod/assets/js/darkmode.js` gets executed. This script does two things: it sets the default template for all Plotly plots to the current color scheme (dark/light mode), and it adds an event listener to the dark mode button in the top right corner of the page. Whenever the button is clicked, the event listener changes the template for all Plotly plots again to the new scheme. 

You can check out the template definitions in `themes/papermod/assets/js/darkmode.js` to see all default values. Note that you can use the names of CSS variables from `theme-vars.css` instead of color names. For example, here is the specification of `font` from `darkTemplate`:
```javascript
const darkTemplate = {
  'template.layout': {
        // ...
        font: {color: '--content'},
        // ...
   }
};
```
The `--content` var sets the color of the text on the website, so it makes sense to use the same color for any text inside Plotly plots. 

When the template is used for the first time, those CSS variables are replaced by the corresponding color from `theme-vars.css` by the function `evalColors`. This way, changing the value of `--content` inside `theme-vars.css` should update the default template. 

In addition to this, the templates also define default discrete and continuous colormaps. The discrete colormap is used, for example, whenever you plot multiple lines without picking a color, the continuous map is used for stuff like contour plots. The continuous maps exist in a sequential and diverging version:

<p align="center">
  <img src="https://github.com/Multiscale-and-Stochastic-Dynamics-TUM/dynamics-explorables/blob/main/.github/wiki/colormaps.png"
       alt="" />
</p>

The continuous colormaps are the only colors that are defined outside `theme-vars`, but they are also not used or changed that often. 
# Content

## Scope
Our aim is not to provide a self-sufficient resource on dynamical systems that will cover everything there is to know on the topic, but to rather focus on a few interesting concepts which can be explained in a visual way. Over time, the collection of posts will grow organically in this way.

## Order of posts
The ordering of posts is very loose, so you should not expect the reader to have read all previous posts before starting yours. If your post does have strict prerequisites, you can link to them in the beginning ("as we discussed in the post on X, ..."). Use keywords to connect related posts!

## Writing style
In general, we aim for a playful and exploratory style. The explorables should be something people would want to read in their free time, not something that feels like a chore. The content should be understandable to people with some basic background in calculus, ODEs and linear algebra (think, non-mathematics STEM-students).

Some good examples of other explorables:
- 3Blue1Brown YouTube videos
- [Nicky Case's](https://ncase.me/) explorables, in particular, [the evolution of trust](https://ncase.me/trust/) is really good
- Bret Victor's [ladder of abstraction](http://worrydream.com/#!2/LadderOfAbstraction)

The explorables should follow the same general structure:

1. Start with an introduction/motivation of the problem that is accessible to people with no mathematical background. Try to start from a specific, real-world question instead of jumping right into the mathematical abstractions. Avoid jargon or too long and complex equations or definitions. Here is a [video](https://www.youtube.com/watch?v=ojjzXyQCzso&feature=youtu.be) by the creator of 3blue1brown that contains lots of tips of how to explain math on the Internet. 
2. Have an interactive widget that does something interesting. Try not to overload it with interactivity -- have maybe just one button that does something interesting. Ideally, it should be clear how to use the widget and interpret the results even without reading the text. 
3. Now that you have the reader's attention, you can gradually increase the level of complexity and abstraction by introducing definitions, using equations and theorems. Use more widgets to illustrate the concepts. The widgets can also gradually allow more interactivity as the reader gets familiar with them. 
4. In the end, you can have a sandbox widget: a widget, which allows all possible interactions. 

## Misc.
We use American English throughout the website.

# Code

## Code style

We use clang-format to style the code uniformly. If you use VS Code, install the [clang-format](https://marketplace.visualstudio.com/items?itemName=xaver.clang-format) extension. It is strongly recommended to set the `formatOnSave` setting to true to format the code every time you save the file. 

The keyword `let` should be used to define new variables instead of `var`. See [here](https://stackoverflow.com/questions/762011/what-is-the-difference-between-let-and-var) for details. Use `const` for immutable variables. 

We use `camelCase` to name functions and variables, `CAPITAL_LETTERS` or `camelCase` for constants (this is not very consistent throughout the code, use whichever you prefer), `PascalCase` for class names. Example:

```js
const TIME_LIMIT = 100.0;

let currentFrame = 0;

function updatePlot(){
    // ... 
}

const person = new Person();
```

Although JavaScript is sometimes weirdly okay with leaving the semicolon `;` out, we are not. Every statement or expression should end with a semicolon.

As to the rest, follow the [MDN style guide](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Writing_style_guide/Code_style_guide/JavaScript) for good formatting practices (but note that we use a different formatter, and some points do not apply to us since those guidelines refer to styling code snippets and not actual code). 

## File structure

The JavaScript files are split into two categories.

Files directly related to posts are located in `/assets/js/`. There is a one-to-one mapping between an explorable and a JavaScript file. Those files manage the widgets, the simulations, and everything there is to do. Because of how Hugo works, it is not possible to have the Markdown files and the corresponding JavaScript files in the same place. To link the JavaScript file `/assets/js/my-explorable.js` to a post, set the YAML property `js: my-explorable` in the Markdown file. 

Files with reusable functions are located in `/assets/js/modules/`. Those files provide some common components which can be used by multiple explorables. For example, `/assets/js/modules/simulation/ode_solver.js` implements an ODE solver. Those files can be imported like this:
```js
import {solve_ode} from './modules/simulation/ode_solver';
```

## In-code documentation

Functions should be documented, especially the public functions in `/assets/js/modules/`. We use JSDoc-style comments. Example:

```js
/**
 * Calculate the sum of two numbers.
 *
 * This function takes two numbers as input and returns their sum.
 *
 * @param {number} a - The first number.
 * @param {number} b - The second number.
 * @returns {number} The sum of the two numbers.
 */
function calculateSum(a, b) {
  return a + b;
}
```

The first line should be short, use present tense and the imperative form ("do this" instead of "does this"). After that, you can explain the function in more details. If the arguments are self-explainable, they can be left out. 
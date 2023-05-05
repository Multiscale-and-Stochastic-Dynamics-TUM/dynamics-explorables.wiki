The first approach used in this project was the package streamlit. It allows to create web pages in python with very simple coding. 

It can be installed using pip and then it has to be imported on the python file. Here are some of the most common streamlit functions:

```python

import streamlit as st

st.title("My title")
st.header("My heather")
st.write("some text")
st.latex("a^2 + b^2 = c^2")

st.plotly_chart(plotly_figure)
```

This code will create a title, header, write text, write a latex equation and show a plotly figure (if it provided). Also latex can be included in the write function using the standard $ for indicating equations if the text is a raw string.

And also some of the most common widgets:

```python
slider_value = st.slider("This is an slider", min_value=0, max_value=10, step=1)
```

For more information, check [https://docs.streamlit.io/](https://docs.streamlit.io/).

### Pros

- Allows to use python.
- Very easy to code.
- You get a first working example very quickly.

### Cons

- Very rigid framework. Many things like custom CSS design are not supported.
- We hoped that Julia would work in streamlit which would allow us to use powerful Julia ODE solvers. Unfortunately, it doesn't work because Streamlit uses multithreading and the Julia interface to Python is not thread-safe (see [here](https://github.com/streamlit/streamlit/issues/4585) for more information).
- Clunky animations. It is expensive to update plots with new information as they have to be redrawn every time from scratch. 

Eventually, we decided to use [[Hugo]] and javascript instead of streamlit. The streamlit progress is archived in the branch `archive/streamlit`. 
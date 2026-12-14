Testing github pages with plain html documents, pyscript and pyodide.

Link to page
[rakko87.github.io](https://rakko87.github.io)  



2026-Desember-14
================

Test locally:

`python3 -m http.server`



Math
====

$O = 2 \pi r$

$\sqrt{3x-1}+(1+x)^2$

**The Cauchy-Schwarz Inequality**\
$$\left( \sum_{k=1}^n a_k b_k \right)^2 \leq \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)$$

rgb(9, 105, 218)


Programming
===========

zero-index
----------

data[0] -> offset zero from the beginning

data[1] -> offset 1 from the beginning
Computer Science
================


Queue
-----

First In First Out



Stack
-----

Last in First Out


Show svg from url in shiny!
=========================

```python
from shiny import render, ui,reactive
from shiny.express import input
from datetime import datetime
from time import ctime

tic = datetime.now()

ui.panel_title("\nHello Shiny!")

@render.ui
def img1():
    return ui.img(src="https://www.yr.no/nb/innhold/1-72837/meteogram.svg")
```
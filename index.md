# navigatr

navigatr provides navigation menus and input forms.

the navigation menu allows piped data processing for hierarchical data
structures. By activating menu items, operations on each item can be
performed while maintaining the overall structure with attributes.

The core functions of this package are as follows,

- [`new_nav_menu()`](https://uchidamizuki.github.io/navigatr/reference/new_nav_menu.md)
  builds a new navigation menu.
  - [`activate()`](https://uchidamizuki.github.io/navigatr/reference/activate.md)
    accesses a menu item.
- [`new_nav_input()`](https://uchidamizuki.github.io/navigatr/reference/new_nav_input.md)
  builds a new input form.
  - [`itemise()`](https://uchidamizuki.github.io/navigatr/reference/itemise.md)
    enters values into the form.
- [`rekey()`](https://uchidamizuki.github.io/navigatr/reference/rekey.md)
  and
  [`rekey_with()`](https://uchidamizuki.github.io/navigatr/reference/rekey.md)
  renames the key of a menu item.

## Installation

You can install navigatr from CRAN.

``` r

install.packages("navigatr")
```

You can also install the development version from GitHub.

``` r

# install.packages("devtools")
devtools::install_github("UchidaMizuki/navigatr")
```

## Examples

``` r

library(navigatr)
library(dplyr)
```

### Build a navigation menu

To create a new navigation menu, give
[`new_menu()`](https://uchidamizuki.github.io/navigatr/reference/new_menu.md)
unique keys and a list of their corresponding values. The top rows show
the menu items (keys on the left, value summaries on the right). The
`description` argument allows you to add descriptions to the menu items
(optional).

``` r

band <- new_nav_menu(
  key = c("band_members", "band_instruments"),
  value = list(
    band_members, 
    band_instruments
  ),
  description = c(
    "A data frame of band members",
    "A data frame of band instruments"
  )
)
band
#> # ☐ band_members:     A data frame of band members
#> # ☐ band_instruments: A data frame of band instruments
#> # 
#> # Please `activate()`.
```

You can activate a menu item by
[`activate()`](https://uchidamizuki.github.io/navigatr/reference/activate.md).
Activating a menu item allows you to perform operations on the active
item.
[`activate()`](https://uchidamizuki.github.io/navigatr/reference/activate.md)
turns a `navigatr_new_menu` object into an `navigatr_nav_item` object,
and
[`deactivate()`](https://uchidamizuki.github.io/navigatr/reference/activate.md)
turns it back.

``` r

band <- band |>
  activate(band_members) |>
  filter(
    band == "Beatles"
  )
band
#> # ☒ band_members:     A data frame of band members
#> # ☐ band_instruments: A data frame of band instruments
#> # 
#> # A tibble: 2 × 2
#>   name  band   
#> * <chr> <chr>  
#> 1 John  Beatles
#> 2 Paul  Beatles
```

``` r

band <- band |> 
  deactivate()
band
#> # ☐ band_members:     A data frame of band members
#> # ☐ band_instruments: A data frame of band instruments
#> # 
#> # Please `activate()`.
```

The
[`rekey()`](https://uchidamizuki.github.io/navigatr/reference/rekey.md)
function is used to change the key of an activated menu item.

``` r

band |> 
  activate(band_instruments) |> 
  rekey("new_band_instruments")
#> # ☐ band_members:         A data frame of band members
#> # ☒ new_band_instruments: A data frame of band instruments
#> # 
#> # A tibble: 3 × 2
#>   name  plays 
#> * <chr> <chr> 
#> 1 John  guitar
#> 2 Paul  bass  
#> 3 Keith guitar
```

You can also build a nested navigation menu. To activate the items,
specify multiple variables.

``` r

bands <- new_nav_menu(
  key = c("key1", "key2"),
  value = list(band, band) # A list of menu objects
) 
bands |> 
  activate(key1, band_instruments) |> 
  select(name)
#> # ☒ key1: nav_menu [2]
#> #   ☐ band_members:     A data frame of band members
#> #   ☒ band_instruments: A data frame of band instruments
#> # ☐ key2: nav_menu [2]
#> # 
#> # A tibble: 3 × 1
#>   name 
#> * <chr>
#> 1 John 
#> 2 Paul 
#> 3 Keith
```

### Build a input form

``` r

input <- new_nav_input(
  key = c("key1", "key2")
)
input
#> # ✖ key1: chr [0]
#> # ✖ key2: chr [0]
#> # 
#> # Please `itemise()`.
```

``` r

input |> 
  itemise(
    key1 = "value1",
    key2 = "value2"
  )
#> # ✔ key1: chr [1]
#> # ✔ key2: chr [1]
#> # 
#> # Please `itemise()`.
```

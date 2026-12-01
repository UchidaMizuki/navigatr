# Build a new input form

To create a new input form, give `new_nav_input()` a unique key and the
corresponding list of values. By default, the values are empty
characters. Each line shows the menu items (keys on the left, value
descriptions on the right). By default, the description from
[`pillar::obj_sum()`](https://pillar.r-lib.org/reference/type_sum.html)
is displayed, but you can set `description`. Each menu item can be
changed by
[`itemise()`](https://uchidamizuki.github.io/navigatr/reference/itemise.md).

## Usage

``` r
new_nav_input(
  key = character(),
  value = list(character()),
  description = NULL,
  ...,
  class = character()
)
```

## Arguments

- key:

  A unique character vector.

- value:

  A list of values corresponding to the keys. By default, the values are
  empty characters.

- description:

  A character vector of descriptions for the keys. By default, the
  description from
  [`pillar::obj_sum()`](https://pillar.r-lib.org/reference/type_sum.html)
  is displayed.

- ...:

  Additional arguments passed to
  [`vctrs::new_data_frame()`](https://vctrs.r-lib.org/reference/new_data_frame.html).

- class:

  A character vector of subclasses passed to
  [`vctrs::new_data_frame()`](https://vctrs.r-lib.org/reference/new_data_frame.html).

## Value

A `navigatr_nav_input` object, a subclass of class `data.frame`.

## See also

[`itemise()`](https://uchidamizuki.github.io/navigatr/reference/itemise.md)

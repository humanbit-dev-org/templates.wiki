# [`_form_mixin.scss`](./blob/main/workspace/static/scss/mixins/_form_mixin.scss)

Utility helper built to enable the styling of one of the most complex ecosystems in web development at a glance.

## Overview

In [this mixin](./blob/main/workspace/static/scss/mixins/_form_mixin.scss), style parameters are declared as `null` so as to make their redeclaration as *scoped* property-value pair arguments possible for the sake of readability.

## Behavior

The idea was to establish two primary logical states (each further divided into smaller steps) for `<form>` elements:

1.  Initial/final state (when the element is untouched or complete).
2.  Transformed state (when the element is interacted with).

<details>
  <summary>Here's the overall animation process:</summary>
  <br>

  1.  Sets element's initial state (`color`, `background-color`, `border`).
  2.  `:hover` and `:active` (click) states trigger minor transition effects (such as `cursor` or `opacity`).
  3.  `:focus` state changes main properties (`color`, `background-color`).
  4.  Upon typing or selecting an `<option>`, `border-color` and `box-shadow` become active.
  5.  Once value is properly filled and `:focus` state is removed, most styles return to their initial state.

  **NOTE:** You can start from step 3 (using the initial palette) by adding the [`.label-placeholder`](./blob/main/workspace/static/scss/mixins/_form_mixin.scss) class together with [`.form-control`](https://getbootstrap.com/docs/5.3/forms/floating-labels/#example).
  <br>
</details>

## External spacing

The [`.input_spacing`](./blob/main/workspace/static/scss/partials/_general.scss) class is designed to regulate the global spacing between individual `<form>` elements and it should be placed on an *independent* (meaning *either* one level above *or* instead of [`.form-floating`](./blob/main/workspace/static/scss/mixins/_form_mixin.scss)) outer wrapper for each input-like block to ensure proper functionality.
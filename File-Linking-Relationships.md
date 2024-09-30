In order to split code into logical blocks, the relationship structure between files is as follows:

## JSX

## Sass (SCSS)

<details>
  <summary>External structure</summary>
  <br>

  1.  A general upper-level entry point file ([`style.scss`](./blob/main/workspace/static/scss/style.scss)) calls (through the scoped loader [@use](https://sass-lang.com/documentation/at-rules/use/) rule) all mid-level controllers and acts as the sole compiling source.
  2.  Four mid-level controllers (*pages* [[`_partials.scss`](./blob/main/workspace/static/scss/controllers/_partials.scss)], *modules* [[`_extends.scss`](./blob/main/workspace/static/scss/controllers/_extends.scss)], [`_mixins.scss`](./blob/main/workspace/static/scss/controllers/_mixins.scss) and [`_variables.scss`](./blob/main/workspace/static/scss/controllers/_variables.scss) [the two latter combined into [`_dynamics.scss`](./blob/main/workspace/static/scss/controllers/_dynamics.scss)]) that [@forward](https://sass-lang.com/documentation/at-rules/forward/) all the single files to [`style.scss`](./blob/main/workspace/static/scss/style.scss) for compilation.
  3.  All the lower-level single files of each component type (*pages* [[partials](./blob/main/workspace/static/scss/partials)], *extends* [[modules](./blob/main/workspace/static/scss/modules)], [mixins](./blob/main/workspace/static/scss/mixins) and [`_variables.scss`](./blob/main/workspace/static/scss/controllers/_variables.scss)) in which the style is actually written.

  **NOTE¹:** The scoped [@use](https://sass-lang.com/documentation/at-rules/use/) rule is encouraged by the [Sass team](https://sass-lang.com/) rather than the global [@import](https://sass-lang.com/documentation/at-rules/import/) rule that will soon be [deprecated](https://github.com/sass/sass/blob/main/accepted/module-system.md#timeline) due to its numerous conflicting issues.<br>
  **NOTE²:** Since they're part of the main page structure, [navigation bar](./blob/main/workspace/static/scss/partials/navbars), [footer](./blob/main/workspace/static/scss/partials/_footer.scss) and [general style](./blob/main/workspace/static/scss/partials/_general.scss) modules are placed within the pages *folder* ([partials](./blob/main/workspace/static/scss/partials)) and called on the pages *controller* ([`_partials.scss`](./blob/main/workspace/static/scss/controllers/_partials.scss)) even though they're [modular](./blob/main/workspace/static/scss/modules) components, for intuitive display.

  <br>
</details>

<details>
  <summary>Internal structure</summary>
  <br>

  Different file types must call different controllers.<br>
  That is because since the [@use](https://sass-lang.com/documentation/at-rules/use/) rule is scoped, it's fundamentally impossible to globally relate all files to each other from a single high-level entry point as it would send them into a loop.<br>
  This was intended to avoid unexpected interactions, such as not being able to call mixins on a contained context.

  1.  [partials](./blob/main/workspace/static/scss/partials) files call the [`_extends.scss`](./blob/main/workspace/static/scss/controllers/_extends.scss) and [`_dynamics.scss`](./blob/main/workspace/static/scss/controllers/_dynamics.scss) controllers.
  2.  [modules](./blob/main/workspace/static/scss/modules) files call the [`_dynamics.scss`](./blob/main/workspace/static/scss/controllers/_dynamics.scss) controller.
  3.  [mixins](./blob/main/workspace/static/scss/mixins) files call the [`_variables.scss`](./blob/main/workspace/static/scss/controllers/_variables.scss) controller.

  <br>
</details>
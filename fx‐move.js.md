<h2>Animation Trigger Script Logic</h2>

<p>This script triggers CSS-based animations on elements grouped into two separate animation sequences:</p>

<h3>Animation Groups:</h3>

<ul>
  <li>
    <p><strong>Ready group</strong> (<code>.fx</code> elements without <code>.wait</code>)</p>
  </li>

  <li>
    <p><strong>Wait group</strong> (<code>.fx.wait</code> elements)</p>
  </li>
</ul>

<p>The <strong>Ready group</strong> animations trigger <strong>first</strong>.<br>

The <strong>Wait group</strong> animations trigger <strong>only after</strong> all animations in the Ready group have <strong>fully completed</strong>.</p>

<hr>

<h3>Element Animation Classes &amp; Behaviors:</h3>

Class(es)           | Behavior
---------           | --------
`.fx`               | Animations trigger immediately and simultaneously within their group.
`.fx.cascade`       | Animations trigger sequentially, each element after the previous `.fx` or `.fx.cascade` animation has fully completed. If there's no preceding `.fx`, the first `.fx.cascade` behaves like `.fx`.
`.fx.cascade.delay` | Same as `.fx.cascade`, but with a small initial delay before starting each animation. Special case: if there's only one visible `.fx.delay element`, it triggers immediately to prevent layout issues (especially useful on mobile).
`.fx.delay`         | Animations trigger with a staggered delay starting from the first `.fx`. If no `.fx` exists, stagger starts from the first `.fx.cascade` or `.fx.cascade.delay`. If neither exists, `.fx.delay` acts as if an `.fx` was present. Special case: if there's only one visible `.fx.delay` element, it triggers immediately to prevent layout issues (especially useful on mobile).

<hr>

<h3>Group Interaction Summary:</h3>

<ul>
  <li>
    <p>Both "Ready" and "Wait" groups follow <strong>the same rules and behaviors outlined above</strong>. The only difference is that the "Wait" group starts animating after the "Ready" group has fully finished.</p>
  </li>

  <li>
    <p>The "Wait" group's animation sequence <strong>begins only after</strong> the entire "Ready" group's animation sequence <strong>fully completes</strong>.</p>
  </li>
</ul>

<p>This ensures predictable, visually consistent, and versatile animation flows.</p>
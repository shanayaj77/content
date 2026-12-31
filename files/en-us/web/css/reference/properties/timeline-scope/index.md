---
title: "`timeline-scope` CSS property"
short-title: timeline-scope
slug: Web/CSS/Reference/Properties/timeline-scope
page-type: css-property
browser-compat: css.properties.timeline-scope
sidebar: cssref
---

The **`timeline-scope`** [CSS](/en-US/docs/Web/CSS) property limits the scope of a named animation timeline to the subtree of the element it is set on.

## Syntax

```css
/* Keyword values */
timeline-scope: all;
timeline-scope: none;

/* Custom name values */
timeline-scope: --custom_name_for_timeline;
timeline-scope: --timeline_name_one, --timeline_name_two;

/* Global values */
timeline-scope: inherit;
timeline-scope: initial;
timeline-scope: revert;
timeline-scope: revert-layer;
timeline-scope: unset;
```

### Values

This property is specified as a keyword or a comma-separated list of custom timeline names:

- `none`
  - : Applies no change to the timeline scope. This is the default.
- `all`
  - : Limits the scope of all timeline names defined on the element or in its subtree, so that those timelines can only be matched by elements within the same subtree, and elements within the subtree can only match timelines defined within it.
- `<dashed-ident>`
  - : Specifies one or more comma-separated timeline names that are declared using {{cssxref("scroll-timeline-name")}} or {{cssxref("view-timeline-name")}}. Limits the scope of the specified timelines in the same way as `all`, but only for the listed names.

## Description

A [named timeline](/en-US/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#animation_timelines) (i.e., declared using {{cssxref("scroll-timeline-name")}} or {{cssxref("view-timeline-name")}}) is global by default: an element can use a timeline defined on itself, or on an element before or after it in tree order — including siblings, cousins, and descendants — by setting {{cssxref("animation-timeline")}} to the timeline name. When several elements define timelines with the same name, the last one in tree order wins.

The `timeline-scope` property limits a timeline name's scope to the subtree of the element it is set on. Timelines with a scoped name that are defined on that element or its descendants are visible only to elements in the same subtree, and elements in the subtree can only match timelines defined within it.

This is useful when the same timeline name is used in several instances of a component. Without `timeline-scope`, every element referencing the name would be driven by the same timeline — the last one defined in the document. With `timeline-scope` set on each component, each element is driven by the timeline defined in its own component instead.

If no timeline with a scoped name exists in the subtree, references to that name resolve to an inactive timeline. The `timeline-scope` property only works with named timelines, and therefore cannot be used in conjunction with anonymous timelines created using the {{cssxref("animation-timeline/view", "view()")}} or {{cssxref("animation-timeline/scroll", "scroll()")}} animation timeline functions.

The `timeline-scope` property works similarly to {{cssxref("trigger-scope")}}, which limits the scope of a trigger name to a subtree.

## Formal definition

{{cssinfo}}

## Formal syntax

{{csssyntax}}

## Examples

In this example, two instances of a component each contain an element to animate and an element to scroll, and both components use the same timeline name, `--my-scroller`. Setting `timeline-scope: --my-scroller` on each component limits that timeline name to the component, so each animated element follows the scroller in its own component.

### HTML

```html
<div class="component">
  <div class="box animation"></div>
  <div class="scroller">
    <div class="long-element"></div>
  </div>
</div>

<div class="component">
  <div class="box animation"></div>
  <div class="scroller">
    <div class="long-element"></div>
  </div>
</div>
```

### CSS

We lay the two components out as two equal columns using flexbox, and set `timeline-scope: --my-scroller` on each component. This limits the `--my-scroller` timeline to that component: the timeline defined inside a component can only be matched by elements inside the same component.

```css
body {
  margin: 0;
  padding: 10px;
  box-sizing: border-box;
  display: flex;
  gap: 10px;
}

.component {
  flex: 1;

  timeline-scope: --my-scroller;
}
```

We set `--my-scroller` as the {{cssxref("scroll-timeline-name")}} on the scrolling element that should provide the scroll progress timeline for our animated element. We add {{cssxref("overflow")}} to enable scrolling, adding a background color to make its boundary visible. We set a large {{cssxref("height")}} on the contents of our scrolling element so the element actually scrolls.

```css
.scroller {
  height: 200px;
  overflow: scroll;
  scroll-timeline-name: --my-scroller;
  background: deeppink;
}

.long-element {
  height: 1000px;
}
```

Next, we give the animated element some rudimentary styles and apply an animation to it using the {{cssxref("animation")}} shorthand property. We set the {{cssxref("animation-timeline")}} to the named scroll timeline: `--my-scroller`.

```css
.box {
  width: 100px;
  height: 100px;
  margin: 0 auto 10px;
  border-radius: 10px;
  background-color: rebeccapurple;
}

.animation {
  animation: rotate-appear 1ms linear;
  animation-timeline: --my-scroller;
}

@keyframes rotate-appear {
  from {
    rotate: 0deg;
    translate: 0;
  }

  to {
    rotate: 720deg;
    translate: 100%;
  }
}
```

```css hidden
@layer supports {
  @supports not (timeline-scope: none) {
    body::before {
      content: "Your browser does not support the 'timeline-scope' property.";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem;
    }
  }
}
```

### Result

Scroll the pink area in the left component to see only the left square animate, then scroll the pink area in the right component to see only the right square animate.

{{EmbedLiveSample("Examples", "100%", "400px")}}

Without `timeline-scope`, both squares would be driven by the same timeline — the last `--my-scroller` defined in the document — because timeline names are global by default. Setting `timeline-scope: --my-scroller` on each component keeps each component's timeline local to that component.

## Specifications

{{Specifications}}

## Browser compatibility

{{Compat}}

## See also

- {{cssxref("animation-timeline")}}
- {{cssxref("scroll-timeline")}}, {{cssxref("scroll-timeline-name")}}
- {{cssxref("view-timeline")}}, {{cssxref("view-timeline-name")}}
- {{cssxref("trigger-scope")}}
- [CSS scroll-driven animations](/en-US/docs/Web/CSS/Guides/Scroll-driven_animations)

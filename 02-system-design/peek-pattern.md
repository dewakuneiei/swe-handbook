# Peek Pattern (Card Peeking)

## Overview

The **Peek Pattern**, also called **Card Peeking** or **Partial Reveal**, is a UI technique for horizontal scrolling layouts. It intentionally leaves part of the next card visible at the edge of the viewport.

That partial card acts as a **visual affordance**: it hints that more content is available and that the row can be swiped or scrolled horizontally.

![Comparison of a horizontal card row without a peek and with the Peek Pattern](assets/peek-pattern.svg)

## How It Works

A typical layout shows one main card and a visible portion of the next card. The next card should be recognizable enough to suggest that the row continues.

A useful starting point is to reveal around **15–25% of the next card**, then adjust it for the card design, spacing, and screen size. This is a design guideline, not a strict rule.

Key parts:

- **Horizontal overflow:** The container uses `overflow-x: auto` so users can scroll the row.
- **Card sizing:** Cards are narrower than the available viewport so the next card can appear.
- **Spacing:** A consistent `gap` separates cards.
- **Scroll snapping:** CSS Scroll Snap can help cards settle into predictable positions after scrolling.

## CSS Implementation

### HTML

```html
<section class="card-carousel" aria-label="Featured articles" tabindex="0">
  <article class="card">
    <h3>Article One</h3>
    <p>Introduction to the topic.</p>
  </article>

  <article class="card">
    <h3>Article Two</h3>
    <p>More content to explore.</p>
  </article>

  <article class="card">
    <h3>Article Three</h3>
    <p>Another item in the collection.</p>
  </article>
</section>
```

### CSS

```css
.card-carousel {
  display: flex;
  gap: 1rem;

  overflow-x: auto;
  padding: 0 1.25rem 1rem;

  scroll-padding-inline: 1.25rem;
  scroll-snap-type: x proximity;
  overscroll-behavior-inline: contain;
}

.card {
  flex: 0 0 80%;
  min-width: 0;
  scroll-snap-align: start;

  padding: 1.25rem;
  border-radius: 0.75rem;
  background: #f1f5f9;
}

@media (min-width: 48rem) {
  .card {
    flex-basis: min(22rem, 42vw);
  }
}
```

### How It Works

- `display: flex` places the cards in a horizontal row.
- `overflow-x: auto` enables native horizontal scrolling, including touch scrolling on supported devices.
- `flex: 0 0 80%` gives each card a width of 80% of the carousel's content area, leaving room for the next card to peek into view.
- `scroll-snap-type: x proximity` gently aligns cards when scrolling stops without forcing every scroll to snap.
- `scroll-snap-align: start` aligns each card with the start edge of the scroll area.

The exact visible portion depends on the viewport width, container padding, card width, and gap. Adjust the card width rather than treating `80%` as a universal value.

## Tailwind CSS Example

```jsx
<section
  className="flex gap-4 overflow-x-auto px-5 pb-4 snap-x snap-proximity"
  aria-label="Featured articles"
  tabIndex={0}
>
  {items.map((item) => (
    <article
      key={item.id}
      className="w-[80%] shrink-0 snap-start md:w-[22rem]"
    >
      <Card item={item} />
    </article>
  ))}
</section>
```

## UX Best Practices

1. **Show a recognizable portion:** The next card should look intentional, not like an accidental clipping issue.
2. **Tune it for each screen size:** Check the layout on narrow phones, large phones, tablets, and desktop screens.
3. **Keep scrolling natural:** Prefer native horizontal scrolling and avoid adding unnecessary drag-handling JavaScript.
4. **Use scroll snapping carefully:** `proximity` is a flexible default; use `mandatory` only when strict snapping is appropriate for the interaction.
5. **Support desktop users:** Consider previous/next buttons when the row is important or mouse users may not discover horizontal scrolling easily.
6. **Consider accessibility:** Give the region an accessible label, keep it keyboard reachable when appropriate, and do not rely on the visual cue as the only way to explain important actions.
7. **Check the final card:** Ensure users can scroll to the last card without its content being clipped by the layout.

## Common Use Cases

- Featured articles and news
- Product recommendations
- Image and media galleries
- Related content
- Category navigation
- Mobile dashboards

## Related Concepts

- Horizontal Scrolling
- Carousel Pattern
- CSS Scroll Snap
- Visual Affordance
- Responsive UI Design

# Modal Navigation Patterns: Avoiding Nested Modals

## The Problem: Nested / Stacked Modals

A **nested modal** is when two or more modals stack on top of each other — each with its own
backdrop, each blocking the one underneath. It's a common trap in complex forms ("create X" →
"add related Y" → "search for Y").

Why it's bad:

- **No emergency exit.** Users can't back out in one action; they have to close each layer in
  order.
- **Uncertainty.** Back button and Esc behavior become ambiguous — which layer do they act on?
- **Focus/accessibility breakage.** Each modal should trap focus and return it to the trigger
  element on close. With two focus traps active, this becomes ill-defined, and screen readers
  can announce overlapping regions.
- **Wasted screen space.** Every additional darkened backdrop wastes real estate without adding
  information.

## The Pattern: Infinite Modal / Single Active Modal Stack

Instead of stacking modals, treat them as a **stack with only one visible layer at a time** —
opening a new modal *replaces* the current one instead of layering on top of it. This is
sometimes called the **"out-and-back" flow**: the user steps sideways from the main task to a
secondary one, then returns to exactly where they left off.

```
[Layer 1: Create Ticket]
   -> user clicks "Add user"
[Layer 1 hides]  [Layer 2: Search/Select User shown]
   -> user selects a user, or cancels
[Layer 2 closes]  [Layer 1 reappears, state preserved]
```

### Why this is better than nested modals

- Only one backdrop, one focus trap, one thing to close — at any given moment.
- Esc/back always does the obviously correct thing: close the current (only) active layer.
- The underlying layer's state (scroll position, form input) is preserved while hidden, not
  destroyed — so returning to it feels seamless.

## Implementation Checklist

Getting the mechanics right is what separates this from just "hiding complexity":

- [ ] **Back vs. close affordance.** If layer 2 only has a close/X, users may think it exits the
      whole flow. Use a back arrow (←), or pair it with the close icon, to signal "this returns
      you to the previous step," not "this ends the task."
- [ ] **Directional transition.** Slide layer 2 in while layer 1 slides out (and reverse on
      return) rather than a hard cut — this reinforces the mental model of moving one level
      deeper and then stepping back out.
- [ ] **Scoped Esc/back-gesture handling.** Esc while layer 2 is open must close only layer 2,
      never the whole stack.
- [ ] **Focus restore.** On closing layer 2, return keyboard focus to the exact element in
      layer 1 that opened it (e.g. the "Add user" button), not to `<body>`.
- [ ] **Preserve state, don't remount.** Layer 1 should be *hidden*, not unmounted/reset, while
      layer 2 is active, so in-progress form data survives the round trip.
- [ ] **Build for arbitrary depth via a real stack, not hardcoded "layer1/layer2" flags.** A
      two-layer flow today can easily become three (e.g. delete → confirm → "reason for
      deletion"). Use a central modal-stack manager (push/pop) instead of ad hoc boolean state
      per layer, so deeper flows don't require re-plumbing.

## Terminology Reference

Multiple communities use different names for the same underlying idea — useful to know so specs
and tickets are unambiguous across design/dev:

| Term | Where it's used | What it emphasizes |
|---|---|---|
| Infinite Modal / Modal Chaining | UX/product design writing | Modals strung together instead of stacked |
| Out-and-back pattern | UX/product design writing | The user-journey shape: step aside, then return |
| Single Active Modal (Stack) | Cross-discipline | Only one modal is visible/interactive at a time |
| Modal Stack / Modal Stacking | Frontend libraries (e.g. Material UI's modal stacking support, `modal-stack`, `stack-modals` npm packages) | The engineering mechanism: a stack data structure managing which modal is on top |
| Dismiss-then-Present | iOS / Hotwire Turbo Navigator | Explicitly dismiss the current modal before presenting the next, rather than pushing on top of it |
| FILO stack of active modal dialogs | WHATWG `<dialog>` spec discussion | The formal model: modals close in reverse order of opening |
| Nested Modal / Stacked Modal | Everywhere (anti-pattern name) | What this pattern exists to avoid |

## Minimal Modal Stack Manager (concept)

Rather than per-feature boolean flags (`showLayer1`, `showLayer2`, ...), centralize it:

```ts
type ModalEntry = { id: string; component: React.ReactNode };

// Only the top of the stack is rendered/interactive.
const modalStack: ModalEntry[] = [];

function pushModal(entry: ModalEntry) {
  modalStack.push(entry);
}

function popModal() {
  modalStack.pop();
  // restore focus to the element that triggered the popped modal
}
```

Any feature that needs a sub-modal calls `pushModal()`; closing/canceling/confirming calls
`popModal()`. This scales to any depth without new state variables per layer, and keeps the
"only render the top of the stack" rule enforced in one place instead of per feature.

## References

- Joseph Mueller, ["Removing Nested Modals From Digital Products"](https://uxplanet.org/removing-nested-modals-from-digital-products-6762351cf6de) — UX Planet
- [Material UI — Modal component docs](https://mui.com/material-ui/react-modal/) (modal stacking)
- [`modal-stack`](https://github.com/alexfigliolia/modal-stack) / [`stack-modals`](https://github.com/Twonster/stack-modals) — example modal-stack utility libraries

# Frontend Standard

## Stack

- Next.js
- React
- TypeScript
- CSS modules or scoped CSS first; avoid heavy UI frameworks until needed
- lucide-react for icons

## UX Principles

- Build operational software, not a marketing page.
- Prioritize clear scanning, dense but organized information, and predictable navigation.
- Use restrained visual style.
- Do not place cards inside cards.
- Keep border radius at 8px or less unless a design system says otherwise.
- Text must not overflow buttons, cards, or panels.

## Dashboard Rules

- First screen should be usable immediately.
- Show live system state when possible.
- Use explicit empty, loading, error, and connected states.
- Avoid decorative visuals that do not help decision-making.

## Verification

Before handoff:

- `npm run build`
- browser check at target viewport sizes when UI changes are significant
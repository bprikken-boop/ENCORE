# ENCORE · Step 5 · Iterate

**Prompt**

```
Change only the menu dish card: add a "popular" badge using color.accent from tokens.json. Return only the updated CSS and HTML for that card.
```

**Updated CSS**

```css
.dish--popular{border:2px solid var(--color-accent)}
.badge-popular{display:inline-flex;align-items:center;gap:var(--space-1);background:var(--color-accent);color:var(--color-on-accent);border-radius:var(--radius-pill);padding:var(--space-1) var(--space-3);font-size:var(--size-xs);font-weight:var(--weight-bold);text-transform:uppercase;letter-spacing:1px;margin-bottom:var(--space-2)}
```

**Updated HTML (one card)**

```html
<article class="dish dish--popular">
  <span class="badge-popular">★ Popular</span>
  <div class="dish-top"><span class="dish-title">01 Wannabe</span><span class="dish-price">€14</span></div>
  <div class="dish-artist">Spice Girls</div>
  <p class="dish-desc">Crispy buttermilk chicken bites with five signature sauces.</p>
</article>
```

Contrast check: coffee-bean text on sugar-ice badge is 13.08 : 1 (passes WCAG AA).
Which dishes are "popular" is mock data (Wannabe and Don't Stop Me Now) until ENCORE has real sales figures.

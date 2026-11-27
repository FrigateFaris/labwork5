# Lab Work 5 - answers for the PDF

## Part C

For the hand-written version I wrote about 300 lines of CSS in style.css, but for the Bootstrap version I only wrote about 50 lines (just the brand colours), because the navbar, grid and cards already come from Bootstrap.

## Part D

### Bug 1 - visited links do not turn gold on hover

Cause: the rules are not in LVHA order (link, visited, hover, active). `nav a:visited` has the same specificity as `nav a:hover` and comes later in the cascade, so for a visited link it overrides the hover background.

Fix:

```css
nav a:link    { color: white; }
nav a:visited { color: white; }
nav a:hover   { background: #E0A526; }
nav a:active  { background: #c48d18; }
```

### Bug 2 - the badge is in the corner of the page, not the card

Cause: an element with `position: absolute` is positioned relative to its nearest positioned ancestor (its containing block). `.card` is `position: static` (the default), so the badge goes to the corner of the page.

Fix:

```css
.card  { position: relative; padding: 16px; border-radius: 10px; }
.badge { position: absolute; top: 10px; right: 10px; }
```

### Bug 3 - the third card drops below the other two

Cause: the box model. With the default `box-sizing: content-box`, width is only the content, so each card is 33.33% + 40px padding + 2px border. Three cards are wider than 100%, so the third float wraps to the next line.

Fix:

```css
.card {
  box-sizing: border-box;
  width: 33.33%;
  float: left;
  padding: 20px;
  border: 1px solid #ddd;
}
```

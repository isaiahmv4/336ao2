# CS 336 Assignment 2: Styling with CSS

Isaiah VanHorn (ivanhorn)

- `assignment2.html` is the provided page. I added only `class` attributes, the logo's `src`, and my name. I added no elements.
- `assignment2.css` holds all of the styling.
- `images/calvin-logo.png` and `images/cs-classroom.jpg` are the logo and the background photo.

To view the page, open `assignment2.html` in a browser. It needs an internet connection to load the Google Fonts.

---

## Part 1: Observe (the calvin.edu main menu)

I looked at www.calvin.edu with the browser dev tools (the Elements and Computed panels) while resizing the window.

All widths below are **viewport** widths in CSS pixels, which is what the dev tools' responsive mode shows. A normal desktop window is a little wider than its viewport because of the scrollbar and the window border.

### What HTML the menu is made of

Searching the Elements panel for "Academics" finds the menu. This is a simplified version, with some wrapper `<div>`s left out:

```html
<header class="header">
  <nav class="navbar navbar-expand-lg">        <!-- Bootstrap navbar -->
    <div class="container">                     <!-- logo | menu | search box -->
      <a class="navbar-brand"><img src="/sites/default/files/logo.png" alt="Home"></a>
      <div class="header__primary-menu">
        <nav class="tbm tbm-main">              <!-- "TB Mega Menu", a Drupal module -->
          <ul class="tbm-nav level-0">
            <li class="tbm-item level-1">
              <div class="tbm-link-container">
                <a class="tbm-link level-1">Academics</a>
              </div>
              <div class="tbm-submenu"> ...the dropdown panel... </div>
            </li>
            <!-- ...five more <li> items... -->
          </ul>
        </nav>
      </div>
      <!-- search box -->
    </div>
  </nav>
</header>
```

Each menu item is an `<li>` in a `<ul>`. The text you see and hover over is an `<a>` inside the `<li>`. Each `<li>` also holds that item's hidden dropdown panel.

### Font and color

The menu items are **Montserrat**, bold (700), 16px, white, with a line height of 21px. The big headline under the menu uses a different font, **Fjalla One**, at 48px.

### Layout and spacing

- The header row (`div.container`) is a flexbox with `justify-content: space-between` and `align-items: center`. The `align-items: center` is what keeps the menu vertically centered on the logo.
- The menu's wrapper has `margin-left: auto`. That pushes the menu to the right, against the search box.
- The `<ul>` is also a flexbox (`display: flex; flex-wrap: wrap`).
- The space between items is **uniform and fixed**. Every `<a>` has `margin: 10px 20px`, so there are always exactly 40px between the end of one label and the start of the next. The items don't spread out to fill the row; the six of them stay together as a group.
- The header sits on top of the banner video. The navbar has a `linear-gradient` background from black to transparent, and the banner adds its own dark gradients, so the white text stays readable over the video.

### Making the window much wider

The container has `max-width: 1250px` and 20px of padding on each side, and it is centered. Once the window is wider than 1250px, the header stops changing:

- The logo, the menu and the search box keep the same positions relative to each other.
- The extra width becomes equal empty space on both sides. The logo starts at x = 115 at 1440px, at x = 355 at 1920px, and at x = 675 at 2560px.
- Only the background (the gradient and the video) keeps stretching to the full width of the window.

### Making the window narrower

| Viewport width  | What the menu does |
|-----------------|--------------------|
| 1250px and up   | One line, in a centered 1250px column. |
| 1201–1249px     | Still one line. The container now fills the window (with 20px padding), so the space between the logo and the menu shrinks. |
| 1144–1200px     | **Wraps to two lines**: five items, then "Life at Calvin" alone on the second line. |
| 992–1143px      | Two lines: four items, then "Athletics" and "Life at Calvin". |
| 991px and below | **The menu items disappear and a hamburger button appears.** |

- **Wrapping to a second line.** Below 1201px, the six items no longer fit between the logo and the search box, so `flex-wrap: wrap` moves the last items onto a second line.
  - The rows are left-aligned: the second row starts under "Academics".
  - The logo stays vertically centered on the two rows.
  - When the menu wraps, each item takes up 40px more room, so the visible gap between the words grows from 40px to about 80px.
- **Disappearing.** At 991px and below, this rule hides the whole menu:
  ```css
  @media (max-width: 61.9988rem) {
    body[class*="layout"] .header .region-header ~ .header__primary-menu { display: none; }
  }
  ```
  992px (62rem) is Bootstrap's `lg` breakpoint. The navbar's `navbar-expand-lg` class refers to it.
- **The hamburger** appears at the same width, 991px and below. It is a `<button class="navbar-toggler">` (three lines) at the right, and the search box shrinks to a magnifying-glass icon next to it. At this breakpoint three other things also change:
  - The logo shrinks from 165px to 142px wide.
  - The headline drops from 48px to 32px.
  - The utility bar above the header loses "Info For", "News", "Events Calendar" and "About Calvin". Only "Request Info", "Visit", "Apply" and "Give" remain.

### Hover feedback

When the mouse is over a menu item:

- A **3px gold bar** (`rgb(243, 205, 1)`, #F3CD01) appears directly under the label.
- The mouse pointer turns into a hand, because the label is a link.
- The item's dropdown "mega menu", a large white panel of links, opens below the header.

The text stays white, and nothing moves.

How it is implemented:

1. Every top-level `<a>` **always** has a 3px bottom border that is transparent:
   `border-bottom: 0.1875rem solid transparent`.
2. The hover rule (inside `@media (min-width: 62rem)`) changes only the border's color:
   ```css
   body[class*="layout"] .header .tbm-nav > .tbm-item > .tbm-link-container > :hover {
     color: white;
     text-decoration: none;
     border-color: rgb(243, 205, 1);
   }
   ```
   The border already takes up its 3px while it is invisible. Turning it gold doesn't change the item's size, so the text doesn't move.
3. The dropdown is done with JavaScript. TB Mega Menu adds the class `open` to the hovered `<li>`, and `.tbm-item.level-1.open > .tbm-submenu { display: block; }` shows its panel.

---

## Part 2: Duplicate (how my CSS works)

| Requirement | How `assignment2.css` meets it |
|---|---|
| Image in the background | The photo is the `<body>` background (`background-size: cover`). Two pseudo-elements, `body::before` and `body::after`, darken it the way calvin.edu darkens its banner: a dark gradient at the top, and a diagonal panel behind the headline (the same `clip-path: polygon(...)` that calvin.edu uses). |
| Calvin's fonts | Fjalla One and Montserrat, loaded from Google Fonts with `@import`, because I can't add a `<link>` element. |
| Nav items vertically centered with the logo | `#navbar-main` is a flexbox with `align-items: center`. Each item also has an invisible 3px top border to balance its 3px bottom border, so the text itself sits exactly on the logo's center line. |
| Uniform space between items | Every item has `margin: 10px 20px`, which gives 40px between every pair, the same as calvin.edu. |
| Items wrap to a second line | The `<ul>` is a flexbox with `flex-wrap: wrap`. The logo has `flex: none`, so the menu wraps instead of squeezing the logo. Without a search box, the menu starts wrapping below about 900px. |
| Colored bar on hover, text doesn't move | Each item always has `border-bottom: 3px solid transparent`. `li:hover` changes only `border-bottom-color`, to Calvin gold. |
| Headline looks like calvin.edu's | Fjalla One, 48px with a 60px line height, in white. The subtitle is Montserrat bold, 16px. `max-width: 10em` makes the headline break after "justly,". |
| Headline's left edge lines up with the logo's | The navbar and the banner use the same side padding (`--side-padding`). The logo image is cropped to its visible edges, because calvin.edu's `logo.png` has a transparent border. The "C" of Calvin and the "T" of Think start within 1px of each other. |
| Adapts to the window size | Like calvin.edu, the content stays in a centered 1210px column on wide screens. On narrow screens it fills the window with 20px gutters. Below 992px, the logo and the headline shrink to calvin.edu's mobile sizes. Below 600px, the logo gets its own row and the menu wraps underneath it. |

As the assignment allows, I left out the search box, the "BEST COLLEGES" badge, the hamburger menu and the dropdown menus.

Notes:

- **Logo.** The assignment says the logo file is in the repo, but the starter repo doesn't include one. I used the logo that calvin.edu serves (`https://calvin.edu/sites/default/files/logo.png`), cropped to its visible edges.
- **Background photo.** "LH - 2025 Computer Science -3" from the *Computer Science Winter 2025* gallery on gallery.calvin.edu (School of Engineering and Computer Science → Computer Science). The gallery link in the assignment no longer works, because that gallery has moved.
- **Phones.** The provided HTML has no `<meta name="viewport">`, and I may not add elements. Phones will therefore draw the page at a desktop width, zoomed out. Resizing a desktop browser window shows the responsive layout.

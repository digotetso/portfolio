# HTML & CSS Cheatsheet

## HTML Document Structure

```html
<!DOCTYPE html>           <!-- Declares HTML5 -->
<html lang="en">          <!-- Root element, lang for language -->
<head>
    <meta charset="UTF-8">                                      <!-- Character encoding -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  <!-- Mobile responsive -->
    <title>Page Title</title>                                   <!-- Browser tab title -->
    <link rel="stylesheet" href="styles.css">                   <!-- Link to CSS file -->
</head>
<body>
    <!-- Visible content goes here -->
</body>
</html>
```

---

## HTML Tags

### Text Tags
| Tag | Purpose | Example |
|-----|---------|---------|
| `<h1>` to `<h6>` | Headings (h1 = biggest) | `<h1>Main Title</h1>` |
| `<p>` | Paragraph | `<p>Some text...</p>` |
| `<span>` | Inline text container | `<span>highlighted</span>` |
| `<strong>` | Bold (important) | `<strong>important</strong>` |
| `<em>` | Italic (emphasis) | `<em>emphasized</em>` |

### Semantic Tags (Page Structure)
| Tag | Purpose |
|-----|---------|
| `<header>` | Intro content, logo, title |
| `<nav>` | Navigation links |
| `<main>` | Main content (use once) |
| `<section>` | Thematic grouping |
| `<article>` | Self-contained content |
| `<aside>` | Sidebar content |
| `<footer>` | Footer content |

### Links & Images
```html
<!-- External link -->
<a href="https://example.com">Click here</a>

<!-- Link to section on same page -->
<a href="#skills">Go to Skills</a>

<!-- Image (self-closing) -->
<img src="photo.jpg" alt="Description">
```

### Lists
```html
<!-- Unordered list (bullets) -->
<ul>
    <li>Item one</li>
    <li>Item two</li>
</ul>

<!-- Ordered list (numbers) -->
<ol>
    <li>First</li>
    <li>Second</li>
</ol>
```

### Containers
```html
<div>Block-level container</div>    <!-- Takes full width, new line -->
<span>Inline container</span>        <!-- Stays in line with text -->
```

### Attributes
| Attribute | Purpose | Example |
|-----------|---------|---------|
| `id` | Unique identifier (one per page) | `id="skills"` |
| `class` | Reusable identifier (many elements) | `class="project"` |
| `href` | Link destination | `href="https://..."` |
| `src` | Image/file source | `src="image.jpg"` |
| `alt` | Image description | `alt="My photo"` |

---

## CSS Basics

### Linking CSS to HTML
```html
<link rel="stylesheet" href="styles.css">
```

### CSS Rule Structure
```css
selector {
    property: value;
    property: value;
}
```

### Selectors
| Selector | Targets | Example |
|----------|---------|---------|
| Element | All of that tag | `p { }` |
| Class | Elements with class | `.project { }` |
| ID | One specific element | `#skills { }` |
| Descendant | Element inside another | `nav a { }` |
| Universal | All elements | `* { }` |

### Pseudo-classes (States)
```css
a:hover { }     /* When mouse hovers */
a:active { }    /* When being clicked */
a:visited { }   /* After link clicked */
```

---

## CSS Box Model

```
┌─────────────────────────────────────┐
│             MARGIN                   │  ← Space OUTSIDE
│   ┌─────────────────────────────┐   │
│   │         BORDER              │   │  ← Visible edge
│   │   ┌─────────────────────┐   │   │
│   │   │     PADDING         │   │   │  ← Space INSIDE
│   │   │   ┌─────────────┐   │   │   │
│   │   │   │   CONTENT   │   │   │   │  ← Your text/image
│   │   │   └─────────────┘   │   │   │
│   │   └─────────────────────┘   │   │
│   └─────────────────────────────┘   │
└─────────────────────────────────────┘
```

```css
.box {
    width: 300px;
    height: 200px;

    padding: 20px;              /* All sides */
    padding: 10px 20px;         /* top/bottom  left/right */
    padding: 10px 20px 15px 5px; /* top right bottom left */

    margin: 20px;               /* All sides */
    margin: 0 auto;             /* Center horizontally */

    border: 2px solid #333;     /* width style color */
    border-radius: 8px;         /* Rounded corners */

    box-sizing: border-box;     /* Include padding/border in width */
}
```

---

## Common CSS Properties

### Colors & Background
```css
color: #333;                    /* Text color */
color: rgb(51, 51, 51);         /* RGB format */
color: white;                   /* Named color */

background-color: #f4f4f4;
background: linear-gradient(135deg, #667eea, #764ba2);  /* Gradient */
```

### Typography
```css
font-family: 'Segoe UI', Arial, sans-serif;  /* Font with fallbacks */
font-size: 18px;                /* Size in pixels */
font-size: 1.5rem;              /* Size relative to root (16px) */
font-weight: bold;              /* bold, normal, 400, 700 */
line-height: 1.6;               /* Space between lines */
text-align: center;             /* left, center, right */
text-decoration: none;          /* none, underline, line-through */
```

### Sizing Units
| Unit | Meaning | Use For |
|------|---------|---------|
| `px` | Pixels (fixed) | Borders, small details |
| `%` | Percentage of parent | Widths |
| `em` | Relative to parent font | Spacing |
| `rem` | Relative to root (16px) | Font sizes |
| `vh/vw` | Viewport height/width | Full-screen sections |

### Layout
```css
max-width: 800px;       /* Maximum width */
margin: 0 auto;         /* Center block element */
```

---

## Flexbox

### Container (Parent)
```css
.container {
    display: flex;              /* Activate flexbox */
    flex-direction: row;        /* row (default), column */
    flex-wrap: wrap;            /* Items wrap to next line */
    gap: 10px;                  /* Space between items */

    justify-content: center;    /* Main axis alignment */
    /* flex-start, center, flex-end, space-between, space-around, space-evenly */

    align-items: center;        /* Cross axis alignment */
    /* flex-start, center, flex-end, stretch */
}
```

### Items (Children)
```css
.item {
    flex: 1;                    /* Grow to fill space equally */
    flex-grow: 1;               /* How much item grows */
    flex-shrink: 0;             /* Don't shrink */
    flex-basis: 200px;          /* Starting size */
}
```

### Common Flexbox Patterns
```css
/* Center everything */
.center-all {
    display: flex;
    justify-content: center;
    align-items: center;
}

/* Space items evenly */
.spaced {
    display: flex;
    justify-content: space-between;
}

/* Horizontal list */
ul {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    list-style: none;
}
```

---

## CSS Reset (Start of Every Project)

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

---

## Lists Styling

```css
ul {
    list-style: none;       /* Remove bullets */
    /* list-style: disc;    Default bullets */
    /* list-style: circle;  Hollow circles */
    /* list-style: square;  Squares */
}
```

---

## Links Styling

```css
a {
    color: #3498db;
    text-decoration: none;      /* Remove underline */
}

a:hover {
    text-decoration: underline;
    color: #2980b9;
}
```

---

## Quick Reference: Portfolio Structure

### HTML
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <nav>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>

    <header>
        <h1>Your Name</h1>
        <p>Your tagline/bio</p>
    </header>

    <section id="skills">
        <h2>Skills</h2>
        <ul>
            <li>Skill 1</li>
            <li>Skill 2</li>
        </ul>
    </section>

    <section id="projects">
        <h2>Projects</h2>
        <div class="project">
            <h3>Project Name</h3>
            <p>Description</p>
        </div>
    </section>

    <section id="contact">
        <h2>Contact</h2>
        <p>email@example.com</p>
    </section>

    <footer>
        <p>&copy; 2024 Your Name</p>
    </footer>
</body>
</html>
```

### CSS
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Arial, sans-serif;
    line-height: 1.6;
    background-color: #f4f4f4;
}

nav {
    background-color: #222;
    padding: 15px;
    text-align: center;
}

nav a {
    color: white;
    margin: 0 15px;
    text-decoration: none;
}

nav a:hover {
    color: #3498db;
}

header {
    background-color: #333;
    color: white;
    padding: 40px;
    text-align: center;
}

section {
    padding: 40px 20px;
    max-width: 800px;
    margin: 0 auto;
}

h2 {
    color: #555;
}

ul {
    list-style: none;
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
}

li {
    background-color: #3498db;
    color: white;
    padding: 8px 16px;
    border-radius: 4px;
}

.project {
    background: white;
    padding: 20px;
    margin-bottom: 20px;
    border-radius: 8px;
}

footer {
    background-color: #333;
    color: white;
    text-align: center;
    padding: 20px;
}
```


#### Breakpoints Comparison table:

| Device Group             | Vanilla CSS (px)     | Bootstrap 5     | Tailwind CSS       |
| ------------------------ | -------------------- | --------------- | ------------------ |
| **Mobile (default)**     | `0 – 639`            | `<576` (`xs`)   | `<640` (no prefix) |
| **Small / Large Mobile** | `≥480` *(optional)*  | `≥576` (`sm`)   | `≥640` (`sm`)      |
| **Tablet**               | `≥768`               | `≥768` (`md`)   | `≥768` (`md`)      |
| **Laptop**               | `≥1024`              | `≥992` (`lg`)   | `≥1024` (`lg`)     |
| **Desktop**              | `≥1200`              | `≥1200` (`xl`)  | `≥1280` (`xl`)     |
| **Large Desktop**        | `≥1400` *(optional)* | `≥1400` (`xxl`) | `≥1536` (`2xl`)    |


---

## Tips

1. **Always use box-sizing: border-box** - Makes sizing predictable
2. **Use rem for font sizes** - Scales with user preferences
3. **Use semantic HTML** - Better accessibility and SEO
4. **Mobile-first** - Design for small screens, then add styles for larger
5. **Combine selectors** - Don't repeat the same selector twice
6. **Comment your code** - Future you will thank you

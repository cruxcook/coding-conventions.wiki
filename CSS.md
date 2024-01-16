### Contents

- [Classes](#classes)
- [Files](#files)

## Classes

Classes & attributes must be lowercase with hyphens (-) used for separation.

```css
.class-name {}

.attribute-name
```

## Files

#### Component Styles
  
```css
src/
|-- components/
    |-- Button/
        |-- Button.js
        |-- Button.css
```

- Name CSS files based on the name of the corresponding component, e.g., `Button.css`

#### Page-Specific Styles

```css
src/
|-- pages/
    |-- Home/
        |-- Home.js
        |-- Home.css
```

- Name CSS files based on the name of the corresponding page, e.g., `Home.css`

#### Global Styles

```css
src/
|-- styles/
    |-- variables.css
    |-- mixins.css
    |-- main.css
```

- lowercase for global styles that are not tied to specific components, e.g., `main.css`

#### Partial Files

```css
src/
|-- styles/
    |-- _reset.css
    |-- _animations.css
    |-- _typography.css
    |-- variables.css
    |-- mixins.css
    |-- main.css
```

- Use a leading `_` for CSS files meant to be imported into other CSS files, e.g., `_reset.css`

#### Global Entry Point

```css
/* main.css or index.css */
@import 'styles/variables.css',
        'styles/_anmations.css';

@import 'components/Button/Button.css';

@import 'pages/Home/Home.css';
```

- It's a good practice to have a global entry point file (e.g., `main.css` or `index.css`) that imports all the necessary partials & component styles.

#### Sample Structure

```scss
src/
|-- components/
|   |-- Button/
|       |-- Button.js
|       |-- Button.scss
|   |-- Navbar/
|       |-- Navbar.js
|       |-- Navbar.scss
|
|-- pages/
|   |-- Home/
|       |-- Home.js
|       |-- Home.scss 
|   |-- About/
|       |-- About.js
|       |-- About.scss
|
|-- styles/
|   |-- _variables.scss
|   |-- _mixins.scss
|   |-- main.scss
|
|-- App.js
|-- index.js
```

Note:
- CSS & SCSS shares the same convention.

## Reference

- [CSS coding standards](https://docs.ckan.org/en/2.9/contributing/css.html)
- [Sass tips tools for developers](https://www.hongkiat.com/blog/sass-tips-tools-for-developers/)
- [Sass guideline](https://sass-guidelin.es/)

Specific conventions have been established for the examples in this repository to ensure the repository as a whole is scalable and maintainable. This guide details those conventions, and you can check out this [diagram](https://excalidraw.com/#json=apQs7adCZz7h45IayXAA5,k_i_h_XO_sixg7m1ev-2EA) for a visual representation.

## Each example is unique

The most important thing about each example is that they are unique. As more and more examples are added over time, some may have similar names. Therefore, uniqueness is [enforced using a hexcode](https://github.com/WordPress/block-development-examples/wiki/04-Why-an-ID-for-every-example%3F) that acts as the example's ID, which will be referred to as `<unique-code>` in this guide.

Furthermore, when you see `<slug>` mentioned in this guide, it refers to `<plugin-slug>-<unique-code>`. For example, a plugin that might normally have the slug `my-example-plugin` would become something like `my-example-plugin-64756b`. 

## Required conventions for each example

### General setup

-   Each plugin example must have its own `<unique-code>`
    -   Get it by running `npm run get:hexcode` from the root of the project
-   The plugin folder name (`<plugin-folder>`) should be the `<slug>`
    -   For example `block-dynamic-rendering-64756b`

### package.json
-   On **`<plugin-folder>/package.json`**
    -   [ ] **`name`** should follow the convention `@wp-block-development-examples/<slug>`
        -   Ex: `"name": "@wp-block-development-examples/block-static-rendering-b16608"`
    -   [ ] **`files`** property should be set to `*`
        -   Ex: `"files": [ "*" ]`
    -   [ ] **`scripts`**
        -   It should have, at least, the following [scripts](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-scripts/) defined:

```
        "scripts": {
            "build": "wp-scripts build",
            "plugin-zip": "wp-scripts plugin-zip",
            "start": "wp-scripts start"
        }
```

### index.php

-   On **`<plugin-folder>/index.php`** the `Plugin Name` should follow the convention: `Block Development Examples` - `<example-name-including-unique-code>`
    -   Ex `Plugin Name:  WP Block Development Examples - Non Block React WP Data 56d6f3`

### block.json

-   On **`<plugin-folder>/src/block.json`**
    -   [ ] **`name`** should follow the convention `block-development-examples/<slug>`
        -   Make sure the block registered at `index.js` is the same
            -   Ex `block.json`: `"name": "block-development-examples/block-static-rendering-b16608"`
            -   Ex `index.js`: `registerBlockType( 'block-development-examples/block-static-rendering-b16608',...`
    -   [ ] (optional) If **`textdomain`**, it should be `block-development-examples`
        -   Ex: `"textdomain": "block-development-examples"`
    -   [ ] **`keywords`** should include, at least, the `<unique-code>`
        -   Ex: `"keywords": [ "64756b"]`

### Block styles (CSS)

-   [ ] Block CSS class should follow the convention `.wp-block-block-development-examples-<slug>`
    -   Ex: `.wp-block-block-development-examples-editable-block-1b8c51`

### Repository-specific conventions

-   On **`<root-folder>/.wp-env.json`**
    -   [ ] The local path of the plugin/example (starting from root) should be included in the array `"plugins"`
        -   Ex: `"./plugins/basic-block-3df23d"`
-   On **`data/example.json`**
    -   [ ] Should have an object (in the array) representing your example with the following info: `slug`, `description` & `tags`. The `tags` property should contain an array of tags "slugs" existing in `data/tags.json`
        -   Ex:

```
{
    "slug": "minimal-block-no-build-e621a6",
    "description": "Minimal Gutenberg Block (No Build)",
    "tags": [
      "minimal",
      "no-build"
    ]
  }
```

-   On **`<root-folder>/README.md`**
    -   [ ] Add a new row with the plugin/example info. You can do so by running `npm run table:update`
        -   Ex: `npm run table:update`

After ensuring these changes a new install of dependencies and build should be run from the root of the project

```
pnpm i
npm run build
```


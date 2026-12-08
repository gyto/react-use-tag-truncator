# react-use-tag-truncator

[![npm](https://img.shields.io/npm/v/react-use-tag-truncator.svg)](https://www.npmjs.com/package/react-use-tag-truncator)
![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

A small React hook that shows only as many tags (or any list items) as fit in their
container, and replaces the rest with a "+ N more" button. Click it to expand the
full list, click again to collapse.

**[Live demo (Storybook)](https://gyto.github.io/react-use-tag-truncator/)**

## Features

- Measures the real rendered size of each item, so it works with tags of any width
- Recalculates when the container is resized (via `ResizeObserver`)
- Gives you the hidden count for the "+ N more" label
- No styles or markup imposed: you render the list, the hook only hides items

## Installation

```bash
npm install react-use-tag-truncator resize-observer-polyfill
# or
yarn add react-use-tag-truncator resize-observer-polyfill
```

`react`, `react-dom` (16+) and `resize-observer-polyfill` are peer dependencies.

## Usage

```jsx
import { useTagTruncator } from "react-use-tag-truncator";

const Tags = ({ tags }) => {
  const [containerRef, isExtended, toggleExtend, hiddenCount] =
    useTagTruncator([tags.length]);

  return (
    <ul
      ref={containerRef}
      style={{
        display: "flex",
        flexWrap: "wrap",
        width: 300,
        maxHeight: isExtended ? "none" : 65, // the height that should fit
      }}
    >
      {tags.map((tag) => (
        <li key={tag}>{tag}</li>
      ))}
      {/* the toggle must be the last child */}
      <li onClick={toggleExtend}>
        {isExtended ? "Hide" : `+ ${hiddenCount} more`}
      </li>
    </ul>
  );
};
```

## API

`useTagTruncator(deps?: any[])` returns an array:

| Index | Value          | Description                                            |
|-------|----------------|--------------------------------------------------------|
| 0     | `containerRef` | Ref to attach to the list container                    |
| 1     | `isExtended`   | `true` while the full list is shown                    |
| 2     | `toggleExtend` | Function that expands or collapses the list            |
| 3     | `hiddenCount`  | Number of items currently hidden                       |

Pass `deps` (for example the number of items) so the hook recalculates when the list changes.

**Rules:** give the container a fixed width and a `maxHeight` while collapsed, use
`flex-wrap: wrap`, and render the toggle as the last child.

## Development

```bash
yarn install
yarn storybook   # demo on http://localhost:6006
yarn build       # bundles to dist/ with Rollup
```

The Storybook demo is deployed to GitHub Pages by a GitHub Actions workflow on every push to `master`.

## License

[MIT](LICENSE). The measuring approach is based on
[react-truncate-list](https://github.com/maladr0it/react-truncate-list).

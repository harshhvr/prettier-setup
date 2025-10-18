# Prettier Setup

## Getting Started

Install `prettier`:

```
npm i -D prettier
```

Or

```
npm i -D prettier prettier-plugin-tailwindcss @trivago/prettier-plugin-sort-imports
```

## Create `.prettierrc`

It contains JSON.

```json
{
  "arrowParens": "always",
  "bracketSpacing": true,
  "endOfLine": "lf",
  "printWidth": 100,
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "all"
}
```

## Create `.prettierignore`

It is similar to `.gitignore`. You can copy paste the content from `.gitignore` to `.prettierignore`.

## Setup Code Formatting

### Format using scripts

Add script to: `package.json`

```json
{
  "scripts": {
    "format": "prettier --write ."
  }
}
```

### Auto format on save

Auto format code in VS Code using Prettier

Install Extension: [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

Create: `.vscode/settings.json`

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```

## Setup Code Sorting

### Sort Tailwind CSS Classes

Install `prettier-plugin-tailwindcss`:

```
npm i -D prettier-plugin-tailwindcss
```

Add to: `.prettierrc`:

```json
{
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

### Sort File Imports

Install `@trivago/prettier-plugin-sort-imports`:

```
npm i -D @trivago/prettier-plugin-sort-imports
```

Add to: `.prettierrc`:

```json
{
  "plugins": ["@trivago/prettier-plugin-sort-imports"]
  "importOrder": [
    "^react$",
    "^next",
    "<THIRD_PARTY_MODULES>",
    "",
    "^@/components/(.*)$",
    "^@/utils/(.*)$",
    "^@/styles/(.*)$",
    "^[./]"
  ],
  "importOrderSeparation": true,
  "importOrderSortSpecifiers": true
}
```

## Sample `.prettierrc`

```json
{
  "arrowParens": "always",
  "bracketSpacing": true,
  "endOfLine": "lf",
  "printWidth": 100,
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "plugins": [
    "prettier-plugin-tailwindcss",
    "@trivago/prettier-plugin-sort-imports"
  ],
  "importOrder": [
    "^react$",
    "^next",
    "<THIRD_PARTY_MODULES>",
    "",
    "^@/components/(.*)$",
    "^@/utils/(.*)$",
    "^@/styles/(.*)$",
    "^[./]"
  ],
  "importOrderSeparation": true,
  "importOrderSortSpecifiers": true
}
```

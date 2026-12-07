# Manual Setup

This document provides detailed instructions for manually setting up each configuration type.

## 📘 TypeScript

1. Install TypeScript as a dev dependency:

    ```bash
    bun add -d typescript@~6.0
    ```

    Stay on 6.0.x: typescript-eslint requires `typescript` below 6.1, and the editor needs
    TypeScript's JS language service.

2. Copy the relevant TypeScript config file from `/src/configs/typescript` to your
   project and rename as `tsconfig.json`.

    | Project Type   | Config                                              |
    | -------------- | --------------------------------------------------- |
    | Next.js        | `/src/configs/typescript/nextjs.config.json`        |
    | TanStack Start | `/src/configs/typescript/tanstackStart.config.json` |
    | Vite           | `/src/configs/typescript/vite.config.json`          |
    | Expo           | `/src/configs/typescript/expo.config.json`          |
    | Node           | `/src/configs/typescript/node.config.json`          |

## 🎨 Prettier

1. Install Prettier as a dev dependency:

    ```bash
    bun add -D prettier
    ```

2. Create a `.prettierrc` file in your project root:

    ```json
    {
        "printWidth": 100,
        "singleQuote": true,
        "tabWidth": 4,
        "trailingComma": "es5"
    }
    ```

## 🔍 ESLint

1.  Install `@codefish/dev-configs` as a dev dependency.

2.  Create an `eslint.config.js` file in your project root that exports or
    extends our base eslint config:

        ```javascript
        import { eslintConfigs } from '@codefish/dev-configs';

        export default eslintConfigs.expo;
        ```

        Or if you need to customise the configuration:

        ```javascript
        import { defineConfig } from 'eslint/config';
        import { eslintConfigs } from '@codefish/dev-configs';

        export default defineConfig([
            ...eslintConfigs.expo,
            {
                // Your custom rules here
                rules: {
                    'no-console': 'warn',
                },
            },
        ]);
        ```

        #### Available Configs

        | Project Type   | Config                        |
        | -------------- | ----------------------------- |
        | Next.js        | `eslintConfigs.nextjs`        |
        | TanStack Start | `eslintConfigs.tanstackStart` |
        | Vite           | `eslintConfigs.vite`          |
        | Expo           | `eslintConfigs.expo`          |
        | Node           | `eslintConfigs.node`          |
        | shadcn/ui      | `eslintConfigs.shadcn`        |
        | TanStack Query | `eslintConfigs.tanstackQuery` |

### Monorepo setup

Type-aware rules are included in the project presets. In a monorepo, add the
language options block below so TypeScript resolves `tsconfig.json` from the
package that owns the ESLint config, even when ESLint is started from the repo
root:

```javascript
import { defineConfig } from 'eslint/config';
import { eslintConfigs } from '@codefish/dev-configs';
export default defineConfig([
    ...eslintConfigs.next,
    // Add this block:
    {
        files: ['**/*.{ts,tsx,mts,cts}'],
        languageOptions: {
            parserOptions: {
                tsconfigRootDir: import.meta.dirname,
            },
        },
    },
]);
```

### TanStack Query rules

`eslintConfigs.tanstackQuery` adds [`@tanstack/eslint-plugin-query`](https://tanstack.com/query/latest/docs/eslint/eslint-plugin-query).
Extend it alongside the project config in any project that uses TanStack Query:

```javascript
export default defineConfig([...eslintConfigs.expo, ...eslintConfigs.tanstackQuery]);
```

### Design-system rules (shadcn/ui)

`eslintConfigs.shadcn` adds [`@shadcn/lint`](https://github.com/shadcn-ui/lint), which
checks how code uses the shadcn/ui primitives. It reads components, variants, and theme
tokens from `components.json`, so the project needs shadcn/ui on Tailwind v4. Extend it
alongside the project config:

```javascript
export default defineConfig([...eslintConfigs.nextjs, ...eslintConfigs.shadcn]);
```

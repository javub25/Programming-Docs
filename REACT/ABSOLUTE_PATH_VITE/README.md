# ABSOLUTE PATH IN VITE
<br/>

When you’re using something like **`../../../src/components`**, it’s easy to get lost.
<br/>

There is a solution, called **absolute paths** 💥
<br/>

Those path, avoid to navigate around a lot of files to get the file what you wanna get.
<br/>

## STEPS

1) Create **tsconfig.app.json** if doesn’t exist.

2) Within the previous file, we must to add **the next lines:**
<br/>

```tsx
"baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    },
```
<br/>

- **baseUrl:** This is the current path is going to start to search every folder.
- **paths:** it tell us every file from **src** is gonna find on **@/**

<br/>


3) Install ***@types/node** to resolve paths without error:*

```tsx
npm install -D @types/node
```

<br/>

4. *Modify **vite.config.ts** to add alias:*

```tsx
import { defineConfig } from 'vite'
import path from "path"
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

// https://vite.dev/config/
export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    **alias: {
      "@": path.resolve(__dirname, "./src"),
    },**
  },
})
```

1. Now, we can imported our function located on **src using @ character.**

```jsx
import getNameValue from "@/features/utils/getNameValue.ts"
```
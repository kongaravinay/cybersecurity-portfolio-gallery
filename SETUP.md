# Complete Setup Guide for Cybersecurity Portfolio Gallery

## Option 1: Clone Repository + Add Files Locally (Recommended)

This is the fastest way to get your portfolio running.

### Step 1: Clone Repository

```bash
git clone https://github.com/kongaravinay/cybersecurity-portfolio-gallery.git
cd cybersecurity-portfolio-gallery
```

### Step 2: Create Project Structure

```bash
mkdir -p src/components
mkdir -p public/data
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Copy All Files Below

Create the following files with content from FILE CONTENTS section below.

**Files to Create:**

1. `vite.config.ts`
2. `tsconfig.json`
3. `tsconfig.node.json`
4. `tailwind.config.js`
5. `postcss.config.js`
6. `index.html`
7. `.gitignore`
8. `src/index.css`
9. `src/main.tsx`
10. `src/App.tsx`
11. `src/components/Gallery.tsx`
12. `src/components/ProjectCard.tsx`
13. `src/components/Hero.tsx`
14. `public/data/projects.json`

---

## FILE CONTENTS

### vite.config.ts

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: './',
  server: {
    port: 5173,
    open: true
  }
})
```

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "jsxImportSource": "react"
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

### tsconfig.node.json

```json
{
  "compilerOptions": {
    "composite": true,
    "skipLibCheck": true,
    "module": "ESNext",
    "moduleResolution": "bundler",
    "allowSyntheticDefaultImports": true
  },
  "include": ["vite.config.ts"]
}
```

### tailwind.config.js

```javascript
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

### postcss.config.js

```javascript
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

### index.html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="SOC Analyst & Blue Team Cybersecurity Portfolio">
    <title>Cybersecurity Portfolio | SOC Analyst & Blue Team</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

### .gitignore

```
node_modules
dist
dist-ssr
*.local
.DS_Store
.env
.env.local
```

---

## Step 5: Run Development Server

```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## Step 6: Customize Projects

Edit `public/data/projects.json` with your SOC/blue team projects. See README.md for format.

---

## Step 7: Build for Production

```bash
npm run build
```

---

## Deploy to GitHub Pages

```bash
# Update vite.config.ts base path
# base: '/cybersecurity-portfolio-gallery/',

npm run build
gh-pages -d dist
```

Live at: `https://YOUR_USERNAME.github.io/cybersecurity-portfolio-gallery/`

---

## Need Help?

See README.md for detailed documentation and LinkedIn integration tips.

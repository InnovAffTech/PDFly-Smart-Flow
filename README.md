PDFly-Smart-Flow/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── .htaccess
├── public/
│   ├── robots.txt
│   ├── sitemap.xml
│   ├── manifest.webmanifest
│   └── favicon.svg
└── src/
    ├── App.tsx
    ├── main.tsx
    ├── styles.css
    ├── data.ts
    ├── i18n.ts
    ├── pdf.ts
    └── types.ts
{
  "name": "pdfly-smart-flow",
  "version": "2.0.0",
  "private": true,
  "description": "PDFly Smart Flow - bilingual browser-based PDF tools",
  "type": "module",
  "scripts": {
    "dev": "vite --host 0.0.0.0",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@vitejs/plugin-react": "^4.3.4",
    "file-saver": "^2.0.5",
    "jszip": "^3.10.1",
    "pdf-lib": "^1.17.1",
    "pdfjs-dist": "^4.10.38",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "tesseract.js": "^6.0.0"
  },
  "devDependencies": {
    "@types/file-saver": "^2.0.7",
    "@types/react": "^18.3.18",
    "@types/react-dom": "^18.3.5",
    "typescript": "^5.7.2",
    "vite": "^6.0.5"
  }
}<!doctype html>
<html lang="fr">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="theme-color" content="#4054d6" />
    <meta name="description" content="PDFly Smart Flow : outils PDF bilingues pour fusionner, diviser, compresser, signer, organiser et convertir vos fichiers dans le navigateur." />
    <link rel="icon" href="/favicon.svg" type="image/svg+xml" />
    <link rel="manifest" href="/manifest.webmanifest" />
    <title>PDFly Smart Flow | Outils PDF en ligne</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>{
  "compilerOptions": {
    "target": "ES2022",
    "useDefineForClassFields": true,
    "lib": ["DOM", "DOM.Iterable", "ES2022"],
    "allowJs": false,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": ["src"]
}import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  build: {
    target: 'es2022',
    sourcemap: false,
    rollupOptions: {
      output: {
        manualChunks: {
          pdf: ['pdf-lib', 'pdfjs-dist'],
          ocr: ['tesseract.js']
        }
      }
    }
  }
});

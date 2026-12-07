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
});RewriteEngine On

RewriteCond %{HTTPS} !=on
RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

RewriteCond %{HTTP_HOST} ^www\.pdflysmartflow\.com$ [NC]
RewriteRule ^(.*)$ https://pdflysmartflow.com/$1 [L,R=301]

<IfModule mod_headers.c>
  Header always set X-Content-Type-Options "nosniff"
  Header always set X-Frame-Options "SAMEORIGIN"
  Header always set Referrer-Policy "strict-origin-when-cross-origin"
  Header always set Permissions-Policy "camera=(), microphone=(), geolocation=()"
</IfModule>

RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]

RewriteRule ^ index.html [L]<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120">
  <rect width="120" height="120" rx="28" fill="#4054d6"/>
  <path d="M33 27h36l18 18v48H33z" fill="#fff"/>
  <path d="M69 27v19h18" fill="#dfe3eb"/>
  <path d="M43 69h34M43 82h25" stroke="#4054d6" stroke-width="7" stroke-linecap="round"/>
</svg{
  "name": "PDFly Smart Flow",
  "short_name": "PDFly",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#f6f7fa",
  "theme_color": "#4054d6",
  "icons": [
    {
      "src": "/favicon.svg",
      "sizes": "any",
      "type": "image/svg+xml"
    }
  ]
}User-agent: *
Allow: /

Sitemap: https://pdflysmartflow.com/sitemap.xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="https://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://pdflysmartflow.com/</loc></url>
  <url><loc>https://pdflysmartflow.com/fr/outils</loc></url>
  <url><loc>https://pdflysmartflow.com/en/tools</loc></url>
  <url><loc>https://pdflysmartflow.com/fr/tarifs</loc></url>
  <url><loc>https://pdflysmartflow.com/en/pricing</loc></url>
  <url><loc>https://pdflysmartflow.com/fr/aide</loc></url>
  <url><loc>https://pdflysmartflow.com/en/help</loc></url>
  <url><loc>https://pdflysmartflow.com/fr/contact</loc></url>
  <url><loc>https://pdflysmartflow.com/en/contact</loc></url>
  <url><loc>https://pdflysmartflow.com/fr/confidentialite</loc></url>
  <url><loc>https://pdflysmartflow.com/en/privacy</loc></url>
</urlset>export type Lang = 'fr' | 'en';

export type ToolCategory =
  | 'organize'
  | 'optimize'
  | 'convert'
  | 'edit'
  | 'security';

export type ToolStatus = 'working' | 'limited';

export type Tool = {
  slug: string;
  category: ToolCategory;
  status: ToolStatus;
  accepts: string;
  multiple: boolean;
  title: Record<Lang, string>;
  description: Record<Lang, string>;
  action: string;
};
import type { Lang } from './types';

export const copy = {
  fr: {
    navTools: 'Outils PDF',
    compress: 'Compresser',
    convert: 'Convertir',
    pricing: 'Tarifs',
    resources: 'Ressources',
    about: 'À propos',
    help: 'Centre d’aide',
    faq: 'FAQ',
    blog: 'Guide PDF',
    contact: 'Contact',
    tryFree: 'Essayer gratuitement',
    heroLabel: 'PDFly Smart Flow',
    heroTitle: 'Tous vos outils PDF, dans un flux plus intelligent.',
    heroText:
      'Fusionnez, divisez, signez, organisez et convertissez vos fichiers PDF directement dans votre navigateur. Une interface professionnelle, bilingue et prête pour votre domaine.',
    primaryCta: 'Ouvrir les outils',
    secondaryCta: 'Voir la confidentialité',
    localPrivacy:
      'Le traitement s’effectue dans votre navigateur lorsque l’outil le permet. Vos fichiers ne sont pas téléversés sur nos serveurs.',
    toolsTitle: 'Tous les outils PDF',
    search: 'Rechercher un outil',
    drop: 'Glissez vos fichiers ici ou cliquez pour sélectionner.',
    process: 'Traiter le fichier',
    processing: 'Traitement en cours…',
    download: 'Télécharger le résultat',
    restart: 'Recommencer',
    noFile: 'Ajoutez au moins un fichier valide.',
    limited:
      'Cette fonction a une limite technique en hébergement statique. Une version backend sera nécessaire pour un résultat avancé.',
    footerText:
      'PDFly Smart Flow est une application de traitement PDF côté navigateur, conçue pour pdflysmartflow.com.',
    legalNotice:
      'Informations éditeur à confirmer avant publication : nom légal, adresse, immatriculation et contact officiel.',
    consentTitle: 'Préférences cookies',
    consentText:
      'Nous utilisons uniquement les cookies nécessaires par défaut. La mesure d’audience reste désactivée sans votre accord.',
    reject: 'Refuser',
    accept: 'Accepter'
  },
  en: {
    navTools: 'PDF tools',
    compress: 'Compress',
    convert: 'Convert',
    pricing: 'Pricing',
    resources: 'Resources',
    about: 'About',
    help: 'Help center',
    faq: 'FAQ',
    blog: 'PDF guide',
    contact: 'Contact',
    tryFree: 'Try for free',
    heroLabel: 'PDFly Smart Flow',
    heroTitle: 'All your PDF tools in a smarter workflow.',
    heroText:
      'Merge, split, sign, organize and convert PDF files directly in your browser. A professional bilingual interface ready for your domain.',
    primaryCta: 'Open tools',
    secondaryCta: 'View privacy',
    localPrivacy:
      'Processing runs in your browser whenever the tool supports it. Your files are not uploaded to our servers.',
    toolsTitle: 'All PDF tools',
    search: 'Search a tool',
    drop: 'Drop files here or click to select.',
    process: 'Process file',
    processing: 'Processing…',
    download: 'Download result',
    restart: 'Start again',
    noFile: 'Add at least one valid file.',
    limited:
      'This feature has a technical limit on static hosting. A backend version is required for advanced output.',
    footerText:
      'PDFly Smart Flow is a browser-based PDF processing app designed for pdflysmartflow.com.',
    legalNotice:
      'Publisher information to confirm before launch: legal name, address, registration and official contact.',
    consentTitle: 'Cookie preferences',
    consentText:
      'Only necessary cookies are used by default. Analytics stays disabled without your consent.',
    reject: 'Reject',
    accept: 'Accept'
  }
} satisfies Record<Lang, Record<string, string>>;
import type { Tool } from './types';

export const tools: Tool[] = [
  {
    slug: 'merge-pdf',
    category: 'organize',
    status: 'working',
    accepts: 'application/pdf',
    multiple: true,
    action: 'merge',
    title: { fr: 'Fusionner des PDF', en: 'Merge PDF' },
    description: { fr: 'Assemblez plusieurs PDF en un seul fichier.', en: 'Combine several PDFs into one file.' }
  },
  {
    slug: 'split-pdf',
    category: 'organize',
    status: 'working',
    accepts: 'application/pdf',
    multiple: false,
    action: 'split',
    title: { fr: 'Diviser un PDF', en: 'Split PDF' },
    description: { fr: 'Séparez chaque page dans un fichier PDF distinct.', en: 'Split each page into a separate PDF file.' }
  },
  {
    slug: 'extract-pages',
    category: 'organize',
    status: 'working',
    accepts: 'application/pdf',
    multiple: false,
    action: 'extract',
    title: { fr: 'Extraire des pages', en: 'Extract pages' },
    description: { fr: 'Exportez une plage de pages depuis un PDF.', en: 'Export a page range from a PDF.' }
  },
  {
    slug: 'reorder-pages',
    category: 'organize',
    status: 'limited',
    accepts: 'application/pdf',
    multiple: false,
    action: 'limited',
    title: { fr: 'Réorganiser les pages', en: 'Reorder pages' },
    description: { fr: 'Réorganisation visuelle prévue dans la version avancée.', en: 'Visual reordering is planned for the advanced version.' }
  },
  {
    slug: 'delete-pages',
    category: 'organize',
    status: 'working',
    accepts: 'application/pdf',
    multiple: false,
    action: 'delete',
    title: { fr: 'Supprimer des pages', en: 'Delete pages' },
    description: { fr: 'Retirez des pages précises de votre PDF.', en: 'Remove selected pages from your PDF.' }
  },
  {
    slug: 'rotate-pdf',
    category: 'organize',
    status: 'working',
    accepts: 'application/pdf',
    multiple: false,
    action: 'rotate',
    title: { fr: 'Faire pivoter un PDF', en: 'Rotate PDF' },
    description: { fr: 'Tournez toutes les pages de 90 degrés.', en: 'Rotate all pages by 90 degrees.' }
  },
  {
    slug: 'compress-pdf',
    category: 'optimize',
    status: 'limited',
    accepts: 'application/pdf',
    multiple: false,
    action: 'compress',
    title: { fr: 'Compresser un PDF', en: 'Compress PDF' },
    description: { fr: 'Réenregistre le PDF et affiche la réduction réelle obtenue.', en: 'Re-saves the PDF and displays the actual reduction.' }
  },
  {
    slug: 'watermark-pdf',
    category: 'edit',
    status: 'working',
    accepts: 'application/pdf',
    multiple: false,
    action: 'watermark',
    title: { fr: 'Ajouter un filigrane', en: 'Add watermark' },
    description: { fr: 'Ajoutez un texte en diagonale sur toutes les pages.', en: 'Add diagonal text to every page.' }
  },
  {
    slug: 'sign-pdf',
    category: 'edit',
    status: 'working',
    accepts: 'application/pdf',
    multiple: false,
    action: 'sign',
    title: { fr: 'Signer un PDF', en: 'Sign PDF' },
    description: { fr: 'Ajoutez une signature texte simple à la dernière page.', en: 'Add a simple typed signature to the last page.' }
  },
  {
    slug: 'page-numbers',
    category: 'edit',
    status: 'working',
    accepts: 'application/pdf',
    multiple: false,
    action: 'numbers',
    title: { fr: 'Numéros de page', en: 'Page numbers' },
    description: { fr: 'Insérez une numérotation en bas de chaque page.', en: 'Insert page numbers at the bottom of each page.' }
  },
  {
    slug: 'metadata',
    category: 'edit',
    status: 'working',
    accepts: 'application/pdf',
    multiple: false,
    action: 'metadata',
    title: { fr: 'Modifier les métadonnées', en: 'Edit metadata' },
    description: { fr: 'Définissez titre, auteur et sujet du document.', en: 'Set title, author and subject.' }
  },
  {
    slug: 'remove-metadata',
    category: 'security',
    status: 'working',
    accepts: 'application/pdf',
    multiple: false,
    action: 'removeMetadata',
    title: { fr: 'Supprimer les métadonnées', en: 'Remove metadata' },
    description: { fr: 'Nettoyez les informations internes du PDF.', en: 'Clean internal PDF information.' }
  },
  {
    slug: 'images-to-pdf',
    category: 'convert',
    status: 'working',
    accepts: 'image/png,image/jpeg',
    multiple: true,
    action: 'imagesToPdf',
    title: { fr: 'Images vers PDF', en: 'Images to PDF' },
    description: { fr: 'Convertissez JPG et PNG en PDF.', en: 'Convert JPG and PNG files to PDF.' }
  },
  {
    slug: 'jpg-to-pdf',
    category: 'convert',
    status: 'working',
    accepts: 'image/jpeg',
    multiple: true,
    action: 'imagesToPdf',
    title: { fr: 'JPG vers PDF', en: 'JPG to PDF' },
    description: { fr: 'Transformez des images JPG en PDF.', en: 'Turn JPG images into PDF.' }
  },
  {
    slug: 'png-to-pdf',
    category: 'convert',
    status: 'working',
    accepts: 'image/png',
    multiple: true,
    action: 'imagesToPdf',
    title: { fr: 'PNG vers PDF', en: 'PNG to PDF' },
    description: { fr: 'Transformez des images PNG en PDF.', en: 'Turn PNG images into PDF.' }
  },
  {
    slug: 'pdf-to-text',
    category: 'convert',
    status: 'working',
    accepts: 'application/pdf',
    multiple: false,
    action: 'pdfToText',
    title: { fr: 'PDF vers texte', en: 'PDF to text' },
    description: { fr: 'Extrayez le texte sélectionnable d’un PDF.', en: 'Extract selectable text from a PDF.' }
  },
  {
    slug: 'text-to-pdf',
    category: 'convert',
    status: 'working',
    accepts: 'text/plain',
    multiple: false,
    action: 'textToPdf',
    title: { fr: 'Texte vers PDF', en: 'Text to PDF' },
    description: { fr: 'Convertissez un fichier texte en PDF simple.', en: 'Convert a text file into a simple PDF.' }
  },
  {
    slug: 'pdf-to-images',
    category: 'convert',
    status: 'limited',
    accepts: 'application/pdf',
    multiple: false,
    action: 'limited',
    title: { fr: 'PDF vers images', en: 'PDF to images' },
    description: { fr: 'Export image avancé à finaliser avec rendu canvas.', en: 'Advanced image export requires canvas rendering finalization.' }
  },
  {
    slug: 'ocr-pdf',
    category: 'convert',
    status: 'limited',
    accepts: 'application/pdf,image/png,image/jpeg',
    multiple: false,
    action: 'limited',
    title: { fr: 'OCR PDF', en: 'OCR PDF' },
    description: { fr: 'OCR local prévu avec Tesseract.js.', en: 'Local OCR planned with Tesseract.js.' }
  },
  {
    slug: 'protect-pdf',
    category: 'security',
    status: 'limited',
    accepts: 'application/pdf',
    multiple: false,
    action: 'limited',
    title: { fr: 'Protéger un PDF', en: 'Protect PDF' },
    description: { fr: 'Protection forte nécessite un moteur dédié.', en: 'Strong encryption requires a dedicated engine.' }
  },
  {
    slug: 'unlock-pdf',
    category: 'security',
    status: 'limited',
    accepts: 'application/pdf',
    multiple: false,
    action: 'limited',
    title: { fr: 'Déverrouiller un PDF', en: 'Unlock PDF' },
    description: { fr: 'Disponible uniquement avec mot de passe et moteur compatible.', en: 'Available only with password and compatible engine.' }
  }
];

export const categoryLabels = {
  fr: {
    organize: 'Organiser',
    optimize: 'Optimiser',
    convert: 'Convertir',
    edit: 'Modifier',
    security: 'Sécurité'
  },
  en: {
    organize: 'Organize',
    optimize: 'Optimize',
    convert: 'Convert',
    edit: 'Edit',
    security: 'Security'
  }
};
import { PDFDocument, StandardFonts, degrees, rgb } from 'pdf-lib';
import JSZip from 'jszip';
import { saveAs } from 'file-saver';

const read = (file: File) => file.arrayBuffer();

function downloadBlob(blob: Blob, filename: string) {
  saveAs(blob, filename);
}

function pageList(input: string, max: number): number[] {
  const raw = input.trim();
  if (!raw) return Array.from({ length: max }, (_, i) => i);
  const pages = new Set<number>();

  raw.split(',').forEach((part) => {
    const value = part.trim();
    if (value.includes('-')) {
      const [a, b] = value.split('-').map((n) => Number(n.trim()));
      if (!Number.isFinite(a) || !Number.isFinite(b)) return;
      for (let i = Math.max(1, a); i <= Math.min(max, b); i += 1) pages.add(i - 1);
    } else {
      const n = Number(value);
      if (Number.isFinite(n) && n >= 1 && n <= max) pages.add(n - 1);
    }
  });

  return [...pages].sort((a, b) => a - b);
}

export async function mergePdf(files: File[]) {
  const out = await PDFDocument.create();

  for (const file of files) {
    const src = await PDFDocument.load(await read(file), { ignoreEncryption: true });
    const copied = await out.copyPages(src, src.getPageIndices());
    copied.forEach((p) => out.addPage(p));
  }

  const bytes = await out.save();
  downloadBlob(new Blob([bytes], { type: 'application/pdf' }), 'pdfly-merged.pdf');
}

export async function splitPdf(file: File) {
  const src = await PDFDocument.load(await read(file), { ignoreEncryption: true });
  const zip = new JSZip();

  for (let i = 0; i < src.getPageCount(); i += 1) {
    const out = await PDFDocument.create();
    const [page] = await out.copyPages(src, [i]);
    out.addPage(page);
    zip.file(`page-${i + 1}.pdf`, await out.save());
  }

  const blob = await zip.generateAsync({ type: 'blob' });
  downloadBlob(blob, 'pdfly-split-pages.zip');
}

export async function extractPages(file: File, range: string) {
  const src = await PDFDocument.load(await read(file), { ignoreEncryption: true });
  const indexes = pageList(range, src.getPageCount());
  const out = await PDFDocument.create();
  const copied = await out.copyPages(src, indexes);
  copied.forEach((p) => out.addPage(p));
  const bytes = await out.save();
  downloadBlob(new Blob([bytes], { type: 'application/pdf' }), 'pdfly-extracted-pages.pdf');
}

export async function deletePages(file: File, range: string) {
  const src = await PDFDocument.load(await read(file), { ignoreEncryption: true });
  const toDelete = new Set(pageList(range, src.getPageCount()));
  const keep = src.getPageIndices().filter((i) => !toDelete.has(i));
  const out = await PDFDocument.create();
  const copied = await out.copyPages(src, keep);
  copied.forEach((p) => out.addPage(p));
  const bytes = await out.save();
  downloadBlob(new Blob([bytes], { type: 'application/pdf' }), 'pdfly-pages-removed.pdf');
}

export async function rotatePdf(file: File) {
  const doc = await PDFDocument.load(await read(file), { ignoreEncryption: true });
  doc.getPages().forEach((page) => page.setRotation(degrees(90)));
  const bytes = await doc.save();
  downloadBlob(new Blob([bytes], { type: 'application/pdf' }), 'pdfly-rotated.pdf');
}

export async function watermarkPdf(file: File, text: string) {
  const doc = await PDFDocument.load(await read(file), { ignoreEncryption: true });
  const font = await doc.embedFont(StandardFonts.HelveticaBold);

  doc.getPages().forEach((page) => {
    const { width, height } = page.getSize();
    page.drawText(text || 'PDFly Smart Flow', {
      x: width * 0.16,
      y: height * 0.48,
      size: Math.max(28, width / 13),
      font,
      color: rgb(0.25, 0.33, 0.84),
      opacity: 0.18,
      rotate: degrees(-32)
    });
  });

  const bytes = await doc.save();
  downloadBlob(new Blob([bytes], { type: 'application/pdf' }), 'pdfly-watermarked.pdf');
}

export async function signPdf(file: File, name: string) {
  const doc = await PDFDocument.load(await read(file), { ignoreEncryption: true });
  const page = doc.getPages()[doc.getPageCount() - 1];
  const font = await doc.embedFont(StandardFonts.TimesRomanItalic);
  page.drawText(name || 'Signed with PDFly', {
    x: 72,
    y: 72,
    size: 28,
    font,
    color: rgb(0.09, 0.13, 0.2)
  });
  const bytes = await doc.save();
  downloadBlob(new Blob([bytes], { type: 'application/pdf' }), 'pdfly-signed.pdf');
}

export async function addPageNumbers(file: File) {
  const doc = await PDFDocument.load(await read(file), { ignoreEncryption: true });
  const font = await doc.embedFont(StandardFonts.Helvetica);
  const pages = doc.getPages();

  pages.forEach((page, i) => {
    const { width } = page.getSize();
    page.drawText(`${i + 1} / ${pages.length}`, {
      x: width / 2 - 18,
      y: 24,
      size: 10,
      font,
      color: rgb(0.4, 0.44, 0.52)
    });
  });

  const bytes = await doc.save();
  downloadBlob(new Blob([bytes], { type: 'application/pdf' }), 'pdfly-page-numbers.pdf');
}

export async function setMetadata(file: File) {
  const doc = await PDFDocument.load(await read(file), { ignoreEncryption: true });
  doc.setTitle('PDFly Smart Flow Document');
  doc.setAuthor('PDFly Smart Flow');
  doc.setSubject('Processed with PDFly Smart Flow');
  doc.setKeywords(['pdf', 'pdfly', 'smart-flow']);
  const bytes = await doc.save();
  downloadBlob(new Blob([bytes], { type: 'application/pdf' }), 'pdfly-metadata.pdf');
}

export async function removeMetadata(file: File) {
  const doc = await PDFDocument.load(await read(file), { ignoreEncryption: true });
  doc.setTitle('');
  doc.setAuthor('');
  doc.setSubject('');
  doc.setKeywords([]);
  doc.setProducer('');
  doc.setCreator('');
  const bytes = await doc.save();
  downloadBlob(new Blob([bytes], { type: 'application/pdf' }), 'pdfly-clean-metadata.pdf');
}

export async function compressPdf(file: File) {
  const doc = await PDFDocument.load(await read(file), { ignoreEncryption: true });
  const bytes = await doc.save({ useObjectStreams: true });
  const before = file.size;
  const after = bytes.byteLength;
  const reduction = before > after ? Math.round(((before - after) / before) * 100) : 0;
  downloadBlob(new Blob([bytes], { type: 'application/pdf' }), `pdfly-compressed-${reduction}pct.pdf`);
  return { before, after, reduction };
}

export async function imagesToPdf(files: File[]) {
  const doc = await PDFDocument.create();

  for (const file of files) {
    const bytes = await read(file);
    const image = file.type === 'image/png' ? await doc.embedPng(bytes) : await doc.embedJpg(bytes);
    const page = doc.addPage([image.width, image.height]);
    page.drawImage(image, { x: 0, y: 0, width: image.width, height: image.height });
  }

  const pdf = await doc.save();
  downloadBlob(new Blob([pdf], { type: 'application/pdf' }), 'pdfly-images.pdf');
}

export async function textToPdf(file: File) {
  const text = await file.text();
  const doc = await PDFDocument.create();
  const font = await doc.embedFont(StandardFonts.Helvetica);
  const page = doc.addPage([595, 842]);
  const lines = text.match(/.{1,88}/g) || [''];
  let y = 790;

  for (const line of lines.slice(0, 52)) {
    page.drawText(line, { x: 48, y, size: 11, font, color: rgb(0.09, 0.13, 0.2) });
    y -= 14;
  }

  const pdf = await doc.save();
  downloadBlob(new Blob([pdf], { type: 'application/pdf' }), 'pdfly-text.pdf');
}

export async function pdfToText(file: File) {
  const pdfjs = await import('pdfjs-dist');
  const worker = await import('pdfjs-dist/build/pdf.worker.mjs?url');
  pdfjs.GlobalWorkerOptions.workerSrc = worker.default;

  const data = await read(file);
  const pdf = await pdfjs.getDocument({ data }).promise;
  let fullText = '';

  for (let i = 1; i <= pdf.numPages; i += 1) {
    const page = await pdf.getPage(i);
    const content = await page.getTextContent();
    const text = content.items.map((item: any) => item.str).join(' ');
    fullText += `\n\n--- Page ${i} ---\n${text}`;
  }

  downloadBlob(new Blob([fullText.trim()], { type: 'text/plain;charset=utf-8' }), 'pdfly-extracted-text.txt');
}
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import './styles.css';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
import { useMemo, useState } from 'react';
import { tools, categoryLabels } from './data';
import { copy } from './i18n';
import type { Lang, Tool } from './types';
import {
  addPageNumbers,
  compressPdf,
  deletePages,
  extractPages,
  imagesToPdf,
  mergePdf,
  pdfToText,
  removeMetadata,
  rotatePdf,
  setMetadata,
  signPdf,
  splitPdf,
  textToPdf,
  watermarkPdf
} from './pdf';

function detectLang(): Lang {
  const path = window.location.pathname;
  if (path.startsWith('/en')) return 'en';
  return 'fr';
}

function localPath(lang: Lang, path: string) {
  const clean = path.replace(/^\/(fr|en)/, '') || '/';
  return `/${lang}${clean === '/' ? '' : clean}`;
}

function slugFromPath() {
  const parts = window.location.pathname.split('/').filter(Boolean);
  const maybe = parts[parts.length - 1];
  return tools.some((tool) => tool.slug === maybe) ? maybe : '';
}

export default function App() {
  const [lang, setLang] = useState<Lang>(detectLang());
  const [query, setQuery] = useState('');
  const [menu, setMenu] = useState(false);
  const [consent, setConsent] = useState(localStorage.getItem('pdfly-consent') || '');
  const slug = slugFromPath();
  const t = copy[lang];

  function switchLang(next: Lang) {
    setLang(next);
    window.history.pushState(null, '', localPath(next, window.location.pathname));
  }

  const filtered = useMemo(() => {
    const q = query.toLowerCase().trim();
    if (!q) return tools;
    return tools.filter((tool) => {
      return (
        tool.title.fr.toLowerCase().includes(q) ||
        tool.title.en.toLowerCase().includes(q) ||
        tool.description.fr.toLowerCase().includes(q) ||
        tool.description.en.toLowerCase().includes(q)
      );
    });
  }, [query]);

  const selected = tools.find((tool) => tool.slug === slug);

  return (
    <>
      <Seo lang={lang} tool={selected} />
      <header className="topbar">
        <div className="announce">PDFly Smart Flow · {t.localPrivacy}</div>
        <nav className="navShell" aria-label="Navigation principale">
          <a className="brand" href={lang === 'fr' ? '/fr' : '/en'}>
            <span className="brandIcon">PD</span>
            <span>PDFly</span>
          </a>

          <button className="mobileMenu" onClick={() => setMenu(!menu)} aria-expanded={menu}>
            <span></span><span></span><span></span>
          </button>

          <div className={`navLinks ${menu ? 'open' : ''}`}>
            <a href={lang === 'fr' ? '/fr/outils' : '/en/tools'}>{t.navTools}</a>
            <a href={toolUrl(lang, 'compress-pdf')}>{t.compress}</a>
            <a href="#convert">{t.convert}</a>
            <a href={lang === 'fr' ? '/fr/tarifs' : '/en/pricing'}>{t.pricing}</a>
            <details className="mega">
              <summary>{t.resources}</summary>
              <div className="megaPanel">
                <a href={lang === 'fr' ? '/fr/aide' : '/en/help'}>{t.help}</a>
                <a href={lang === 'fr' ? '/fr/faq' : '/en/faq'}>{t.faq}</a>
                <a href={lang === 'fr' ? '/fr/guide-pdf' : '/en/pdf-guide'}>{t.blog}</a>
                <a href={lang === 'fr' ? '/fr/contact' : '/en/contact'}>{t.contact}</a>
              </div>
            </details>
            <a href={lang === 'fr' ? '/fr/a-propos' : '/en/about'}>{t.about}</a>
            <div className="langSwitch" aria-label="Language">
              <button onClick={() => switchLang('fr')} className={lang === 'fr' ? 'active' : ''}>FR</button>
              <button onClick={() => switchLang('en')} className={lang === 'en' ? 'active' : ''}>EN</button>
            </div>
            <a className="navCta" href="#tools">{t.tryFree}</a>
          </div>
        </nav>
      </header>

      <main>
        {selected ? (
          <ToolPage tool={selected} lang={lang} />
        ) : (
          <>
            <Hero lang={lang} />
            <ToolsGrid lang={lang} query={query} setQuery={setQuery} filtered={filtered} />
            <InfoPages lang={lang} />
          </>
        )}
      </main>

      <Footer lang={lang} />

      {!consent && (
        <section className="cookie" aria-label={t.consentTitle}>
          <h2>{t.consentTitle}</h2>
          <p>{t.consentText}</p>
          <div>
            <button onClick={() => { localStorage.setItem('pdfly-consent', 'reject'); setConsent('reject'); }}>{t.reject}</button>
            <button className="primary" onClick={() => { localStorage.setItem('pdfly-consent', 'accept'); setConsent('accept'); }}>{t.accept}</button>
          </div>
        </section>
      )}
    </>
  );
}

function Seo({ lang, tool }: { lang: Lang; tool?: Tool }) {
  const title = tool
    ? `${tool.title[lang]} | PDFly Smart Flow`
    : lang === 'fr'
      ? 'PDFly Smart Flow | Outils PDF en ligne'
      : 'PDFly Smart Flow | Online PDF tools';

  document.title = title;
  document.documentElement.lang = lang;
  return null;
}

function Hero({ lang }: { lang: Lang }) {
  const t = copy[lang];

  return (
    <section className="hero">
      <div className="heroCopy">
        <p className="eyebrow">{t.heroLabel}</p>
        <h1>{t.heroTitle}</h1>
        <p>{t.heroText}</p>
        <div className="heroActions">
          <a className="button primary" href="#tools">{t.primaryCta}</a>
          <a className="button ghost" href={lang === 'fr' ? '/fr/confidentialite' : '/en/privacy'}>{t.secondaryCta}</a>
        </div>
        <div className="proof">
          <span>Local-first PDF</span>
          <span>FR / EN</span>
          <span>Hostinger ready</span>
        </div>
      </div>

      <div className="flowDemo" aria-hidden="true">
        <div className="fileCard a">contract.pdf</div>
        <div className="fileCard b">scan.pdf</div>
        <div className="processor">PDFly Flow</div>
        <div className="fileCard c">ready.pdf</div>
      </div>
    </section>
  );
}

function ToolsGrid({
  lang,
  query,
  setQuery,
  filtered
}: {
  lang: Lang;
  query: string;
  setQuery: (v: string) => void;
  filtered: Tool[];
}) {
  const t = copy[lang];

  return (
    <section className="section" id="tools">
      <div className="sectionHead">
        <div>
          <p className="eyebrow">{t.navTools}</p>
          <h2>{t.toolsTitle}</h2>
        </div>
        <input value={query} onChange={(e) => setQuery(e.target.value)} placeholder={t.search} />
      </div>

      {(['organize', 'optimize', 'convert', 'edit', 'security'] as const).map((category) => {
        const group = filtered.filter((tool) => tool.category === category);
        if (!group.length) return null;

        return (
          <div className="toolGroup" key={category} id={category === 'convert' ? 'convert' : undefined}>
            <h3>{categoryLabels[lang][category]}</h3>
            <div className="toolsGrid">
              {group.map((tool) => (
                <a className="toolCard" href={toolUrl(lang, tool.slug)} key={tool.slug}>
                  <span className="toolGlyph">{tool.title[lang].slice(0, 2).toUpperCase()}</span>
                  <strong>{tool.title[lang]}</strong>
                  <small>{tool.description[lang]}</small>
                  {tool.status === 'limited' && <em>{lang === 'fr' ? 'Limité' : 'Limited'}</em>}
                </a>
              ))}
            </div>
          </div>
        );
      })}
    </section>
  );
}

function ToolPage({ tool, lang }: { tool: Tool; lang: Lang }) {
  const t = copy[lang];
  const [files, setFiles] = useState<File[]>([]);
  const [option, setOption] = useState('');
  const [status, setStatus] = useState('');

  async function run() {
    if (!files.length) {
      setStatus(t.noFile);
      return;
    }

    if (tool.status === 'limited') {
      setStatus(t.limited);
      return;
    }

    setStatus(t.processing);

    try {
      const f = files[0];

      if (tool.action === 'merge') await mergePdf(files);
      if (tool.action === 'split') await splitPdf(f);
      if (tool.action === 'extract') await extractPages(f, option || '1');
      if (tool.action === 'delete') await deletePages(f, option || '1');
      if (tool.action === 'rotate') await rotatePdf(f);
      if (tool.action === 'watermark') await watermarkPdf(f, option || 'PDFly Smart Flow');
      if (tool.action === 'sign') await signPdf(f, option || 'Signature');
      if (tool.action === 'numbers') await addPageNumbers(f);
      if (tool.action === 'metadata') await setMetadata(f);
      if (tool.action === 'removeMetadata') await removeMetadata(f);
      if (tool.action === 'compress') {
        const result = await compressPdf(f);
        setStatus(`OK · ${formatSize(result.before)} → ${formatSize(result.after)} · ${result.reduction}%`);
        return;
      }
      if (tool.action === 'imagesToPdf') await imagesToPdf(files);
      if (tool.action === 'textToPdf') await textToPdf(f);
      if (tool.action === 'pdfToText') await pdfToText(f);

      setStatus(lang === 'fr' ? 'Fichier généré.' : 'File generated.');
    } catch (error) {
      setStatus(error instanceof Error ? error.message : 'Error');
    }
  }

  return (
    <section className="toolPage">
      <a className="back" href={lang === 'fr' ? '/fr/outils' : '/en/tools'}>← {copy[lang].navTools}</a>
      <div className="toolHero">
        <p className="eyebrow">{categoryLabels[lang][tool.category]}</p>
        <h1>{tool.title[lang]}</h1>
        <p>{tool.description[lang]}</p>
        <p className="privacy">{t.localPrivacy}</p>
      </div>

      <div className="toolWorkspace">
        <label className="dropzone">
          <input
            type="file"
            multiple={tool.multiple}
            accept={tool.accepts}
            onChange={(e) => setFiles(Array.from(e.target.files || []))}
          />
          <strong>{t.drop}</strong>
          <span>{tool.accepts}</span>
        </label>

        {!!files.length && (
          <div className="fileList">
            {files.map((file) => <span key={file.name}>{file.name} · {formatSize(file.size)}</span>)}
          </div>
        )}

        {['extract', 'delete'].includes(tool.action) && (
          <input className="option" value={option} onChange={(e) => setOption(e.target.value)} placeholder="1-3, 5" />
        )}

        {['watermark', 'sign'].includes(tool.action) && (
          <input className="option" value={option} onChange={(e) => setOption(e.target.value)} placeholder={tool.action === 'sign' ? 'Votre nom' : 'Texte du filigrane'} />
        )}

        <button className="button primary" onClick={run}>{t.process}</button>
        {status && <p className="status">{status}</p>}
      </div>

      <section className="how">
        <h2>{lang === 'fr' ? 'Comment utiliser cet outil' : 'How to use this tool'}</h2>
        <ol>
          <li>{lang === 'fr' ? 'Ajoutez votre fichier.' : 'Add your file.'}</li>
          <li>{lang === 'fr' ? 'Choisissez les options si nécessaire.' : 'Choose options if needed.'}</li>
          <li>{lang === 'fr' ? 'Lancez le traitement et téléchargez le résultat.' : 'Run processing and download the result.'}</li>
        </ol>
      </section>
    </section>
  );
}

function InfoPages({ lang }: { lang: Lang }) {
  const path = window.location.pathname;
  const t = copy[lang];

  if (path.includes('tarifs') || path.includes('pricing')) {
    return (
      <section className="section pageText">
        <h1>{t.pricing}</h1>
        <p>{lang === 'fr' ? 'Les tarifs publics ne sont pas encore publiés. Le plan Gratuit permet d’utiliser les outils locaux disponibles. Le plan Pro sera activé après configuration du paiement.' : 'Public pricing is not published yet. The Free plan provides access to available local tools. The Pro plan will be enabled after payment setup.'}</p>
      </section>
    );
  }

  if (path.includes('confidentialite') || path.includes('privacy')) {
    return (
      <section className="section pageText">
        <h1>{lang === 'fr' ? 'Politique de confidentialité' : 'Privacy policy'}</h1>
        <p>{t.localPrivacy}</p>
        <p>{t.legalNotice}</p>
      </section>
    );
  }

  if (path !== '/' && !path.startsWith('/fr') && !path.startsWith('/en')) {
    return (
      <section className="section pageText">
        <h1>404</h1>
        <p>{lang === 'fr' ? 'Page introuvable.' : 'Page not found.'}</p>
      </section>
    );
  }

  return (
    <section className="section split">
      <div>
        <p className="eyebrow">{lang === 'fr' ? 'Confiance' : 'Trust'}</p>
        <h2>{lang === 'fr' ? 'Un site plus clair pour les utilisateurs et Google.' : 'A clearer site for users and Google.'}</h2>
      </div>
      <div className="cards">
        <article><h3>{lang === 'fr' ? 'Pages légales' : 'Legal pages'}</h3><p>{t.legalNotice}</p></article>
        <article><h3>{lang === 'fr' ? 'Consentement' : 'Consent'}</h3><p>{t.consentText}</p></article>
        <article><h3>{lang === 'fr' ? 'Traitement local' : 'Local processing'}</h3><p>{t.localPrivacy}</p></article>
      </div>
    </section>
  );
}

function Footer({ lang }: { lang: Lang }) {
  const t = copy[lang];
  const links = lang === 'fr'
    ? [
      ['Tous les outils', '/fr/outils'], ['Tarifs', '/fr/tarifs'], ['Centre d’aide', '/fr/aide'], ['FAQ', '/fr/faq'],
      ['Contact', '/fr/contact'], ['À propos', '/fr/a-propos'], ['Confidentialité', '/fr/confidentialite'],
      ['Conditions', '/fr/conditions'], ['Cookies', '/fr/cookies'], ['Mentions légales', '/fr/mentions-legales'],
      ['Remboursements', '/fr/remboursements'], ['Sécurité', '/fr/securite'], ['Accessibilité', '/fr/accessibilite'],
      ['Suppression des données', '/fr/suppression-donnees']
    ]
    : [
      ['All tools', '/en/tools'], ['Pricing', '/en/pricing'], ['Help center', '/en/help'], ['FAQ', '/en/faq'],
      ['Contact', '/en/contact'], ['About', '/en/about'], ['Privacy', '/en/privacy'],
      ['Terms', '/en/terms'], ['Cookies', '/en/cookies'], ['Legal notice', '/en/legal'],
      ['Refunds', '/en/refunds'], ['Security', '/en/security'], ['Accessibility', '/en/accessibility'],
      ['Data deletion', '/en/data-deletion']
    ];

  return (
    <footer className="footer">
      <div>
        <strong>PDFly Smart Flow</strong>
        <p>{t.footerText}</p>
      </div>
      <nav>
        {links.map(([label, url]) => <a key={url} href={url}>{label}</a>)}
      </nav>
    </footer>
  );
}

function toolUrl(lang: Lang, slug: string) {
  return lang === 'fr' ? `/fr/outils/${slug}` : `/en/tools/${slug}`;
}

function formatSize(size: number) {
  if (size < 1024 * 1024) return `${Math.round(size / 1024)} KB`;
  return `${(size / 1024 / 1024).toFixed(1)} MB`;
}
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Space+Grotesk:wght@600;700&display=swap');

:root {
  --primary: #4054d6;
  --primary-dark: #3043bd;
  --ink: #172033;
  --muted: #667085;
  --line: #dfe3eb;
  --surface: #ffffff;
  --page: #f6f7fa;
  --soft: #eef1ff;
  --radius: 22px;
  --shadow: 0 24px 80px rgba(23, 32, 51, .10);
}

* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  font-family: Inter, system-ui, sans-serif;
  color: var(--ink);
  background:
    radial-gradient(circle at top left, rgba(64,84,214,.14), transparent 34rem),
    var(--page);
}
a { color: inherit; text-decoration: none; }
button, input { font: inherit; }
button { cursor: pointer; }

.announce {
  padding: 9px 20px;
  color: white;
  background: var(--ink);
  text-align: center;
  font-size: 13px;
}

.navShell {
  position: sticky;
  top: 0;
  z-index: 20;
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 76px;
  padding: 0 clamp(18px, 5vw, 70px);
  background: rgba(255,255,255,.9);
  border-bottom: 1px solid var(--line);
  backdrop-filter: blur(16px);
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  font-family: "Space Grotesk", Inter, sans-serif;
  font-size: 24px;
  font-weight: 700;
  letter-spacing: -.04em;
}

.brandIcon {
  display: grid;
  width: 46px;
  height: 46px;
  place-items: center;
  color: white;
  background: linear-gradient(135deg, var(--primary), var(--primary-dark));
  border-radius: 14px;
  font-size: 15px;
  box-shadow: 0 16px 34px rgba(64,84,214,.28);
}

.navLinks {
  display: flex;
  align-items: center;
  gap: 24px;
  color: #475467;
  font-size: 14px;
  font-weight: 650;
}

.navLinks a:hover,
.mega summary:hover { color: var(--primary); }

.navCta,
.button.primary {
  color: white;
  background: var(--primary);
  border-color: var(--primary);
  box-shadow: 0 14px 34px rgba(64,84,214,.24);
}

.navCta {
  padding: 11px 16px;
  border-radius: 12px;
}

.langSwitch {
  display: inline-flex;
  padding: 4px;
  background: #eef1f7;
  border-radius: 999px;
}

.langSwitch button {
  border: 0;
  padding: 7px 9px;
  color: var(--muted);
  background: transparent;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 800;
}

.langSwitch .active {
  color: white;
  background: var(--ink);
}

.mega { position: relative; }
.mega summary { list-style: none; cursor: pointer; }
.megaPanel {
  position: absolute;
  top: 32px;
  right: 0;
  display: grid;
  gap: 10px;
  min-width: 220px;
  padding: 16px;
  background: white;
  border: 1px solid var(--line);
  border-radius: 18px;
  box-shadow: var(--shadow);
}

.mobileMenu { display: none; }

.hero {
  display: grid;
  grid-template-columns: minmax(0, 1.05fr) minmax(340px, .95fr);
  gap: 48px;
  align-items: center;
  max-width: 1220px;
  margin: 0 auto;
  padding: clamp(56px, 8vw, 110px) 20px 60px;
}

.eyebrow {
  margin: 0 0 13px;
  color: var(--primary);
  font-size: 12px;
  font-weight: 800;
  letter-spacing: .14em;
  text-transform: uppercase;
}

h1, h2, h3 {
  font-family: "Space Grotesk", Inter, sans-serif;
  letter-spacing: -.045em;
}

h1 {
  max-width: 760px;
  margin: 0;
  font-size: clamp(42px, 7vw, 82px);
  line-height: .92;
}

h2 {
  margin: 0;
  font-size: clamp(30px, 4vw, 52px);
  line-height: 1;
}

h3 { margin: 0; font-size: 22px; }

.heroCopy > p:not(.eyebrow) {
  max-width: 660px;
  color: var(--muted);
  font-size: 19px;
  line-height: 1.7;
}

.heroActions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 28px;
}

.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 50px;
  padding: 13px 19px;
  border: 1px solid var(--line);
  border-radius: 14px;
  font-weight: 750;
}

.button.ghost {
  background: white;
}

.proof {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 28px;
}

.proof span {
  padding: 8px 12px;
  background: white;
  border: 1px solid var(--line);
  border-radius: 999px;
  color: var(--muted);
  font-size: 13px;
  font-weight: 700;
}

.flowDemo {
  position: relative;
  min-height: 440px;
  padding: 30px;
  background: linear-gradient(145deg, #ffffff, #eef1ff);
  border: 1px solid var(--line);
  border-radius: 34px;
  box-shadow: var(--shadow);
  overflow: hidden;
}

.fileCard,
.processor {
  position: absolute;
  padding: 18px 22px;
  background: white;
  border: 1px solid var(--line);
  border-radius: 20px;
  box-shadow: 0 16px 50px rgba(23,32,51,.1);
  font-weight: 800;
}

.fileCard::before {
  content: "";
  display: block;
  width: 42px;
  height: 54px;
  margin-bottom: 12px;
  background: linear-gradient(135deg, var(--primary), var(--primary-dark));
  border-radius: 9px;
}

.fileCard.a { top: 44px; left: 42px; transform: rotate(-7deg); }
.fileCard.b { bottom: 54px; left: 66px; transform: rotate(5deg); }
.fileCard.c { right: 50px; bottom: 80px; transform: rotate(-3deg); }

.processor {
  top: 150px;
  right: 74px;
  color: white;
  background: var(--ink);
  border: 0;
}

.section,
.toolPage {
  max-width: 1220px;
  margin: 0 auto;
  padding: 70px 20px;
}

.sectionHead {
  display: flex;
  align-items: end;
  justify-content: space-between;
  gap: 24px;
  margin-bottom: 32px;
}

.sectionHead input,
.option {
  width: min(100%, 340px);
  min-height: 48px;
  padding: 0 15px;
  border: 1px solid var(--line);
  border-radius: 14px;
  outline: none;
}

.sectionHead input:focus,
.option:focus {
  border-color: var(--primary);
  box-shadow: 0 0 0 4px rgba(64,84,214,.12);
}

.toolGroup { margin-top: 38px; }
.toolGroup h3 { margin-bottom: 16px; }

.toolsGrid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
}

.toolCard,
.cards article,
.toolWorkspace,
.how {
  background: white;
  border: 1px solid var(--line);
  border-radius: var(--radius);
  box-shadow: 0 10px 34px rgba(23,32,51,.045);
}

.toolCard {
  position: relative;
  display: grid;
  gap: 10px;
  min-height: 186px;
  padding: 22px;
  transition: transform .2s, border-color .2s, box-shadow .2s;
}

.toolCard:hover {
  transform: translateY(-4px);
  border-color: rgba(64,84,214,.5);
  box-shadow: var(--shadow);
}

.toolGlyph {
  display: grid;
  width: 48px;
  height: 48px;
  place-items: center;
  color: white;
  background: var(--primary);
  border-radius: 16px;
  font-weight: 900;
}

.toolCard small {
  color: var(--muted);
  line-height: 1.55;
}

.toolCard em {
  position: absolute;
  top: 18px;
  right: 18px;
  padding: 5px 9px;
  color: var(--primary-dark);
  background: var(--soft);
  border-radius: 999px;
  font-style: normal;
  font-size: 12px;
  font-weight: 800;
}

.split {
  display: grid;
  grid-template-columns: .9fr 1.1fr;
  gap: 34px;
}

.cards {
  display: grid;
  gap: 14px;
}

.cards article { padding: 22px; }
.cards p { color: var(--muted); }

.back {
  display: inline-flex;
  margin-bottom: 24px;
  color: var(--primary);
  font-weight: 800;
}

.toolHero {
  max-width: 760px;
}

.toolHero p {
  color: var(--muted);
  font-size: 18px;
  line-height: 1.7;
}

.privacy {
  padding: 14px 16px;
  background: var(--soft);
  border-radius: 16px;
  color: var(--ink) !important;
  font-size: 14px !important;
  font-weight: 700;
}

.toolWorkspace {
  display: grid;
  gap: 16px;
  max-width: 760px;
  margin-top: 30px;
  padding: 24px;
}

.dropzone {
  display: grid;
  place-items: center;
  min-height: 220px;
  padding: 24px;
  border: 2px dashed #cbd3e6;
  border-radius: 22px;
  background: #fbfcff;
  text-align: center;
  cursor: pointer;
}

.dropzone input { display: none; }
.dropzone strong { font-size: 19px; }
.dropzone span { color: var(--muted); }

.fileList {
  display: grid;
  gap: 8px;
}

.fileList span,
.status {
  padding: 10px 12px;
  background: var(--page);
  border-radius: 12px;
  color: var(--muted);
}

.how {
  max-width: 760px;
  margin-top: 24px;
  padding: 24px;
}

.pageText {
  max-width: 820px;
  min-height: 52vh;
}

.pageText p {
  color: var(--muted);
  font-size: 18px;
  line-height: 1.7;
}

.footer {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 32px;
  padding: 44px clamp(20px, 5vw, 70px);
  background: var(--ink);
  color: white;
}

.footer p {
  max-width: 420px;
  color: #c9d0dc;
}

.footer nav {
  display: flex;
  flex-wrap: wrap;
  gap: 12px 18px;
  justify-content: flex-end;
}

.footer a {
  color: #e5e9f2;
  font-size: 14px;
}

.cookie {
  position: fixed;
  right: 18px;
  bottom: 18px;
  z-index: 30;
  width: min(420px, calc(100vw - 36px));
  padding: 20px;
  background: white;
  border: 1px solid var(--line);
  border-radius: 22px;
  box-shadow: var(--shadow);
}

.cookie h2 {
  font-size: 22px;
}

.cookie p {
  color: var(--muted);
}

.cookie div {
  display: flex;
  gap: 10px;
}

.cookie button {
  flex: 1;
  min-height: 44px;
  border: 1px solid var(--line);
  border-radius: 12px;
  background: white;
  font-weight: 800;
}

.cookie .primary {
  color: white;
  background: var(--primary);
  border-color: var(--primary);
}

@media (max-width: 920px) {
  .mobileMenu {
    display: grid;
    gap: 4px;
    width: 46px;
    height: 46px;
    place-content: center;
    background: white;
    border: 1px solid var(--line);
    border-radius: 14px;
  }

  .mobileMenu span {
    width: 20px;
    height: 2px;
    background: var(--ink);
  }

  .navLinks {
    position: absolute;
    top: 76px;
    left: 0;
    right: 0;
    display: none;
    flex-direction: column;
    align-items: stretch;
    gap: 0;
    padding: 18px;
    background: white;
    border-bottom: 1px solid var(--line);
  }

  .navLinks.open { display: flex; }
  .navLinks a, .mega summary { padding: 13px 4px; }
  .megaPanel { position: static; box-shadow: none; margin-top: 6px; }

  .hero,
  .split,
  .footer {
    grid-template-columns: 1fr;
  }

  .flowDemo { min-height: 360px; }
  .toolsGrid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .footer nav { justify-content: flex-start; }
}

@media (max-width: 560px) {
  .announce { font-size: 12px; }
  h1 { font-size: 43px; }
  .hero { padding-top: 44px; }
  .toolsGrid { grid-template-columns: 1fr; }
  .sectionHead { align-items: stretch; flex-direction: column; }
  .fileCard.c { right: 24px; }
  .processor { right: 34px; }
}
npm install
npm run dev
http://localhost:5173
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="https://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://pdflysmartflow.com/</loc>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://pdflysmartflow.com/fr/outils</loc>
    <changefreq>weekly</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://pdflysmartflow.com/en/tools</loc>
    <changefreq>weekly</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://pdflysmartflow.com/fr/outils/merge-pdf</loc>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://pdflysmartflow.com/fr/outils/split-pdf</loc>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://pdflysmartflow.com/fr/outils/compress-pdf</loc>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://pdflysmartflow.com/fr/outils/watermark-pdf</loc>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://pdflysmartflow.com/fr/outils/sign-pdf</loc>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://pdflysmartflow.com/fr/tarifs</loc>
    <changefreq>monthly</changefreq>
    <priority>0.6</priority>
  </url>
  <url>
    <loc>https://pdflysmartflow.com/en/pricing</loc>
    <changefreq>monthly</changefreq>
    <priority>0.6</priority>
  </url>
  <url>
    <loc>https://pdflysmartflow.com/fr/confidentialite</loc>
    <changefreq>yearly</changefreq>
    <priority>0.5</priority>
  </url>
  <url>
    <loc>https://pdflysmartflow.com/en/privacy</loc>
    <changefreq>yearly</changefreq>
    <priority>0.5</priority>
  </url>
</urlset>

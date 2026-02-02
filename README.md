# Liquidazione Gratuito Patrocinio – Tribunale di Brindisi (Sezione Penale)

Progetto Next.js + Tailwind pronto per Vercel (config coerente CJS, nessun conflitto ESM).

## Avvio locale
```bash
npm i
npm run dev
```

## Deploy Vercel
- Importa il repo su Vercel
- Framework: Next.js (automatico)
- Build: `npm run build`

## Template DOCX
`public/template-liquidazione.docx` contiene il template con placeholder `{{...}}`.
La mappatura dei campi è in `app/page.tsx` -> `templateData`.

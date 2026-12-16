# Site Casal Neuro

Site institucional do Casal Neuro (Dra. Carolina e Dr. Daniel Paranhos), feito em [Astro](https://astro.build) pela GB Branding.

## Editar conteúdo

Textos e listas que mudam com frequência ficam em `src/data/`:

| Arquivo | O que guarda |
|---|---|
| `site.json` | WhatsApp, e-mail institucional, redes, assinatura |
| `medicos.json` | Minicurrículos, CRM/RQE, fotos e áreas de atuação |
| `projetos.json` | Cartões de projeto (PINE, DESENVOLVER, Podcast, Palestras) |
| `eventos.json` | "Onde estivemos" (nome, cidade, ano) |
| `temas.json` | Temas de palestra |

Itens pendentes estão marcados com `TODO(casal):` no código e aparecem no site com contorno tracejado.

## Rodar localmente

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # gera dist/
```

## Publicação

O projeto `casal-neuro` na Vercel está ligado a este repositório: cada push na branch `main` publica em https://casal-neuro.vercel.app. O site tem `noindex` até o lançamento (ver `src/layouts/Base.astro`).

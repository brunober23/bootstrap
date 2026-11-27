# UiLook — site

Site estático da UiLook (UX Designer sob demanda): HTML, CSS e JavaScript puros, sem etapa de build.

- `index.html` — página única
- `css/style.css` — estilos (design system UiLook)
- `js/main.js` — interações, animações e formulários (abrem o WhatsApp)
- `js/hero3d.js` — hero 3D em three.js (carregado do jsDelivr)
- `assets/` — imagens e a biblioteca Lenis (rolagem suave)
- `docs/` — conteúdo original, critérios de qualidade, design system e histórico do ciclo de design

## Rodar localmente

```bash
npx serve .
```

## Deploy

Na Vercel, importe o repositório com o preset **Other**, sem comando de build e com a raiz como diretório de saída.

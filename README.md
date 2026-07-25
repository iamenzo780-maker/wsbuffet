# WS Buffet e Eventos — Site Institucional

Site premium em **HTML + CSS + JavaScript puro**, sem frameworks.
Pronto para hospedagem em **Vercel, Netlify, Hostinger** ou qualquer servidor estático.

## Estrutura

```
ws-buffet/
├── index.html          → estrutura e conteúdo do site
├── style.css           → design system, layout, animações e responsividade
├── script.js           → navbar, reveal, contadores, carrossel, lightbox
├── robots.txt          → SEO — instruções para crawlers
├── sitemap.xml         → SEO — mapa do site
├── README.md           → este arquivo
└── assets/
    ├── images/         → fotos do hero, galeria e favicon
    ├── icons/          → ícones extras (opcional)
    └── fonts/          → fontes locais (opcional — usamos Google Fonts)
```

## Como editar

### Textos
Abra `index.html` e altere diretamente o conteúdo entre as tags. Cada seção está
comentada (`<!-- HERO -->`, `<!-- SOBRE -->`, etc.) para facilitar a localização.

### Telefone e WhatsApp
Todos os botões de WhatsApp usam o número **(11) 97715-7428**.
Para trocar, faça um "buscar e substituir" no `index.html` por `5511977157428`
e por `(11) 97715-7428`.

### Endereço
Localizado no `<footer>` e no bloco `application/ld+json` (Schema.org) no `<head>`.

### Imagens (galeria + hero)
Substitua os arquivos dentro de `assets/images/` mantendo os nomes:

- `hero.jpg` — imagem grande do topo
- `gallery-1.jpg` até `gallery-6.jpg` — imagens da galeria
- `favicon.png` — ícone do site (32×32 ou 512×512)

Ou altere os caminhos dentro de `index.html` (procure por `assets/images/`).

**Dica:** use imagens em `.webp` ou `.jpg` otimizadas (máx. 300 KB cada) para performance.

### Cores e tipografia
Todas as variáveis de design vivem no topo de `style.css`, dentro de `:root`:

```css
--gold:      #c9a24c;   /* dourado principal */
--off-white: #faf7f2;   /* fundo */
--black:     #0d0d0d;   /* preto elegante */
```

Altere os valores ali para redesenhar o site inteiro em segundos.

### Depoimentos
Edite os `<article class="testimonial">` dentro da seção `#depoimentos` no `index.html`.

### Serviços / FAQ / Timeline
Duplique ou remova os cards/itens correspondentes no HTML. Nada mais precisa ser feito.

## SEO

- Meta description, keywords, Open Graph e Twitter Card já configurados.
- Schema.org **FoodEstablishment** com endereço, telefone e nota.
- `robots.txt` liberado para todos os crawlers.
- `sitemap.xml` pronto (atualize a URL quando publicar o domínio final).
- Canonical relativo — atualize para o domínio final após publicação.

## Deploy

### Vercel
1. Faça login em [vercel.com](https://vercel.com).
2. Arraste a pasta do projeto para o dashboard.
3. Pronto. Nenhuma configuração adicional.

### Netlify
1. [netlify.com](https://app.netlify.com/drop) — arraste a pasta.
2. Domínio gerado automaticamente.

### Hostinger / cPanel
1. Compacte a pasta em `.zip`.
2. Envie para `public_html/` pelo Gerenciador de Arquivos.
3. Descompacte.

## Performance / Lighthouse

- Imagens com `loading="lazy"` (exceto o hero, com `fetchpriority="high"`).
- Fontes com `preconnect` e `display=swap`.
- CSS/JS enxutos, sem dependências externas.
- HTML semântico + ARIA labels — pronto para acessibilidade.

## Licença

Uso exclusivo da **WS Buffet e Eventos**. Todos os direitos reservados.

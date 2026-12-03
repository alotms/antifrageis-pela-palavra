# Landing page: Antifrágeis pela Palavra

Site estático (só HTML, CSS e imagens). Não precisa de build.

## 1. Colocar o link do checkout
Abra `index.html`, procure a linha:

    const CHECKOUT = "";

e cole o link da Hotmart entre as aspas, por exemplo:

    const CHECKOUT = "https://pay.hotmart.com/A12345678B";

Todos os botões da página passam a levar direto ao checkout. Os parâmetros do anúncio
(utm_source, utm_campaign, src etc.) são repassados para a Hotmart automaticamente.

## 2. Publicar na Vercel
- Opção rápida: em vercel.com > Add New > Project, arraste a pasta `landing` inteira.
- Ou pelo terminal, dentro da pasta `landing`: `npx vercel --prod`.
- Framework preset: "Other". Sem comando de build. Diretório de saída: a própria pasta.

## 3. Depois de publicar
- Troque `og:image` no `<head>` pelo endereço completo, por exemplo
  `https://seu-dominio.vercel.app/img/capa-livro.png`. Assim a prévia aparece certinho no WhatsApp e no Facebook.
- Foto do autor: salve sua foto como `img/autor.jpg` e, em `estilo.css`, troque em `.autor .monograma`
  `url("img/ipe-quadrado.svg")` por `url("img/autor.jpg")`.

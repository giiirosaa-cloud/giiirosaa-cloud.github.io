# Gisele Rosa · Brand & Product Designer

Portfólio estático (HTML, CSS e JS, sem build), bilíngue:
- Inglês na raiz: `/`
- Português em `/pt/`

## Como subir no GitHub Pages (passo a passo)

1. Entre em github.com com a sua conta e clique em **New repository** (o botão verde "New" ou o "+" no canto de cima).
2. Em **Repository name**, escreva exatamente `giselerosadesign.github.io`.
   Se usar outro nome de conta, o padrão é `SEUUSUARIO.github.io`. Nesse caso, troque `giselerosadesign.github.io` pelo endereço novo no `sitemap.xml`, no `robots.txt` e na linha `BASE` dos arquivos `.html` (é só usar o localizar e substituir).
3. Deixe o repositório como **Public** e clique em **Create repository**.
4. Na página do repositório vazio, clique em **uploading an existing file**.
5. Descompacte o zip no seu computador, abra a pasta e **arraste todo o conteúdo dela** (não a pasta em si) para a área de upload: `index.html`, `pt`, `work`, `assets`, `404.html`, `robots.txt`, `sitemap.xml`, `og.jpg`, `favicon.png`, `apple-touch-icon.png` e `.nojekyll`.
   - O `.nojekyll` começa com ponto e fica escondido no Mac. Para ver, aperte **Cmd + Shift + .** no Finder.
6. Clique em **Commit changes**.
7. Vá em **Settings → Pages**. Em **Source**, escolha **Deploy from a branch**, branch **main** e pasta **/ (root)**, depois **Save**.
8. Espere de 1 a 3 minutos e abra **https://giselerosadesign.github.io**.

### Para atualizar depois
Entre no repositório, clique em **Add file → Upload files**, arraste só os arquivos que mudaram (mantendo as mesmas pastas) e clique em **Commit changes**.

## Depois de subir (SEO)
1. Abra o Google Search Console (search.google.com/search-console), adicione `https://giselerosadesign.github.io/` como propriedade de **Prefixo do URL** e verifique pelo arquivo HTML que ele oferece (é só subir esse arquivo no repositório).
2. Em **Sitemaps**, envie `sitemap.xml`.
3. Coloque o link do site no LinkedIn, no Instagram e nos perfis das plataformas de freela: os links de volta ajudam no ranqueamento.

## O que já está pronto
- **SEO:** título e descrição por página nas duas línguas, palavras-chave, canonical, hreflang EN/PT, Open Graph com imagem para compartilhar (`og.jpg`), dados estruturados (Person) na home, sitemap e robots.
- **Segurança:** Content Security Policy (só carrega arquivos do próprio site e as fontes do Google), links externos com `noopener noreferrer`, política de referrer e nenhum formulário ou script de terceiros.
- **Celular:** testado em 390px, sem rolagem lateral.
- **Acessibilidade:** link para pular para o conteúdo, textos alternativos e animações desligadas para quem pede menos movimento.

## Estrutura
- `index.html` e `pt/index.html`: home
- `work/*.html` e `pt/work/*.html`: um case por página
- `assets/css/site.css`: estilos
- `assets/js/site.js`: animação de entrada e ano do rodapé
- `assets/img/`: imagens (thumbs, cases, logos)

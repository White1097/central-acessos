# Central de Acessos SAD

Projeto unificado com três áreas: Central de Certidões, Links Importantes e Modelos/Checklists.

Para publicar no GitHub Pages, envie todo o conteúdo desta pasta para a raiz do repositório e habilite Pages na branch `main`.

## Visual do site

- Todo o visual fica em `style.css`, sem frameworks nem serviços externos. O sumário no topo do arquivo lista as seções.
- Fonte: Fira Sans, hospedada em `fonts/` (licença em `fonts/OFL.txt`). Ícone da aba do navegador: `favicon.svg`.
- Ícones de linha (Lucide), usados assim: `<span class="ico i-download" aria-hidden="true"></span>`.
  Disponíveis: `i-arrow-left`, `i-arrow-right`, `i-arrow-up-right`, `i-badge-check`, `i-book-marked`, `i-book-open`, `i-book-open-text`, `i-building`, `i-building-2`, `i-chart-column`, `i-clipboard-check`, `i-clipboard-list`, `i-download`, `i-external-link`, `i-file-pen`, `i-file-search`, `i-file-stack`, `i-file-text`, `i-folder-open`, `i-house`, `i-landmark`, `i-library`, `i-link`, `i-list-checks`, `i-map-pin`, `i-menu`, `i-newspaper`, `i-piggy-bank`, `i-receipt`, `i-scale`, `i-shield-check`, `i-x`.
- As animações respeitam a opção do sistema "reduzir movimento". O menu do celular usa o recurso nativo `popover` do navegador, sem JavaScript.

### Incluir um novo modelo ou checklist

Em `modelos.html`, copie um bloco `<article class="download-row">` e troque o título (`<h3>`), o caminho no `href` e o formato do arquivo:
`file-icon--docx` com `DOCX`, `file-icon--doc` com `DOC` ou `file-icon--pdf` com `PDF`.

### Incluir um novo serviço ou documento nas demais páginas

Copie um bloco `<article class="service-card">` e altere o ícone, o órgão (`category-pill`), o título, a descrição e o link do botão.

As contagens exibidas (por exemplo, "16 acessos" ou "12 arquivos") são texto fixo: ao incluir ou remover itens, atualize-as na página e no cartão correspondente da página inicial.

# Agência Criativa Web

Site institucional fictício — exercício de HTML5 e CSS3, sem frameworks, JavaScript ou backend.

## Executar
Abra `index.html` no navegador. Se preferir, use a extensão Live Server do VS Code.

## Estrutura
- `index.html`: HTML semântico, navegação, seções, formulário e imagem responsiva.
- `estilos.css`: variáveis, Flexbox, CSS Grid, unidades relativas e media queries.
- `imagens/`: três resoluções WebP de uma imagem original do estúdio.

## Responsividade
- Desktop: serviços em três colunas.
- Tablet (até 64rem): duas colunas de serviços e menu reorganizado.
- Celular (até 34rem): uma coluna de serviços.
- O banner, depoimentos e contato passam para uma coluna até 48rem.

O formulário valida campos obrigatórios e formato de e-mail no navegador. Ao enviar, mostra uma confirmação demonstrativa usando CSS :target. Os campos não têm atributo name porque não devem transmitir os dados digitados. Os contatos e depoimentos são fictícios.

## Refatoração BEM
Classes organizadas por bloco, elemento e modificador. Seletores de componentes substituídos por classes diretas; regras compartilhadas de cards e grids agrupadas. IDs preservados para navegação, acessibilidade e confirmação do formulário. Breakpoints originais mantidos.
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

## Publicar no GitHub
1. Crie um repositório público vazio chamado `agencia-criativa-web`.
2. Abra o terminal na pasta do projeto e execute:
```sh
git init
git add .
git commit -m "Cria site institucional responsivo"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/agencia-criativa-web.git
git push -u origin main
```
3. Entregue a URL do repositório público. Opcionalmente, em Settings > Pages, selecione Deploy from a branch, main e / (root) para hospedar o site.

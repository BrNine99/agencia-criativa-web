# Agência Criativa Web

Projeto desenvolvido durante o curso de desenvolvimento Full Stack. O objetivo é criar um site responsivo para uma agência fictícia e aplicar os conhecimentos adquiridos ao longo dos módulos.

Nesta etapa, reorganizei os estilos do projeto utilizando SASS, mantendo a metodologia BEM e o layout anterior.

## Tecnologias utilizadas

- HTML5
- CSS3
- SASS (SCSS)
- Node.js e npm
- Git e GitHub

## O que foi desenvolvido

- Organização do CSS em arquivos parciais (partials).
- Utilização de variáveis para cores, fontes e espaçamentos.
- Criação de mixins reutilizáveis.
- Utilização de operadores matemáticos.
- Aninhamento de seletores com SASS.
- Padronização das classes com a metodologia BEM.
- Manutenção do layout responsivo.

## Estrutura do projeto

```text
agencia-criativa-web/
├── css/
│   └── estilos.css
├── scss/
│   ├── _base.scss
│   ├── _variaveis.scss
│   ├── _mixins.scss
│   ├── _layout.scss
│   ├── _componentes.scss
│   └── estilos.scss
├── imagens/
├── index.html
├── package.json
├── .gitignore
└── README.md
```

## Como executar o projeto

É necessário ter o Node.js instalado.

Instale as dependências:

```bash
npm install
```

Compile os arquivos SCSS:

```bash
npm run build
```

Para compilar automaticamente durante o desenvolvimento:

```bash
npm run watch
```

Após a compilação, abra o arquivo `index.html` no navegador ou utilize a extensão Live Server do VS Code.

## Aprendizados

Durante o desenvolvimento deste exercício, aprendi a organizar os estilos de um projeto utilizando SASS, dividir o código em arquivos menores e reutilizar estilos através de variáveis e mixins.

Também pratiquei a metodologia BEM, buscando manter o código mais organizado, padronizado e fácil de dar manutenção.

## Sobre o projeto

Este projeto foi desenvolvido para fins acadêmicos. A agência é fictícia e o formulário de contato é apenas demonstrativo.

---

Desenvolvido por Rafael Junior.
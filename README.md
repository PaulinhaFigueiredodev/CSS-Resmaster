# CSS Resmaster

Repositório criado para armazenar os exercícios, exemplos e anotações dos meus estudos sobre **organização, arquitetura e boas práticas com CSS**.

## Sobre o projeto

O projeto reúne exemplos práticos sobre como escrever e organizar estilos de forma mais clara, reutilizável e fácil de manter.

Além dos fundamentos do CSS, o conteúdo apresenta metodologias e padrões utilizados para estruturar projetos front-end.

## Conteúdos estudados

O repositório está organizado por aulas, abordando os seguintes conteúdos:

1. A importância da organização do CSS;
2. Como funciona a cascata;
3. Criação de um guia de estilo para o código;
4. Filosofia Unix aplicada ao CSS;
5. Semântica;
6. Pré-processadores;
7. SMACSS;
8. BEM;
9. ITCSS;
10. Atomic Design.

## Tecnologias utilizadas

* HTML5
* CSS3
* Stylus
* JavaScript
* Git
* GitHub

## Estrutura do repositório

```text
CSS-Resmaster/
├── organizacao-de-CSS-REMASTER/
│   └── aulas/
│       ├── 01-a-importancia-da-organizacao/
│       ├── 02-como-funciona-a-cascata/
│       ├── 03-code-style-guide/
│       ├── 04-filosofia-do-unix-aplicada-ao-css/
│       ├── 05-semantica/
│       ├── 06-pre-processadores/
│       ├── 07-smacss/
│       ├── 08-bem/
│       ├── 09-itcss/
│       └── 10-atomic-design/
└── README.md
```

Cada pasta representa uma aula ou um conceito estudado e pode conter arquivos HTML, CSS, Stylus, JavaScript e outros recursos utilizados nos exercícios.

## Como executar os exemplos

Clone o repositório:

```bash
git clone https://github.com/PaulinhaFigueiredodev/CSS-Resmaster.git
```

Entre na pasta do projeto:

```bash
cd CSS-Resmaster
```

Abra a pasta no Visual Studio Code:

```bash
code .
```

Depois, acesse a pasta da aula desejada e abra o arquivo `index.html` diretamente no navegador.

Também é possível utilizar uma extensão como **Live Server** para executar os exemplos em um servidor local.

## Metodologias estudadas

### SMACSS

Metodologia utilizada para dividir os estilos em categorias, facilitando a organização e a manutenção do CSS.

### BEM

Padrão de nomenclatura baseado em:

* **Block:** bloco independente;
* **Element:** parte de um bloco;
* **Modifier:** variação de um bloco ou elemento.

Exemplo:

```css
.card {
}

.card__title {
}

.card--featured {
}
```

### ITCSS

Arquitetura que organiza os estilos em camadas, controlando a especificidade e evitando conflitos entre seletores.

### Atomic Design

Metodologia que divide as interfaces em componentes menores:

* átomos;
* moléculas;
* organismos;
* templates;
* páginas.

## Objetivo

O objetivo deste repositório é praticar formas mais organizadas de escrever CSS, compreender diferentes metodologias de arquitetura e acompanhar minha evolução nos estudos de desenvolvimento front-end.

## Status

Projeto de estudos em desenvolvimento.

Novos exercícios e anotações podem ser adicionados conforme o avanço das aulas.

## Contribuição

Sugestões e melhorias são bem-vindas.

Para contribuir:

1. Faça um fork do repositório;
2. Crie uma branch para sua alteração;
3. Faça as modificações;
4. Crie um commit;
5. Envie a branch para o GitHub;
6. Abra um Pull Request.

Exemplo:

```bash
git checkout -b docs/atualiza-readme
git commit -m "docs: atualiza readme"
git push origin docs/atualiza-readme
```

## Autora

Desenvolvido por **Paula Figueiredo** como parte dos seus estudos de desenvolvimento front-end.

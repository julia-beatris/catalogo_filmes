# 🎬 Catálogo de Filmes Indicados ao Oscar 2026

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Metodologia BEM](https://img.shields.io/badge/CSS-BEM-000000?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=for-the-badge)

## 1. Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em Desenvolvimento de Sistemas, em conjunto com o meu professor, com o objetivo de consolidar fundamentos essenciais do front-end. Ao construir este **Catálogo de Filmes Indicados ao Oscar 2026**, foquei na estruturação semântica de dados complexos, na organização escalável de estilos com a metodologia BEM e na entrega de uma interface acessível e multimídia.

## 2. O que o Projeto Faz

A aplicação funciona como uma vitrine informativa e interativa que reúne fichas técnicas completas de grandes produções cinematográficas da temporada de 2026 (*Uma Batalha Após a Outra*, *Pecadores*, *O Agente Secreto* e uma seção especial de destaque para o lançamento *Vingadores: Doutor Destino*).

O conteúdo da página foi organizado em duas tabelas estruturadas que apresentam:
* **Identidade Visual:** Cartazes oficiais otimizados em formato `.webp`.
* **Informações Detalhadas:** Título, sinopse completa, elenco principal, data de lançamento e status de exibição nos cinemas e streamings.
* **Recursos Multimídia:** Trailers oficiais incorporados diretamente na página (`<iframe>`) e faixas de áudio (`<audio>`) com a narração de cada obra.
* **Responsividade em Tabelas:** Contêineres com rolagem horizontal (`overflow-x: auto`) para garantir a leitura integral dos dados em diferentes tamanhos de tela.

## 3. Tecnologias e Tomada de Decisão

Construí toda a aplicação utilizando tecnologias puras da web, sem recorrer a frameworks ou bibliotecas externas:

* **HTML5:** Para estruturar tabelas de dados complexos, incorporar vídeos e players de áudio nativos e configurar metadados de SEO.
* **CSS3 (Metodologia BEM + Modularização):** Utilizei `@import` para carregar o `reset.css` dentro do `global.css` e apliquei o padrão **BEM (Block, Element, Modifier)** — como `.catalogo`, `.catalogo__tabela` e `.catalogo--destaque` — para estilizar os componentes.

**Por que escolhi construir com base nativa?**
Para um desenvolvedor em formação, dominar a base nativa antes de adotar frameworks é fundamental. Construir do zero me permitiu ter controle absoluto sobre o box model, a cascata do CSS e a responsividade de tabelas extensas. Além disso, o uso da metodologia BEM evitou conflitos de especificidade e tornou o código previsível e fácil de manter, resultando em uma página leve e sem dependências externas.

## 4. Boas Práticas (HTML Semântico e Acessibilidade)

A qualidade estrutural e a inclusão digital foram pilares centrais no desenvolvimento deste código:

* **HTML Semântico:** Estruturei o layout com `<header>`, `<main>`, `<section>` e `<footer>`. Nas tabelas, utilizei `<caption>` para contextualizar o conteúdo, `<thead>` e `<tbody>` para separar cabeçalhos de dados, e o atributo `scope="col"` nas células `<th>` para associar cada coluna às suas respectivas informações.
* **Acessibilidade com `aria-label` e Atributos Descritivos:** Apliquei o atributo `aria-label` nas seções e nos controles de `<audio>` para que usuários de leitores de tela identifiquem facilmente a narração de cada filme. Complementei a acessibilidade adicionando textos alternativos (`alt`) em todos os cartazes e títulos descritivos (`title`) nos `<iframe>` dos trailers.

## 5. Como Executar Localmente

Para rodar este projeto no seu computador, siga o passo a passo abaixo:

### Pré-requisitos
Ter o **Git** e o editor **Visual Studio Code (VS Code)** instalados.

### Passo a passo
1. **Clone o repositório:**
   Abra o terminal e execute:
   ```bash
   git clone [https://github.com/julia-beatris/catalogo_filmes.git](https://github.com/julia-beatris/catalogo_filmes.git)
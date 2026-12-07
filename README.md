# 🎬 Catálogo de Filmes — Universo Marvel

![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

## 1. Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em desenvolvimento front-end, durante a minha formação em Desenvolvimento de Sistemas. Meu objetivo com esta aplicação foi transformar conceitos teóricos de estruturação web em uma interface funcional, organizada e acessível, consolidando a base necessária antes de avançar para bibliotecas e frameworks mais complexos.

---

## 2. O que o Projeto Faz

A aplicação consiste em uma página web de catálogo cinematográfico focada nos grandes lançamentos dos Vingadores (incluindo *Os Vingadores*, *Guerra Infinita*, *Ultimato* e o futuro lançamento *Doomsday*). 

O conteúdo está dividido em duas seções principais organizadas de forma tabular para facilitar a leitura e a comparação de dados:
* **Catálogo Principal:** Apresenta os filmes já lançados com cartaz oficial em formato `.webp`, trailer incorporado diretamente do YouTube, lista completa do elenco, sinopse, data de estreia, período em cartaz e um player de áudio nativo com a narração/transcrição da sinopse.
* **Último Lançamento:** Uma seção em destaque dedicada à próxima grande estreia da franquia, mantendo o mesmo padrão visual e informativo.

---

## 3. Tecnologias e Tomada de Decisão

* **HTML5**
* **CSS3**

**Por que construir com base nativa?**
Optei por desenvolver este projeto utilizando exclusivamente HTML5 e CSS3 puros — sem o uso de frameworks ou bibliotecas externas — por uma decisão estratégica de aprendizado e performance. Dominar os fundamentos da web me garante controle total sobre a estrutura do DOM, resulta em um código extremamente leve, com carregamento rápido e zero dependências de terceiros para manutenção.

---

## 4. Boas Práticas (HTML Semântico e Acessibilidade)

Para garantir que o código seja fácil de manter, bem indexado por mecanismos de busca (SEO) e inclusivo para diferentes perfis de usuários, apliquei as seguintes práticas:

* **HTML Semântico:** Substituí marcações genéricas por tags com significado claro, como `<header>`, `<main>`, `<section>`, `<table>`, `<caption>`, `<thead>`, `<tbody>` e `<th scope="col">`. Isso orienta os motores de busca sobre a hierarquia e a relação entre os dados das tabelas.
* **Acessibilidade e Leitores de Tela:** Utilizei descrições detalhadas no atributo `alt` das imagens dos cartazes, títulos descritivos (`title`) nos `<iframe>` dos trailers e players de áudio nativos (`<audio controls>`) para oferecer a audiodescrição das sinopses. 
  > *Nota de evolução:* Como próximo passo de refatoração, pretendo adicionar atributos `aria-label` específicos nas seções e nos controles de mídia para tornar a navegação por leitores de tela ainda mais fluida.

---

## 5. Como Executar Localmente

Você pode rodar este projeto na sua máquina em poucos passos:

1. **Clone o repositório:**
   Abra o terminal e execute o comando abaixo:
   ```bash
   git clone [https://github.com/rodrigogfilho-cloud/catalago_de_filmes.git](https://github.com/rodrigogfilho-cloud/catalago_de_filmes.git)
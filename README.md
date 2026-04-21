# Kenoji - Biblioteca de Emojis

Este é o repositório para a página de aterrissagem (landing page) do projeto "Kenoji", uma biblioteca de emojis online. A página foi construída com HTML5 e CSS3, focando em um design limpo e uma animação dinâmica para atrair os usuários.

## 🚀 Visão Geral

A página apresenta um layout de duas colunas:

1.  **Conteúdo Principal (Esquerda):** Contém o título, uma breve descrição do serviço e um formulário de busca para que os usuários possam encontrar os emojis que desejam.
2.  **Animação (Direita):** Uma área visualmente atraente com vários emojis flutuando de forma suave e assíncrona, criando um efeito dinâmico e moderno.

## ✨ Funcionalidades

-   **Layout Flexível:** O layout principal é construído com Flexbox, garantindo que os elementos se ajustem bem em diferentes tamanhos de tela.
-   **Animação com CSS Puro:** Os emojis flutuantes são animados usando `position: absolute` e `@keyframes`. Cada emoji tem uma duração e um atraso de animação diferentes para criar um movimento mais natural e menos repetitivo.
-   **Tipografia Moderna:** Utiliza a fonte "Montserrat" do Google Fonts para uma aparência limpa e profissional.
-   **Fundo em Gradiente:** Um fundo com gradiente radial suave (`radial-gradient`) que adiciona profundidade visual à página.

## 📂 Estrutura de Arquivos

```
d:/Curso WEB/Animacao/
├── 📂 images/
│   ├── logo.svg
│   ├── emoji-1.svg
│   ├── emoji-2.svg
│   ├── ... (e outros emojis)
├── 📂 style/
│   └── style.css
└── 📄 kenoji.html
```

## 🛠️ Como Executar

Como este é um projeto puramente front-end (HTML/CSS), não há necessidade de um servidor ou processo de compilação.

1.  Clone ou baixe este repositório.
2.  Abra o arquivo `kenoji.html` diretamente em seu navegador de preferência (Google Chrome, Firefox, etc.).

## 🎨 Customização

### Alterar a Animação

A animação de flutuação pode ser ajustada no arquivo `style/style.css`.

-   **Movimento:** Modifique a regra `@keyframes topleft` para alterar o destino da animação.
-   **Velocidade e Comportamento:** Altere as propriedades `animation` dentro das regras `.animation img:nth-child(n)` para ajustar a duração, o atraso e a direção de cada emoji individualmente.

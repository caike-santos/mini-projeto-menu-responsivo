# Menu Responsivo

Este é um projeto prático de um **Menu Responsivo** desenvolvido para a web. O objetivo principal é demonstrar a criação de uma interface de navegação que se adapta de forma dinâmica a diferentes tamanhos de tela (smartphones, tablets e desktops).

## 💻 Sobre o Projeto

O projeto consiste em uma página web simples com um menu de navegação responsivo. O comportamento do menu muda dependendo do dispositivo:
- **Em dispositivos móveis (telas menores):** O menu fica oculto para economizar espaço e pode ser acessado através de um botão com o ícone de "hambúrguer" (menu).
- **Em telas maiores (PCs e monitores):** O menu é exibido de forma expandida na parte superior da tela.

Além disso, o projeto conta com um script para monitorar o redimensionamento da janela do navegador, garantindo que o menu não desapareça acidentalmente ao alternar entre as resoluções.

## 🚀 Tecnologias Utilizadas

Este projeto foi construído utilizando as principais tecnologias do desenvolvimento web front-end:

- **HTML5**: Estruturação semântica do conteúdo da página, utilizando tags como `<header>`, `<menu>`, `<main>` e `<article>`.
- **CSS3**: Estilização do visual da página e layout. O projeto faz o uso de **Media Queries** para aplicar diferentes estilos com base no tamanho da tela. Os estilos são organizados em dois arquivos principais:
  - `style.css`: Estilos padrão e layout focado em dispositivos móveis (Mobile First).
  - `pc.css`: Estilos aplicados especificamente para telas maiores (desktops).
- **JavaScript (Vanilla)**: Manipulação do DOM (Document Object Model) para adicionar interatividade. É usado para:
  - Alternar a visibilidade do menu quando o ícone de hambúrguer é clicado (`onclick`).
  - Corrigir o estado do menu caso a janela seja redimensionada pelo usuário (`onresize`).
- **Google Fonts (Material Symbols)**: Importação de ícones vetoriais modernos, especificamente o ícone do menu.

## 📂 Estrutura de Arquivos

O projeto possui a seguinte estrutura de arquivos:

```text
📁 projeto-menu-responsivo/
├── 📄 index.html        # Estrutura principal da página e scripts
├── 📄 favicon.ico       # Ícone da aba do navegador
├── 📄 README.md         # Documentação do projeto
└── 📁 estilos/          # Pasta contendo as folhas de estilo
    ├── 📄 style.css     # Estilização geral e mobile
    └── 📄 pc.css        # Adaptações visuais para desktop
```

## ⚙️ Como Executar

O projeto não requer instalação de dependências, servidores locais ou processos de build. Para visualizá-lo:

1. Faça o clone deste repositório ou baixe os arquivos (ZIP).
2. Dê um duplo clique no arquivo `index.html` para abri-lo no seu navegador web padrão.
3. Para testar a responsividade, tente diminuir e aumentar a largura da janela do navegador ou utilize o modo de simulação de dispositivos móveis do DevTools (F12).

## 📝 Funcionalidades Principais

- **Menu Interativo**: Botão para abrir e fechar as opções de navegação no formato mobile.
- **Adaptação de Layout**: O menu assume um formato horizontal clássico quando há espaço suficiente na tela (≥ 768px).
- **Tratamento de Redimensionamento (Resizing)**: Se o usuário abrir/fechar o menu no mobile e depois maximizar a janela, o JavaScript age para garantir que o menu volte a ser exibido adequadamente, prevenindo falhas de interface.

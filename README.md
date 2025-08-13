# Plann.er - Planejador de Viagens (NLW Journey)

![Badge](https://img.shields.io/badge/Evento-NLW%20Journey-8257E5?style=for-the-badge)

O Plann.er é uma aplicação web de página única (SPA) desenvolvida durante a imersão **NLW Journey**, promovida pela **Rocketseat**. O objetivo do projeto é criar um planejador de viagens simples e funcional, onde o usuário pode cadastrar e organizar os compromissos de sua viagem de forma rápida e intuitiva.

## 🎨 Preview do Projeto
| Versão Mobile | Versão Desktop
| :---: | :---: |
| ![Preview Mobile](./imgs/preview-mobile.png) | ![Preview Desktop](./imgs/preview-desktop.png) |

## ✨ Funcionalidades Principais

### 1. Cadastro de Compromissos da Viagem
- **Formulário Intuitivo:** Adicione novos compromissos (como passeios, jantares ou reuniões) através de um formulário simples que solicita o nome da atividade, o dia e a hora.
- **Seletores de Data e Hora Dinâmicos:** As opções de dia são pré-definidas para o período da viagem e, junto com as horas, são geradas dinamicamente via JavaScript para facilitar a seleção.
- **Validação de Conflitos:** O sistema impede o cadastro de duas atividades no mesmo dia e horário, exibindo um alerta para o usuário e garantindo que não haja sobreposição de tarefas.

### 2. Organização dos Compromissos
- **Lista Clara e Cronológica:** Os compromissos são exibidos em uma lista organizada. Novos itens são adicionados no topo para fácil visualização.
- **Animação de Entrada:** Ao adicionar um novo compromisso, ele aparece na lista com uma suave animação de fade-in, melhorando a experiência visual.
- **Estado de "Sem Compromissos":** Caso nenhuma atividade tenha sido cadastrada ainda, uma mensagem amigável é exibida para guiar o usuário.

### 3. Interação com os Compromissos
- **Marcar como Concluído:** É possível marcar um compromisso como "concluído" simplesmente clicando sobre ele. O estado é atualizado instantaneamente na interface.
- **Feedback Visual Instantâneo:** A troca de estado (concluído/pendente) é refletida visualmente pela troca de ícones. Isso é feito de forma eficiente com a pseudo-classe `:has()` do CSS, minimizando a manipulação do DOM.

### 4. Design Responsivo
- **Mobile-First:** A aplicação foi projetada para funcionar perfeitamente em dispositivos móveis.
- **Layout Adaptativo para Desktop:** Em telas maiores (acima de 1024px), o layout se transforma em duas colunas, otimizando o espaço com o formulário à esquerda e a lista de atividades à direita.
- **Formato de Data Inteligente:** A exibição da data se adapta ao tamanho da tela: um formato curto em dispositivos móveis e um formato completo e descritivo em desktops.

## 🚀 Tecnologias Utilizadas

- **HTML5:** Estrutura semântica da página.
- **CSS3:** Estilização, layout responsivo (Flexbox e Grid), animações e interatividade com a pseudo-classe `:has()`.
- **JavaScript (Vanilla):** Manipulação do DOM, gerenciamento de estado das atividades (adição, conclusão, validação) e renderização dinâmica dos componentes.
- **Day.js:** Biblioteca leve para manipulação e formatação de datas, usada para exibir as informações de forma amigável e localizada em português.

## 🔧 Possíveis Melhorias Futuras

  Melhorias que poderiam ser implementadas para torná-lo ainda mais robusto:

- **1. Gerenciamento da Viagem (Local e Datas):**
  - **Alterar Localização:** Permitir que o usuário clique no campo "Florianópolis, SC" e edite o local da viagem.
  - **Datas Dinâmicas:** Substituir as datas fixas no código por um seletor de datas (datepicker), permitindo que o usuário defina o período de início e fim da sua viagem. As opções no seletor de dia seriam atualizadas com base nesse período.

- **2. Persistência de Dados:**
  - Atualmente, as atividades são perdidas ao recarregar a página. A implementação do `localStorage` do navegador permitiria salvar os compromissos, fazendo com que a lista persista entre as sessões.

- **3. Edição e Exclusão de Atividades:**
  - Adicionar botões (ícones) para cada atividade, permitindo que o usuário edite os detalhes (nome, dia, hora) ou exclua um compromisso da lista.

- **4. Agrupamento Visual por Dia:**
  - Para viagens mais longas com muitos compromissos, agrupar as atividades visualmente por dia (com títulos como "Dia 28", "Dia 29", etc.) melhoraria significativamente a legibilidade e a organização da lista.

# 📝 To-do List - ETEC

Projeto prático para treinar **DOM**, **eventos** e **manipulação de listas** com JavaScript.

Olá, pessoal! Neste projeto vamos trabalhar algo que vocês usam todos os dias: listas de tarefas. A ideia não é apenas “fazer funcionar”, mas entender a lógica por trás de cada clique, de cada elemento exibido na tela e de cada comportamento construído por meio do DOM.

Observe bem cada parte, porque tudo o que temos aqui aparece em sistemas reais: criação de elementos, validação de dados, atualização de contadores, remoção de itens e alteração dinâmica de estilos.

---

## 🎯 Objetivo do Projeto

O objetivo desta prática é reforçar:

- Manipulação da árvore DOM
- Criação e remoção de elementos com `createElement()` e `appendChild()`
- Uso de eventos, como `click`
- Estilização dinâmica com `classList.toggle()`
- Validação simples de formulário
- Contador de tarefas em tempo real
- Organização do código em funções

> Nada de frameworks e nada de atalhos. Aqui vocês controlam tudo diretamente, como deve ser aprendido na base.

---

## 🚀 Como Funciona o Projeto

### ✅ Adicionar Tarefa

O aluno digita uma tarefa e clica em **Enviar**. O JavaScript cria dinamicamente:

- um elemento `<li>`;
- o texto da tarefa;
- um botão de fechar.

Em seguida, todos esses elementos são adicionados dentro da lista `<ul>`. Cada nova tarefa também atualiza automaticamente o contador.

### ✏️ Riscar Tarefa

Ao clicar em um item, a classe `.riscar` é aplicada para sinalizar visualmente que a tarefa foi concluída.

Isso permite praticar a manipulação de classes pelo DOM, habilidade essencial no desenvolvimento web.

### 🗑️ Excluir Tarefa

O botão de fechar remove apenas o item específico da lista.

Nesta etapa, aprendemos a:

- remover elementos da árvore DOM;
- atualizar o contador corretamente;
- diferenciar o clique no `<li>` do clique no `<button>`.

### 🧹 Limpar Tudo

O botão de limpar reseta:

- o contador;
- a lista;
- o conteúdo visual.

Ideal para testar o comportamento completo da aplicação.

---

## 🧠 Conceitos Praticados

### 🌱 1. DOM na Prática

O navegador representa uma página como uma árvore de elementos. Criar, adicionar e remover elementos significa manipular essa estrutura.

### 🎛️ 2. Eventos

Cada ação do usuário dispara uma função. Esse mecanismo é a base da interação em sites e sistemas reais.

### 🎨 3. Classes e Estilos pelo JavaScript

Aplicar uma classe dinamicamente permite alterar a aparência de um elemento sem modificar diretamente o HTML.

### 🧩 4. Organização do Código

Separar as responsabilidades em funções, como `enviarTarefa()` e `limparTudo()`, deixa o código mais organizado, limpo e fácil de manter.

### 🛡️ 5. Validação

Antes de criar um item, verificamos se o campo está vazio. Isso evita erros e ajuda a compreender como sistemas reais lidam com entradas do usuário.

---

## 🗂️ Estrutura dos Arquivos

```text
lista-11/
├── index.html
├── style.css
└── script.js
```

- `index.html` contém a estrutura da página e o Bootstrap.
- `style.css` contém os estilos da aplicação, incluindo a classe `.riscar`.
- `script.js` controla toda a lógica da aplicação.

---

## 🧪 Resultado Final

Ao final, você terá um mini-sistema funcional que pode ser adaptado para diversos projetos.

Mais importante do que o resultado visual é compreender a lógica por trás de cada ação:

- como os elementos são criados;
- como os eventos são tratados;
- como o estado da aplicação é atualizado;
- como o DOM é alterado dinamicamente.

Esse é exatamente o tipo de base necessária para a programação profissional.

---

## 🌐 Video

Para visualizar o projeto funcionando diretamente no navegador, acesse:

### 👉 [Abrir o To-do List](https://www.youtube.com/watch?v=IqfFeASanxU&authuser=0)

Use o link para consultar o resultado final, comparar com o que vocês desenvolveram e entender como cada parte do código se conecta ao funcionamento real da aplicação.

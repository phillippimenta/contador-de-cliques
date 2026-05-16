# Contador de Cliques

Projeto desenvolvido utilizando React para implementar um contador de cliques simples.

## 📚 Sobre o Projeto

Este projeto consiste em uma aplicação React que possui um botão e um contador.  
Cada vez que o botão é clicado, o valor do contador é incrementado em 1.

O objetivo deste exercício é praticar conceitos fundamentais do React, como:

- Componentes funcionais
- Hook `useState`
- Manipulação de eventos
- Atualização de estado
- Renderização dinâmica

---

## 🎓 Informações do Curso

Este projeto faz parte do:

- **Projeto da Trilha 3**
- **Trilha React**
- **Fase 8**
- **Projeto de Certificação**
- Curso **DevStart**

---

## 🚀 Tecnologias Utilizadas

- React
- JavaScript
- HTML5
- CSS3

---

## 📂 Estrutura do Projeto

```bash
src/
├── App.js
├── Contador.jsx
└── index.js
```

---

## ⚙️ Como Executar o Projeto

### 1. Clonar o repositório

```bash
git clone <url-do-repositorio>
```

### 2. Acessar a pasta do projeto

```bash
cd contador-cliques
```

### 3. Instalar as dependências

```bash
npm install
```

### 4. Executar a aplicação

```bash
npm start
```

A aplicação será aberta no navegador no endereço:

```bash
http://localhost:3000
```

---

## 💻 Funcionalidades

- Exibir contador na tela
- Incrementar contador ao clicar no botão
- Atualização dinâmica da interface

---

## 📸 Exemplo da Aplicação

```txt
Contador: 0

[ Clique aqui ]
```

Após clicar:

```txt
Contador: 1
```

---

## 📖 Conceitos Praticados

### useState

Utilizado para controlar o estado do contador:

```jsx
const [count, setCount] = useState(0);
```

### Evento onClick

Responsável por executar a função de incremento:

```jsx
<button onClick={incrementarContador}>
```

---

## 👨‍💻 Autor

Projeto desenvolvido por Phillip Eduardo Pimenta Forte para fins de estudo e certificação no curso DevStart.

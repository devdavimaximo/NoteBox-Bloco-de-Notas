# 📝 NoteBox

O **NoteBox** é um bloco de notas moderno e minimalista feito com **HTML, CSS e JavaScript puro**, com salvamento automático via **LocalStorage**.  
A ideia é permitir que o usuário crie, edite, fixe, duplique, pesquise e exporte notas de forma rápida e simples.

🔗 **Acesse o projeto online:**  
https://notebox-sooty.vercel.app/

---

## 🚀 Funcionalidades

- ✏️ **Criar notas** rapidamente.
- 📌 **Fixar/desafixar** notas (notas fixadas aparecem primeiro).
- 🗑️ **Excluir notas**.
- 📄 **Duplicar notas** com um clique.
- 🔍 **Buscar notas** em tempo real.
- 💾 **Salvar tudo automaticamente** no LocalStorage.
- 📤 **Exportar notas em CSV**.
- 🌓 Interface minimalista inspirada no Google Keep.

---

## 🖥️ Tecnologias utilizadas

- **HTML5**
- **CSS3**
- **JavaScript (Vanilla)**
- **Bootstrap Icons**
- **LocalStorage**
- **Vercel (deploy)**

---

## 📂 Estrutura do projeto

/
├── index.html # Estrutura principal
├── styles.css # Estilos
├── script.js # Lógica das notas
└── README.md # Documentação


---

### Tela inicial  
Bloco de notas minimalista, com barra de busca e botão de exportar.

### Notas  
Notas editáveis, duplicáveis e fixáveis, todas organizadas automaticamente em grid.

---

## 🧠 Como funciona

O NoteBox usa o **LocalStorage** para guardar as notas localmente.  
Ou seja: mesmo fechando o navegador, as notas continuam lá.

As notas possuem:

```js
{
  id: Number,
  content: String,
  fixed: Boolean
}

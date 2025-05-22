# Semana 02 – CRUD no Terminal e Avançando em OOP

🗓️ **Foco da semana: PHP (segunda a sexta)**  
🗓️ **Estudo complementar em Kotlin no final de semana (sábado e domingo)**

---

## 📘 PHP (Obrigatório durante a semana)

### Objetivos
- [ ] Entender CRUD (Create, Read, Update, Delete) usando arquivos e arrays
- [ ] Praticar manipulação de arquivos (`fopen`, `fwrite`, `file_get_contents`)
- [ ] Aprimorar conceitos de OOP: interfaces, herança, métodos estáticos
- [ ] Exercício: criar mini aplicação CRUD no terminal

### Projeto
- Incrementar repositório `php-basics` com módulo CRUD terminal

---

## 📗 Kotlin (Estudo complementar no final de semana)

### ✅ Objetivos concluídos

* [x] Estudar classes, objetos e visibilidade (`public`, `private`, `protected`, `internal`)
* [x] Praticar funções de extensão e collections básicas (`List`, `filter`, `forEach`)
* [x] Exercício: criar um mini CRUD básico em Kotlin no terminal

### 🛠️ Projeto

* [kotlin-basics-Semana2](https://github.com/VitorVts/kotlin-basics/tree/main/semana2_POO)
* Implementado `mini_crud_terminal.kt` com:

  * `data class Produto(id, nome, preco)`
  * Lista mutável de produtos com controle de ID
  * Funções: `criarProduto()`, `listarProdutos()`, `editarProduto()`, `removerProduto()`, `buscarProdutoPorNome()`
  * Menu de terminal com `when` + `readLine()`

### 🤩 Recursos aplicados

* `readLine()` para entrada no terminal
* `String.capitalizeWords()` como **função de extensão**
* Uso de `filter` para busca dinâmica de produtos
* Controle de acesso com `private` para variáveis internas
* Boas práticas de encapsulamento e organização do código

---

## 📌 Links úteis

* [[Manipulação de arquivos em PHP](https://www.php.net/manual/en/book.filesystem.php)](https://www.php.net/manual/en/book.filesystem.php)
* [[OOP avançada PHP](https://www.php.net/manual/en/language.oop5.php)](https://www.php.net/manual/en/language.oop5.php)
* [[Kotlin Classes e Objetos](https://kotlinlang.org/docs/classes.html)](https://kotlinlang.org/docs/classes.html)
* [[Collections em Kotlin](https://kotlinlang.org/docs/collections-overview.html)](https://kotlinlang.org/docs/collections-overview.html)
* [[Funções de extensão](https://kotlinlang.org/docs/extensions.html)](https://kotlinlang.org/docs/extensions.html)

---

## 🧠 Observações e aprendizados

* Refinei o uso de `class`, `init`, visibilidade e métodos
* Aprendi a usar funções de extensão para reutilizar lógicas como formatação
* Usei `filter` para criar uma busca prática e últil
* Entendi o papel de `data class` e `mutableListOf`
* Estruturei um CRUD funcional e reutilizável com boas práticas
* ⚠️ `readLine()` não funciona no playground, só em terminal real (IDE ou CLI)

## ✅ Status da Semana
- [ ] Estudos PHP concluídos
- [ ] Estudos Kotlin realizados no fim de semana
- [ ] Projeto CRUD PHP implementado
- [ ] Projeto CRUD Kotlin implementado

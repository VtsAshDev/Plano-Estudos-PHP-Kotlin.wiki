# Semana 01 – Fundamentos Iniciais

🗓️ **Foco da semana: PHP (segunda a sexta)**  
🗓️ **Estudo opcional/focado em Kotlin no final de semana (sábado e domingo)**

---

## 📘 PHP (Obrigatório durante a semana)

### Objetivos
- [ ] Revisar sintaxe: variáveis, arrays, estruturas de controle
- [ ] Entender funções, escopo, parâmetros padrão
- [ ] OOP básica: classes, atributos, métodos, construtor
- [ ] Mini desafio com `array_map` e `foreach`

### Projeto
- Criar repositório `php-basics` com scripts e exercícios resolvidos

---

## 📗 Kotlin (Estudo complementar no final de semana)

### Objetivos
- [x] Instalar Kotlin via SDKMAN ou usar [Playground](https://play.kotlinlang.org/)
- [x] Estudar: tipos, `val` vs `var`, operadores, funções
- [ ] Exercícios: `Collections`, `ControlFlow`, `Functions`, `Classes`, `Null Safety`

### Projeto
- Criar repositório `kotlin-basics` com os scripts da semana

---

## 📎 Links úteis

- [Documentação oficial PHP](https://www.php.net/manual/en/)
- [Kotlin Docs](https://kotlinlang.org/docs/home.html)
- [Kotlin Playground](https://play.kotlinlang.org/)

---

## 🧠 Observações e aprendizados

- Escreva aqui o que achou difícil, o que foi tranquilo, e o que precisa revisar mais.

## ✅ Tabela Comparativa(Kotlin)

| Tipo   | Características                                                                 | Quando usar                                                        |
|--------|----------------------------------------------------------------------------------|---------------------------------------------------------------------|
| `List` | ✅ Mantém a ordem<br>✅ Permite elementos repetidos<br>✅ Acesso por índice       | Quando a **ordem importa** (ex: histórico, lista de tarefas)       |
| `Set`  | ✅ Não permite duplicatas<br>❌ Não tem índice<br>✅ Ordem pode variar            | Quando precisa garantir **unicidade** (ex: e-mails, IDs únicos)    |
| `Map`  | ✅ Estrutura de **pares chave → valor**<br>✅ Chaves únicas<br>✅ Acesso direto   | Quando precisa associar **um dado a outro** (ex: nome → telefone)  |

---

### List
```kotlin
val nomes = listOf("Ana", "Carlos", "Ana")
// Permite duplicatas e mantém ordem
```
### Set
```kotlin
val nomesUnicos = setOf("Ana", "Carlos", "Ana")
// Resultado: ["Ana", "Carlos"]
// Duplicata é automaticamente ignorada
```

### Map
```kotlin
val contatos = mapOf("Ana" to "9999-1234", "Carlos" to "8888-5678")
// Chave: "Ana" → Valor: "9999-1234"
println(contatos["Ana"]) // Saída: 9999-1234
```
---

## ✅ Status da Semana
- [ ] Estudos PHP concluídos
- [ ] Estudos Kotlin realizados no fim de semana
- [ ] Projetos criados no GitHub
- [ ] README dos projetos com instruções

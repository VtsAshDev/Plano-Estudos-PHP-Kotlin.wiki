# Semana 01 – Fundamentos Iniciais

🗓️ **Foco da semana: PHP (segunda a sexta)**  
🗓️ **Estudo opcional/focado em Kotlin no final de semana (sábado e domingo)**

---

## 📘 PHP (Obrigatório durante a semana)

### Objetivos
- [X] Revisar sintaxe: variáveis, arrays, estruturas de controle
- [X] Entender funções, escopo, parâmetros padrão
- [X] OOP básica: classes, atributos, métodos, construtor
- [X] Mini desafio com `array_map` e `foreach`

### Projeto
- Repositório [php-basics](https://github.com/VitorVts/php-basics) com scripts e exercícios resolvidos

---

## 📗 Kotlin (Estudo complementar no final de semana)

### Objetivos
- [x] Instalar Kotlin via SDKMAN ou usar [Playground](https://play.kotlinlang.org/)
- [x] Estudar: tipos, `val` vs `var`, operadores, funções
- [x] Exercícios: `Collections`, `ControlFlow`, `Functions`

### Projeto
- Repositório [kotlin-basics](https://github.com/VitorVts/kotlin-basics) com scripts e exercícios resolvidos

---

## 📎 Links úteis

- [Documentação oficial PHP](https://www.php.net/manual/en/)
- [Kotlin Docs](https://kotlinlang.org/docs/home.html)
- [Kotlin Playground](https://play.kotlinlang.org/)

---

## 🧠 Observações e aprendizados(Kotlin)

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


# 📘 Resumo de Funções em Kotlin

## 🔁 Funções Recursivas

Uma **função recursiva** é uma função que **chama ela mesma** até atingir uma **condição de parada** (caso base). É útil para resolver problemas que podem ser quebrados em partes menores semelhantes.

### ✅ Estrutura típica:
```kotlin
fun exemplo(x: Int): Tipo {
    if (condicaoDeParada) {
        return resultadoFinal
    }
    return chamadaRecursiva(x - 1)
}
```

### 📌 Exemplo prático – Fatorial:
```kotlin
fun fatorial(n: Int): Int {
    if (n == 0 || n == 1) return 1
    return n * fatorial(n - 1)
}
```

### ⚠️ Cuidado:
- Toda função recursiva **deve ter um caso base**.
- Caso contrário, ocorrerá um **StackOverflowError**.

---

## 🧠 Funções Lambda e Anônimas

### 🔹 Lambda (expressões de função):
São **funções anônimas** criadas de forma direta, sem `fun`.

### ✅ Sintaxe:
```kotlin
val nomeDaFuncao: (TipoParametro) -> TipoRetorno = { parametro -> corpo }
```

### 📌 Exemplo:
```kotlin
val dobro: (Int) -> Int = { x -> x * 2 }
println(dobro(4)) // 8
```

### 🌀 Usando em listas:
```kotlin
val lista = listOf(1, 2, 3)
val quadrados = lista.map { it * it }
```

---

## 🔼 Funções de Alta Ordem (High-Order Functions)

Funções de **alta ordem** recebem outras funções como argumento, ou retornam funções.

### ✅ Sintaxe:
```kotlin
fun operar(valor: Int, operacao: (Int) -> Int): Int {
    return operacao(valor)
}
```

### 📌 Exemplo:
```kotlin
val triplo = { x: Int -> x * 3 }
println(operar(10, triplo)) // 30
```

### 🔁 Exemplos úteis com listas:
```kotlin
val lista = listOf(1, 2, 3, 4, 5)

val pares = lista.filter { it % 2 == 0 }     // [2, 4]
val dobrados = lista.map { it * 2 }          // [2, 4, 6, 8, 10]
val soma = lista.reduce { acc, n -> acc + n } // 15
```

---

## ✅ Conclusão

- **Recursão** resolve problemas repetitivos dividindo em partes menores.
- **Lambda** permite funções rápidas e reutilizáveis.
- **Alta ordem** permite compor lógica de forma elegante e funcional.

Use essas ferramentas com clareza e responsabilidade, e seu Kotlin vai ficar muito mais poderoso e expressivo!

## ✅ Status da Semana
- [ ] Estudos PHP concluídos
- [ ] Estudos Kotlin realizados no fim de semana
- [ ] Projetos criados no GitHub
- [ ] README dos projetos com instruções

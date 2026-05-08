[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/zHqjFsRx)

# Diagnóstico de retomada - Teoria da Computação

Esta atividade serve para mapear o que você já domina sobre linguagens formais, autômatos, gramáticas e computabilidade.

Responda individualmente. Use suas palavras. Se usar IA depois da primeira tentativa, registre o uso na seção 7.

---

## 1. Mapa do que eu lembro

Marque cada tópico como: lembro bem, lembro parcialmente, não lembro, nunca vi ou não tenho certeza.

- **Alfabeto:** lembro parcialmente
- **Cadeia:** lembro parcialmente
- **Linguagem:** lembro parcialmente
- **Gramática:** lembro parcialmente
- **Autômato finito:** lembro bem
- **Linguagem regular:** lembro bem
- **Linguagem livre de contexto:** lembro parcialmente
- **Linguagem sensível ao contexto:** lembro parcialmente
- **Linguagem irrestrita:** nunca vi ou não tenho certeza
- **Hierarquia de Chomsky:** nunca vi ou não tenho certeza
- **Computabilidade:** lembro bem
- **Máquina de Turing:** lembro bem

---

## 2. Definições com exemplo

Explique, com suas palavras e com um exemplo simples, usando o alfabeto `Σ = {a, b}`.

**1. O que é um alfabeto?**
É o conjunto de símbolos que podemos utilizar. No caso de Σ, temos `a` e `b`.

**2. O que é uma cadeia?**
É uma sequência de símbolos do alfabeto, colocados um do lado do outro.
Exemplos: `a`, `ab`, `bba`, `aaab`.

**3. O que é uma linguagem?**
É um conjunto de cadeias seguindo alguma regra.
Exemplo: "todas as cadeias que começam com a" → `{a, aa, ab, aab, aba, ...}`.

**4. O que é uma gramática?**
É um conjunto de regras que serve pra gerar as cadeias de uma linguagem, como se fosse uma "receita".

---

## 3. Linguagens

Considere as linguagens:

```text
L1 = { w em {0,1}* | w termina com 01 }
L2 = { a^n b^n | n >= 0 }
L3 = { a^n b^n c^n | n >= 0 }
```

Para cada linguagem:

1. escreva três palavras que pertencem à linguagem;
2. escreva duas palavras que não pertencem;
3. diga, se souber, em qual classe ela provavelmente se encaixa;
4. explique o motivo em linguagem simples.

Não há problema em dizer "não sei". Nesse caso, escreva o que te deixou em dúvida.

### L1 = { w ∈ {0,1}* | w termina com 01 }

- **Pertencem:** `01`, `101`, `11001`
- **Não pertencem:** `10`, `011`
- **Classe:** Linguagem Regular (reconhecida por um autômato finito).
- **Motivo:** Só precisa olhar os dois últimos símbolos da cadeia, sem contar nada. Um autômato finito resolve.

### L2 = { aⁿbⁿ | n ≥ 0 }

- **Pertencem:** `ε`, `ab`, `aaabbb`
- **Não pertencem:** `aab`, `ba`
- **Classe:** Não sei.
- **Motivo:** Não sei.

> **Dúvida:** percebi que precisa contar os `a`s e comparar com os `b`s, mas não sei dizer qual classe encaixa esse tipo de linguagem.

### L3 = { aⁿbⁿcⁿ | n ≥ 0 }

- **Pertencem:** `ε`, `abc`, `aabbcc`
- **Não pertencem:** `aabbc`, `abcabc`
- **Classe:** Não sei.
- **Motivo:** Não sei.

> **Dúvida:** parece mais complicada porque tem três símbolos pra comparar, mas não sei se isso muda a classe da linguagem.

---

## 4. Autômato finito

Considere o autômato abaixo, sobre o alfabeto `{0,1}`:

```text
Estados: q0, q1, q2
Estado inicial: q0
Estado final: q2

Transições:
q0 --0--> q1
q0 --1--> q0
q1 --0--> q1
q1 --1--> q2
q2 --0--> q1
q2 --1--> q0
```

**1. Qual linguagem esse autômato parece reconhecer?**

Acho que ele aceita cadeias que terminam com `01`. O q2 (estado final) só é alcançado quando vem um `0` e depois um `1`, então parece que ele tá "esperando" essa sequência no fim da cadeia pra aceitar.

**2. Executando as cadeias:**

- `01` → q0 → q1 → q2 — aceita
- `101` → q0 → q0 → q1 → q2 — aceita
- `100` → q0 → q0 → q1 → q1 — rejeita
- `1101` → q0 → q0 → q0 → q1 → q2 — aceita
- `111` → q0 → q0 → q0 → q0 — rejeita

**3. Caminho dos estados:**

Cadeia `1101`:
- Começa em q0, lê `1` e fica em q0
- Lê `1` de novo e continua em q0
- Lê `0` e vai pra q1
- Lê `1` e vai pra q2 — aceita

Cadeia `100`:
- Começa em q0, lê `1` e fica em q0
- Lê `0` e vai pra q1
- Lê `0` e fica em q1 — rejeita

---

## 5. Gramática

Considere a gramática:

```text
S -> aS
S -> b
```

**1. Cinco cadeias geradas:**

- `b`
- `ab`
- `aab`
- `aaab`
- `aaaab`

**2. Linguagem em palavras:**

São cadeias com zero ou mais `a`s seguidos de um `b` no final.

**3. Classe da gramática:**

Acho que é **regular**. As regras seguem o padrão: ou geram só um terminal (`S → b`), ou um terminal seguido de um não-terminal (`S → aS`).

---

## 6. Ponto de dificuldade

Tópico escolhido: **Hierarquia de Chomsky**.

**1. O que eu entendo:**
Existem níveis de linguagens, e cada um precisa de uma máquina diferente pra ser reconhecido (autômato finito, com pilha, etc).

**2. Onde eu me confundo:**
Não sei identificar em qual classe uma linguagem se encaixa só de olhar pra ela, como aconteceu com L2 e L3.

**3. Que tipo de explicação ajudaria:**
Analogia simples + exercício guiado mostrando como descobrir a classe da linguagem.

---

## 7. Uso de IA, se houver

```text
Pergunta feita: não se aplica
Resumo da resposta: não se aplica
Como eu verifiquei: não se aplica
O que eu alterei na minha resposta: não se aplica
O que ainda não entendi: não se aplica
```

---

## Submissão no Moodle

```text
Repositório: https://github.com/frndchagas-org/diagn-stico-de-retomada-teoria-da-computa-o-KauanHerbst

Commit final: []

Autoavaliação:
- Nível atual: mediano. Entendi os conceitos básicos e os exercícios
  mais simples (autômato finito e gramática regular).
- Maior dificuldade: identificar a classe das linguagens L2 e L3.
- Tópico que precisa ser retomado: hierarquia de Chomsky e os tipos
  de autômatos.
```

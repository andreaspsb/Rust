---
mode: 'agent'
description: 'Gera exercícios práticos para um tópico ou módulo do curso de Rust.'
---

# Prompt: Gerar Exercícios de Rust

**Módulo**: ${input:modulo:Número do módulo (ex: 3)}
**Tópico**: ${input:topico:Tópico específico (ex: Ownership e Move Semantics)}
**Nível**: ${input:nivel:Nível dos exercícios — iniciante / intermediário / avançado}

## O que fazer

1. Leia o notebook `notebooks/modulo_0${input:modulo}_*.ipynb` para entender o que foi ensinado
2. Gere **5 exercícios** progressivos para o tópico indicado

### Formato de cada exercício

```markdown
## Exercício <N> — <Título>

**Conceito**: <Qual habilidade de Rust este exercício treina>
**Dificuldade**: ⭐ / ⭐⭐ / ⭐⭐⭐

### Enunciado
<Descrição clara do problema em linguagem simples. Use contexto do cotidiano.>

### Código inicial
```rust
// TODO: complete o código abaixo
fn main() {
    // <esqueleto com TODOs>
}
```

### Dica
> <Uma dica que ajuda sem entregar a resposta. Pode referenciar a documentação do Rust.>

### Solução comentada
```rust
fn main() {
    // <solução completa com comentários explicando cada decisão>
}
```
```

## Nível de dificuldade

- **Iniciante** (⭐): Exercícios de sintaxe e uso básico do conceito
- **Intermediário** (⭐⭐): Combinam 2-3 conceitos do módulo
- **Avançado** (⭐⭐⭐): Desafios que exigem entender as regras do borrow checker em profundidade

## Regras

- Todo código deve compilar com `rustc` (edição 2021)
- Inclua ao menos 1 exercício que envolva um **erro de compilação intencional** para o aluno corrigir
- Exercícios de ownership devem testar as três regras: move, borrow imutável e borrow mutável

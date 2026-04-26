# Repositório: Rust do Zero ao Profissional

## Contexto do Aluno
- **Nível em Rust**: Iniciante (pode ter noções de outra linguagem)
- **Objetivo**: Dominar Rust: segurança de memória, performance e o ecossistema Cargo

## Estrutura do Curso

O curso é dividido em 6 módulos progressivos. Cada módulo possui **dois artefatos complementares**:

| Módulo | Tema | Notebook (interativo) | Script (referência) |
|--------|------|-----------------------|---------------------|
| 1 | Fundamentos | `notebooks/modulo_01_fundamentos.ipynb` | `scripts/modulo_01_fundamentos.rs` |
| 2 | Controle de Fluxo | `notebooks/modulo_02_controle_fluxo.ipynb` | `scripts/modulo_02_controle_fluxo.rs` |
| 3 | Ownership e Borrowing | `notebooks/modulo_03_ownership.ipynb` | `scripts/modulo_03_ownership.rs` |
| 4 | Structs, Enums e Pattern Matching | `notebooks/modulo_04_structs_enums.ipynb` | `scripts/modulo_04_structs_enums.rs` |
| 5 | Coleções, Iterators e Closures | `notebooks/modulo_05_colecoes.ipynb` | `scripts/modulo_05_colecoes.rs` |
| 6 | Rust Moderno | `notebooks/modulo_06_rust_moderno.ipynb` | `scripts/modulo_06_rust_moderno.rs` |

### Papel de cada artefato

- **Notebook (`.ipynb`)** — Aula interativa com o kernel **evcxr_jupyter**. Células markdown com teoria intercaladas com células Rust executáveis. Cada tópico novo é appended ao notebook do módulo.
- **Script (`.rs`)** — Código de referência standalone. Compilar com `rustc scripts/<arquivo>.rs -o /tmp/<nome> && /tmp/<nome>`.
- **Livro (`livro/`)** — Versão em Markdown gerada automaticamente a cada aula, com sumário em `livro/SUMARIO.md`.

## Convenções de Código

- **Linguagem**: Rust (edição 2021)
- **Estilo**: `rustfmt` padrão — snake_case para variáveis e funções, PascalCase para tipos e enums
- Scripts ficam em `scripts/`, notebooks em `notebooks/`
- Todo script deve ser autocontido com `fn main()` e compilável com `rustc`

### Padrão de Comentários
Cada bloco de código deve ser precedido por um comentário explicando o **porquê**, não apenas o **o quê**:
```rust
// Usamos `let mut` porque vamos acumular valores dentro do loop.
// Em Rust, variáveis são imutáveis por padrão — mutabilidade é explícita.
let mut soma = 0;
```

### Padrão de Seções nos Scripts
```rust
// ============================================================
// MÓDULO X — Nome do Módulo
// Rust do Zero ao Profissional
// ============================================================

// ------------------------------------------------------------
// 1. Título da Seção
// ------------------------------------------------------------
```

## Estilo de Ensino

Ao gerar qualquer conteúdo neste repositório, siga sempre esta sequência:
1. **Intuição** — Explique o conceito em linguagem simples, sem jargão. Por que o Rust faz isso diferente das outras linguagens?
2. **Teoria** — Apresente a sintaxe formal e as regras do compilador
3. **Exemplo passo a passo** — Trace o que o compilador/runtime faz em cada linha
4. **Código Rust** — Implemente com comentários pedagógicos
5. **Erro comum** — Mostre o erro de compilação típico que um iniciante cometeria e como o compilador ajuda a corrigi-lo

## Diretrizes Gerais

- **O compilador do Rust é seu professor** — quando mostrar erros, copie a mensagem exata e explique o que ela diz
- Mostre sempre a **versão segura** (sem `unsafe`) primeiro
- Use exemplos com dados do cotidiano (lista de produtos, cadastro de alunos)
- O módulo 3 (Ownership) merece atenção especial — é o conceito mais difícil e mais importante
- Após cada tópico, inclua uma seção `// EXERCÍCIOS` com 3 a 5 desafios práticos

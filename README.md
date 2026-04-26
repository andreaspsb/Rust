# Rust do Zero ao Profissional

Curso interativo de Rust — dos fundamentos até programação de sistemas moderna e segura.

## Como usar

1. Abra um notebook em `notebooks/` para acompanhar as aulas interativas
   > Os notebooks usam o kernel **evcxr_jupyter** — instale com `cargo install evcxr_jupyter && evcxr_jupyter --install`
2. Consulte os scripts em `scripts/` como referência limpa de cada módulo (compilar com `rustc`)
3. Leia o livro em `livro/` para revisar teoria e exemplos

Para iniciar uma nova aula, use o prompt:
```
/nova-aula M<número> <tópico>
```

---

## Roteiro do Curso

### Módulo 1 — Fundamentos
> `notebooks/modulo_01_fundamentos.ipynb`

- [ ] Variáveis e mutabilidade (`let`, `let mut`)
- [ ] Tipos primitivos: inteiros, floats, bool, char
- [ ] Funções e `println!` / `format!`
- [ ] Cargo: criar, compilar e rodar projetos
- [ ] Comentários e documentação (`///`)

### Módulo 2 — Controle de Fluxo
> `notebooks/modulo_02_controle_fluxo.ipynb`

- [ ] if / else if / else (expressão, não statement)
- [ ] loop, while e for
- [ ] Iteração com ranges (`0..10`, `0..=10`)
- [ ] match básico: valores e ranges
- [ ] break com valor de retorno

### Módulo 3 — Ownership e Borrowing
> `notebooks/modulo_03_ownership.ipynb`

- [ ] O sistema de ownership do Rust — por que existe?
- [ ] Move semantics vs. Copy types
- [ ] Referências e borrowing (`&` e `&mut`)
- [ ] Regras do borrow checker
- [ ] Slices: `&str` e `&[T]`

### Módulo 4 — Structs, Enums e Pattern Matching
> `notebooks/modulo_04_structs_enums.ipynb`

- [ ] Structs: definição, instanciação e métodos (`impl`)
- [ ] Enums e variantes com dados
- [ ] `Option<T>`: tratando ausência de valor
- [ ] `Result<T, E>`: tratando erros
- [ ] Pattern matching avançado: if let, while let, destructuring

### Módulo 5 — Coleções, Iterators e Closures
> `notebooks/modulo_05_colecoes.ipynb`

- [ ] `Vec<T>`: o array dinâmico do Rust
- [ ] `String` vs `&str`
- [ ] `HashMap<K, V>`
- [ ] Closures: captura de ambiente e tipos
- [ ] Iterator traits: `map`, `filter`, `fold`, `collect`

### Módulo 6 — Rust Moderno
> `notebooks/modulo_06_rust_moderno.ipynb`

- [ ] Traits: definir e implementar comportamentos
- [ ] Generics: funções e structs genéricos
- [ ] Módulos e visibilidade (`pub`, `mod`, `use`)
- [ ] Error handling com `?` operator e `thiserror`
- [ ] Introdução ao async/await com `tokio`

---

## Pré-requisitos

- [Rust](https://rustup.rs/) instalado (`rustup`)
- Kernel Jupyter para Rust:

```bash
cargo install evcxr_jupyter
evcxr_jupyter --install
```

Verificar instalação:
```bash
rustc --version
cargo --version
```

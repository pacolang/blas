[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![Apache 2.0 License][license-shield]][license-url]

<br />
<div align="center">
  <h1 align="center">Paco BLAS</h1>

  <p align="center">
    Bindings oficiais de BLAS para o Paco — um acelerador opcional para o Matrix multiply do pacolang/math via o libblas do sistema
    <br />
    <a href="https://github.com/pacolang/paco"><strong>Conheça o compilador paco »</strong></a>
    <br />
    <br />
    <a href="https://github.com/pacolang/blas/issues">Relatar um problema</a>
    ·
    <a href="https://github.com/pacolang/rfcs">Propor uma RFC</a>
  </p>
</div>

**Leia em:** [English](README.md) · **Português** · [Español](README.es.md)

## Índice

<ol>
  <li><a href="#sobre-o-projeto">Sobre o Projeto</a></li>
  <li><a href="#começando">Começando</a>
    <ul>
      <li><a href="#pré-requisitos">Pré-requisitos</a></li>
      <li><a href="#instalação">Instalação</a></li>
    </ul>
  </li>
  <li><a href="#uso">Uso</a></li>
  <li><a href="#roadmap">Roadmap</a></li>
  <li><a href="#contribuindo">Contribuindo</a></li>
  <li><a href="#licença">Licença</a></li>
  <li><a href="#contato">Contato</a></li>
</ol>

## Sobre o Projeto

`blas::matmul` multiplica dois valores
[`math::Matrix`](https://github.com/pacolang/math) pela `libblas` do
sistema, com a dimensão interna conferida pelo tipo, e `blas::dgemm`
multiplica slices de `float` organizados por linhas. Uma forma que só é
conhecida em execução e não bate é um `ShapeError` do
[`pacolang/tensor`](https://github.com/pacolang/tensor).

É uma biblioteca à parte porque usa ligação dinâmica: um binário Paco é
estático, a menos que o programa importe algo como ela. A regra está na
[RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md).

## Começando

### Pré-requisitos

- Um toolchain `paco`, de [`pacolang/paco`](https://github.com/pacolang/paco).
- Um BLAS com a interface C (`cblas_dgemm`) instalado como `libblas`: no
  Debian e no Ubuntu, `apt install libblas-dev`.

### Instalação

```sh
paco get github.com/pacolang/tensor@<version>
paco get github.com/pacolang/math@<version>
paco get github.com/pacolang/blas@<version>
```

A biblioteca chama C, então o `paco.mod` precisa permitir:

```toml
ffi = ["github.com/pacolang/blas"]
```

## Uso

```paco
use github.com/pacolang/blas;
use github.com/pacolang/math;

fn main() {
    let mut a = math::Matrix<float, 1, 2>::zeros();
    a.set(0, 0, 3.0);
    a.set(0, 1, 4.0);
    match blas::matmul(&a, &a.transpose()) {
        Ok(product) => print(product.get(0, 0)),
        Err(e) => print(e.found),
    }
}
```

## Roadmap

- Só `float` (`f64`) tem binding. Falta o de `f32` (`cblas_sgemm`).
- As chamadas rodam na task que as faz. Ponha um produto grande em um
  `spawn_blocking` para deixar a thread para outras tasks.

## Contribuindo

1. Faça um fork do repositório.
2. Crie sua branch (`git checkout -b feature/<issue>`).
3. Rode `paco test` antes de abrir um pull request.

Uma mudança de design começa como uma RFC em
[`pacolang/rfcs`](https://github.com/pacolang/rfcs).

## Licença

Distribuído sob a Apache License, Version 2.0. Veja [`LICENSE`](LICENSE)
para mais informações.

## Contato

Link do projeto: [https://github.com/pacolang/blas](https://github.com/pacolang/blas)

[contributors-shield]: https://img.shields.io/github/contributors/pacolang/blas.svg?style=for-the-badge
[contributors-url]: https://github.com/pacolang/blas/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/pacolang/blas.svg?style=for-the-badge
[forks-url]: https://github.com/pacolang/blas/network/members
[stars-shield]: https://img.shields.io/github/stars/pacolang/blas.svg?style=for-the-badge
[stars-url]: https://github.com/pacolang/blas/stargazers
[issues-shield]: https://img.shields.io/github/issues/pacolang/blas.svg?style=for-the-badge
[issues-url]: https://github.com/pacolang/blas/issues
[license-shield]: https://img.shields.io/github/license/pacolang/blas.svg?style=for-the-badge
[license-url]: https://github.com/pacolang/blas/blob/main/LICENSE

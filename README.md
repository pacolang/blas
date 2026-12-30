[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![Apache 2.0 License][license-shield]][license-url]

<br />
<div align="center">
  <h1 align="center">Paco BLAS</h1>

  <p align="center">
    Official BLAS bindings for Paco — an optional accelerator for pacolang/math's Matrix multiply via the system libblas
    <br />
    <a href="https://github.com/pacolang/paco"><strong>Explore the paco compiler »</strong></a>
    <br />
    <br />
    <a href="https://github.com/pacolang/blas/issues">Report an issue</a>
    ·
    <a href="https://github.com/pacolang/rfcs">Propose an RFC</a>
  </p>
</div>

**Read this in:** **English** · [Português](README.pt-BR.md) · [Español](README.es.md)

## Table of Contents

<ol>
  <li><a href="#about-the-project">About The Project</a></li>
  <li><a href="#getting-started">Getting Started</a>
    <ul>
      <li><a href="#prerequisites">Prerequisites</a></li>
      <li><a href="#installation">Installation</a></li>
    </ul>
  </li>
  <li><a href="#usage">Usage</a></li>
  <li><a href="#roadmap">Roadmap</a></li>
  <li><a href="#contributing">Contributing</a></li>
  <li><a href="#license">License</a></li>
  <li><a href="#contact">Contact</a></li>
</ol>

## About The Project

`blas::matmul` multiplies two
[`math::Matrix`](https://github.com/pacolang/math) values through the
system's `libblas`, with the inner dimension checked by the type, and
`blas::dgemm` multiplies row-major slices of `float`. A shape that is only
known at run time and doesn't match is a `ShapeError` of
[`pacolang/tensor`](https://github.com/pacolang/tensor).

It is a library of its own because it links dynamically: a Paco binary is
static unless the program imports something like this one. The rule is in
[RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md).

## Getting Started

### Prerequisites

- A `paco` toolchain, from [`pacolang/paco`](https://github.com/pacolang/paco).
- A BLAS with the C interface (`cblas_dgemm`) installed as `libblas`: on
  Debian and Ubuntu, `apt install libblas-dev`.

### Installation

```sh
paco get github.com/pacolang/tensor@<version>
paco get github.com/pacolang/math@<version>
paco get github.com/pacolang/blas@<version>
```

The library calls C, so `paco.mod` has to allow it:

```toml
ffi = ["github.com/pacolang/blas"]
```

## Usage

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

- Only `float` (`f64`) has a binding. `f32` (`cblas_sgemm`) is missing.
- The calls run on the task that makes them. Wrap a large product in
  `spawn_blocking` to leave the thread to other tasks.

## Contributing

1. Fork the repository.
2. Create your branch (`git checkout -b feature/<issue>`).
3. Run `paco test` before opening a pull request.

A design change starts as an RFC in
[`pacolang/rfcs`](https://github.com/pacolang/rfcs).

## License

Distributed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE)
for more information.

## Contact

Project Link: [https://github.com/pacolang/blas](https://github.com/pacolang/blas)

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

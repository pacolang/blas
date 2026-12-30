[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![Apache 2.0 License][license-shield]][license-url]

<br />
<div align="center">
  <h1 align="center">Paco BLAS</h1>

  <p align="center">
    Bindings oficiales de BLAS para Paco — un acelerador opcional para el Matrix multiply de pacolang/math a través del libblas del sistema
    <br />
    <a href="https://github.com/pacolang/paco"><strong>Explora el compilador paco »</strong></a>
    <br />
    <br />
    <a href="https://github.com/pacolang/blas/issues">Reportar un problema</a>
    ·
    <a href="https://github.com/pacolang/rfcs">Proponer una RFC</a>
  </p>
</div>

**Leer en:** [English](README.md) · [Português](README.pt-BR.md) · **Español**

## Índice

<ol>
  <li><a href="#sobre-el-proyecto">Sobre el Proyecto</a></li>
  <li><a href="#primeros-pasos">Primeros Pasos</a>
    <ul>
      <li><a href="#requisitos-previos">Requisitos Previos</a></li>
      <li><a href="#instalación">Instalación</a></li>
    </ul>
  </li>
  <li><a href="#uso">Uso</a></li>
  <li><a href="#hoja-de-ruta">Hoja de Ruta</a></li>
  <li><a href="#contribuir">Contribuir</a></li>
  <li><a href="#licencia">Licencia</a></li>
  <li><a href="#contacto">Contacto</a></li>
</ol>

## Sobre el Proyecto

`blas::matmul` multiplica dos valores
[`math::Matrix`](https://github.com/pacolang/math) con la `libblas` del
sistema, con la dimensión interna comprobada por el tipo, y `blas::dgemm`
multiplica slices de `float` ordenados por filas. Una forma que solo se
conoce en ejecución y no coincide es un `ShapeError` de
[`pacolang/tensor`](https://github.com/pacolang/tensor).

Es una biblioteca aparte porque usa enlazado dinámico: un binario de Paco
es estático, salvo que el programa importe algo como ella. La regla está en la
[RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md).

## Primeros Pasos

### Requisitos Previos

- Un toolchain `paco`, de [`pacolang/paco`](https://github.com/pacolang/paco).
- Un BLAS con la interfaz C (`cblas_dgemm`) instalado como `libblas`: en
  Debian y Ubuntu, `apt install libblas-dev`.

### Instalación

```sh
paco get github.com/pacolang/tensor@<version>
paco get github.com/pacolang/math@<version>
paco get github.com/pacolang/blas@<version>
```

La biblioteca llama a C, así que `paco.mod` tiene que permitirlo:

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

## Hoja de Ruta

- Solo `float` (`f64`) tiene binding. Falta el de `f32` (`cblas_sgemm`).
- Las llamadas corren en la task que las hace. Pon un producto grande en un
  `spawn_blocking` para dejar el thread a otras tasks.

## Contribuir

1. Haz un fork del repositorio.
2. Crea tu rama (`git checkout -b feature/<issue>`).
3. Ejecuta `paco test` antes de abrir un pull request.

Un cambio de diseño empieza como una RFC en
[`pacolang/rfcs`](https://github.com/pacolang/rfcs).

## Licencia

Distribuido bajo la Apache License, Version 2.0. Consulta
[`LICENSE`](LICENSE) para más información.

## Contacto

Enlace del proyecto: [https://github.com/pacolang/blas](https://github.com/pacolang/blas)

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

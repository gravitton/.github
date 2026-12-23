<div align="center" width="100%">

<a href="https://github.com/gravitton">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gravitton/.github/refs/heads/main/profile/logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/gravitton/.github/refs/heads/main/profile/logo-light.svg">
  <img alt="Gravitton" src="https://raw.githubusercontent.com/gravitton/.github/refs/heads/main/profile/logo-light.svg" width="300">
</picture>
</a>

[![Stars][ico-stars]][link-repositories]
[![Go Dev Reference][ico-go-dev-reference]][link-go-dev-reference]
[![Go Version][ico-go-version]][link-go]
[![Software License][ico-license]][link-license]
[![Blog][ico-blog]][link-blog]

Go libraries and a 2D engine for game development

<hr>

</div>

## Engine

Built on the libraries below: on geometry, container and errors, and used with grid, spatial and ecs
where a game needs them.

- [engine](https://github.com/gravitton/engine#readme): 2D game engine above a replaceable driver: fixed-step scenes, sprites, sound and user interface, with replays, rewind and saves. Its examples [play in the browser](https://gravitton.github.io/engine/).

## Libraries

Generic, allocation-conscious and tested to 100% coverage, with cross-platform deterministic
results, bit-identical across amd64 and arm64.

Geometry is the base: hexagon, spatial and container build on it alone, and grid on it, hexagon and
container; ecs builds on nothing.

- [geometry](https://github.com/gravitton/geometry#readme): generic, cross-platform deterministic 2D geometry: shapes, paths, collisions and raycasts.

  <a href="https://github.com/gravitton/geometry#readme">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gravitton/geometry/refs/heads/main/docs/images/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/gravitton/geometry/refs/heads/main/docs/images/hero-light.svg">
    <img alt="Shapes of every kind on grid paper, crowded around a hexagon and fading outward, with three rays that leave every other corner of the hexagon and reflect off the shapes they hit, each ray dimmer after every hit until it stops at the ninth, and the shapes tinted blue by the ray that hits them" src="https://raw.githubusercontent.com/gravitton/geometry/refs/heads/main/docs/images/hero-light.svg">
  </picture>
  </a>

- [hexagon](https://github.com/gravitton/hexagon#readme): hexagonal grid math: coordinates, ranges, lines and field of view.

  <a href="https://github.com/gravitton/hexagon#readme">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gravitton/hexagon/refs/heads/main/docs/images/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/gravitton/hexagon/refs/heads/main/docs/images/hero-light.svg">
    <img alt="A scout's field of view of radius 23 in hexes, ring by ring, fading outward, with dark gaps where the walls hide the hexes behind them, and the goal at the edge of sight" src="https://raw.githubusercontent.com/gravitton/hexagon/refs/heads/main/docs/images/hero-light.svg">
  </picture>
  </a>

- [grid](https://github.com/gravitton/grid#readme): generic 2D grids: rectangular, isometric and hexagonal, with sight and pathfinding.

  <a href="https://github.com/gravitton/grid#readme">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gravitton/grid/refs/heads/main/docs/images/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/gravitton/grid/refs/heads/main/docs/images/hero-light.svg">
    <img alt="The cost of every cell of a square grid from a start, in bands that bend around the walls and fade outward, and the cheapest path from the start to the goal" src="https://raw.githubusercontent.com/gravitton/grid/refs/heads/main/docs/images/hero-light.svg">
  </picture>
  </a>

- [spatial](https://github.com/gravitton/spatial#readme): generic broad-phase spatial indexes: spatial hashes, flat or wrapped, with box, point and cast queries and touching pairs.

  <a href="https://github.com/gravitton/spatial#readme">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gravitton/spatial/refs/heads/main/docs/images/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/gravitton/spatial/refs/heads/main/docs/images/hero-light.svg">
    <img alt="620 bodies over the cells of a spatial hash, a cell stronger the more bodies it holds, and a segment across them with the 20 keys QuerySegment yields for it, over the cells it walks" src="https://raw.githubusercontent.com/gravitton/spatial/refs/heads/main/docs/images/hero-light.svg">
  </picture>
  </a>

- [ecs](https://github.com/gravitton/ecs#readme): archetype entity component system: typed component columns, queries, relationships, batches and snapshots.

  <a href="https://github.com/gravitton/ecs#readme">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gravitton/ecs/refs/heads/main/docs/images/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/gravitton/ecs/refs/heads/main/docs/images/hero-light.svg">
    <img alt="A spiral of 1000 entities orbiting a mass, each with the trail of its last ticks, moved by one query over two tables, the entities with a tag of their own in blue" src="https://raw.githubusercontent.com/gravitton/ecs/refs/heads/main/docs/images/hero-light.svg">
  </picture>
  </a>

### Supporting libraries

- [container](https://github.com/gravitton/container#readme): generic containers the standard library leaves out.
- [assert](https://github.com/gravitton/assert#readme): generic, strict test assertions with readable failures.
- [errors](https://github.com/gravitton/errors#readme): a drop-in superset of the standard errors: fields, causes, stack traces and a concurrent-safe multi-error.

## Blog

Each post on the [blog][link-blog] takes one decision from these libraries and shows the code and
the numbers behind it.

- [What a 2D game needs in Go](https://gravitton.github.io/blog/posts/gravitton-libraries/)
- [Generics over number types in Go](https://gravitton.github.io/blog/posts/generic-numbers/)
- [Closed boundaries in Go](https://gravitton.github.io/blog/posts/closed-boundaries/)
- [Fused multiply-add in Go](https://gravitton.github.io/blog/posts/fused-multiply-add/)
- [2D collision detection in Go](https://gravitton.github.io/blog/posts/collisions/)
- [Spatial hash in Go](https://gravitton.github.io/blog/posts/spatial-hash/)
- [Line of sight on hex grids in Go](https://gravitton.github.io/blog/posts/hex-line-of-sight/)
- [Hexagonal grids in Go](https://gravitton.github.io/blog/posts/hexagonal-grids/)

## Contributing

Bug reports and proposals are welcome in each repository's issues. Please see
[Contributing][link-contributing] before opening a pull request, and [Security][link-security]
to report a vulnerability.

## License

Every library and the engine are released under the MIT License, in the `LICENSE.md` of each repository.


[ico-stars]:                https://img.shields.io/github/stars/gravitton?style=flat-square&color=e8883a
[ico-go-version]:           https://img.shields.io/github/go-mod/go-version/gravitton/geometry?style=flat-square&color=007d9c
[ico-go-dev-reference]:     https://img.shields.io/badge/go.dev-reference-007d9c?style=flat-square
[ico-license]:              https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square
[ico-blog]:                 https://img.shields.io/badge/blog-posts-e8883a?style=flat-square

[link-repositories]:        https://github.com/orgs/gravitton/repositories
[link-go]:                  https://go.dev/doc/devel/release
[link-go-dev-reference]:    https://pkg.go.dev/search?limit=25&m=package&q=github.com%2Fgravitton
[link-license]:             https://github.com/gravitton/geometry/blob/main/LICENSE.md
[link-contributing]:        https://github.com/gravitton/.github/blob/main/CONTRIBUTING.md
[link-security]:            https://github.com/gravitton/.github/blob/main/SECURITY.md
[link-blog]:                https://gravitton.github.io/blog/

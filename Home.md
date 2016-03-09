# Docker and OCaml

## TL;DR for OPAM use

### Build a development image

Can use `dockerfile-gen` to easily build.

`docker run ocaml/opam opam depext -ui foo`

### Docker Cloud

Use build hooks for efficient Alpine images

## Base Images

The base OCaml images install the development tools and a base system compiler that is sufficient to build OPAM.  Not intended to be used directly by users.

* `docker pull ocaml/ocaml`
* See various distros in README. TODO
* Built by calling dockerfile-ocaml and pushing to ocaml/ocaml-dockerfiles and an autobuild on Docker Hub.

On top of this we build a set of OPAM packages that represent the matrix of supported OPAM versions, OCaml versions and distributions.  This is a much larger matrix with full details in the README TODO.

* `docker pull ocaml/opam`

### Contributing new base images

New images are most welcome.

Steps:
* opam depext must work with the distro
* add ocaml-dockerfile support for the new one
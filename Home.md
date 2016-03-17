# Docker and OCaml

## TL;DR for OPAM use

### Build a development image

Can use `dockerfile-gen` to easily build.

`docker run ocaml/opam opam depext -ui foo`

### Docker Cloud

Use build hooks for efficient Alpine images

## Base Images

There are several sets of layered images published on the Docker Hub:

* [ocaml/ocaml](https://hub.docker.com/r/ocaml/ocaml/):  The base OCaml images install the development tools and a system OCaml compiler that is sufficient to build OPAM.  These are not intended to be used directly by users since the exact version of the OCaml compiler depends on the distribution involved.
* [ocaml/opam](https://hub.docker.com/r/ocaml/opam/): The base OPAM images that provide an initialised OPAM environment with a specific version of the OCaml compiler, and a working `opam depext` plugin.
* [ocaml/dev](https://hub.docker.com/r/ocaml/dev/): Base images that contain a set of precompiled common libraries, such as Lwt, Core and Merlin.

### Using these images

#### Automated testing

Travis CI multidistro.

#### Local development

* `docker pull ocaml/ocaml`

* `docker pull ocaml/opam`

### Contributing new base images

* See various distros in README. TODO
* Built by calling dockerfile-ocaml and pushing to ocaml/ocaml-dockerfiles and an autobuild on Docker Hub.

New images are most welcome.

Steps:
* opam depext must work with the distro
* add ocaml-dockerfile support for the new one
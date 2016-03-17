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

Most users should primarily use the `ocaml/opam` endpoint for development. These images all have multiple Docker tags associated with them, each of which represents a combination of the distribution and OCaml version.  For example, `docker pull ocaml/opam:alpine-3.3_ocaml-4.02.3` will obtain the latest Alpine Linux and OCaml 4.02.3 image.

When building Dockerfiles from this image, the [entrypoint](https://docs.docker.com/engine/reference/builder/#entrypoint) to the container runs the command via `opam config exec --`, which ensures that all of the locally installed OPAM libraries and environment variables are set.

See the Docker Hub [README](https://hub.docker.com/r/ocaml/opam/) for the full list of supported distributions and compiler snapshots.

### Using these images

The Hub images are rebuilt daily from the latest public [OPAM repository](https://github.com/ocaml/opam-repository]. You can therefore use them as the basis for automated testing and local development.

#### Automated testing

Many continuous integration systems now support Docker containers, and so you can use them to test your software on several distributions.

##### Travis CI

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
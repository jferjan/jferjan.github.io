# Commands

* `docker run --rm -it -v ${PWD}:/docs squidfunk/mkdocs-material new [dir-name]` - Create a new project.
* `docker compose up -d` - Start the live-reloading docs server.
* `docker run --rm -it -v ${PWD}:/docs squidfunk/mkdocs-material build` - Build the documentation site.
* `docker run --rm -it -v ${PWD}:/docs squidfunk/mkdocs-material gh-deploy` - Deploy to GitHub gh-pages branch
* `docker run --rm -it -v ${PWD}:/docs squidfunk/mkdocs-material -h` - Print help.

# Project layout

    mkdocs.yml    # The configuration file.
    docs/
        index.md  # The documentation homepage.
        ...       # Other markdown pages, images and other files.


For full documentation visit [mkdocs.org](https://www.mkdocs.org) and [squidfunk.github.io/mkdocs-material](https://squidfunk.github.io/mkdocs-material/).
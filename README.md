<h1 align="center">resources</h1>

<p align="center">
  <strong>My own reading list for learning Kubernetes and Rust, kept as a small searchable site: links with one-line notes.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/resources/actions/workflows/build.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/resources/build.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/resources/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/meysam81/resources?label=release&logo=github&style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/resources?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/resources"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
</p>

This is a personal list, not a complete index: two topics so far, and each page holds only the
links I have kept. If a page matches what you are studying, take what is useful.

Read it at **<https://meysam81.github.io/resources/>**.

## Topics

| Page                                                                      | What is on it                                                                                                       |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| [Kubernetes](https://meysam81.github.io/resources/latest/kubernetes.html) | Linux Foundation and CNCF certification material (CKA and CKAD), a hands-on lab site, and Kubernetes docs by topic. |
| [Rust](https://meysam81.github.io/resources/latest/rust.html)             | The official books and guides, a blog, and a few Rust team pages.                                                   |

The source of each page is a Markdown file in [`docs/`](docs/).

## How the site is built

The site is built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and
published with [mike](https://github.com/jimporter/mike): the `edge` version is the latest `main`,
and the root of the site redirects to the newest tagged release.

## License

[MIT](LICENSE).

---

If a list like this saved you a search, a [star](https://github.com/meysam81/resources) helps
other people find it.

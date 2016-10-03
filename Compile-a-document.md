This section introduces the typical use case of compiling a document accompanied with a `biblatex` package generally. In order to compile your `<document>`, run:

```bash
latex <document>[.tex]
biber <document>[.bcf]
latex <document>[.tex]
```

More details and an explanation of the compiling procedure can be found right in the [`biblatex` documentation](http://mirrors.nic.cz/tex-archive/macros/latex/contrib/biblatex/doc/biblatex.pdf#subsection.3.12).
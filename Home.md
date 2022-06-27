Welcome to the sphinx-notebook wiki!

# Feature Plan

## 0.9.0
We now have a reasonable solid solution and it's time to refactor all of the things.

### Refactor

**cli.build()**

> Should look something like:

> notes, meta_data = notebook.get_notes(root_dir, pattern, filter)

> tree = notebook.to_tree(notes, meta_data)

> with output.open(encoding='utf-8', mode='w') as fd_out:

> >   notebook.render_index(tree, template, fd_out)

**Index Template**

* Refactor index template so it can handle both kinds of tables; including rendering both under a single heading.
* We don't need to use the list-table format because we're not writing the index table by hand
* Update and/or subclass node class as required to support template readability
* Enable indenting in index template for readability

## 0.10.0

* CLI Interactive add note
* Migrate to typer from click
* Implement mypy static type checking
* Refactor tests
* Update included templates to match canonical examples from existing notebooks
* Update readme
* Update cc-sphinx-notebook

## 1.0.0
* TBD

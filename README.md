# dinkster-pack-template

Build your first [Dinkster](https://github.com/Kosinkadink/Dinkster) node pack.
The example node, Shout, turns `Hi` with `times=2` into `HI!HI!`. You can test
it in a worker without installing the editor, downloading models or signing in.
To use existing packs instead, start with the [Dinkster installation guide](https://github.com/Kosinkadink/Dinkster/blob/main/docs/install.md).

If you already maintain ComfyUI nodes, read [Bring existing nodes](#bring-existing-nodes)
after the first run. If your pack builds on someone else's work, read
[Credit what you build on](#credit-what-you-build-on) before you publish.

## Run locally

Install Git and [uv](https://docs.astral.sh/uv/). The project requires Python
3.12 or newer; uv can supply 3.12. Choose **Use this template** and clone your
new repository, or clone this one for a local trial. From the repository root,
run the rename step once. Replace `maple-text` with your permanent pack name:

```sh
uv run --no-project --python 3.12 tools/rename.py maple-text
uv sync --python 3.12
uv build --wheel
uv pip install --no-deps --reinstall dist/*.whl
uv run --no-sync pytest -q
uv run --no-sync dinkster-doctor .
```

Expect passing tests and `healthy: 0 error(s), 0 warning(s)`. The install above
replaces the editable copy in `.venv` with the wheel. `--no-sync` keeps it there
while the tests run a two-node graph and check that a second run uses the cache.
This does not install a pack in Dinkster or submit it to a registry.

## Make it yours

For `maple-text`, edit `Shout.define_schema` and `Shout.execute` in
`src/maple_text/__init__.py`. The [manifest](dinkster-pack.toml) points to
`maple_text:NODES`. Add new classes to that list, keep ids under `maple-text.`
and update [tests](tests/test_pack.py) and [node docs](docs/nodes/).
Rebuild, reinstall and rerun the checks after each change. Commit the refreshed
`uv.lock` with the rename.

The template tests against the published API and engine versions pinned in
[pyproject.toml](pyproject.toml). The guides on Dinkster's `main` can describe
newer APIs. Check compatibility before raising the manifest's engine floor.
Use only a disposable registry for trial submissions.

The template has no license file. Add the license you choose, as `LICENSE` at
the repository root, before your first release.

## Bring existing nodes

To support a particular ComfyUI node, define a replacement rule on its
Dinkster counterpart. The rule names the
old class and maps its inputs. A `[[pack.removed]]` manifest entry gives users
a note for a node you decide not to carry over. Both are described under
[Deprecation and replacement](https://github.com/Kosinkadink/Dinkster/blob/main/docs/pack-authoring.md#deprecation-and-replacement)
in the authoring guide. That guide follows Dinkster's `main`, so check what it
describes against the versions this template pins.

Write `execute` against Dinkster's API. Test a saved workflow with the old
node and check the links, widget values and output. A rule for one node does
not guarantee that the entire workflow will import or give the same result.

## Credit what you build on

Before you publish, add a Credits section to your README that says, for each
source:

- the repository and the commit or release you worked from;
- what you took: a port of the code, an adaptation, a separate implementation
  that imports the same workflows, or an idea;
- the author, by the name or handle they publish under;
- the source's license.

If you copied or adapted code, keep the license and notice files its license
requires. A README section does not replace them. Put `LICENSE` and `NOTICE`
files at the repository root: the wheel build includes them from there. The
README is not in the wheel, so repeat the credit in the [node docs](docs/nodes/),
which are.

Distinguish a replacement rule from an adaptation of source code. For
example, name the old class and its new counterpart when documenting a
mapping. If you adapted code too, identify the files you used. See the
[dinkster-nodes credits](https://github.com/Kosinkadink/dinkster-nodes#credits).

## Reference and operating notes

- [Development checks and runtime install check](docs/development.md).
- [Publisher setup and release procedure](docs/publishing.md).
- [Pack authoring reference](https://github.com/Kosinkadink/Dinkster/blob/main/docs/pack-authoring.md): public node API and manifest contract.
- [Registry submission guide](https://github.com/Kosinkadink/Dinkster/blob/main/docs/registry-submission.md): disposable example, admission, findings and withdrawal.
- [Node documentation](docs/nodes/).

Just some general quick thoughts about type hints.

##  Background reading:
 - [PEP 483](https://peps.python.org/pep-0483/) - Background on type hints
 - [PEP 484](https://peps.python.org/pep-0484/) - Type hints specification
 - [PEP 561](https://peps.python.org/pep-0561/) - Type stubs

### There are three ways to annotate type hints for code:
 1. **Inline**, for example:
    ```python
    def foo(a: int, b: str) -> bool:
        return a > 0 and len(b) < 10
    ```
 2. As a **stub file**, along side the source file.  If the source file is in a module or package, that module or package also needs to include a marker file `py.typed`.  If there are not stubs for every file, `py.typed` should contain `partial\n`, otherwise it should be empty.  To write a stub file for a file, say `bolt.py`, make a file `bolt.pyi`.  The stub file **SHOULD** contain typing stubs for every publicly exported symbol.  You can use eplipse (`...`) for default arguments and for function or class bodies.  Imports in a stub file do not get exposed unless you use the syntax `from <module> import <symbol> as <symbol>`.

 3. As a **stub only library**, alongside the module or package.  To do this, mirror the package/module structure, but name the stub-only version ending with `-stubs`. In this case, a `py.typed` marker is not required, unless it is a partial stub library.  For example, a stub-only package for all of Wrye Bash would be a `bash-stubs` module along side `bash` in the repository.

## Advantages / Disadvantages of each:
- **Inline**:
  - Pros:
    - IDEs have direct access to the typing information, as do code readers.  The IDEs part is helpful for finding type errors *within* a single source file.
    - No additional files are needed, keeps the file count down.
  - Cons:
    - Adding type hints to already existing code causes code churn.
    - Pulls in importa from `typing` and potentially other libraries that are otherwise unneeded.
    - For complicated type hints, especially those requiring the `@overload` decorator, methods can be *less* readable.
    - Especially for generic types (mappings, iterables, etc where the types are specified at usage), the boilerplate for generic types is
     a bit of an eyesore.

- **Alongside Stubs**:
   - Pros:
     - Pretty much all IDEs and type checkers support them.
     - Keeps code churn down on existing code.
     - Can freely import what is needed to properly annotate methods.  Even typing features from python versions newer than what the codebase runs on.  Typing stubs are never run by the program, only type checkers / IDEs.
     - Specifically for generic types, there is a small runtime overhead for instantiating them.  So typing them as a generic type in the stub frees us from that.
     - Can freely make very specific `@overload` versions of methods for various code paths.
   - Cons:
     - Adds additional files to the repository.
     - Most IDEs don't read from the stubs when working within a given source file.  For example if writing code in `bolt.py`, the type hints from `bolt.pyi` are not used, only those already present in `bolt.py`.
     - A generic type cannot be type-instantiated if the generic typing information only exists in type stubs.  So for example if `bolt.DataDict` is typed as `DataDict(MutableMapping[KT, VT]):` in the type stub, in actual code `DataDict[str, int]` is still an invalid type hint.

- **Stub-only** packages:
   - Pros:
     - Same pros as alongside stubs.
     - Keeps all the type stubs cleanly away from the working code.
   - Cons:
     - Most IDEs don't automatically pull from a stub only package when present.
     - I can be harder to remember to update stubs when editing a source file.

# WIP Policy on type hints:
[initial suggestions by [@lojack5](/lojack5)]:
- For new or newly edited code, supply type hints inline.  If complicated type hints are required, consider an alongside type stub as well.
- Once a source file is fully typed, analyze: If no complicated type hints were needed in an alongside stub, delete the stub.  Otherwise, keep the stub
  for when the source's methods are exported.
- Don't use stub-only packages, there's not enough IDE support for them yet.
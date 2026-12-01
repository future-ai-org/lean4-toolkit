## 🔮 Lean 4 Toolkit

<br>

<p align="center">
<img src="docs/images/teacher.png" width="60%" align="center"/>
</p>

---

### installation

<br>

##### on macos

```bash
curl -L https://github.com/leanprover/elan/releases/latest/download/elan-x86_64-apple-darwin.tar.gz | tar xz
./elan-init
source $HOME/.elan/env
```

##### on linux
```bash
curl -L https://github.com/leanprover/elan/releases/latest/download/elan-x86_64-unknown-linux-gnu.tar.gz | tar xz
./elan-init
source $HOME/.elan/env
```

<br>

test the installation with:
```bash
lean --version
lake --version
```

<br>

---

### running

<br>

#### project structure

<br>

- `src.lean`: the main entry point for the source code
- `src/`: source code for concepts and `examples/` 
- `lakefile.lean`: the lean package manager configuration file
- `lean-toolchain`: specifies the Lean version for the project (elan manages the compiler toolchains)
- `Makefile`: specify all available commands

<br>

#### `make build`

<br>

run all `src/*.lean` files with:

```shell
make build
```

<br>

#### basic types, theorems, type classes...

<br>

run any other file inside `src/example/` following its command inside `Makefile`.

<br>


----

### study resources

<br>

#### my notes

- [basics](docs/basic_concepts.md)
- [formal verification](docs/formal_verification.md)
- [advanced concepts](docs/advanced_concepts.md)

<br>

#### learning lean and theorem proving

- ✅ [learn Lean from lean-lang.org](https://lean-lang.org/documentation/)
- ✅ [Lean prover community](https://leanprover-community.github.io/)
- ✅ [Lean 4 documentation](https://leanprover.github.io/lean4/doc/)
- 🟡 [mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/C01_Introduction.html)
- 🟡 [learning mathematics with lean (videos)](https://www.youtube.com/playlist?list=PLgBHexwnIcduLcwinFhr8mHMk9WttUs4O)
- 🟡 [theorem proving in Lean 4](https://leanprover.github.io/theorem_proving_in_lean4/)
- 🟡 [the matrix cookbook](https://www.math.uwaterloo.ca/~hwolkowi/matrixcookbook.pdf) with [code](https://github.com/eric-wieser/lean-matrix-cookbook)
- 🟡 [the Lean 4 theorem prover and programming language](https://lean-lang.org/papers/lean4.pdf)
- 🟡 [more theorem proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/)
- 🟡 [an extensible theorem proving frontend](https://lean-lang.org/papers/thesis-sebastian.pdf)
- 🟡 [a metaprogramming framework for formal verification](https://lean-lang.org/papers/tactic.pdf)
- 🟡 [terence tao on future of AI in mathematics](https://www.youtube.com/watch?v=bzMh4b5awHw)
- 🟡 [the mechanics of proof](https://hrmacbeth.github.io/math2001/#)
- 🟡 [partial Lean formalization of analysis I](https://teorth.github.io/analysis/)
- 🟡 [welcome to the natural number game](https://adam.math.hhu.de/#/g/leanprover-community/nng4)
- 🟡 [cool tutorial xor and others](https://hashcloak.com/blog/tutorial-introduction-to-formal-verification-with-lean-(part-1))

<br>

#### useful

- [vscode/cursor plugin](https://marketplace.visualstudio.com/items?itemName=leanprover.lean4)
- [mathlib algebra methods ref](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Algebra/Group/Defs.html#Group)
- [zulip Lean channel](https://leanprover.zulipchat.com/)
- [moogle.ai (find theorems)](https://www.moogle.ai/)


<br>

#### applied examples

- [Lean prover community's blog](https://leanprover-community.github.io/blog/) and [projects](https://leanprover-community.github.io/lean_projects.html)
- [social choice theory in Lean (code)](https://github.com/asouther4/lean-social-choice?tab=readme-ov-file)
- [the deep link equating math proofs and computer programs](https://www.quantamagazine.org/the-deep-link-equating-math-proofs-and-computer-programs-20231011/)
    - *"types are fundamentally equivalent to logical propositions"*
- [AI safety via debate, by g. irving et al (2018)](https://arxiv.org/pdf/1805.00899)
    - *"in the debate game, it is harder to lie than to refute a lie"*
- [meta's teaching AI advanced mathematical reasoning](https://ai.meta.com/blog/ai-math-theorem-proving/)
    - *"our method, HyperTree Proof Search (HTPS), is trained on a dataset of successful mathematical proofs and then learns to generalize to new, very different  kinds of problems. It was able to deduce a correct proof for an IMO problem that involved some arithmetic reduction to a finite number of cases"

<br>

---

### latest cool science stuff

<br>

- [Navier-Stokes Solution](https://openai.com/index/navier-stokes-solution/)

- [Alpha-Genoma Atlas](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/alphagenome-atlas/)

- [The Riemann Handbook](https://github.com/tamnd/riemann-handbook)

- [Existence of Quantum Yang-Mills Theory](https://www.kitp.ucsb.edu/sites/default/files/YM_working_group.pdf)

- [VP ≠ VNP](https://github.com/openai/math/blob/main/lean/OAI/Computability/VPVNP/ClassSeparation.lean) (and [good explanation](https://www.youtube.com/watch?v=RPGa7u-Syo0))

- [Post-Quantum / Lattice Cryptography](https://github.com/anthropics/formal-math/tree/main/lattices?utm_source=chatgpt.com) (along with [Cloudflare's notes on the results](https://blog.cloudflare.com/pq-is-still-safe/?utm_source=chatgpt.com) and [my own research on Learning With Errors (LWE)](https://paragraph.com/@go-outside/on-simple-private-information-retrieval-experiments?utm_source=chatgpt.com#h-learning-with-errors-lwe), where I explain the concept intuitively).
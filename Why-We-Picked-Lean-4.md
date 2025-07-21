## Overview

The Logical Emergence Hypothesis (LEH) project relies on formal proof to bridge philosophy and physics. For this, choosing the right theorem prover was critical.  
After evaluating several proof assistants, we selected **Lean 4** as our core formalization tool.

---

## Reasons for Choosing Lean 4

### 1. **Modern Language Design**
Lean 4 combines a powerful dependent type theory with a modern, user-friendly programming language. Its syntax is accessible for mathematicians and computer scientists, reducing the learning curve compared to earlier systems.

### 2. **Strong Mathematical Library (mathlib)**
Lean’s `mathlib` is one of the most extensive and actively maintained mathematics libraries available in any formal system. It provides a solid foundation for formalizing logic, algebra, topology, and many of the concepts required by LEH.

### 3. **Performance and Extensibility**
Lean 4 is designed for speed and scalability. It compiles quickly, supports large-scale projects, and can handle complex proofs efficiently—important as LEH grows to include geometry, quantum theory, and beyond.

### 4. **Community and Documentation**
The Lean community is active, helpful, and rapidly growing. Documentation and support resources are extensive, making it practical for contributors from multiple backgrounds to get involved.

### 5. **Integration with Modern Development Tools**
Lean 4 integrates smoothly with tools like GitHub Codespaces, Visual Studio Code, and continuous integration systems. This helps maintain reproducibility and allows contributors to work in cloud or local environments with minimal setup.

### 6. **Proven Track Record**
Major mathematical results—like the formalization of the Feit–Thompson theorem—have already been verified in Lean (and similar systems), showing the approach is feasible even for deep and foundational mathematics.

---

## Alternatives Considered

- **Coq**: Mature and powerful, but with a steeper learning curve and less active math library growth compared to Lean.
- **Isabelle/HOL**: Excellent for classical logic, but not as tightly integrated with modern type theory and Lean’s extensibility.
- **Agda** and **HOL Light**: Useful in specific domains, but less practical for a large, collaborative, open-source project.
- **Metamath**: Maximal minimalism, but harder to scale for complex, multi-layered theories.

---

## Limitations and Caveats

- Not all advanced topics (e.g., category theory, quantum formalism) are fully developed in mathlib yet.
- Contributors may still face a learning curve—especially those new to proof assistants.
- As Lean 4 is still evolving, occasional compatibility updates may be required.

---

## Summary

**Lean 4 provides a uniquely balanced platform**: expressive enough for foundational logic, robust for large proofs, accessible for collaboration, and well supported for open, reproducible research.  
We believe it is the best available environment to realize the vision of a machine-verified, emergence-based foundation for physics and mathematics.

---

**Further reading:**
- [Lean 4 Documentation](https://leanprover.github.io/)
- [mathlib Documentation](https://leanprover-community.github.io/mathlib4_docs/)
- [AI-Assisted Formalization Guide](https://github.com/jdlongmire/logical_emergence/blob/main/AI_Assisted_Formalization_Guide.md)

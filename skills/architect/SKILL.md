---
name: architect
description: Sketch the types, signatures and module boundaries of a change before writing code, then keep the sketch authoritative while the bodies are filled in. Use for "architect this", "design this", or work where starting with code would fix the wrong shape.
disable-model-invocation: true
---

# Architect

1. **Trace.** List every system the change touches: callers, owned state, data formats, process and package boundaries, tests that pin behaviour.
2. **Sketch two shapes.** Make them differ in structure, not naming. For each: the types, the function signatures, which module owns which state, and what a caller must know.
3. **Pick.** Prefer the shape where each piece of state has one owner, each task has one way to do it, and callers need to know least. Write it as stubs: types and signatures, no bodies.
4. **Agree.** On non-trivial work, show the chosen sketch, the rejected one and the reason, and wait for a yes.
5. **Fill in.** Implement against the stubs. When a body needs something the sketch lacks, change the sketch first and say so. A second workaround for the same gap means the shape is wrong: return to step 2.

Output: the sketch as committed stubs, the rejected shape in two lines, and each later change to the sketch with its reason.

Several competing designs built in parallel and judged against each other are `arena`'s job.

+++
title = "An Introduction to Lambda Calculus and the Hindley-Milner Type System"
date = 2026-10-18
draft = true

[taxonomies]
categories = ["theory"]
tags = ["type systems", "math"]

[extra]
toc = true
+++

How does a compiler _infer_ types? And how we be certain that the inferred type
is correct?

<!-- more -->

## An Illustration

```rust
let mut a = Vec::new();
a.push("hello")
```

Even though we didn't explicit annotate `a: Vec<&str>`, a LSP symbol hover over
`a` will confirm that that is indeed the inferred type of `a`. But how?

## Why Lambda Calculus?

Lambda calculus and the
[Hindley-Milner](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system)
type system over it gives a formal, complete mathematical system for describing
programs.

If you take a look into lambda calculus papers and you see something like:

$$
$$

It is easy to disregard this as a needlessly complex abstraction over programs.

However, with lambda calculus, we can describe a universal machine (a means of
simulating a Turing machine), meaning that we have a model of computation that
bot extends for **all** computable programs and can

<!-- fill in with the Hindley-Milner meat of the article -->

## Back to the Original Snippet

Now that we've walk through the meat of the Hindley-Milner system and the core
concepts, we can see how it applies to a real example of code.

Let's return back to this Rust snippet that I posed at the beginning of the :

```rust
let mut a = Vec::new();
a.push("hello")
```

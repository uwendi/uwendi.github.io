---
layout: post
title: "Revisiting my Master’s Thesis — Chapter 1"
date: 2026-12-20 03:00:00 +0000
permalink: /research/masters-thesis/chapter-1/
categories: [research, masters-thesis]
tags: [masters-thesis, formal verification, dfs, bfs, acl2, gacela, program derivation]
excerpt: "Suppose I give you a graph and the order in which a program first visited its vertices. Could a depth-first search have produced that order?"
---

{% assign thesis_references = '/research/masters-thesis/references/' | relative_url %}

<style>
a[id^="cite-"] { scroll-margin-top: 6em; }
a[id^="cite-"]:target { background: rgba(100, 150, 145, .22); outline: 1px solid currentColor; }
</style>

Suppose I give you a graph and, on a separate sheet of paper, the order in which a program first visited its vertices.

Could a depth-first search have produced that order?

Here is the graph from Chapter 5 of my Master’s thesis. I gave two examples of traversals, one depth-first and one breadth-first. Both began with *a, b, c*.

<figure id="ch1-graph" style="margin: 1.4em auto; max-width: 28em;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 416 170" role="img" aria-labelledby="ch1-graph-title ch1-graph-desc" style="display: block; width: 100%; height: auto; background: #fff;">
  <title id="ch1-graph-title">A directed graph after visiting a, b and c</title>
  <desc id="ch1-graph-desc">The outgoing neighbors of a are b, c and f. From b one can reach a and c directly. From c one can go to d, and from d to e and f. The vertices e and f point to each other. The two edges leading from visited to unvisited vertices are a to f and c to d.</desc>
  <defs>
    <marker id="ch1-arrow" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto-start-reverse" markerUnits="userSpaceOnUse"><path d="M0 0 L8 4 L0 8 Z" fill="#53646a"/></marker>
    <marker id="ch1-next" markerWidth="10" markerHeight="10" refX="9" refY="5" orient="auto" markerUnits="userSpaceOnUse"><path d="M0 0 L10 5 L0 10 Z" fill="#ae521d"/></marker>
  </defs>
  <g fill="none" stroke="#53646a" stroke-width="1.75" marker-end="url(#ch1-arrow)">
    <path d="M54 110 L87 60" marker-start="url(#ch1-arrow)"/>
    <path d="M112 59 L146 110"/>
    <path d="M63 129 H136"/>
    <path d="M304 111 L270 60"/>
    <path d="M328 111 L362 60"/>
    <path d="M280 41 H352" marker-start="url(#ch1-arrow)"/>
  </g>
  <g fill="none" stroke="#ae521d" stroke-width="3" marker-end="url(#ch1-next)">
    <path d="M122 41 H234"/>
    <path d="M181 129 H293"/>
  </g>
  <g stroke="#164d52" stroke-width="2">
    <g fill="#164d52"><circle cx="100" cy="41" r="21"/><circle cx="41" cy="129" r="21"/><circle cx="159" cy="129" r="21"/></g>
    <g fill="#ffffff"><circle cx="316" cy="129" r="21"/><circle cx="375" cy="41" r="21"/><circle cx="257" cy="41" r="21"/></g>
  </g>
  <g font-family="Georgia, serif" font-size="25" font-style="italic" text-anchor="middle">
    <g fill="#ffffff"><text x="100" y="48">a</text><text x="41" y="136">b</text><text x="159" y="136">c</text></g>
    <g fill="#123c41"><text x="316" y="136">d</text><text x="375" y="48">e</text><text x="257" y="48">f</text></g>
  </g>
</svg>
<figcaption style="font-size: 0.9em;">Figure 5.1, redrawn. The filled circles are the vertices already visited. The two highlighted arrows lead to unvisited vertices.</figcaption>
</figure>

Now suppose the fourth letter on my sheet of paper is *f*.

[Could this still be a depth-first search?](#ch1-fourth)

In later chapters, we’ll describe in mathematical terms which orders each search can produce. From these specifications, we’ll derive a program for each search and prove that it terminates and produces one of the allowed orders.

---

*This is Chapter 1 of the [reconstructed and guided edition](https://uwendi.github.io/research/masters-thesis/2026/02/13/revisiting-masters-thesis.html) of my Master’s thesis. It corresponds to pages 1–7 of the [Spanish original](https://www.researchgate.net/publication/393004451_Verificacion_Formal_Asistida_por_Computador_de_Algoritmos_de_Busqueda_en_Profundidad_y_en_Amplitud). I’ve kept the original numbering. Each citation takes you to its entry in the [shared bibliography]({{ thesis_references }}).*

> **A note on the translation**
>
> I’ve tried to stay faithful to what I wrote in 2007 without translating it word for word. To make the text easier to read in English, I’ve split some of the longer sentences and paragraphs.
>
> Where the Spanish is impersonal, I often use the first person and the active voice in English. In Section 1.1, for instance, <i lang="es">«inicialmente se realizó una revisión…»</i> (“a review was initially carried out…”) becomes “I began by reviewing…”
>
> The opening question, the reading notes and the closing reflection are new to this edition.

## 1. Introduction

Much of mathematics and computer science is concerned with solving problems. To solve a problem, we first need to become familiar with the concepts involved, understand what the problem means and analyze it. We then read about methods that might help us solve it, examine possible solutions and finally put together a solution of our own. Formal logic plays an increasingly important part in this process.

The use of formal logic in computing grew in the 1970s. At the time, researchers were facing a crisis. How could they say exactly what their programs were supposed to do? How could they make the programs do it? And how could they be sure that the programs did what they were supposed to do? In short, could they rely on them? One response to this crisis was the development of *formal methods*.

Formal methods lie at the boundary between theory and practice. They draw on mathematics, particularly logic, to specify and develop software and hardware systems and to verify their reliability. The problems we encounter in practice both inspire these methods and give us occasion to apply them. We can start from a specification and construct a program or a model that satisfies it, as we do in *program derivation* and *program refinement*. We can also take an existing program or model and check whether it is consistent with its specification, as we do in *formal verification* and *model checking*.

To verify an algorithm formally is to use mathematical logic and rules of inference to prove that the algorithm satisfies its specification. Formal verification has many applications, among them proving the correctness of digital designs, functions, system models, algorithms and programs, as well as proving mathematical theorems. As early as 1949, Alan Turing had anticipated the use of program proofs <a id="cite-44" href="{{ thesis_references }}#ref-44" title="An Early Program Proof by Alan Turing">[44]</a>.

A *specification* describes what a program must do. We can write it in natural language, express it graphically or use the language of mathematics. A mathematical description is a *formal specification*. It states precisely how the program must behave or what conditions it must satisfy.

A *formal specification* may consist of logical axioms describing the essential properties to be satisfied, as in algebraic specifications. It may also take the form of an expression that models the required behavior. In the approach we use here, we expect at least two conditions.

- The *precondition* states what must hold when the program begins.
- The *postcondition* states what must hold when the program ends.

We can also split a specification into several others. Building the program one component at a time helps us organize the design and simplify the proof.

Given the specification of a problem, we can apply formal methods by hand. The work, however, can become exceedingly long and tedious. For this reason, we use tools known variously as *theorem provers*, *proof checkers*, *proof development systems* and *proof assistants*. I will refer to them collectively as *automated proof environments*.

These environments allow us to study programs and, more generally, theories and models. Within a logical system we can define functions and predicates, state mathematical theorems and specifications, and construct formal proofs. The tools support reasoning in a variety of formal theories. In many cases the resulting proofs rival traditional informal presentations in elegance and simplicity.

Researchers have used these environments to check a considerable body of work in arithmetic, category theory and parts of algebra, as well as in areas of computing such as circuit design and graph algorithms.

Among the many tools available are Nqthm <a id="cite-9" href="{{ thesis_references }}#ref-9" title="The Boyer-Moore Theorem Prover and Its Interactive Enhancement">[9]</a>, Coq <a id="cite-57" href="{{ thesis_references }}#ref-57" title="The Coq Proof Assistant">[57]</a>, HOL <a id="cite-2" href="{{ thesis_references }}#ref-2" title="The HOL System">[2]</a>, PVS <a id="cite-50" href="{{ thesis_references }}#ref-50" title="PVS Related Research Sponsored by NASA Langley">[50]</a>, Isabelle <a id="cite-26" href="{{ thesis_references }}#ref-26" title="Isabelle">[26]</a>, Nuprl <a id="cite-10" href="{{ thesis_references }}#ref-10" title="Implementing Mathematics with the Nuprl Proof Development System">[10]</a>, Mizar <a id="cite-45" href="{{ thesis_references }}#ref-45" title="An Outline of PC Mizar">[45]</a>, Veritas <a id="cite-37" href="{{ thesis_references }}#ref-37" title="Formal Synthesis in Circuit Design — A Classification and Survey">[37]</a>, LP <a id="cite-18" href="{{ thesis_references }}#ref-18" title="A Guide to LP: The Larch Prover">[18]</a>, Simplify <a id="cite-12" href="{{ thesis_references }}#ref-12" title="Simplify: A Theorem Prover for Program Checking">[12]</a>, ELAN <a id="cite-7" href="{{ thesis_references }}#ref-7" title="ELAN: A Logical Framework Based on Computational Systems">[7]</a>, ProofPower <a id="cite-29" href="{{ thesis_references }}#ref-29" title="ICL ProofPower">[29]</a>, EVES <a id="cite-36" href="{{ thesis_references }}#ref-36" title="Final Report for the Investigation of Proof Techniques within the EVES Verification Technology">[36]</a>, RRL <a id="cite-31" href="{{ thesis_references }}#ref-31" title="An Overview of Rewrite Rule Laboratory (RRL)">[31]</a>, E Prover <a id="cite-52" href="{{ thesis_references }}#ref-52" title="E — A Brainiac Theorem Prover">[52]</a>, OSHL <a id="cite-49" href="{{ thesis_references }}#ref-49" title="Ordered Semantic Hyper-Linking">[49]</a>, SDVS <a id="cite-39" href="{{ thesis_references }}#ref-39" title="Using the State Delta Verification System (SDVS) for Hardware Verification">[39]</a>, EQP <a id="cite-15" href="{{ thesis_references }}#ref-15" title="EQP: Equational Theorem Prover">[15]</a>, Gypsy <a id="cite-1" href="{{ thesis_references }}#ref-1" title="Gypsy: A Language for Specification and Implementation of Verifiable Programs">[1]</a>, haRVey <a id="cite-21" href="{{ thesis_references }}#ref-21" title="haRVey Prover">[21]</a>, Otter <a id="cite-40" href="{{ thesis_references }}#ref-40" title="Otter 2.0">[40]</a> and SPIKE <a id="cite-8" href="{{ thesis_references }}#ref-8" title="SPIKE, an Automatic Theorem Prover">[8]</a>, as well as the two used in this work, ACL2 <a id="cite-34" href="{{ thesis_references }}#ref-34" title="ACL2 Version 3.0">[34]</a> and GaCeLa <a id="cite-54" href="{{ thesis_references }}#ref-54" title="El Wiki de GaCeLa">[54]</a>.

**ACL2** is a proof assistant based on a quantifier-free first-order logic with induction. It uses a subset of Lisp. Its applications include the verification of microprocessor models and of algorithms in mathematics, computer networks and term rewriting, among many others.

**GaCeLa** is a step toward a verifying compiler. It allows us to write a program together with its specification, generate the *proof obligations* for its correctness and attempt to prove them using a verifier written in ACL2. GaCeLa has already been used to mechanize proofs of algorithms such as binary search.

Both tools make a proof of termination part of the work of writing an algorithm. Every function admitted into the logic of ACL2 terminates. In GaCeLa, each loop requires a *variant*, a quantity that must decrease at each iteration according to a well-founded ordering. Proving that it does so establishes that the loop terminates.

> **Reading note — What does the prover have to prove?**
>
> Suppose we use the number of vertices still to be visited as a loop variant. We have to show that this number cannot be negative and that each pass through the loop makes it strictly smaller. These are two examples of proof obligations. Assuming each pass finishes, we now know the loop must stop. We could still be visiting the vertices in the wrong order.
>
> Another obligation might be to show that swapping two entries in an array preserves the fact that every vertex occurs exactly once. A property we establish before a loop and show that each iteration preserves is called a *loop invariant*.

### 1.1. Statement of the problem

This thesis describes my experience using GaCeLa to prove the correctness of two algorithms, depth-first search (DFS) and breadth-first search (BFS). I will also describe the earlier attempts to carry out the proofs directly in ACL2, present the results obtained with both systems, draw some conclusions and suggest directions for future work.

I began by reviewing the languages used for specification and programming in ACL2 and GaCeLa. In ACL2 we program in a functional subset of Lisp. In GaCeLa we write the algorithms in the GaCeLa language, an implementation of Dijkstra’s Guarded Command Language (GCL), and use Lisp for the proofs.

To familiarize myself with the two environments, I studied their documentation, in particular <a id="cite-34-2" href="{{ thesis_references }}#ref-34" title="ACL2 Version 3.0">[34]</a>, <a id="cite-33" href="{{ thesis_references }}#ref-33" title="Computer-Aided Reasoning: An Approach">[33]</a> and <a id="cite-32" href="{{ thesis_references }}#ref-32" title="Computer-Aided Reasoning: ACL2 Case Studies">[32]</a> for ACL2, and <a id="cite-20" href="{{ thesis_references }}#ref-20" title="Ambiente de Verificación de Programas">[20]</a> and <a id="cite-55" href="{{ thesis_references }}#ref-55" title="Verificación asistida por ordenador del algoritmo de Búsqueda Binaria">[55]</a> for GaCeLa. As a first exercise, I worked through an existing proof in each system. In ACL2, the exercise was to verify that a given function finds a path between two vertices of a directed graph whenever such a path exists <a id="cite-32-2" href="{{ thesis_references }}#ref-32" title="Computer-Aided Reasoning: ACL2 Case Studies">[32]</a>. In GaCeLa, I chose the proof of binary search <a id="cite-55-2" href="{{ thesis_references }}#ref-55" title="Verificación asistida por ordenador del algoritmo de Búsqueda Binaria">[55]</a>.

The next step was to choose the algorithms to verify. Initially we considered graph algorithms and term rewriting algorithms. One proposal was to mechanize a proof of an algorithm for finding the strongly connected components of a directed graph. This algorithm relies on DFS.

I first wrote a functional implementation in OCaml, following the specification in Wegener’s paper <a id="cite-61" href="{{ thesis_references }}#ref-61" title="A Simplified Correctness Proof for a Well-Known Algorithm Computing Strongly Connected Components">[61]</a>, and then translated it into Lisp. I tried to follow the proof in that same paper. In ACL2, I was able to prove termination and some correctness properties for the auxiliary functions needed to implement DFS. For DFS itself, I got as far as proving termination. By then it had become apparent how difficult it would be to prove correctness directly in ACL2.

One of the main difficulties arose as I went through the literature on DFS. I could find individual properties of DFS and general specifications that applied equally well to DFS and to other search algorithms. What I could not find was a formal specification describing the behavior of DFS itself.

We knew how to describe DFS in words. We had also decided how to represent the data and had defined the state space and the precondition. What remained was to devise a postcondition that would characterize the result, namely the order in which the vertices of the graph were visited. At the same time, the specification had to lend itself to the derivation of the algorithm using Dijkstra’s techniques. Professor [Jesús Ravelo](https://www.linkedin.com/in/jes%C3%BAs-ravelo-s%C3%A1nchez-09293125b/) provided invaluable help in designing it.

> <strong id="ch1-fourth">Reading note — The fourth vertex</strong>
>
> Look again at [the graph](#ch1-graph) after visiting *a, b, c*. Both neighbors of *b* have already been visited. Two choices remain. We can reach *f* from *a*, or *d* from *c*.
>
> DFS continues from the **last** vertex in the list that still has an unvisited neighbor. That vertex is *c*, so the fourth letter has to be *d*. The *f* on my sheet of paper rules out DFS.
>
> BFS continues from the **first** such vertex, *a*. Its only unvisited neighbor is *f*.
>
> The two orders in Chapter 5 are *a, b, c, d, e, f* for DFS and *a, b, c, f, d, e* for BFS. Requiring every vertex to appear exactly once would have allowed either list.

From this specification I was able to derive the algorithm by hand. I chose GaCeLa as the more suitable tool for mechanizing the proof. I wrote the DFS program in GaCeLa together with its formal specification and, for each loop, its invariant and its variant.

At this point, I had proved termination for both the ACL2 and the GaCeLa implementations of DFS.

For the correctness proof of DFS, I then used GaCeLa’s verifier. GaCeLa first generates the list of proof obligations and translates them into the language of ACL2. The verifier then attempts to prove them. It could not complete the proof automatically. With guidance from the user, however, it could prove the remaining theorems one by one.

The formal specification of DFS makes extensive use of quantifiers. At the time, GaCeLa offered little support for reasoning about them. Very few basic properties had been proved, either for quantifiers in general or for particular quantifiers. I had to prove a number of theorems about them and explored several proof techniques with the prover. I will give the details later in this thesis.

The proof for BFS is very similar. A few small changes to the formal specification of DFS give us the specification of BFS.

> **Reading note — Where do the quantifiers go?**
>
> Earlier I described ACL2’s logic as quantifier-free. How, then, do we express a statement such as “For every vertex, there is a position in the array that contains it”?
>
> The two quantifiers, *for every* and *there is*, range over finite sets here. GaCeLa translates these bounded quantifiers into Lisp functions. We can then prove theorems about those functions in ACL2. We’ll come back to this in Chapter 8.

### 1.2. Related work

Moore and Zhang <a id="cite-42" href="{{ thesis_references }}#ref-42" title="Proof Pearl: Dijkstra’s Shortest Path Algorithm Verified with ACL2">[42]</a> developed a mechanically checked proof in ACL2 of Dijkstra’s shortest path algorithm <a id="cite-13" href="{{ thesis_references }}#ref-13" title="A Note on Two Problems in Connexion with Graphs">[13]</a> for finite directed graphs with nonnegative edge lengths. They represent graphs by association lists and formalize both the algorithm and its specification, including the central invariant, in ACL2.

At the heart of the algorithm is an iterative procedure that computes a table of paths. The table, too, is an association list, representing a finite function from vertices to paths. The algorithm then returns a shortest path between the two given vertices.

The authors outline their definitions and the proof itself. The hardest part of the proof was a theorem concerning the invariant. The proof assistant needed considerable guidance from the user, although the paper describes only one instance of such help. The implementation is relatively inefficient, but the work gives a complete proof using a concrete representation of the data.

A formalization of DFS in Isabelle/HOL <a id="cite-27" href="{{ thesis_references }}#ref-27" title="Depth First Search">[27]</a> shows that the algorithm visits all vertices reachable from a given list of vertices. The authors obtained two executable versions in ML, one using a stack and the other using nested recursion. They proved the two versions equivalent and established the termination condition for the recursive version.

King and Launchbury <a id="cite-35" href="{{ thesis_references }}#ref-35" title="Structuring Depth-First Search Algorithms in Haskell">[35]</a> formalized DFS in Haskell. By taking advantage of lazy evaluation, they obtained a linear-time implementation. They specify three properties of DFS and acknowledge that these do not fully characterize the algorithm. They also briefly examine other graph algorithms that use DFS.

In his Master’s thesis <a id="cite-60" href="{{ thesis_references }}#ref-60" title="Monadic Dynamic Logic: Application and Implementation">[60]</a>, Dennis Walter presents the first extensive application of a calculus of monadic dynamic logic and shows how to use it for verification. His examples include proofs of total correctness for an implementation of BFS and for a pattern matching algorithm with Java-style exception handling.

An interesting application of GaCeLa is the verification of binary search by Suárez and Tahhan <a id="cite-55-3" href="{{ thesis_references }}#ref-55" title="Verificación asistida por ordenador del algoritmo de Búsqueda Binaria">[55]</a>. They wrote an imperative version of the algorithm in GaCeLa and proved in ACL2 the obligations that GaCeLa generated to establish its correctness. They also wrote a functional version directly in ACL2, where they stated and proved the theorems needed to establish the correctness of that implementation.

Ravelo <a id="cite-51" href="{{ thesis_references }}#ref-51" title="Relations, Graphs and Programs">[51]</a> used program refinement to construct several graph algorithms from their specifications. The problems he considered included computing closures, maximal sets, minimum spanning trees and strongly connected components. He proved the correctness of the algorithms by discharging the proof obligations that arose during their construction. His work is an excellent example of how to construct programs formally by hand from their specifications while developing the proofs of correctness alongside them.

### 1.3. Motivation

Our aim is to help programmers develop correct programs from specifications, using a computer to verify each step. The software crisis is still with us, particularly in the development of critical systems, industrial applications and systems that require substantial investment. This work calls for both a sound theoretical foundation and practical experience with automated proof environments.

Proving the correctness of algorithms, models and theories is a familiar concern in computer science. We would like to establish correctness quickly or discover a flaw before committing ourselves to what may be a lengthy proof. It is therefore important to work with the automated techniques already available to us.

The efforts to mechanize the proofs of DFS and BFS are therefore of interest in their own right. By building on proofs already completed, we may eventually tackle more difficult proofs in this area in less time and with less effort than we would need by hand.

### 1.4. Significance

Many algorithms have been verified using ACL2. I was interested in finding out what further results we could obtain with GaCeLa, since its language brings together a specification and the algorithm that satisfies it, as Dijkstra proposed <a id="cite-14" href="{{ thesis_references }}#ref-14" title="Guarded Commands, Nondeterminacy and Formal Derivation of Programs">[14]</a>.

This work makes three main contributions.

1. We formulated concrete specifications for DFS and BFS.
2. Starting from these specifications, we obtained computer-assisted proofs of termination and correctness for the two programs we derived.
3. We improved GaCeLa’s prover, particularly its handling of quantifiers, by proving properties of these quantifiers and contributing new theorems to its library.

Originally we intended to verify algorithms from several fields using ACL2 or GaCeLa. In the end, we chose only DFS and BFS. Both are important in graph theory and in everyday applications of computing.

The literature often points out how much effort proof systems demand even of expert users <a id="cite-28" href="{{ thesis_references }}#ref-28" title="Isabelle — Overview">[28]</a>. Users need considerable training in proof assistants, or at least in the system they intend to use. Although several formal methods help us detect faults, their use in practice is still far from widespread.

Reasoning about these two algorithms, familiar as they are to students of computer science, turned out to be a difficult and interesting problem in its own right.

> **Closing reflection — Who’s right?**
>
> Suppose you take the [breadth-first order](#ch1-fourth) on my sheet of paper, *a, b, c, f, d, e*, and move *f* just one place to the right.
>
> You get *a, b, c, d, f, e*.<br>
> On page 26, I gave *a, b, c, d, e, f*.
>
> Which of us got the depth-first traversal right?
>
> We both did. Look at [the graph](#ch1-graph) again. After *a, b, c*, we have to visit *d*. From *d* we can go to either *e* or *f*, and from either one we can reach the other.
>
> I knew how to give you **a** correct answer. What I needed was a way to tell, for any graph, whether **yours** was correct too.

---

[References for the entire thesis]({{ thesis_references }})

*Next in the series — Chapter 2, Preliminary Remarks.*

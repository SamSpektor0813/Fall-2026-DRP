# Dimensional Invariance of Topological Manifolds

Slides and LaTeX source for my Rutgers Directed Reading Program (DRP) talk, Fall 2026, given under the mentorship of a PhD student in the Rutgers Mathematics Department.

📄 **[View the slides (PDF)](slides.pdf)**

## Theorem

If $U \subseteq \mathbb{R}^m$ and $V \subseteq \mathbb{R}^n$ are nonempty open sets and $U \cong V$, then $m = n$.

As a result, every nonempty topological manifold has a well-defined dimension.

## Proof Strategy

The proof avoids homology and goes through a combinatorial route:

1. **Sperner's lemma:** every Sperner coloring of a triangulated simplex contains a fully colored cell.
2. **Brouwer fixed point theorem:** every continuous map $f : D^n \to D^n$ has a fixed point. This follows from Sperner's lemma through finer and finer triangulations and compactness.
3. **Invariance of domain:** an injective continuous map from an open $W \subseteq \mathbb{R}^n$ to $\mathbb{R}^n$ is open.
4. **Invariance of dimension:** suppose $m < n$ and $f : U \to V$ is a homeomorphism. Then $\iota \circ f^{-1} : V \to \mathbb{R}^m \times \{0\} \subseteq \mathbb{R}^n$ is continuous and injective on an open subset of $\mathbb{R}^n$. By invariance of domain its image is open in $\mathbb{R}^n$, but it lies inside $\mathbb{R}^m \times \{0\}$, which has empty interior. This is a contradiction.

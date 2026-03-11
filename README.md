# Percolation on Random Hypergraphs

**Status:** In progress
**Target journal:** Physical Review E
**arXiv:** [link when posted]
**DOI:** [link when published]

## One-line summary

Analytical formula for percolation thresholds in random hypergraphs with variable hyperedge sizes, validated numerically and on real co-authorship networks.

## Background

Standard percolation theory deals with graphs where edges connect exactly 2 nodes. In many real systems — chemical reactions, protein complexes, social group interactions, neural ensembles — interactions are **higher-order**: a single interaction involves k ≥ 3 nodes simultaneously. These are naturally modeled as hypergraphs.

Key open problem: the percolation threshold p_c for hypergraphs with **mixed hyperedge sizes** (some edges of size 2, some of size 3, some of size k) has no closed-form solution. Existing results (Ghoshal et al. 2009; Bianconi & Dorogovtsev 2024) cover only k-uniform hypergraphs.

## Approach

### Analytical
- Generalize Molloy-Reed criterion to mixed-size hyperedge distributions
- Mean-field theory: branching process argument for giant component threshold
- Conjecture: p_c depends on the full degree sequence, not just mean hyperedge size

### Numerical
- BFS-based giant component detection on random hypergraphs
- Finite-size scaling to extract critical exponents
- Compare universality class with ordinary graph percolation

### Validation
- Reproduce known results for k-uniform case (Ghoshal et al. 2009)
- Real-world hypergraphs: co-authorship networks (DBLP, Semantic Scholar)

## Structure

```
paper/          LaTeX source
  main.tex      Journal-agnostic content
  revtex/       APS wrapper (PRL, PRE, PRB)
  si.tex        Supplementary Information
  references.bib
notebooks/      Jupyter notebooks (exploration → production)
src/            Python package (reusable code)
data/
  raw/          Original data, never modified
  processed/    Cleaned / computed results
figures/        Final publication figures (PDF + SVG source)
tests/          Unit tests for src/
```

## Reproduce results

```bash
uv sync
uv run jupyter notebook notebooks/
```

## References

- Ghoshal G. et al. (2009). Random hypergraphs and their applications. *Physical Review E* 79, 066118
- Bianconi G., Dorogovtsev S.N. (2024). Theory of percolation on hypergraphs. *Physical Review E*
- Molloy M., Reed B. (1995). A critical point for random graphs with a given degree sequence

## Citation

```bibtex
@article{Matiushkin2026,
  author  = {Matiushkin, Lev},
  title   = {Percolation thresholds in random hypergraphs with variable hyperedge sizes},
  journal = {Physical Review E},
  year    = {2026},
}
```

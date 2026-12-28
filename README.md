# Local stability of Gibbs averages under per-site force errors

Review draft by Nataliya Polikarpova for [PC-91227](https://openrsi.foundation/openrsi-physics/#commons/p/PC-91227), [original proposal](https://github.com/OpenRSI-Foundation/physics-commons/issues/10976).

**Answer: yes.** The absolute error of the alchemical free-energy difference is at most C times the per-site RMS force error, uniformly in the size of the three-dimensional lattice. The theorem on page 1 uses the reference logarithmic Sobolev inequality and only a centered site variance bound on the perturbed side.

## Verification

Run the following command in this directory.

    tectonic Article.tex

The proof requires expert review. No numerical data or official checking program are needed. Section 3 controls the boundary influence and site means. Section 4 removes the logarithmic volume loss. The appendix justifies the entropy estimate for adapted controls.

Background sources include [Cui, Liu and Tong](https://arxiv.org/abs/2410.11771) and [Lacker and Zhou](https://arxiv.org/abs/2509.08619). The proof does not assume conditional transport inequalities. Prepared with OpenAI Codex (GPT-6). The research log summarizes the work and is not a session export.

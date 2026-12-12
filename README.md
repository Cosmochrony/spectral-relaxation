# Spectral Relaxation

*Asymptotic Saturation of Projective Resolution: Spectral Growth along the Projective Cascade*.

This paper studies a conditional relaxation model on finite-valence LPS graphs, keeping spectral
statements separate from their proposed projective and physical interpretation.

## Spectral setting

At fixed prime $p$, the LPS graphs are $(p+1)$-regular. Their growing-girth limit is the infinite
$(p+1)$-regular tree, whose normalized-Laplacian measure is the Kesten–McKay law.
They do not approximate the $S^3$ Laplacian. Its support is

$\lambda_\pm=1\pm2\sqrt p/(p+1)$,

and its probability density is

$\rho(\lambda)=\sqrt{4p-(p+1)^2(1-\lambda)^2}/[2\pi(1-(1-\lambda)^2)]$

inside the support, and zero outside. The density integrates to one and has half its probability
below $\lambda=1$. The numerical library `code/spectral_relaxation_lib.py` implements this normalization.
At fixed $p$, the graph counting function has the corresponding asymptotic CDF after normalization
by the vertex count. Identifying that count with a cascade rank is a separate model input.

## Interpretation and limitations

The projective coherence closure and its use of graph connectivity are explicit model assumptions.
Saturation and mass readings require the additional identifications stated in the paper; this is
not a derivation of the observed particle masses. The fixed-valence model does not reproduce the
observed inter-generation hierarchy. Increasing the valence is a proposed direction, not a closed
physical mechanism.

The spectral measure and support must not be confused with a thermodynamic or energy distribution.

## Sources and compilation

- `tex/`: manuscript and bibliographies.
- `code/`: numerical library, figure scripts and declared dependencies.
- `compile.sh`: LaTeX and bibliography build.
- `out/`: generated output, not versioned.

```bash
bash compile.sh
```

The figure generator's external import path remains a recorded reproducibility debt; compilation
against existing figures is not a fresh-clone figure-regeneration check.
The printed density correction leaves the existing numerical library and tables unchanged.

## Links and citation

- [Zenodo concept DOI](https://doi.org/10.5281/zenodo.19056975)
- [Programme website](https://cosmochrony.org/science/spectral/program/relaxation/)

J. Beau, *Asymptotic Saturation of Projective Resolution: Spectral Growth along the Projective Cascade*,
Zenodo, 2026.

## Acknowledgements

Portions of the development benefited from iterative interactions with large language models used as
analytical assistants. The theoretical results and interpretations remain the author's responsibility.

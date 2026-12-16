# Hexagon notes

Short mathematics notes by Timothy Werby, deposited on [Hexagon](https://hexagonmath.org). This repository keeps a copy of
the current Hexagon version of each note. The Hexagon page of each note is the record of publication; this copy adds the
checksums and timestamp proofs.

| Hexagon | Version | Title | Files | Zenodo DOI |
|---|---|---|---|---|
| [2612.00725](https://hexagonmath.org/2612.00725) | 3 | Multiplicative lower bounds for the sign-rank of Kronecker products with hyperplane-arrangement matrices | [`2612.00725/`](2612.00725/) | [10.5281/zenodo.25283225](https://doi.org/10.5281/zenodo.25283225) |
| [2612.00731](https://hexagonmath.org/2612.00731) | 1 | The number of independent sets modulo an odd prime is not definable in the uniform rank logic IFP+R | [`2612.00731/`](2612.00731/) | [10.5281/zenodo.25283252](https://doi.org/10.5281/zenodo.25283252) |
| [2612.00861](https://hexagonmath.org/2612.00861) | 1 | Inner product against linearly many halfspaces: an exponentially small correlation bound at any circuit depth | [`2612.00861/`](2612.00861/) | [10.5281/zenodo.25283265](https://doi.org/10.5281/zenodo.25283265) |
| [2612.00972](https://hexagonmath.org/2612.00972) | 1 | Exact second-order nonlinearity of the cubic power functions $x^{2^{2r}+2^r+1}$ on $\mathbb{F}_{2^{4r}}$ and $\mathbb{F}_{2^{5r}}$ | [`2612.00972/`](2612.00972/) | [10.5281/zenodo.25283283](https://doi.org/10.5281/zenodo.25283283) |
| [2612.01160](https://hexagonmath.org/2612.01160) | 1 | Majority votes of threshold gates computing the parity of the number of inversions need size 2^{(1/2−o(1))n} | [`2612.01160/`](2612.01160/) | [10.5281/zenodo.25283299](https://doi.org/10.5281/zenodo.25283299) |
| [2612.01311](https://hexagonmath.org/2612.01311) | 1 | A weight–window tradeoff for max-pooling readouts: deciding whether the largest degree is odd needs and attains weight $2^{\Theta(n/c)}$ with windows of at most $c$ vertices, $41\sqrt n\le c\le n/2$ | [`2612.01311/`](2612.01311/) | [10.5281/zenodo.25283315](https://doi.org/10.5281/zenodo.25283315) |
| [2612.01574](https://hexagonmath.org/2612.01574) | 1 | Low-degree polynomials on permutation matrices: a proof of the Liebler–Zimmermann bound for the regular module over every field, with an equality theorem | [`2612.01574/`](2612.01574/) | [10.5281/zenodo.25283329](https://doi.org/10.5281/zenodo.25283329) |
| [2612.01854](https://hexagonmath.org/2612.01854) | 2 | The independence number of claw-free graphs is definable in fixed-point logic with counting | [`2612.01854/`](2612.01854/) | [10.5281/zenodo.25283342](https://doi.org/10.5281/zenodo.25283342) |
| [2612.02194](https://hexagonmath.org/2612.02194) | 2 | The intersection of r ≥ 3 majorities on disjoint blocks of odd length m ≥ r^(2+δ) has threshold degree Ω(r log m) for every fixed δ > 0 | [`2612.02194/`](2612.02194/) | [10.5281/zenodo.25218518](https://doi.org/10.5281/zenodo.25218518) |
| [2612.02576](https://hexagonmath.org/2612.02576) | 1 | A DNF formula of width h with threshold degree h has at least 2^{h-1} terms | [`2612.02576/`](2612.02576/) | [10.5281/zenodo.25262900](https://doi.org/10.5281/zenodo.25262900) |

## What each folder holds

- `<name>.pdf`: the PDF built from the source below. Hexagon compiles its own PDF from the same source.
- `<name>.tex`: the LaTeX source exactly as uploaded to Hexagon.
- `<name>-source.zip`: the same source as a zip.
- `SHA256SUMS`: SHA-256 checksums of the PDF and the zip. Check them with `shasum -a 256 -c SHA256SUMS`.
- `*.ots`: [OpenTimestamps](https://opentimestamps.org) proofs of the PDF and the zip. Check them with `ots verify <file>.ots`.

How each note was produced, including the use of AI systems, is stated in the note itself.

## License

The notes are released under the Creative Commons Attribution 4.0 International License (CC BY 4.0), as on Hexagon. See
`LICENSE`.

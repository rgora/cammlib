# To do

* **LMTP for very large systems.** `lmtp` computes full moment-integral matrices about every orbital centroid,
  so its cost grows as n_occ × n_AO². For systems of ~10⁴ atoms use method B instead: one set of moment
  integrals about a common origin, additive moments of the localized-orbital densities, and translation to the
  centroids with the shift-of-origin formulas (`DMTP.recentered`). This is the route taken in Coulomb.py,
  where it made calculations for such systems about 100 times faster. Check the round-off of the translation
  for distant centroids (see [Theory](docs/Theory.md#numerical-and-computational-aspects)); a common origin
  close to each orbital (e.g. per block of orbitals) keeps it small.

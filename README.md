# affinemess-ecdata

Lookup table of elliptic curves over ℚ for the [Diophantine Analyzer](https://affinemess.com/#applets/diophantine-analyzer)
on affinemess.com: every curve of conductor below 500000 (3,064,705 curves), from
[J. E. Cremona's database](https://github.com/JohnCremona/ecdata) (Artistic License 2.0), which is also the source of
the [LMFDB](https://www.lmfdb.org/EllipticCurve/Q/)'s pages for these curves.

The LMFDB's API cannot be read from a web page on another site (it sends no CORS header), so the Analyzer reads this
static copy instead, one small file per curve looked up.

- `manifest.json`: source, conductor bound, number of shards, row layout.
- `<n>.json.gz`: one shard, a JSON object `"a1,a2,a3,a4,a6"` (reduced minimal model) →
  `[lmfdb_label, rank, rank_proven, analytic_rank, torsion_structure, generators, sha_an, integral_x]`.
  A generator `[x, y, z]` is the point (x/z², y/z³); `integral_x` lists the x-coordinates of all integral points.
- `x/`: a second table in the same layout (its own `manifest.json` and shards), named by `"more"` in the main
  manifest and consulted when a curve is not in the first: the 759,667 curves of conductor 500000 or more that the
  [LMFDB](https://www.lmfdb.org/EllipticCurve/Q/) lists (prime conductors up to 300 million, and conductors divisible
  only by 2, 3, 5, 7), exported in December 2026 from the LMFDB's public database mirror (tables `ec_curvedata` and
  `ec_mwbsd`). That data is the LMFDB Collaboration's, licensed
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); the table here is a reformatted excerpt under the
  same license. Unlike the first table it is not complete for any conductor range. The raw export is on the branch
  `lmfdb-extra-raw`.
- Shard of a curve: FNV-1a (32 bit) of the string `a1,a2,a3,a4,a6`, modulo `shards`.

Built by `tools/diophantine-analyzer/sage/ecdata_build.py` in
[affinemess-website](https://github.com/alonamit1729/affinemess-website) (plain Python). The table is written once;
rebuild only when Cremona's database changes (`x/`: `ecdata_build.py <dir>/x --lmfdb <export>`, when the LMFDB adds curves). Served by GitHub Pages; the page asks for
`https://alonamit1729.github.io/affinemess-ecdata/`.

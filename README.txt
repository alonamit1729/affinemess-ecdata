LMFDB elliptic curves over Q with conductor >= 500000 (raw export)

Export date: 2026-12-09 (UTC)
Source: LMFDB public read-only PostgreSQL mirror, devmirror.lmfdb.xyz:5432, db lmfdb
        tables ec_curvedata (c) and ec_mwbsd (m)

Query:
  SELECT c.lmfdb_label, c.conductor, c.ainvs, c.rank, c.analytic_rank,
         c.torsion_structure, c.sha, m.rank_bounds, m.gens, m.xcoord_integral_points
  FROM ec_curvedata c LEFT JOIN ec_mwbsd m ON m.lmfdb_label = c.lmfdb_label
  WHERE c.conductor >= 500000
  ORDER BY c.conductor, c.lmfdb_iso, c.lmfdb_number

File: lmfdb_ec_ge500000.jsonl.gz (gzip -9; 17703603 bytes; 63422659 bytes uncompressed)
  sha256 48309ae87b41ffbc36238bbb2d83c67f86d5b83e3ea5bdd0cc6f9c677195106d
Rows: 759667 (one JSON array per line)

Column order in each line:
  0 lmfdb_label            text
  1 conductor              integer
  2 ainvs                  [a1,a2,a3,a4,a6]
  3 rank                   integer
  4 analytic_rank          integer
  5 torsion_structure      list of invariants ([] = trivial)
  6 sha                    integer (order of Sha as stored in ec_curvedata)
  7 rank_bounds            [lower, upper]
  8 gens                   list of points, each [X,Y,Z] projective, as stored
  9 xcoord_integral_points list of x-coordinates of integral points

Encoding: values as returned by the database. Integers with absolute value
above 2^53 are written as JSON strings (41446 lines contain at least one);
all other integers are JSON numbers. The point format is not reinterpreted.

Notes: every curve had an ec_mwbsd row (no nulls in columns 7-9).
Largest conductor: 299996953. The LMFDB's coverage above 500000 is not
complete for all conductors (it includes special families, e.g. prime or
7-smooth conductors), so absence of a curve here is not proof of absence.

# Mechanical Design Portfolio

12 Autodesk Fusion designs · 4 projects · 17 December 2026

| Project | Designs | Solid bodies |
|---|---:|---:|
| [NEERA](NEERA/) | 7 | 12 |
| [Personal Lamps](Personal-Lamps/) | 2 | 56 |
| [College Projects](College-Projects/) | 2 | 9 |
| [Casting Defects](Casting-Defects/) | 1 | 5 |

## Working with the files

Open F3D archives in Fusion to inspect native design data. Use STEP for solid geometry exchange. Import the binary STL meshes in millimetres. Each PNG is a shaded orthographic render of the corresponding STL. The original Fusion project named `personel` appears here as Personal Lamps.

## Verification

Fusion reported valid solid bodies for every record. Each STEP file contains the same number of manifold solid entities as the source body count. The archive checks cover ZIP integrity. Mesh checks cover triangle counts, finite coordinates and edge incidence. These checks do not establish tolerances, assembly fit or print readiness. No linked engineering drawings appeared in the Fusion parent references or the four project root listings.

After downloading and extracting the repository, run `shasum -a 256 -c SHA256SUMS.txt` from the root to check the files.

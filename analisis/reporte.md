# Reporte de Interacciones Proteína-Ligando (PLIP)

## 1. Metadatos del Análisis

| Parámetro | Valor |
| :--- | :--- |
| **Versión de PLIP** | `2.4.0` |
| **Fecha de creación** | `2026/12/16` |
| **Modo** | `default` |
| **PDB ID** | `COMPLEJO_VISUALIZAR_PROTEIN` |
| **Modelo** | `1` |
| **Tipo de archivo** | `PDB` |
| **Nombre de archivo** | `plipfixed.complejo_visualizar_2y88w9_m.pdb` |
| **Ruta del archivo PDB** | `/opt/plip-web/job-results/42fd27c9-93e2-4b55-a5cf-39d0d7c713c7/outputs/plipfixed.complejo_visualizar_2y88w9_m.pdb` |
| **Correcciones PDB (`pdbfixes`)** | `True` |
| **Ligandos excluidos** | Ninguno |
| **Enlaces covalentes (`covlinkages`)** | Ninguno |
| **Citación** | Adasme, M. et al. PLIP 2021: expanding the scope of the protein-ligand interaction profiler to DNA and RNA. *Nucl. Acids Res.* (05 May 2021), gkab294. doi: `10.1093/nar/gkab294` |
| **Mantenimiento** | PharmAI GmbH (2020-2021) - www.pharm.ai - hello@pharm.ai |

---

## 2. Sitio de Unión (`bindingsite id="1"`) — Identificadores del Ligando

| Campo | Valor |
| :--- | :--- |
| **ID del sitio de unión** | `1` |
| **Presenta interacciones** | `True` |
| **Nombre largo (`longname`)** | `UNL` |
| **Tipo de ligando (`ligtype`)** | `SMALLMOLECULE` |
| **HET ID** | `UNL` |
| **Cadena** | `A` |
| **Posición** | `1` |
| **Compuesto (`composite`)** | `False` |
| **Miembros (`id="1"`)** | `UNL:A:1` |
| **Cadenas interactuantes (`id="1"`)** | `A` |
| **SMILES** | `O=C(c1c(F)cccc1F)[N]c1cccc(c1)c1nn2c(c1c1ccnc(n1)[N]c1ccc3c(c1)nc(c(n3)C)C)cccc2` |
| **InChIKey** | `IELRDZVAXXFLCK-UHFFFAOYSA-N` |

---

## 3. Propiedades Fisicoquímicas del Ligando

| Propiedad | Valor |
| :--- | :---: |
| **Átomos pesados (`num_heavy_atoms`)** | `45` |
| **Donadores de enlaces de H (`num_hbd`)** | `2` |
| **Donadores de H no apareados (`num_unpaired_hbd`)** | `1` |
| **Aceptores de enlaces de H (`num_hba`)** | `6` |
| **Aceptores de H no apareados (`num_unpaired_hba`)** | `6` |
| **Átomos de halógeno (`num_hal`)** | `2` |
| **Halógenos no apareados (`num_unpaired_hal`)** | `2` |
| **Anillos aromáticos (`num_aromatic_rings`)** | `7` |
| **Enlaces rotables (`num_rotatable_bonds`)** | `7` |
| **Peso molecular (`molweight`)** | `596.5882863999999` |
| **LogP (`logp`)** | `6.940400000000003` |

---

## 4. Interacciones Detectadas

### 4.1. Interacciones Hidrofóbicas (7)

| ID | Residuo | Cadena | Ligando | Dist. (Å) | Átomo C Ligando | Átomo C Proteína | Coordenadas Ligando `(x, y, z)` | Coordenadas Proteína `(x, y, z)` |
| :-: | :--- | :-: | :--- | :-: | :-: | :-: | :--- | :--- |
| 1 | `ILE 422` | A | `UNL 1 (A)` | 3.73 | 39 | 6311 | `(88.840, 99.967, -8.326)` | `(91.214, 102.821, -7.915)` |
| 2 | `ILE 422` | A | `UNL 1 (A)` | 3.59 | 40 | 6310 | `(88.906, 99.157, -9.457)` | `(91.781, 101.111, -10.334)` |
| 3 | `THR 423` | A | `UNL 1 (A)` | 3.98 | 33 | 6328 | `(86.281, 105.915, -10.768)` | `(89.939, 107.106, -9.741)` |
| 4 | `LYS 511` | A | `UNL 1 (A)` | 3.67 | 31 | 7766 | `(84.115, 107.004, -10.883)` | `(83.258, 110.417, -11.931)` |
| 5 | `TRP 512` | A | `UNL 1 (A)` | 3.68 | 32 | 7787 | `(85.509, 107.067, -10.944)` | `(87.168, 108.469, -7.973)` |
| 6 | `LEU 527` | A | `UNL 1 (A)` | 3.86 | 40 | 8055 | `(88.906, 99.157, -9.457)` | `(91.425, 97.443, -11.819)` |
| 7 | `PRO 546` | A | `UNL 1 (A)` | 3.65 | 39 | 8383 | `(88.840, 99.967, -8.326)` | `(90.130, 100.479, -4.951)` |

### 4.2. Puentes de Hidrógeno (1)

| ID | Residuo | Cadena | Ligando | Cadena Lateral | Dist. H-A (Å) | Dist. D-A (Å) | Ángulo Donador (°) | Proteína es Donador | Donador (ID / Tipo) | Aceptor (ID / Tipo) | Coordenadas Ligando `(x, y, z)` | Coordenadas Proteína `(x, y, z)` |
| :-: | :--- | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :--- | :--- | :--- | :--- |
| 1 | `ILE 422` | A | `UNL 1 (A)` | `False` | 2.04 | 2.92 | 148.24 | `False` | `8` (`Nam`) | `6307` (`O2`) | `(86.357, 103.466, -10.372)` | `(88.668, 103.707, -12.146)` |

### 4.3. Otras Interacciones Evaluadas

| Tipo de Interacción | Cantidad Detectada |
| :--- | :-: |
| Puentes de agua (`water_bridges`) | `0` |
| Puentes salinos (`salt_bridges`) | `0` |
| Apilamiento π (`pi_stacks`) | `0` |
| Interacciones π-catión (`pi_cation_interactions`) | `0` |
| Enlaces de halógeno (`halogen_bonds`) | `0` |
| Complejos metálicos (`metal_complexes`) | `0` |

---

## 5. Residuos del Sitio de Unión (`bs_residues`)

| ID | Aminoácido | Posición y Cadena | Contacto | Distancia Mínima (Å) |
| :-: | :---: | :---: | :---: | :---: |
| 1 | `ILE` | `509A` | `False` | 5.9 |
| 2 | `ALA` | `419A` | `False` | 6.8 |
| 3 | `LEU` | `522A` | `False` | 6.8 |
| 4 | `LYS` | `519A` | `False` | 3.0 |
| 5 | `ILE` | `533A` | `False` | 5.7 |
| 6 | `GLN` | `523A` | `False` | 2.6 |
| 7 | `GLN` | `518A` | `False` | 6.5 |
| 8 | `TRP` | `512A` | **`True`** | 2.9 |
| 9 | `LEU` | `543A` | `False` | 5.9 |
| 10 | `ASN` | `514A` | `False` | 6.7 |
| 11 | `LYS` | `611A` | `False` | 7.2 |
| 12 | `ARG` | `530A` | `False` | 6.7 |
| 13 | `SER` | `525A` | `False` | 2.6 |
| 14 | `ASN` | `529A` | `False` | 5.5 |
| 15 | `ALA` | `542A` | `False` | 5.8 |
| 16 | `TYR` | `510A` | `False` | 6.7 |
| 17 | `VAL` | `547A` | `False` | 5.9 |
| 18 | `THR` | `526A` | `False` | 4.2 |
| 19 | `ILE` | `418A` | `False` | 6.0 |
| 20 | `ALA` | `521A` | `False` | 5.2 |
| 21 | `ARG` | `520A` | `False` | 6.7 |
| 22 | `PRO` | `546A` | **`True`** | 2.6 |
| 23 | `ASN` | `424A` | `False` | 5.1 |
| 24 | `LYS` | `531A` | `False` | 3.3 |
| 25 | `GLY` | `508A` | `False` | 4.2 |
| 26 | `LEU` | `527A` | **`True`** | 2.8 |
| 27 | `LYS` | `169A` | `False` | 4.9 |
| 28 | `THR` | `550A` | `False` | 5.4 |
| 29 | `VAL` | `516A` | `False` | 3.3 |
| 30 | `LYS` | `511A` | **`True`** | 2.6 |
| 31 | `TYR` | `524A` | `False` | 2.8 |
| 32 | `GLU` | `421A` | `False` | 6.7 |
| 33 | `ASP` | `425A` | `False` | 7.1 |
| 34 | `GLN` | `515A` | `False` | 2.4 |
| 35 | `SER` | `528A` | `False` | 7.2 |
| 36 | `TYR` | `545A` | `False` | 6.3 |
| 37 | `THR` | `423A` | **`True`** | 2.4 |
| 38 | `VAL` | `532A` | `False` | 5.0 |
| 39 | `LYS` | `517A` | `False` | 6.8 |
| 40 | `HIS` | `513A` | `False` | 6.0 |
| 41 | `ILE` | `422A` | **`True`** | 2.5 |
| 42 | `PHE` | `537A` | `False` | 7.5 |

---

## 6. Mapeo de Átomos (`smiles_to_pdb`)

| Índice SMILES | Índice PDB | Índice SMILES | Índice PDB | Índice SMILES | Índice PDB |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 17 | 1 | 25 | 16 | 13 | 31 |
| 18 | 2 | 23 | 17 | 12 | 32 |
| 27 | 3 | 22 | 18 | 11 | 33 |
| 24 | 4 | 21 | 19 | 10 | 34 |
| 26 | 5 | 38 | 20 | 15 | 35 |
| 37 | 6 | 36 | 21 | 8 | 36 |
| 34 | 7 | 31 | 22 | 7 | 37 |
| 9 | 8 | 30 | 23 | 2 | 38 |
| 20 | 9 | 29 | 24 | 3 | 39 |
| 16 | 10 | 28 | 25 | 4 | 40 |
| 43 | 11 | 33 | 26 | 5 | 41 |
| 42 | 12 | 32 | 27 | 6 | 42 |
| 41 | 13 | 35 | 28 | 44 | 43 |
| 40 | 14 | 39 | 29 | 1 | 44 |
| 19 | 15 | 14 | 30 | 45 | 45 |

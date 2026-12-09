<div align="center">

<img src="Ages-Distribution-Histogram-cover-rounded.png" alt="Ages Distribution Histogram cover" width="100%" />

# Ages Distribution Histogram

**Hybrid MPI + OpenMP histogram in C: MPI scatters viewers' ages across processes, OpenMP threads bin each block, and rank 0 gathers the results into bar counts.**

<p>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/MPI-00599C?style=for-the-badge" alt="MPI" />
  <img src="https://img.shields.io/badge/OpenMP-4B8BBE?style=for-the-badge" alt="OpenMP" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/ages-distribution-histogram"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/Ages-Distribution-Histogram/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

A TV channel wants to know **which age groups watch a show**. This program reads the viewers' ages from `dataset.txt`, splits the age range into a chosen number of **bars** (bins) and counts how many viewers fall into each one.

It is a **hybrid parallel** program in C that uses both levels of parallelism found on a cluster:

- **MPI** distributes the dataset across **processes** (distributed memory, one or more nodes).
- **OpenMP** splits each process's share across **threads** (shared memory, inside a node).

## ✨ Highlights

- **Root-driven data decomposition**: rank 0 reads the file, finds the maximum age and computes the bar width, then the work is spread with MPI collectives.
- **Even split with sentinel padding**: the array is padded with `-1` values to `Points_per_process × processes`, so a single `MPI_Scatter` gives every rank a block of the same size. Padding is ignored when counting.
- **Four broadcasts** share the run parameters: total size, number of bars, bar width and block size.
- **OpenMP inside each rank**: an `omp for` loop with a `static` schedule bins the rank's block.
- **`MPI_Gather`** brings the bar index of every point back to rank 0, which counts them and prints one line per bar.

## 🧠 How It Works

```mermaid
flowchart TB
    subgraph R0["rank 0"]
        A["read dataset.txt<br/>max age, Bars from stdin"] --> B["Range = ceil(max / Bars)<br/>pad with -1 sentinels"]
    end
    B -- "MPI_Bcast ×4<br/>size, Bars, Range, block size" --> S["MPI_Scatter<br/>one block per rank"]
    S --> W["every rank: OpenMP threads<br/>bin their part of the block"]
    W -- "MPI_Gather<br/>bar index per point" --> C["rank 0: count per bar, print"]
```

**Binning rule.** With `Range = ⌈max / Bars⌉`, a value *v* goes to the first bar *l* with `v ≤ (l + 1) · Range`. Bar 0 covers 0…Range, bar 1 covers Range+1…2·Range, and so on, so the top bar always ends at the maximum age or just above it.

## 🖥️ Example

`dataset.txt` holds **33 ages from 1 to 100**, one per line. Three MPI processes, 4 bars:

```console
$ OMP_NUM_THREADS=1 mpirun -np 3 ./histogram
Enter Number Of Bars
4
The Range Start With 0 , end with 25 with count 14
The Range Start With 25 , end with 50 with count 10
The Range Start With 50 , end with 75 with count 5
The Range Start With 75 , end with 100 with count 4
```

The same data with **10 bars** (bar width 10), drawn from the printed counts:

```text
  0–10   █████████  9
 10–20   ███        3
 20–30   ████       4
 30–40   █████      5
 40–50   ███        3
 50–60   ███        3
 60–70   ██         2
 70–80   █          1
 80–90   ██         2
 90–100  █          1
```

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | C99 |
| **Distributed memory** | MPI: MPI_Bcast, MPI_Scatter, MPI_Gather |
| **Shared memory** | OpenMP: omp parallel, omp for with a static schedule |
| **Build** | mpicc -fopenmp, CMakeLists.txt (CLion project) |
| **Concepts** | Hybrid MPI + OpenMP, Data decomposition with sentinel padding, Histogram binning |

## 📁 Project Structure

```text
Ages-Distribution-Histogram
├── main.c           # MPI + OpenMP histogram
├── dataset.txt      # 33 ages, one per line
└── CMakeLists.txt   # CLion project (C99)
```

## 🚀 Getting Started

**Prerequisites:** an MPI implementation (Open MPI or MPICH) and a compiler with OpenMP support (GCC or Clang).

```bash
git clone https://github.com/KhaledAshrafH/Ages-Distribution-Histogram.git
cd Ages-Distribution-Histogram
sed -i 's#/shared/dataset.txt#dataset.txt#' main.c      # see the note below
mpicc -std=c99 -O2 -fopenmp main.c -o histogram
OMP_NUM_THREADS=1 mpirun -np 3 ./histogram             # then type the number of bars
```

> [!NOTE]
> - `main.c` reads `/shared/dataset.txt`, a folder shared by the nodes of the cluster the program was run on; the `sed` line points it at the local file.
> - Keep `OMP_NUM_THREADS=1` for now: inside the OpenMP loop the bar counter and the result index are shared between threads, so 2+ threads give wrong counts (see the Roadmap). With one thread per process, `-np 1`, `2` and `3` give the exact counts for the 33 sample ages; `-np 4` misses the last age.

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf Hanafy | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Ahmed Sayed Hassan | [@AhmedSayed117](https://github.com/AhmedSayed117) |
| Samah Moustafa Hussien | [@SamahMoustafa](https://github.com/SamahMoustafa) |

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>

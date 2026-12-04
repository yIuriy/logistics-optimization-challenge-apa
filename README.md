<!-- Figures come from the Figma file "README figures" (frames 00 to 07). The animated chart comes from results/*.json. -->

<p align="center">
  <img src="docs/figures/readme-hero.png" alt="Wave Order Picking. The genetic algorithm reached 98.41% of the best official value on average, the official checker accepted 60 of 60 solutions, the run covered 30 instances of datasets B and X, and the exact algorithm proved 2 optima." width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.13%2B-2e5bd8" alt="Python 3.13 or newer">
  <img src="https://img.shields.io/badge/solver-HiGHS-167a6a" alt="Solver HiGHS">
  <img src="https://img.shields.io/badge/official%20checker-60%2F60%20accepted-1f9e8a" alt="Official checker accepted 60 of 60 solutions">
  <img src="https://img.shields.io/badge/genetic%20algorithm-98.41%25%20of%20best-d9467a" alt="Genetic algorithm at 98.41% of the best official value">
  <img src="https://img.shields.io/badge/course-APA%20%C2%B7%20UNIPAMPA-f2b33d" alt="Course APA at UNIPAMPA">
</p>

<p align="center">
  <a href="#1-the-problem">The problem</a> ·
  <a href="#2-how-we-modeled-it">How we modeled it</a> ·
  <a href="#3-results">Results</a> ·
  <a href="#4-how-to-run">How to run</a> ·
  <a href="#5-team">Team</a>
</p>

Solver for the **Wave Order Picking** problem of the [SBPO 2025 / Mercado Livre optimization challenge](https://github.com/mercadolibre/challenge-sbpo-2025), built for the APA course (Algorithm Design and Analysis) at UNIPAMPA. The team delivers two algorithms, an **exact algorithm** and a **genetic algorithm**, and both ran on the same 30 instances.

## 1. The problem

A Mercado Livre warehouse keeps items in aisles, and customer orders wait in a backlog. A picker walks the warehouse once and collects a group of orders, called a **wave**. We choose which orders go into the wave and which aisles the picker visits, so that the wave collects as many units as possible **per visited aisle**.

![A picker collects a wave of orders from the backlog and visits only the aisles it needs. The objective is units collected divided by aisles visited, under three rules: unit limits, enough stock and whole orders.](docs/figures/readme-wave-problem.png)

| Rule             | What it says                                                         |
| ---------------- | -------------------------------------------------------------------- |
| **Unit limits**  | The wave has at least `LB` and at most `UB` units in total.          |
| **Enough stock** | The visited aisles hold every unit that the orders of the wave need. |
| **Whole orders** | An order enters with all of its units or stays out.                  |

The official example has 5 orders, 5 items and 5 aisles. Its best wave collects fewer units than another valid wave, and it wins because it visits only two aisles. That trade between more units and more aisles is the heart of the problem.

![Three valid waves of the 5 × 5 example. Wave A gives 5 ÷ 2 = 2.5, wave B gives 12 ÷ 3 = 4 and wave C, the optimal one, gives 10 ÷ 2 = 5.](docs/figures/readme-comparing-waves.png)

<details>
<summary><b>Size of the instances we solved</b></summary>

| Dataset | Instances | Orders      | Aisles     |
| ------- | --------: | ----------- | ---------- |
| B       |        15 | 1.8k to 45k | 163 to 483 |
| X       |        15 | 2k to 68k   | 164 to 483 |

The formal statement and the file formats are in [docs/problem.md](docs/problem.md). The official PDFs are in [docs/reference/](docs/reference/).

</details>

## 2. How we modeled it

Both algorithms read the same instance, write the same solution format and pass through the official checker. Only the search in the middle changes. A wave is two sets of yes or no choices, one per order (`x[o]`) and one per aisle (`y[a]`).

![Pipeline from the instance file to the official checker, the two decision variables x[o] and y[a], and the model: maximize units divided by visited aisles, subject to the unit limits and enough stock for every item.](docs/figures/readme-modeling.png)

The diagram below is the same flow as a Mermaid chart, which GitHub lets you zoom and drag.

```mermaid
flowchart LR
    A["data/*.txt<br/>instance file"] --> B["instance.py<br/>read_instance"]
    B --> C{"method in<br/>configs/*.json"}
    C -->|exact| D["Dinkelbach<br/>guess λ"]
    D --> E["HiGHS solves<br/>max units − λ · aisles"]
    E -->|"maximum > 0"| D
    E -->|"maximum = 0<br/>or time limit"| G
    C -->|genetic| F["population of<br/>aisle bit vectors"]
    F --> H["tournament → crossover<br/>→ mutation → decoder"]
    H -->|"time left"| F
    H -->|"time limit"| G["solution .txt<br/>+ run .json"]
    G --> I["checker.py<br/>feasible? objective"]
```

### Exact algorithm: Dinkelbach with HiGHS

The objective is a fraction, so the exact algorithm uses the **Dinkelbach method**. It guesses a ratio λ and asks the solver [HiGHS](https://highs.dev/) for the wave that maximizes `units − λ · aisles`, a mixed integer linear program where every order and every aisle is a 0 or 1 variable. When the maximum reaches 0, no wave beats λ, and λ is the proven optimum. If the time limit ends first, the algorithm returns its best wave together with a lower bound and an upper bound for the optimum. Code in [src/order_selection/exact_algorithm.py](src/order_selection/exact_algorithm.py).

![The three steps of Dinkelbach, the three rounds on the 5 × 5 example (λ goes from 0 to 2.4 to 5) and the bounds returned when the time limit ends first.](docs/figures/readme-exact-algorithm.png)

### Genetic algorithm: one bit per aisle

The genetic algorithm writes a wave as a vector with **one bit per aisle**, where 1 means the picker visits that aisle. A decoder turns the visited aisles into the orders their stock can serve, from the largest order to the smallest, while the wave stays within `UB`. Each generation picks parents by tournament, mixes their bits by uniform crossover, flips bits by mutation and decodes the children. The best wave found is kept apart and is the final answer. Code in [src/order_selection/genetic_algorithm.py](src/order_selection/genetic_algorithm.py).

![The chromosome with one bit per aisle, the four steps of the decoder and the five steps of one generation, with the parameters of the final run.](docs/figures/readme-genetic-algorithm.png)

> [!TIP]
> The search space of the genetic algorithm has one bit per aisle (at most 483), while the exact algorithm also carries one variable per order (up to 68k). Searching only aisles keeps each individual small, and the decoder fills in the orders.

## 3. Results

The final run (commit `e957035`) used datasets B and X, 600 seconds per instance and per algorithm. The official checker accepted all 60 solutions. Each value is the objective as a percent of the best official value of the challenge.

| Dataset                | Genetic algorithm | Exact algorithm |
| ---------------------- | ----------------: | --------------: |
| B (15 instances)       |            98.92% |          58.34% |
| X (15 instances)       |            97.91% |          50.62% |
| **All (30 instances)** |        **98.41%** |      **54.48%** |

![Bar chart with the percent of the best official value for both algorithms on each of the 30 instances, next to the mean of each algorithm.](docs/figures/readme-results.png)

| What happened                                                                    |    Count |
| -------------------------------------------------------------------------------- | -------: |
| Genetic algorithm matched the best official value                                |  5 of 30 |
| Genetic algorithm at 99% or more of the best official value                      | 15 of 30 |
| Genetic algorithm at 95% or more of the best official value                      | 26 of 30 |
| Exact algorithm proved the optimum (`b_instance_0007` and `x_instance_0002`)     |  2 of 30 |
| Genetic algorithm beat the exact algorithm (the other 2 are ties at the optimum) | 28 of 30 |

The animation replays the best wave of the genetic algorithm over the 600 seconds of three instances. Two of them show the exact algorithm stopping far below the best official value, and the third is the worst result of the genetic algorithm (`x_instance_0004`, 92.97%). The dashed line is where the exact algorithm stopped.

![Animated chart. On b_instance_0012 and x_instance_0014 the genetic algorithm climbs to 98.21% and 98.98% while the exact algorithm stops at 31.3% and 11.2%. On x_instance_0004 the genetic algorithm reaches 92.97% and the exact algorithm 88.1%.](docs/figures/readme-genetic-evolution.gif)

> [!NOTE]
> The exact algorithm reached the time limit in 28 instances. In those, its result is the best wave found so far, and its upper bound shows how far the optimum could still be. The upper bounds of every instance are in [results/summary.md](results/summary.md).

<details>
<summary><b>Machine and parameters of the final run</b></summary>

| Setting           | Value                                                                            |
| ----------------- | -------------------------------------------------------------------------------- |
| Processor         | AMD Ryzen 5 4500, 6 cores, 12 threads                                            |
| Memory            | 15.8 GB                                                                          |
| Time limit        | 600 s per instance and per algorithm                                             |
| Genetic algorithm | population 50, tournament 3, mutation rate 0.002, seed 1                         |
| Execution         | exact algorithm one process at a time, genetic algorithm in 5 parallel processes |

</details>

## 4. How to run

![Three steps: install and test with uv, run a configuration file, then check a solution and open the web interface. Below, the five keys of configs/run.json.](docs/figures/readme-how-to-run.png)

You need [uv](https://docs.astral.sh/uv/), a Python package manager that also installs Python 3.13. The web interface also needs Node.js.

```bash
uv sync                                               # install
uv run pytest                                         # run the tests
uv run python -m order_selection configs/run.json     # one instance, genetic algorithm, into results/run/
uv run python -m order_selection configs/batch.json   # final run: 30 instances, both algorithms, into results/
uv run python src/order_selection/checker.py <instance> <solution>
uv run python -m order_selection.charts               # PNG charts of results/ into results/figures/
```

Every run setting (instances, algorithms, time limit, genetic algorithm parameters and output folder) lives in the JSON configuration file. Each parameter is a list, and the batch runs every combination. The final run has 60 runs of 600 seconds, which add up to 10 hours when they run one after another.

<details>
<summary><b>configs/run.json</b></summary>

```json
{
  "instances": ["data/b_instance_0001.txt"],
  "methods": ["genetic"],
  "time_limit_seconds": 600,
  "results_dir": "results/run",
  "genetic": {
    "population_size": [50],
    "tournament_size": [3],
    "mutation_rate": [0.002],
    "max_generations": [1000000],
    "seed": [1]
  }
}
```

</details>

### Web interface

```bash
cd frontend && npm ci && npm run build && cd ..
uv run python -m order_selection.server   # open http://localhost:8000
```

The page shows the final batch of `results/` and runs the genetic algorithm with parameters chosen on screen. Those runs go to `results/web/` (ignored by git), so they never overwrite the final batch. For development, `npm run dev` in `frontend/` forwards `/api` to the server on port 8000.

![Results tab of the web interface, with the mean percent of each algorithm per dataset and a bar chart per instance.](docs/figures/readme-web-interface.png)

<details>
<summary><b>Repository layout</b></summary>

```
src/order_selection/   package (instance files, exact algorithm, genetic algorithm, batch runner, CLI, charts, web server)
frontend/              React web interface (Vite, TypeScript, Recharts)
tests/                 unit and property tests
data/                  the 30 instances of datasets B and X (prefix b_ or x_) and best_objectives.csv
configs/               batch configuration files
results/               one .txt and .json pair per run, and summary.md
docs/                  problem, plan, figures, study pages (Portuguese) and official PDFs
```

The full plan, with every decision, is in [docs/plano-implementacao.md](docs/plano-implementacao.md). Team workflow and rules are in [docs/workflow.md](docs/workflow.md).

</details>

## 5. Team

<table>
  <tr>
    <td align="center" width="20%">
      <a href="https://github.com/yIuriy"><img src="https://github.com/yIuriy.png?size=160" width="96" alt="Iuri Fernandes"><br><b>Iuri Fernandes</b></a><br>
      <sub>project setup and the instance base</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/amandadiasdev"><img src="https://github.com/amandadiasdev.png?size=160" width="96" alt="Amanda Dias"><br><b>Amanda Dias</b></a><br>
      <sub>genetic algorithm and slides</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/Rafaela-06"><img src="https://github.com/Rafaela-06.png?size=160" width="96" alt="Rafaela Menezes"><br><b>Rafaela Menezes</b></a><br>
      <sub>exact algorithm</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/sidneicjr28"><img src="https://github.com/sidneicjr28.png?size=160" width="96" alt="Sidnei Jr"><br><b>Sidnei Jr</b></a><br>
      <sub>batch runner, charts and web interface</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/Dyonathan-Laner"><img src="https://github.com/Dyonathan-Laner.png?size=160" width="96" alt="Dyonathan Laner"><br><b>Dyonathan Laner</b></a><br>
      <sub>command line and final results</sub>
    </td>
  </tr>
</table>

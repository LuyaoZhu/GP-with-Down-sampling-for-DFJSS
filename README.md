# Genetic Programming with Adaptive Simulation Down-sampling for Dynamic Flexible Job Shop Scheduling

This repository provides the open-source Java implementation of Genetic Programming (GP) with adaptive simulation down-sampling for Dynamic Flexible Job Shop Scheduling (DFJSS), including the proposed **Two-Stage Iterative Down-Sampling (TS-IDS)** method.

The project is developed upon the Java ECJ evolutionary computation framework and designed to reduce computational overhead during fitness evaluation while preserving the generalization capability of evolved dispatching rules.

---

### Prerequisites & Setup

1. **Environment**: Java Development Kit (JDK 8 or higher).
2. **Project Import**:
    * This repository is pre-configured as an IntelliJ IDEA project.
    * Ensure that source files under `src/` and library dependencies under `libraries/` are correctly recognized on your build path.
3. **Core Framework**:
    * The underlying evolutionary computation functions are located in `src/ec/`.
    * The dynamic scheduling, dispatching rules, down-sampling strategies, and evaluation models are located in `src/yimei/jss/`.

---

### Project Structure

The primary code base resides in `src/yimei/`:

* `algorithms/downSampling/`: Implementations of simulation down-sampling methods, including TS-IDS parameter configurations and evaluation workflows.
* `gp/`: Core genetic programming evolutionary loop, tree representation, and genetic operators for dispatching rules.
* `simulation/`: Discrete-event simulation engines for dynamic job shop environments.
* `ruleevalulation/`: Evaluation models, fitness functions, and down-sampled state case evaluation strategies.
* `surrogate/`: Surrogate-assisted modules and down-sampled instance evaluators.
* `ruleanalysis/`: Test scripts for evolved rule analysis, program complexity metrics, and performance evaluation under unseen scenarios.

---

### Running the Proposed Method (TS-IDS)

To run GP with the proposed tournament selection with simulation down-sampling (TS-IDS):

1. Locate the configuration parameter file:
   ```text
   src/yimei/algorithms/downSampling/multitreegp-dynamic-ds.params
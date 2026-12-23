# True Quantum Random Number Generator (QRNG) & Statistical Tester

**1M1B Quantum Computing Virtual Internship | Intermediate Project**

## Project Overview

This project implements a quantum measurement-based random-bit generator using Python and Qiskit. A single-qubit quantum circuit uses the Hadamard gate to create an equal superposition, followed by measurement to generate binary outcomes.

The generated sequence is evaluated using Frequency and Runs statistical tests and compared with a classical pseudo-random number generator.

## Objectives

- Build a single-qubit quantum random-bit generation circuit.
- Generate 10,000 binary measurement outcomes.
- Evaluate the output using statistical tests.
- Compare quantum simulator output with a classical PRNG.
- Visualize experimental results.

## Technologies Used

- Python
- Qiskit
- Qiskit Aer
- NumPy
- SciPy
- Matplotlib
- Google Colab

## Methodology

1. Initialize a single qubit in state |0⟩.
2. Apply a Hadamard gate.
3. Measure the qubit.
4. Execute the circuit for 10,000 shots using AerSimulator.
5. Collect the binary outcomes.
6. Perform Frequency and Runs Tests.
7. Compare with a classical pseudo-random sequence.

## Experimental Results

| Parameter | Result |
|---|---:|
| Total bits | 10,000 |
| Zeros | 4,945 |
| Ones | 5,055 |
| Observed runs | 4,986 |
| Expected runs | 5,000.4 |
| Frequency Test p-value | 0.2757 |
| Runs Test p-value | 0.7734 |

Both statistical tests passed at the 0.05 significance level.

## Project Files

- `Quantum_Random_Number_Generator.ipynb` – Complete source code.
- `quantum_circuit.png` – Quantum circuit diagram.
- `comparison_graph.png` – Quantum and classical comparison.
- `statistical_tests.png` – Statistical test visualization.
- `QRNG_1M1B_Final_Presentation.pptx` – Project presentation.

## How to Run

1. Open the Jupyter Notebook using Google Colab.
2. Install the required dependencies.
3. Run the notebook cells in order.
4. Review the generated bits, statistical results and graphs.

## Limitations

This implementation uses Qiskit Aer Simulator rather than physical quantum hardware. The experiment demonstrates a quantum circuit simulation workflow; it does not establish physical quantum entropy or cryptographic-grade security.

Passing two statistical tests does not prove that a sequence is truly random.

## Acknowledgement

Developed as part of the 1M1B Quantum Computing Virtual Internship. Qiskit and its documentation were used as technical learning resources.


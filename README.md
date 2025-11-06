# PennyLane Device Plugin

A native PennyLane device plugin for seamless integration with Xanadu's PennyLane ecosystem.

## Overview

This project provides a PennyLane device plugin that integrates FPGA-accelerated quantum computing with the PennyLane framework, enabling seamless workflow integration.

## Features

- **Native Device Plugin**: Full PennyLane device implementation supporting standard operations
- **Seamless Workflow**: Compatible with existing PennyLane circuits and algorithms
- **Quantum Machine Learning**: QML classifier example using quantum kernels
- **Xanadu Ecosystem**: Demonstrates ability to contribute to and extend PennyLane

## Installation

```bash
pip install -r requirements.txt
```

Or install as a package:

```bash
pip install -e .
```

## Quick Start

```python
import pennylane as qml

# Use our FPGA simulator as a PennyLane device
dev = qml.device("fpga.simulator", wires=4)

@qml.qnode(dev)
def circuit():
    qml.Hadamard(0)
    qml.CNOT(wires=[0, 1])
    return qml.state()

result = circuit()
```

## Project Structure

```
.
├── pennylane_device/   # PennyLane device plugin
└── examples/          # Example demos (PennyLane integration, QML)
```

## License

MIT License


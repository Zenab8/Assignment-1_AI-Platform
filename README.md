# Assignment-1_AI-Platform

Computational Graph Structure:

INPUT
  │
  ↓ x
  │
Layer 1 (3 neurons)
  │
  ├─ Neuron 0: w00*x + b00 → ReLU → a00 ────┐
  ├─ Neuron 1: w01*x + b01 → ReLU → a01 ───┼┐
  └─ Neuron 2: w02*x + b02 → ReLU → a02 ──┼┼┐
                                         │││
Layer 2 (2 neurons)                      │││
  │                                      │││
  ├─ Neuron 0:                           │││
  │   w10[0]*a00 + w10[1]*a01 + w10[2]*a02 + b10 → Sigmoid → a10 ─┐
  └─ Neuron 1:                                                     │
      w11[0]*a00 + w11[1]*a01 + w11[2]*a02 + b11 → Sigmoid → a11 ─┘
  │
Combine Layer
  │
  ↓ a10 + a11
  │
Tanh Activation
  │
  ↓ tanh(a10 + a11)
  │
Output Layer (1 neuron)
  │
  └─ w20 * tanh_output + b20 → final_output

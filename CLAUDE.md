# CLAUDE.md - AI Assistant Guide

## Project Overview

This repository implements a **2D Kalman Filter** example in Python, based on Dr. CAN's tutorial. The Kalman filter is an optimal estimation algorithm that uses a series of measurements observed over time to produce estimates that tend to be more accurate than those based on a single measurement alone.

**Original Source:**
- Video Tutorial: https://www.bilibili.com/video/BV1dV411B7ME
- Article: https://zhuanlan.zhihu.com/p/48876718
- Author: Dr. CAN (Dr Can卡尔曼滤波)

**What it does:**
- Tracks position and velocity of a moving object in 2D space
- Demonstrates the complete Kalman filter cycle: prediction → update → correction
- Visualizes true values, measurements, prior estimates, and posterior estimates

## Repository Structure

```
2D-Kalman-Filter-Example_Dr_CAN_in_python/
├── main.py           # Main implementation of 2D Kalman filter
├── README.md         # Brief project description in Chinese
├── Figure_1.png      # Example output visualization
└── CLAUDE.md         # This file - AI assistant guide
```

### File Purposes

- **main.py** (4502 bytes, 114 lines)
  - Core Kalman filter implementation
  - Simulation of true state, measurements, and estimates
  - Visualization using matplotlib
  - Single-file, self-contained implementation

- **Figure_1.png**
  - Example output showing two subplots (speed and position)
  - Demonstrates filter performance over 30 time steps

## Technical Architecture

### Kalman Filter Implementation

The implementation follows the standard Kalman filter equations:

**Prediction (Prior):**
```python
X_prior = A @ X_posterior
P_prior = A @ P_posterior @ A.T + Q
```

**Update (Posterior):**
```python
K = P_prior @ H.T @ inv(H @ P_prior @ H.T + R)
X_posterior = X_prior + K @ (Z_measure - H @ X_prior)
P_posterior = (I - K @ H) @ P_prior
```

### State Space Model

**State Vector (X):**
```
X = [position]  (2x1 vector)
    [velocity]
```

**Key Matrices:**

1. **A (State Transition Matrix)** - 2x2
   ```
   [[1, 1],
    [0, 1]]
   ```
   - Models constant velocity motion
   - position_{k+1} = position_k + velocity_k
   - velocity_{k+1} = velocity_k

2. **Q (Process Noise Covariance)** - 2x2
   ```
   [[0.1, 0],
    [0, 0.1]]
   ```
   - Diagonal matrix with 0.1 variance
   - Represents uncertainty in the motion model

3. **R (Measurement Noise Covariance)** - 2x2
   ```
   [[1, 0],
    [0, 1]]
   ```
   - Diagonal matrix with 1.0 variance
   - Represents sensor uncertainty

4. **H (Observation Matrix)** - 2x2
   ```
   [[1, 0],
    [0, 1]]
   ```
   - Identity matrix (we observe both states directly)

5. **P (State Covariance Matrix)** - 2x2
   - Initialized as identity matrix
   - Updated each iteration to track estimation uncertainty

### Initial Conditions

```python
X0 = [[0],    # Initial position: 0
      [1]]    # Initial velocity: 1
```

### Simulation Flow

The main loop (30 iterations) performs:

1. **Generate True State** (main.py:58-63)
   - Add process noise from Gaussian distribution
   - Update true position and velocity

2. **Generate Measurements** (main.py:65-71)
   - Add measurement noise from Gaussian distribution
   - Simulate noisy sensor readings

3. **Predict (Prior Estimate)** (main.py:73-78)
   - Project state forward using motion model
   - Update covariance estimate

4. **Update (Posterior Estimate)** (main.py:80-90)
   - Calculate Kalman gain
   - Correct prediction with measurement
   - Update covariance

5. **Record Results**
   - Store all values for visualization

## Dependencies

The project uses only standard scientific Python libraries:

```python
import numpy as np          # Matrix operations, random number generation
import matplotlib.pyplot as plt  # Visualization
```

**No requirements.txt exists** - manually install:
```bash
pip install numpy matplotlib
```

## Development Workflows

### Running the Code

```bash
# From repository root
python main.py
```

**Expected Output:**
- Opens matplotlib window with two subplots
- Left subplot: Speed over time
- Right subplot: Position over time
- Each shows 4 lines: true, measured, prior estimate, posterior estimate

### Code Execution Flow

1. Initialize state vectors and covariance matrices (lines 40-54)
2. Run 30-iteration simulation loop (line 56)
3. Visualize results with matplotlib (lines 95-113)

### Modifying Parameters

Common modifications for AI assistants:

**Change simulation duration:**
```python
for i in range(30):  # Change to range(50) for more iterations
```

**Adjust process noise:**
```python
Q = np.array([[0.1, 0],   # Decrease to 0.01 for smoother motion
              [0, 0.1]])
```

**Adjust measurement noise:**
```python
R = np.array([[1, 0],     # Increase to 5 for noisier sensors
              [0, 1]])
```

**Change initial conditions:**
```python
X0 = np.array([[0],       # Starting position
               [1]])       # Starting velocity
```

### Adding Features

When extending this code, consider:

1. **Additional state variables** (e.g., acceleration)
   - Expand X to 3x1 vector
   - Update A to 3x3 matrix
   - Adjust H, Q, R, P accordingly

2. **Different motion models**
   - Modify A matrix (e.g., constant acceleration)
   - Adjust Q to match new model

3. **Partial observations**
   - Change H to observe only position: `H = np.array([[1, 0]])`
   - Adjust R to 1x1 matrix

4. **Saving results**
   - Add CSV export of tracking data
   - Save figures programmatically

## Key Conventions

### Code Style

- **Language**: Python 3.x
- **Comments**: Mix of English and Chinese
- **Naming**: Descriptive variable names in English
  - `X_true`: True state
  - `X_prior`: Prior estimate (prediction)
  - `X_posterior`: Posterior estimate (after update)
  - `Z_measure`: Measurement

### Mathematical Notation

The code follows standard Kalman filter notation:
- `X`: State vector
- `A`: State transition matrix
- `Q`: Process noise covariance
- `R`: Measurement noise covariance
- `H`: Observation matrix
- `K`: Kalman gain
- `P`: State estimate covariance

### Data Storage Pattern

Lists are used to store time series data:
```python
speed_true = []          # True values
speed_measure = []       # Measured values
speed_prior_est = []     # Prior estimates
speed_posterior_est = [] # Posterior estimates
```

### Matrix Operations

Uses NumPy for all matrix math:
- `np.dot(A, B)` for matrix multiplication
- `A.T` for transpose
- `np.linalg.inv()` for matrix inversion
- `np.eye(n)` for identity matrix

## Common Tasks for AI Assistants

### 1. Debugging Visualization Issues

If plots don't appear:
- Check `plt.show()` is called (line 113)
- Verify matplotlib backend: `matplotlib.use('TkAgg')`
- Check if running in headless environment

### 2. Improving Numerical Stability

The Kalman gain calculation (lines 80-82) can be numerically unstable:
```python
# Current implementation
K = np.dot(k1, np.linalg.inv(k2))

# More stable alternative
K = np.linalg.solve(k2.T, k1.T).T
```

### 3. Adding Data Export

Insert before visualization (after line 91):
```python
import csv
with open('results.csv', 'w', newline='') as f:
    writer = csv.writer(f)
    writer.writerow(['iteration', 'pos_true', 'pos_measure', 'pos_est'])
    for i in range(len(position_true)):
        writer.writerow([i, position_true[i], position_measure[i],
                        position_posterior_est[i]])
```

### 4. Making Plots Publication-Ready

Enhance visualization section (lines 95-113):
```python
fig, axs = plt.subplots(1, 2, figsize=(12, 5))
# Add grid
axs[0].grid(True, alpha=0.3)
axs[1].grid(True, alpha=0.3)
# Increase font sizes
axs[0].set_xlabel('Time Step (k)', fontsize=12)
axs[0].set_ylabel('Speed', fontsize=12)
# Save figure
plt.savefig('kalman_filter_results.png', dpi=300, bbox_inches='tight')
```

### 5. Adding Unit Tests

Create `test_main.py`:
```python
import numpy as np
from main import gaussian_distribution_generator, A, Q, R, H

def test_matrices_shape():
    assert A.shape == (2, 2)
    assert Q.shape == (2, 2)
    assert R.shape == (2, 2)
    assert H.shape == (2, 2)

def test_gaussian_generator():
    samples = [gaussian_distribution_generator(1.0) for _ in range(1000)]
    assert abs(np.mean(samples)) < 0.1  # Mean near 0
    assert abs(np.std(samples) - 1.0) < 0.1  # Std near 1
```

## Important Notes for AI Assistants

### Language and Documentation

- README is in **Chinese** (中文)
- Code comments are in **Chinese**
- Variable names are in **English**
- This is an **educational example** from a tutorial
- When modifying, maintain bilingual documentation if possible

### Mathematical Correctness

- The implementation follows **textbook Kalman filter equations**
- Do not "simplify" matrix operations without verification
- Covariance matrices must remain **positive semi-definite**
- Maintain numerical stability in matrix inversions

### Code Simplicity

This is a **learning example**, not production code:
- Keep it simple and readable
- Avoid over-engineering
- Prioritize clarity over performance
- Don't add unnecessary abstractions

### References and Attribution

When modifying or extending:
- Credit Dr. CAN's original work
- Link to original video: https://www.bilibili.com/video/BV1dV411B7ME
- Maintain reference to original article: https://zhuanlan.zhihu.com/p/48876718

## Git Workflow

### Current Branch Structure

- Work on feature branches with prefix `claude/`
- Branch naming: `claude/claude-md-mibjk8gq47qts86j-{session-id}`
- Always commit before pushing
- Use descriptive commit messages

### Commit Message Convention

```bash
# Good examples
git commit -m "Add CSV export functionality"
git commit -m "Fix numerical stability in Kalman gain calculation"
git commit -m "Update README with English translation"

# Avoid
git commit -m "Update"
git commit -m "Fix bug"
```

## Testing

Currently **no automated tests** exist. When adding tests:

1. Create `test_main.py`
2. Test matrix dimensions and properties
3. Test Gaussian noise generator statistics
4. Verify Kalman filter convergence
5. Compare against known analytical solutions

Run tests:
```bash
pytest test_main.py
```

## Performance Considerations

Current implementation is **not optimized** for performance:
- Single-threaded
- Small dataset (30 iterations)
- No caching or memoization
- Fine for educational purposes

For larger simulations:
- Use NumPy vectorization for multiple runs
- Consider Numba JIT compilation
- Profile before optimizing

## Quick Reference

### Running the simulation
```bash
python main.py
```

### Key variables to track
- `X_true`: Ground truth state
- `X_posterior`: Best estimate (after measurement update)
- `P_posterior`: Uncertainty in estimate
- `K`: Kalman gain (how much to trust measurement vs prediction)

### Tuning the filter
- **Increase Q**: Trust model less, adapt faster to changes
- **Decrease Q**: Trust model more, smoother estimates
- **Increase R**: Trust measurements less, rely on model
- **Decrease R**: Trust measurements more, track closely

---

**Last Updated:** 2025-11-23
**Repository:** https://github.com/liuchangji/2D-Kalman-Filter-Example_Dr_CAN_in_python
**For AI Assistants:** This document is designed to help you quickly understand and work with this codebase effectively.

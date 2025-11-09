# Modern Setup Instructions

This guide provides updated instructions for setting up the Value-Based Methods repository with modern dependencies (2024+).

## Quick Start

### 1. Create a Python Environment

You can use either conda or venv. **Python 3.9-3.11** is recommended for best compatibility.

#### Using Conda (Recommended)

```bash
conda create --name drlnd python=3.10
conda activate drlnd
```

#### Using venv

```bash
python3 -m venv drlnd
source drlnd/bin/activate  # On Mac/Linux
# or
drlnd\Scripts\activate  # On Windows
```

### 2. Install OpenAI Gym (Optional)

For the DQN examples using OpenAI Gym environments:

```bash
pip install gymnasium[box2d]
```

Note: OpenAI Gym has been renamed to Gymnasium. The new package provides better compatibility.

### 3. Install Repository Dependencies

Navigate to the python directory and install:

```bash
cd python
pip install .
```

This will install:
- PyTorch 2.0+ (for DQN agent)
- NumPy, Matplotlib, Pandas, SciPy
- Jupyter for running notebooks
- Other supporting libraries

### 4. Create IPython Kernel

Make the environment available in Jupyter:

```bash
python -m ipykernel install --user --name drlnd --display-name "drlnd"
```

### 5. Test Your Installation

Test that PyTorch is installed correctly:

```bash
python -c "import torch; print(f'PyTorch version: {torch.__version__}')"
```

## Unity ML-Agents Setup (Optional)

If you need to work with Unity environments (like the Navigation project), you have two options:

### Option A: Use Modern ML-Agents (Recommended)

```bash
pip install mlagents==0.30.0
```

### Option B: Skip Unity Environments

The DQN code works independently of Unity. You can:
- Use OpenAI Gym/Gymnasium environments instead
- Work with the DQN solution code in `dqn/solution/`
- Skip the Unity-specific projects

## Running the Code

### DQN Example (OpenAI Gym)

```bash
cd dqn/solution
# Open and run Deep_Q_Network_Solution.ipynb
jupyter notebook
```

### Navigation Project (Unity)

1. Download the Unity Banana environment for your platform
2. Update the path in `p1_navigation/Navigation.ipynb`
3. Run the notebook with the `drlnd` kernel

## Troubleshooting

### NumPy Version Conflicts

If you encounter NumPy compatibility issues:

```bash
pip install "numpy>=1.21.0,<2.0.0"
```

### PyTorch Installation Issues

For specific PyTorch installations (CPU, CUDA, etc.):

```bash
# CPU only
pip install torch --index-url https://download.pytorch.org/whl/cpu

# CUDA 11.8
pip install torch --index-url https://download.pytorch.org/whl/cu118
```

Visit [PyTorch Get Started](https://pytorch.org/get-started/locally/) for more options.

### Unity ML-Agents Issues

If you have issues with Unity environments, consider:
- Using Gymnasium environments instead for learning
- The core DQN code is platform-independent
- Unity environments are optional for understanding the algorithms

## What's Changed from Original Setup

- **Python 3.10** instead of 3.6 (3.6 is end-of-life)
- **PyTorch 2.0+** instead of 0.4.0 (major performance improvements)
- **TensorFlow removed** from core dependencies (PyTorch-only)
- **Gymnasium** recommended over deprecated OpenAI Gym
- **mlagents package** instead of manual Unity ML-Agents installation

## Next Steps

1. Open `dqn/solution/Deep_Q_Network_Solution.ipynb` to see a complete DQN implementation
2. Try the Navigation project if you have Unity environments
3. Experiment with different hyperparameters in the DQN agent

## Additional Resources

- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [Gymnasium Documentation](https://gymnasium.farama.org/)
- [Unity ML-Agents](https://github.com/Unity-Technologies/ml-agents)

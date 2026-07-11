# Free Fall with Linear Drag

An introductory computational-physics project that simulates the vertical motion of an object under gravity with a **linear drag force**.

The project studies how terminal velocity emerges, compares the numerical result with the theoretical prediction, and explores how the initial height and drag coefficient affect the motion.

## Physical model

The equation of motion is based on the balance between gravity and a drag force proportional to velocity:

```text
m dv/dt = mg - bv
```

where:

- `m` is the object mass;
- `g` is gravitational acceleration;
- `b` is the linear-drag coefficient;
- `v` is vertical velocity.

As the speed increases, the drag force grows until it balances the object's weight. At that point, acceleration approaches zero and the velocity tends towards the theoretical terminal value:

```text
terminal velocity = mg / b
```

## What the notebook explores

- numerical integration of the equation of motion;
- evolution of position and velocity over time;
- emergence of terminal velocity;
- comparison between theoretical and numerical terminal velocity;
- effect of changing the initial height;
- sensitivity to the drag coefficient;
- interpretation of numerical and physical results.

## Repository structure

```text
caída_libre_con_rozamiento.ipynb
```

The notebook contains the complete model, simulation, plots, and discussion.

## Technologies

- Python
- NumPy
- Matplotlib
- Jupyter Notebook
- Numerical time integration

## How to run

```bash
git clone https://github.com/javiergonzalvez07-star/Caida-con-rozamiento.git
cd Caida-con-rozamiento

python -m venv .venv
python -m pip install --upgrade pip
python -m pip install numpy matplotlib jupyter
```

Open `caída_libre_con_rozamiento.ipynb` and run the cells in order.

## Main learning outcomes

This project demonstrates:

- translation of a differential equation into an iterative numerical algorithm;
- comparison between analytical and simulated results;
- parameter-sensitivity analysis;
- interpretation of asymptotic physical behaviour;
- use of plots to validate a model.

## Limitations and next steps

The model uses linear drag, which is useful pedagogically but does not represent all real falling-body regimes. Possible extensions include:

- quadratic drag;
- comparison of numerical integrators;
- step-size convergence analysis;
- variable air density;
- experimental validation using recorded motion data.

## Author

**Javier Gonzálvez Sempere**  
Double Degree student in Mathematical Engineering and Physics.

- Portfolio: https://javiergonzalvez07-star.github.io/
- GitHub: https://github.com/javiergonzalvez07-star

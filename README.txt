# Ising Model

Author: Thomas Horn, s2163159@ed.ac.uk

## Overview
  Generates a 2D Ising model (NxN lattice with spin=+-1 at each site)
  Updates the model using Monte-Carlo methods: Glauber or Kawasaki dynamics

  The code supports:
    Real-time animation of lattice evolution
    Measurement of thermodynamic observables (magnetisation, energy, susceptibility, and heat capacity) over a range of temperatures
    Bootstrap error estimation
    Numba optimisation


## Dependencies

  Required Python packages:
    numpy
    pandas
    numba
    matplotlib
    LaTeX installation for figure text rendering

## Outputs

  Thermodynamic observables from simulation:
    Glauber values.csv / Kawasaki values.csv

  Plots of the observables:
    Glauber plots.png / Kawasaki plots.png

## Usage

  >> python ising.py [-h] [-a ACTION] [-t TEMPERATURE] [-m METHOD] [-s SIZE]

## Options

  -h, --help            show this help message and exit
  -a, --action ACTION   What to do with model: 'plot' (animation) or 'measure' (calculate thermodynamic observables) or 'draw' (plot observables, requires     
                        .csv files from 'measure'). Default='plot'
  -t, --temperature TEMPERATURE
                        Thermal energy of system (k_B * T). Default=1.5
  -m, --method METHOD   Monte-Carlo update method: 'glauber' or 'kawasaki'. Default='glauber'
  -s, --size SIZE       NxN size of lattice. Default=50
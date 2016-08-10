# FIND_ME

Find_me is optimization software for minimum energy structure **under development**.

## Our Goal

Input element and atoms number, 

via optimization method, and [VASP](http://www.vasp.at/), 

with calculation and optimization, 

it output the global minimum energy structure.

## Did

### A wrap for VASP

As you see in [POSCAR example](https://github.com/zh19970205/find_me/blob/master/test/H2O/POSCAR), 
We define a format to get the true POSCAR for VASP, 
with parser [shared.py](https://github.com/zh19970205/find_me/blob/master/shared.py). 
So we get a python function with structure parameters(positions of atoms) as arguments, 
which call VASP and return energy.

## Some Test

## About repo

- please ignore README.md
- shared.py is wrap of VASP
- surf_energy.py is is calculate energy with random structure, just for test
- pso_find_me.py is


## TODO

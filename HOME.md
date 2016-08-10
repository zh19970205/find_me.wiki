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

#### A Test

Try:
```
# git clone git@github.com:zh19970205/find_me.git
...
# cd find_me
# ./get_data.sh H2O
# python
...
>>> from shared import get_energy
>>> get_energy([1,1,1],0,0)
-10.57472652
```

POSCAR:
```
H2O
1.00
5       0       0
0       5       0
0       0       5
H       O
2       1
cart
0.00    0.00    0.00
{(a)}   0.00    0.00
{(b)}   {(c)}   0.00
{{
precision       2
vars
a       0.1     2
b       -2      2
c       0.1     2
}}
```

#### instruction for POSCAR

- {...} means this should be replace before calling VASP, and inside it, you can write expression like {(r)*cos(theta)}, this is useful if you know about some symmetry of the structure
- variables should be in (...), for parsing easier
- inside {{...}}, there is some options, eg: precision means decimal places, 
there are some options for random search: cores and times(the totally structure you will calculate is cores*times), 
there are some options for pso: omega, phip, phig.
- after vars, there is variables and its domain

#### Attention

find_me need VASP without mpi, or there will be conflict between mpi in VASP and it in find_me. 
It is general knowledge that parallel program isn't as efficient as serial program. 

![http://cms.mpi.univie.ac.at/vasp/vasp/img49.png](http://cms.mpi.univie.ac.at/vasp/vasp/img49.png)

so we decide to give the parallel chance to optimization method, for its good parallel performance. 

So please compile a version without mpi for VASP and rename it as "vasp_without_mpi" and put it into $PATH

## About repo

- please ignore README.md
- shared.py is wrap of VASP
- surf_energy.py is is calculate energy with random structure, just for test
- pso_find_me.py is


## TODO

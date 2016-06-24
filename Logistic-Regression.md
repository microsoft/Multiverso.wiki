# Logistic Regression

This tool is a distributed implementation of the Logistic Regression with (Asynchronous) Stochastic Gradient Descent and FTRL-Proximal algorithm on top of Multiverso. 

Follow the [build guild]() to download and install firstly.

##How to run

For single machine training, run 
```
LogisticRegression config_file_path
```

To run in a distributed environment, run with [MPI](https://www.open-mpi.org/doc/v1.8/man1/mpirun.1.php)
```
mpirun -m $machine_file LogisticRegression config_file_path
```


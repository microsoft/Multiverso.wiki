# Word Embedding

The Distributed Word Embedding tool is a parallelization of the Word2Vec algorithm on top of our DMTK parameter server. It provides an efficient "scaling to industry size" solution for word embedding.

For more details, please view our website [http://www.dmtk.io](http://www.dmtk.io).

##How to install

Linux Installation

```
git clone https://github.com/Microsoft/multiverso.git 

cd multiverso/Applications/WordEmbedding

cmake CMakeLists.txt

make
```

Windows Installation

  1) Get and build the DMTK Framework multiverso.

  2) Open Multiverso.sln, change configuration and platform to Release and x64, set the include and lib path of multiverso in WordEmbedding project property.
 
  3) Enable openmp 2.0 support. To set this compiler option in the Visual Studio development environment,you need to:

     1. Open the **project's Property** Pages dialog box.

     2. Expand the **Configuration Properties** node.

     3. Expand the **C/C++** node.

     4. Select the **Language property** page.

     5. Modify the **OpenMP Support property**,change to "yes".

  4) Build the solution.

### How to run

For single machine training, run 
```
set param_name = param_value

WordEmbedding.exe -param_name %param_name% 
```

To run in a distributed environment, run with [MPI](https://www.open-mpi.org/doc/v1.8/man1/mpirun.1.php),you can create a run.cat like that:
```
set param_name = param_value

mpiexec.exe -machinefile machine_file_path -port port_number WordEmbedding.exe -param_name %param_name% 
```

### Configure file

### Basic model configure

### Parameter server configure

### FTRL model configure

### File configure

### Reader Configure

### Other configuration

## Performance


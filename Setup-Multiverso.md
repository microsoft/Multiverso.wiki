# Setup Multiverso

You can build the source code of Multiverso and install on your machines. This page gives the installation guide. To get Multiverso source code, run

```
git clone https://github.com/Microsoft/multiverso.git
```

### Windows

You need a 64 bit Windows for using Multiverso.

Multiverso depends on MPI. Please install the latest version of [MSMPIv7(windows)](https://msdn.microsoft.com/en-us/library/windows/desktop/bb524831(v=vs.85).aspx) firstly.

Open the `Multiverso.sln` with [Microsoft Visual Studio 2013](https://www.visualstudio.com/downloads/download-visual-studio-vs) and build.

### Ubuntu

Run 
```
sudo apt-get install libopenmpi-dev openmpi-bin build-essential cmake git
git clone https://github.com/Microsoft/multiverso.git && cd multiverso
mkdir build && cd build
cmake .. && make && sudo make install
```
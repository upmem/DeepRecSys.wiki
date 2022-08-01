# Install DeepRecSys requirements

- Clone DeepRecSys
- Remove versions from [pip_requirements.txt](https://github.com/harvard-acc/DeepRecSys/blob/master/build/pip_requirements.txt)
- Remove mkl-fft, mkl-random (unneeded as we're going to install the full mkl)
- Remove backports.functools-lru-cache, torchviz (not on conda)
- Remove pytorch
- Make new conda env
- `mamba install --file build/pip_requirements.txt`
- `pip install backports.functools-lru-cache torchviz`

# Compile Pytorch

- Clone and move to [pytorch v1.12.0](https://github.com/pytorch/pytorch/tree/v1.12.0-rc8) folder
- `mamba install astunparse numpy ninja pyyaml setuptools cmake cffi typing_extensions future six requests dataclasses`
- `mamba install mkl mkl-include`
- `export CMAKE_PREFIX_PATH=${CONDA_PREFIX:-"$(dirname $(which conda))/../"}`
- `BUILD_CAFFE2=1 USE_NATIVE_ARCH=1 python setup.py install`

The "all opts" benchmarks is compiled with
- `USE_MKLDNN=1 BUILD_CAFFE2=1 USE_NATIVE_ARCH=1 USE_DISTRIBUTED=1 USE_MPI=1 MKL=OMP BLAS=MKL MKLDNN_CPU_RUNTIME=OMP`

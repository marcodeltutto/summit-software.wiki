Log in to Summit

```
module load python/3.7.0
module load gcc/4.8.5
module load cuda/9.2.148
```

```
pip install keras_applications==1.0.4 --no-deps --user
pip install keras_preprocessing==1.0.2 --no-deps --user
```

## Install Bazel
```
wget https://github.com/bazelbuild/bazel/releases/download/0.18.0/bazel-0.18.0-dist.zip
mkdir bazel
cd bazel
unzip ../bazel-0.18.0-dist.zip
./compile.sh
```
Copy the executable to your local bin/ directory:
```
cp  output/bazel /ccs/home/${USER}/.local/bin/
cd ..
```

## Install NCCL
```
cd nccl/
git checkout v2.4.2-1
make -j src.build CUDA_HOME=$CUDA_DIR
make pkg.txz.build CUDA_HOME=$CUDA_DIR
tar -xf build/pkg/txz/* -C ..
cd ..
ln -s nccl_2.4.2-1+cuda9.2_ppc64le nccl2
```

```
export CUDNN_DIR=$CUDA_DIR
```

## Install Tensorflow
```
git clone --recursive https://github.com/tensorflow/tensorflow
git checkout v1.12.0 
./configure
```

Export these variables to make our life just a little bit easier:
```
export CUDA_VER=9.2
export CUDNN_VER=7.5.0
export NCCL_VER=2.4.2-1
export TF_CUDA_VERSION=$CUDA_VER
export CUDA_TOOLKIT_PATH=$CUDA_DIR
export TF_CUDNN_VERSION=$CUDNN_VER
export CUDNN_INSTALL_PATH=$CUDNN_DIR
export TF_NCCL_VERSION=$(echo $NCCL_VER | cut -d. -f1,2)
export NCCL_INSTALL_PATH=$(pwd)/../nccl2
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:$CUDA_DIR/lib64/stubs
```

```

bazel build -c opt --config=cuda tensorflow/tools/pip_package:build_pip_package
```


module load gcc/4.8.5
module load cuda/9.2.148

mkdir summit_tf
cd summit_tf
PY_VER=3.6
CONDA_VER=5.2.0
TF_VER=1.12.0
CUDA_VER=9.2
CUDNN_VER=7.5.0
NCCL_VER=2.4.2-1
BAZEL_VER=0.18.0

export PYTHON_BIN_PATH=/autofs/nccs-svm1_sw/summit/.swci/0-core/opt/spack/20180914/linux-rhel7-ppc64le/gcc-4.8.5/python-3.7.0-ei3mpdncii74xsn55t5kxpuc46i3oezn/bin/python
export PYTHON_LIB_PATH=/ccs/home/${USER}/.local/lib/python3.7/site-packages/
export CUDA_VER=9.2
export CUDNN_VER=7.5.0
export NCCL_VER=2.4.2-1
export TF_CUDA_VERSION=$CUDA_VER
export CUDA_TOOLKIT_PATH=$CUDA_DIR
export TF_CUDNN_VERSION=$CUDNN_VER
export CUDNN_INSTALL_PATH=$CUDNN_DIR
export TF_NCCL_VERSION=$(echo $NCCL_VER | cut -d. -f1,2)
export NCCL_INSTALL_PATH=$(pwd)/../nccl2
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:$CUDA_DIR/lib64/stubs
```
module load python/3.7.0
module load cmake/3.6.1
module load cuda/9.2.148
module load hdf5/1.8.18
```

```
pip install numpy --user
pip install scikit-build --user
pip install torchvision --user
```

Instructions adapted from https://developer.ibm.com/tutorials/install-pytorch-on-power/

```
pip install certifi cffi numpy setuptools wheel pip pyyaml --user
```

```
git clone --recursive https://github.com/pytorch/pytorch
cd pytorch
python setup.py bdist_wheel
pip install dist/<torch wheel file name>.whl --user
```
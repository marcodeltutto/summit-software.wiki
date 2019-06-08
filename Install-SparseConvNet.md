SparseConvNet: https://github.com/facebookresearch/SparseConvNet

Google SparseHash is needed first:
```
git clone https://github.com/sparsehash/sparsehash.git
cd  sparsehash
./configure -prefix=/ccs/home/${USER}/.local
make -j
make install
```

Then install SparseConvNet:
```
git clone https://github.com/facebookresearch/SparseConvNet.git
cd  SparseConvNet
python setup.py build -j 128
python setup.py install --user
```

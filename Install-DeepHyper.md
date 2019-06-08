DeepHyper: https://deephyper.readthedocs.io/en/latest/index.html

```
module load python/3.7.0
module load gcc/4.8.5
module load py-scipy/0.18.1-py3
pip install Cython --user
pip install scikit-learn --user

git clone https://github.com/deephyper/deephyper
cd  deephyper
```
Comment out the requirement for tensorflow in `setup.py` if you don't have tensorflow. You won't be able to run the provided examples though.
Finally:

```
pip install -e . --user
```
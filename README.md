
# Calysto Hy

Calysto Hy is a Hy kernel for Jupyter based on [Metakernel](https://github.com/Calysto/metakernel). [Hy is a language](https://github.com/hylang/hy) that converts Lisp-like syntax to Python semantics.

This kernel is based on [bollwyvl/hy_kernel/](https://github.com/bollwyvl/hy_kernel/) That kernel treats Hy as a Python preprocessor, and can therefore use the standard IPython tools. Calysto Hy treats Hy as a full language. Because of this, it uses the MetaKernel to gain magics, shell, parallel processing, etc.

This is a fork of [Calysto/calysto_hy](https://github.com/Calysto/calysto_hy), updated to support **Hy 1.0+**.

## Requirements

- Python 3.8+
- Hy >= 1.0.0
- MetaKernel
- toolz

## Install

```shell
pip install git+https://github.com/rdhyee/calysto_hy.git
python -m calysto_hy install
```

If installing into the system, you may want to:

```shell
sudo pip install git+https://github.com/rdhyee/calysto_hy.git
sudo python -m calysto_hy install
```

Or into your personal space:

```shell
pip install git+https://github.com/rdhyee/calysto_hy.git --user
python -m calysto_hy install --user
```

Or into a virtualenv, when it is already activated:

```shell
pip install git+https://github.com/rdhyee/calysto_hy.git
python -m calysto_hy install --sys-prefix
```

### Optional: Enhanced Code Completion

For full code completion via [jedhy](https://github.com/ekaschalk/jedhy), install it separately:

```shell
pip install git+https://github.com/ekaschalk/jedhy.git
```

Note: jedhy is optional. Calysto Hy includes a built-in fallback completer that works without it.

## Use

```shell
jupyter console --kernel calysto_hy
```

You can use Calysto Hy in Jupyter notebook by selecting the "Calysto Hy" kernel. See example [notebooks](https://github.com/rdhyee/calysto_hy/tree/master/notebooks).

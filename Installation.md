# Installation

### Dependencies

This library requires python >= 3.8, [Node](https://nodejs.org/en/), and
the [JIFF library](https://github.com/multiparty/jiff).

### Configure environment

Once you have python >= 3.8 installed, set up a virtual environment as
follows. The script below assumes that your python >= 3.8 executable is 
called `python3`, but it could also be called `python3.x` depending on
your environment:

```shell
> cd congregation
> python3 -m venv venv
> source venv/bin/activate
(venv) > pip install -r requirements.txt
export PYTHONPATH=$PYTHONPATH:<path/to/congregation>
```

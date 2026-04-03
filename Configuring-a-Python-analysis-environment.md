To set up `impisc` for use on the ground,
you need to configure a virtual environment and install the `impisc` Python package.

First, if needed, install the `uv` version management tool:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv self update
```

Now, go to the directory you want to perform analysis in,
and create a virtual environment:
```bash
uv venv --python (whatever version)
source .venv/bin/activate
```

Finally, install the `impisc` package from GitHub in your newly-created venv:
```bash
uv pip install git+https://github.com/umn-impish/impisc.git[dev]

# Optionally install some helpful packages for later analysis
uv pip install jupyter matplotlib numpy scipy astropy
```

You should be able to run the [example code](https://github.com/umn-impish/impisc/wiki/Taking-debug-data#acquiring-and-reading-spectrum-data) from the debug data guide, now.
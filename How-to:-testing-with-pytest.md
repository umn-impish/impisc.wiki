# `pytest` basics

We use [`pytest`](https://docs.pytest.org/en/stable/) for Python code testing.
It is straightforward to get set up, but requires specific formatting.

Say you want to add a test to `impisc`. Assume that you've cloned the repository and set up an appropriate `venv`.

Now say your module is in `impisc/module`. Make a test file in `impisc/module`:

```bash
mkdir -p impisc/module
touch impisc/module/test_module.py
```

Now you can edit the tests in that file. You don't need to call any functions, just define them and `pytest` will take care of the rest. An example of tests can be found in [`impisc/i2c/tests/test_ds3231.py`](https://github.com/umn-impish/impisc/blob/main/impisc/i2c/tests/test_ds3231.py). You can split the test files up by module, hardware device, or whatever else seems sensible.

Pytest also has some "quickstart" guides, like this one: https://docs.pytest.org/en/stable/example/simple.html

If your tests work, you should see green output when you run them, like this:
<img width="647" height="249" alt="image" src="https://github.com/user-attachments/assets/ce265b28-5aab-4fd4-b7aa-c7d19304207c" />


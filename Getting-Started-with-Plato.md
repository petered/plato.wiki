To use Plato from within your project, use the following to install Plato and its dependencies: (You probably want to do this in a virtualenv with the latest version of pip - run `virtualenv venv; source venv/bin/activate; pip install --upgrade pip;` to make one).

```
pip install -e git+http://github.com/petered/plato.git#egg=plato 
pip install -r venv/src/plato/requirements.txt
```
**That's it.  You've installed Plato.**  To verify that everything works, try running the Variational Autoencoder demo: 
```
python venv/src/plato/tools/va/demo_gaussian_vae.py 
```
After some time spent on compilation, a window should pop up, visualizing samples from a Variational Autoencoder as it learns on MNIST data.  For a more thorough test, go 
```
cd venv/src/plato
py.test
```
All tests should pass in about 8 minutes.

You can at this point either use the project from within an IDE (like PyCharm), or keep running things from terminal.  If you run from terminal, the next time you return to the project, you just need to get into the virtual environment again.  You can do that by running:
```
cd path/to/plato/project  # Which you obviously replace by your actual path to the project
source venv/bin/activate  # This will get you inside the venv.
```
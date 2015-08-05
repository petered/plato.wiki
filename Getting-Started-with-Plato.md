To get started (Works on OSX, and maybe Linux):

1. Open a terminal.
1. Make sure you have virtualenv (run `virtualenv` to check).  If you do not, run `sudo pip install virtualenv`
1. Now, cd to whatever folder you store your projects in, and run the following commands in terminal:
```
git clone https://github.com/petered/plato.git
cd plato
source setup.sh  # This installs a bunch of stuff, and may take some time.
```
You should now be in the virtual environment (there should be a little `(venv)` on the left side in the terminal).  To see if everything worked, try running the Variational Autoencoder demo: 
```
python plato/tools/va/demo_gaussian_vae.py 
```
A window should pop up, visualizing an RBM as it learns on MNIST data.

You can at this point either use the project from within an IDE (like PyCharm), or keep running things from terminal.  If you run from terminal, the next time you return to the project, you just need to get into the virtual environment again.  You can do that by running:
```
cd path/to/plato/project  # Which you obviously replace by your actual path to the project
source venv/bin/activate  # This will get you inside the venv.
```
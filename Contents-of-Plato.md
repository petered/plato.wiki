To separate the messy, experimental stuff from the clean, reuseable stuff, we've separated the repo into several packages, which should be split off into separate repos once things mature.  The packages are as follows:

**plato** - Contains a very nice framework built on top of theano, primarily for doing deep learning stuff.  Things in here should in theory be nice, clean, and tested.

**utils** - Various utilities that don't involve theano (for loading datasets, doing numpy operations, comparing predictors, etc)

**experimental** - Various scripts and experiments.  Don't expect much hygene here.

**general** - Generally useful things that don't necessairily relate to machine learning.  Things here should be nice and individually useful, and probably just included in python/numpy one day.

**plotting** - Code related to plotting - this should be moved out to a separate repo once it's satisfactory and stable.

Dependency:
```
experimental --> plato --> utils --> general
  |                                    /\
  '----------> plotting ---------------'
```
Arrow from A to B indicates "A imports from B, but B doesn't import from A"

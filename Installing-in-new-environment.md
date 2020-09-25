### Create new environment with python 3.7 

`$ conda create -y --name pyfish python=3.7`

#### Activate the environment

`$ conda activate pyfish`

#### Install the package
    $ git clone https://github.com/tee-lab/pyFish.git
    $ cd pyFish
    $ python setup.py install
or

    $ python -m pip install git+https://github.com/tee-lab/pyFish.git

### Testing the installation
Run the provided notebook files or use one of these methods provided below to test the package.
##### Method 1
The test codes will run the analysis on one of the provided data and save the results in the `current/working/directory/results` folder.

```
$ conda activate pyfish
(pyfish)$ python
```
```
>>> import pyFish
>>> import pyFish.tests
>>> pyFish.tests.sclar_test()
>>> pyFish.test.vector_test()
```
If the above lines of codes run without error and save the results in `results` folder then the package is installed successfully.

##### Method 2
Clone the repo if not already done
`$ git clone https:github.com/tee-lab/pyFish.git`
```
$ cd pyFish/notebooks
$ conda activate pyfish
(pyfish) $ python test_code.py
```
If `test_code.py` runs without giving error and the results are saved in `results` folder then the package is installed successfully.

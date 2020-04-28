
You can easily run DeepDIG against any other dataset or pre-trained model. You just need to make sure to follow the same format with our developed. 

1. For each dataset, you need to develop an Autoencoder and name it `ae.py` e.g., look at [this](https://github.com/hamidkarimi/DeepDIG/blob/master/PreTrainedModels/MNIST/ae.py) for MNIST.

2. [utils.py](https://github.com/hamidkarimi/DeepDIG/blob/master/PreTrainedModels/MNIST/utils.py) for a dataset contains four functions. `get_original_data` returns data and labels of a train or test set based on the argument. `get_class_specific_data` takes an index of a class (e.g., 1 for _Trouser_ in FashionMNIST) as well as split (test and train) and return the relevant data. `save_samples` function saves samples (images) in a given directory (it uses `imshow` function in `utils.py`)

3.   
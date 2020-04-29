`project-dir`: This is the path to the project directory where the data and results are.

`dataset`: The name of the dataset. Currently, it can be 'MNIST', 'FASHIONMNSIT', or 'CIFAR10'.

`pre-trained-model`: The name of the pre-trained model. For MNIST and FASHIONMNIST it can be either 'CNN' or 'FCN' and for CIFAR10 'GoogleNet' or 'ResNet'. 

`dropout`: The amount of dropout in the range [0,1].

`lr`: The initial learning rate.

`step-size-scheduler`: The number of steps for enforcing learning rate decay (see [here](https://pytorch.org/docs/stable/_modules/torch/optim/lr_scheduler.html#StepLR)).

`gamma-scheduler`: decay rate of learning rate (see [here](https://pytorch.org/docs/stable/_modules/torch/optim/lr_scheduler.html#StepLR)).

`cuda`: Enter _True_ if you want to use CUDA (GPU) and _False_ otherwise. Also, the program checks if cuda is available, so for better performance leave this as True unless you do not want to use cuda at all. 

`steps`: The number of steps for running the training. 

`batch_size` : Input batch size for training. 

`middle-point-threshold`: You can set parameter beta in [Algorithm 1](https://arxiv.org/pdf/1912.11460.pdf) using this argument. Essentially, if the difference between prediction probabilities of classes _s_ and _t_ is for an instance is less than this value, the instance is considered as a _borderline sample _. 
                    
`alpha`: Coefficient of target loss in Equations (1) and (2).

`num_classes`: The number of classes. This value is 10 for all three datasets i.e. MNIST, FASHIONMNSIT, and CIFAR10.

`classes`: The classes _s_ and _t_ for investigation. Classes start from 0 to n-1 where n is the number of classes in the input dataset e.g., enter "4;8" for _Coat_ and _Sneaker_  in FASHIONMNIST dataset.

`save_samples`: When this flag is set to 'True', generated samples will be saved on disk (in the directory entered in `project-dir`) and 'False' otherwise.

`pre-trained-model-input-shape`: The shape of the input data of the pre-trained model.  For MNIST and FASHIONMNIST, the value is "1;28;28" and for CIFAR10 is "3;32;32"

`num-samples-trajectory`: The number of samples generated in the trajectory line between xi and xj (x(t)=t*xi+(1-t)*xj"). This argument corresponds to variable _k_ in [Equation (4)](https://arxiv.org/pdf/1912.11460.pdf).
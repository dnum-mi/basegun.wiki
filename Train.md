All code for training is in [this repo](https://github.com/datalab-mi/Basegun-lab/tree/main/training).

# 1. Data preparation

## 1.1 Train / Validation

The [[Dataset]] already contains train/val subfolders.

## 1.2 Formatting

The images, to enter the network, must respect certain constraints:

- have only 3 channels
- be a precise size (depends on the DL model chosen, see section “3. Model choice”)
- be normalized in the same way as ImageNet

For these reasons we apply these transformations to the images of train and val.

## 1.3 Data augmentation

To increase the quality of training, we artificially increase the number of images that the neural network will see during training. At each epoch, the entire train dataset will undergo the following transformations:

- random rotation of +- 5°
- random perspective
- colorimetric distortions on brightness, saturation and contrast.

> NB: We do not apply vertical axial symmetry, often common in DL training, because **our images are not symmetry invariant**: the left side of arms is often not the same as the right side.


# 2. DL model choice

By making a state of the art of classification models at the end of 2021, we notice that there are very few light models (<100M parameters) being better than EfficientNet. These are EfficientNetV2, FixEfficientNet and NoisyStudent. But [by studying their papers more closely](https://www.notion.so/Recherches-Machine-Learning-395831933cae492b84e46282196da432), we see that these adaptations are not relevant for the Basegun project.
Therefore we use a classic EfficientNet for a start.

Images entering EfficientNet must have a fixed size, listed in this table:

| EfficientNet Version | Input size | Recommended before crop size (optional) |
| --- | --- | --- |
| B0 | 224 | 256 |
| B1 | 240 | 256 |
| B2 | 288 | 288 |
| B3 | 300 | 320 |
| B4 | 380 | 384 |
| B5 | 456 | 489 |
| B6 | 528 | 561 |
| B7 | 600 | 633 |

# 4. Choice of parameters

- number of Epochs: at random, to be adjusted with training
- batch_size: the maximum 2^x value fitting in the GPU memory of the machines that we will use for training. This is recommended by [research](https://arxiv.org/pdf/1506.01186.pdf) in ML.
- type of optimizer: Adam is generally recommended because it adapts quite well on its own. A friend who does Pytorch in Computer Vision recommended me the [AdamW](https://pytorch.org/docs/stable/generated/torch.optim.AdamW.html) variant which apparently performs better in Pytorch than the Basic Adam.
- type of learning rate: this same friend recommended an LR type One Cycle. [Reading articles](https://towardsdatascience.com/finding-good-learning-rate-and-the-one-cycle-policy-7159fe1db5d6) about this, it does seem like a solution recommended by the [scientific literature ](https://arxiv.org/pdf/1506.01186.pdf).

# 5. Model evaluation

## During training
We log the training and validation phases accuracy and loss at each Epoch to Tensorboard and visualize the curves.

## Post training
* We write to a file details.txt the accuracy, precision, recall on val dataset and parameters used for the training of this model
* We write the confusion matrix (format .csv) on val dataset
* We write a .csv file containing for each image of val dataset, the probability output by the model to belong to each class. This file can be used later to visualize easily images of class X being confused with Y.
* We can highlight the parts of images being responsible of the predicted result by using a GradCam code we implemented.

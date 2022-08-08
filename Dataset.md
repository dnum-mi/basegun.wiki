Currently we only have **one dataset** for Basegun project.
It is made of **images**, for **classification task**.

# Origin of images
Some images were obtained through partenarships with gun sellers or governmental databases.

**Gun sellers:**
* [NaturaBuy](https://www.naturabuy.fr/)
* [Cybergun France](https://cybergun.com/) for dummy weapons

**Governmental databases**
* [Army Museum](https://www.musee-armee.fr/accueil.html)
* [Ministry of Culture](https://www.pop.culture.gouv.fr/) - Base Joconde

For privacy reasons we cannot disclose more details of the origin of the images and method of collection, for more information please contact datalab@interieur.gouv.fr or ask access to [this repo](https://github.com/datalab-mi/Basegun-lab/tree/main/dataset).

# Quality verification
## Labelling
Most images have gone through the labellisation interface of Dataiku. Labellers were members of the Ministry of the Interior with varied knowledge levels in firearms identification. Therefore the labelling task could not require too much expert knowledge.
Since gun websites already categorize their images, when scraping images we automatically reassigned them to the most appropriate folder among the classes we arbitrarily decided to use.  
For each of these classes, we decided to ask labellers to put in one of 2 categories : "valid image" or "invalid image". A valid image must contain the entire firearm in the image frame, the firearm should be complete (no missing parts), finally there should be only one firearm per image. Any other image is invalid.  
For images where we had doubts on their classification, we asked firearm expects from [SCAE (French regulation of firearms)](https://www.interieur.gouv.fr/Le-ministere/Secretariat-general/Service-central-des-armes-et-explosifs/Presentation-du-SCAE) to help us categorize them.

## Automatic reassignment
In the first versions of the dataset we have for sure a few images which are assigned in the wrong class. Therefore, once we have a correct first version of classifier model, we will run it on the dataset to try to detect firearms which were put in the wrong category.

# Dataset organisation
The dataset main folder has 2 subfolders:
* train: images reserved for the training of ML model, which will teach it how to improve its predictions
* val: images reserved for evaluating the quality of ML model during and after the training.

We choose from the beginning to separate the train/validation subsets for the following reasons:
* we can manually check the correct distribution of firearm images in validation, for example that in the “other gun” category there are not only Derringers
* Pytorch (the Python ML framework we use for training Basegun models) basically expects the Dataset to be organized like this
* if train/val datasets are fixed (and not created randomly) we are sure 2 training with the same parameters will be done in the exact same conditions.

Then, for each train/val folder, we have one subfolder for each class we have decided to use for the classification task. For instance, in dataset v0 each train/val folder has 10 subfolders.

# Dataset versions

A copy of each of these versions have been stored in 2 places:
* a private OVH data storage container "basegun"
* the Ministry of Interior NAS of DNUM direction.

## v0
* [[10 classes|The 10 firearm typologies in Basegun]]
* no exact duplicates (verified with image hash)
* no artificially created image
* limiting the number of images to max 5000/class
* separation train/val : 80/20
* final number of images in each class (light blue=val, dark blue=train):
![dataset-v0](https://user-images.githubusercontent.com/24997639/155361321-415ef8f9-a556-4a74-9a5e-7e80dafa4b47.png)

## v1
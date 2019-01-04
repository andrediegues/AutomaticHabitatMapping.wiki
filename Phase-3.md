# Optic Predictive Modelling

Here we explain how we train and test the models. Since we're adding Dropout to the VGG16 and not on the InceptionV3, DenseNet or ResNet50 we used different filenames that you can find in the notebook folder in [src](https://github.com/andrediegues/AutomaticHabitatMapping/tree/master/src): VGGTraining.ipynb and CNNTraining.ipynb

### Preparing the training environment

First we need to create directories for the train and validation sets and, within them, a sub-folder for each classification. The function `createDirectoryEnvironment` deals with this problem.

### Training the Models

To start training the models just change the `name` variable to your weight name and change the `batch_size` to a value that your processing unit can handle (in my case Resnet50 and InceptionV3: 16; DenseNet: 8; VGG16: 1; using a Nvidia GeForce GTX 1050 Ti)

If you're running the VGGTraining.ipynb, you only need to change the name of the weight file in this line:

`best_checkpoint = ModelCheckpoint('./weights/lr0_1vgg16_cp.h5', monitor='val_acc', save_best_only=True, verbose=1)`

Afterwards just train the model.

### Testing the Models

Similarly, using the notebook CNNTesting.ipynb, we create the test environment using the `createTestDirectory` function. Afterwards, just change the path to your weights and run. If you wanto to test a VGG16 model run from 'VGG16 with Dropout' and change the value of `name` to the path of the weight.

After running the notebook you should have available in your working directory a CSV file with the predictions performed.

P.S.: In case of any doubts, the Fine-Tuning.ipynb notebook available in [test](https://github.com/andrediegues/AutomaticHabitatMapping/tree/master/test) contain more code.
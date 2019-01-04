# Sidescan Sonar Predictive Modelling
**IN PROGRESS**

1. Split the sidescan images in subimages (check SSS.ipynb) **DONE**
***
2. Read the labels sidescan sonar (the CSV generated in Phase 4) 
3. Train a CNN with high learning rate (example: 0.1):
   1. From scratch 
   2. Using ImageNet weights
4. Test the model with new data
5. If it doesn't work:
   1. Try with different learning rates 
   2. Try oversampling
   3. Cross-Validation

You may encounter errors such as "Input is of dimension 1, expected 3", which means that the model only accepts RGB images, which have 3 dimensions, and you are feeding grayscale images, which only contains 1.

To solve this you can use OpenCV conversion methods: cv2.cvtColor(image, cv2.COLOR_BGR2GRAY). This creates a RGB image.
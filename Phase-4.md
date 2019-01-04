# Associating sidescan sonar images to optic images

Using the AssociatingOpticAndSSS.ipynb notebook, we calculate the distance between each point of a sidescan sonar subimage with every optic image. In case the sidescan sensor covers 60 meters the maximum distance between the photo to the sidescan subimage must be 3.5 meters, if it cover 100 meters then this distance can be up to 5 meters. This control is essential to not occur overlapping of classifications between 2 sidescan subimages.

To run the notebook just change the paths along the code.
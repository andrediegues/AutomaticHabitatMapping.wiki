# Image Retrieval and Processing

In [src](https://github.com/andrediegues/AutomaticHabitatMapping/tree/master/src), you can find the code and notebooks that were used. For this phase, we first need to export the images from Neptus MRA by using the "VideoToFrames" exporter for optic images and the "Filtered sidescan" exporter for sidescan sonar images. in both these exporters, you will need to choose the roll, pitch and altitude values from which you want to filter the data. These values should be considered with respect to the turbidity of the water when retrieving and should match the altitude of the plan.

After running the exporters, a CSV file is generated with info of the state of the AUV (roll, pitch, altitude, latitude, longitude, timestamp, etc). The photos that were in the values introduced in the exporter are copied to a folder inside mra directory. 

If the photos are going to be annotated by biologists, you need to enhance these images to improve visibility.
To apply the image enhancement use the CV.ipynb notebook that perform 2 algorithms:
* White Balance: Max-White algorithm
* Contrast Stretching using the HSV color space 

Or
    
    python3 imageProcessing.py [path to the photos directory]


**WARNING:** Depending on the number of photos on the directory, this process may take a while and it'll be using all the threads available on your CPU. If you do not want to use all your threads please edit all occurrences of this line in the **imageProcessing.py** file:

    processes = mp.cpu_count() 

and change the value __mp.cpu_count()__ for the number of your choice.

This is an example of this implementation, on the left the original retrieved image, on the middle the white balanced image and on the right the white balanced image after applying contrast stretching the HSV color space
![Enhancement](https://user-images.githubusercontent.com/17827185/50163153-bcc8a100-02d7-11e9-8f4a-d6a72d75afcf.png)

For Sidescan sonar images, Neptus MRA has 2 variables that are able to enhance the image: Time-Variable Gain (TVG) and Normalization. You can visualize the improvement in the Sidescan Analyzer before exporting the images.

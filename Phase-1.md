# Phase 1 - Image Retrieval and Processing


To apply the filters available use:
    
    python3 imageProcessing.py [path to the photos directory]


**WARNING:** Depending on the amount of photos on the directory, this process may take a while and it'll be using all the threads available on your CPU. If you do not want to use all your threads please edit all occurrences of this line in the **imageProcessing.py** file:

    processes = mp.cpu_count() 

and change the value __mp.cpu_count()__ for the number of your choice.

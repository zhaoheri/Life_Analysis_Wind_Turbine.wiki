# _**3D Demo for Life Analysis of Wind Turbine wiki**_
This is wiki from Github.
***  

## File List Explanation
***
1. **Wind turbine model package**:  
Modern 60m high wind turbine.   
![](https://d2ujflorbtfzji.cloudfront.net/package-screenshot/2111afe6-a896-436c-ba50-aca98d06e0cb_scaled.jpg)  
The model is made of 3 pieces: tower, case and rotor so that every part can be easily animated.  
This model is bought on Asset Store.  
If you are interested in it, please visit [here](https://www.assetstore.unity3d.com/en/#!/content/3331).    
2. **Autumn environment package:**  
This is package to create the perfect autumn (and not only) sceneries.  
![](https://d2ujflorbtfzji.cloudfront.net/package-screenshot/a1e9ff81-2103-400c-af5b-00e4fea68a78_scaled.jpg)  
This also comes from Asset Store. Since this package exceeds the limit file size in Github, you can find it [here](http://pan.baidu.com/s/1sjn5AqD), the retrieval code is "d8w5".  
3. **3D demonstration package**:  
This is our 3D demonstration package. This package is developed based on the above two packages and other customized features.  
![](https://raw.githubusercontent.com/zhaoheri/Life_Analysis_Wind_Turbine/master/Image/3D%20demo.png)  
In this package, the unity model communicates with Matlab by reading the Matlab output files every frame. The two files are "lifeEst.txt" and "rotorSpeed.txt", and they are specified in the script textcontrl.cs. After grabs all the data, the 3D model display them as shown in the figure.   

    These are the customized features in this package:
    * Rotor speed control based on input
    * Top (nacelle, blade) direction control
    * Warning blink (tower, blade, nacelle) based on input flags
    * Detail panel when move cursor onto wind turbine (tower, blade nacelle)  

    Package content:  
    ![](https://raw.githubusercontent.com/zhaoheri/Life_Analysis_Wind_Turbine/master/Image/package_content.png)
    * _Scene: 3D demo unity file
    * _Script: All major scripts (Please refer to comments in scripts to find the functionalities and usage for every script.)
    * Plugin: All library used in this demo, including Autumn and Wind Turbine model
    * Resours: Font and image logo

## Installation
***
1. [**Download Unity**](https://unity3d.com/get-unity)  
In this project, we use personal free version. Please follow the installation instruction.
2. **Import the package**  
Create a new project in Unity, and click on "Assets" -> "Import Package“ -> "Custom Package", then select the .package file you want to import. Here we take a closer look at how to import 3D_demo package. You will see these folders under "Assets" folder after import.   
![](https://raw.githubusercontent.com/zhaoheri/Life_Analysis_Wind_Turbine/master/Image/package_content.png)  
Click into "_Scene" folder, open "3D demo" scene. Then just click run button, and you are all set!  
If you are interested in developing your own 3D demo, you can import "Wind Turbine model" package and "Autumn" package so as to build trees, houses, wind turbine, and any other objects. 
3. **Build and Run**  
Click "File" -> "Build Setting" to set which platform you are willing to deploy on.

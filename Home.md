Welcome to the IDP-Sites-Mapping-Toolbox wiki!
# Use Case
Rapid Mapping of Tent Structures within Internally Displaced Persons (IDP) Camps. It is a semi-Automatic approach as the user may be required to sample at least 20 areas and to post process the output to ensure it conforms to the required accuracy.

# Installation
1. Download and install QGIS from the official [website.](https://qgis.org/)
2. Open the QGIS application.
3. From the code section in github, download this repository as a zipped file or click on the link below to donwload the [repository](https://codeload.github.com/passies95/IDP-Sites-Mapping-Toolbox/zip/refs/heads/main).
4. From the Main Menu, navigate to the Plugins --> Manage and Install Plugins
5. From the Plugins Pane, click on the Install from Zip option
6. Navigate to the donwload location of the zipped file and select the downloaded file.
7. Click on the _**Install Plugin**_ option

![image](https://github.com/user-attachments/assets/666b28bc-8a21-4ef7-b81d-6e569ff49859)

8. Plugin will install the required python dependencies. Ensure that you have a stable internet connection

![image](https://github.com/user-attachments/assets/461bc7d8-50b7-44a9-8844-db68fb2f4c15)

9. Once the plugin has been installed click on _**Close**_
10. From the Installed Plugins, activate your **Processing** Toolbox
11. The Plugin will be added as a provider named **IDP Sites Mapping** within your **Processing** Toolbox

![image](https://github.com/user-attachments/assets/f9d66ca8-be49-4eee-a400-a41592d72c4e)

# Configure
1. Ensure the **Orfeo Toolbox** is activated on your qgis as shown in the instructions at the [link](https://www.orfeo-toolbox.org/CookBook/QGISInterface.html). Your Orfeo settings in your processing settings should look similar to 

![image](https://github.com/user-attachments/assets/a6f4f091-66ce-46b8-a8ae-21df9f06b8a9)

2. Ensure that **Grass GIS** provider which is preinstalled with your Qgis Installation is activated by going to **Plugins --> Manage and Install Plugin --> Installed Plugins, search for Grass and make sure the checkbox besides it is checked** as shown below.

![image](https://github.com/user-attachments/assets/290279ea-a9f9-496b-9379-4ee370e87f23)



**These configuration steps are only required if the installation failed during plugin installation**
3. Ensure your Pc is connected to a stable internet connection
4. Expand the tool group Configure to access the **Configure IDP Sites Mapping Tools**
5. Right Click on the Tool --> Execute or Double Click on tool to run the tool. 
6. This will begin to download and install the required dependencies. 
7. Once finalized, the tools will be ready to run.
8. On the event you run into an installation error, a manual installation of the required dependencies through **OSGEO** may be required.

# Identify the IDP Areas
1. Prepare your High resolution Imagery. This tool assumes a True Color 3 channel imagery with low or no cloud cover % will be used. An image of 20,000 * 20,000 is recommended. Although larger images may be processed, the accuracy greatly degrades and the storage spaces, processing time and compute resources required increases.
2. Prepare a point geometry shapefile with only an ID attribute. Specify the same coordinate for the Point Shapefile as the Input Image.
3. Manually Sample from your image points to be considered as bare areas. At least 20 points distributed across your image will suffice. Using Bare Areas samples from another Imagery may result to wrong results since conditions change from time to time.

![image](https://github.com/user-attachments/assets/38e8f21e-6714-4628-96c7-7398dcb16162)


4. Expand the **Segmentation** tool group
5. Double Click on the **Tent Extraction** tool to run

![image](https://github.com/user-attachments/assets/c65c216e-50b9-4ffb-8732-04070b7e5cd2)


6. Follow the Prompt to input your Image and Bare Areas file.

![image](https://github.com/user-attachments/assets/e1b04ea4-aaa5-4007-9f04-1bec8a071eb7)


7. Click Run to begin processing
8. Once finalized, a layer for the structures will be output in your qgis window.

![image](https://github.com/user-attachments/assets/787f8161-d64b-4859-883c-749649902ea9)


9. Post process the layer to ensure accuracy.
10. Should you run into an error, check the logs to understand the error source.

![image](https://github.com/user-attachments/assets/190a517b-6bab-40b7-a3eb-6cbe00f84eec)

![image](https://github.com/user-attachments/assets/c4771d94-e3dc-4058-9d8d-f0e06df88bc0)

![image](https://github.com/user-attachments/assets/e6f8fb42-c936-4c53-a725-a8b8d740cca6)

![image](https://github.com/user-attachments/assets/bd09f9f0-b1b3-49f9-a86e-c97bf2db370a)


11. If you have Known IDP Areas polygon layer, use the second tool **Tent Extraction for Known Areas**

# Post Processing
The following Post Processing is recommended
1. Fix Geomtries
2. Clip to Known IDP Areas
3. Compute a difference with Known buildings especially in previously built up areas. A buildings layer can be retrieved from Open Street Map. However, care has to be taken to ensure the accuracy of the building layer. This step may not be required in Greenfield sites.
4. Split Geomtries.
5. Delete Holes.
6. Regularize geometries through the process of Rectanglify.

![image](https://github.com/user-attachments/assets/ca683455-0023-47ef-b943-ce262777e251)



# Limitation
1. A large storage space is required as the image size increases.
2. The accuracy degrades as the Image Size increases.
3. Some of the resultant geometries may be slightly disfigured when compared to the actual shape on the Image especially in areas with occlusions such as shadows that may make only part of the building visible.

# RoadMap
1. The limitations will be filled in V2 as steps to plug in the Segment Anything Machine Learning Model into the pipeline is ongoing.
2. Edge detection is ongoing by ensuring edges area detected even as the distinction between background and foreground degrades in some areas. These have to be corrected during Quality Checks.



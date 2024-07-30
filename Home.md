Welcome to the IDP-Sites-Mapping-Toolbox wiki!
# Installation
1. Download and install QGIS from the official [website.](https://qgis.org/)
2. Open the QGIS application.
3. From the code section in github, download this repository as a zipped file or click on the link below to donwload the [repository](https://codeload.github.com/passies95/IDP-Sites-Mapping-Toolbox/zip/refs/heads/main).
4. From the Main Menu, navigate to the Plugins --> Manage and Install Plugins
5. From the Plugins Pane, click on the Install from Zip option
6. Navigate to the donwload location of the zipped file and select the downloaded file.
7. Click on the _**Install Plugin**_ option

![image](https://github.com/user-attachments/assets/666b28bc-8a21-4ef7-b81d-6e569ff49859)

8. Once the plugin has been installed click on _**Close**_
9. From the Installed Plugins, activate your **Processing** Toolbox
10. The Plugin will be added as a provider named **IDP Sites Mapping** within your **Processing** Toolbox

![image](https://github.com/user-attachments/assets/f9d66ca8-be49-4eee-a400-a41592d72c4e)

# Configure
1. Ensure your Pc is connected to a stable internet connection
2. Expand the tool group Configure to access the **Configure IDP Sites Mapping Tools**
3. Right Click on the Tool --> Execute or Double Click on tool to run the tool. 
4. This will begin to download and install the required dependencies. 
5. Once finalized, the tools will be ready to run.
6. On the event you run into an installation error, a manual installation of the required dependencies through **OSGEO** may be required.

# Identify the IDP Areas
1. Prepare your High resolution Imagery. This tool assumes a True Color 3 channel imagery will be used. An image of 20,000 * 20,000 is recommended. Although larger images may be processed, the accuracy greatly degrades and the storage spaces, processing time and compute resources required increases.
2. Prepare a point file with only an ID attribute. 
3. Manually Sample from your image points to be considered as bare areas. At least 20 points distributed across your image will suffice.
4. Expand the **Segmentation** tool group
5. Double Click on the **Tent Extraction** tool to run

![image](https://github.com/user-attachments/assets/c65c216e-50b9-4ffb-8732-04070b7e5cd2)


6. Follow the Prompt to input your Image and Bare Areas file.
7. If you have Known IDP Areas polygon layer, use the second tool **Tent Extraction for Known Areas**


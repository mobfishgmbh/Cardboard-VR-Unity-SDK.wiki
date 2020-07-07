## Steps to build 'sdk-debug.aar' - Android native Cardboard plugin for Unity3D:

1. Download/Clone the Fork from official Google Cardboard SDK   
    - https://github.com/mobfishgmbh/cardboard 
    - git clone https://github.com/mobfishgmbh/cardboard.git
    - Check out the branch `mobfish-dev`
2. Open this project in IntelliJ Idea. 
    - You can choose "build.gradle" file which is in the root folder. Then click "Open as Project".    
![image](https://user-images.githubusercontent.com/15671368/85945648-809be500-b93f-11ea-8fcf-1f39c78da973.png)

3. Open "gradle" view on the right side, and double click the task "assemble" under the "cardboard/sdk/Tasks/build/"  
![image](https://user-images.githubusercontent.com/15671368/85945460-28b0ae80-b93e-11ea-9b7a-cc6835fcaae8.png)

4. Wait for the compile and assemble process. When finished, the file can be find under "cardboard/sdk/build/outputs/aar/" in "project" view   
![image](https://user-images.githubusercontent.com/15671368/85945476-47af4080-b93e-11ea-868a-cafed0cc6452.png)  
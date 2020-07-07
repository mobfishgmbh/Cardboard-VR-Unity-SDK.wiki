### Steps to build "libsdk.a" - iOS native Cardboard plugin for Unity3D:

Note: This tutorial is based on XCode 11.5

1. Download/Clone the Fork from official Google Cardboard SDK   
    - https://github.com/mobfishgmbh/cardboard 
    - git clone https://github.com/mobfishgmbh/cardboard.git
    - Check out the branch `mobfish-dev`

2. Open project in Xcode - "Cardboard.xcworkspace"  
![Screenshot 2020-07-07 at 14 02 38](https://user-images.githubusercontent.com/62422880/86778554-cef56600-c05a-11ea-8a60-272d10fe8ded.png)

3. Select the project "sdk"  
![Screenshot 2020-07-07 at 14 02 59](https://user-images.githubusercontent.com/62422880/86779087-6d81c700-c05b-11ea-9a9a-5c3925a48644.png)

4. Set the active scheme to "Generic iOS Device"  
![Screenshot 2020-07-07 at 14 02 38](https://user-images.githubusercontent.com/62422880/86778900-357a8400-c05b-11ea-82b8-01f39f60c586.png)

5. In PROJECT->sdk, under the "Info" tab, set "iOS Deployment Target" to 10.0.  
![Screenshot 2020-07-07 at 13 56 29](https://user-images.githubusercontent.com/62422880/86779528-f862c180-c05b-11ea-9ae2-b223b7a1eebf.png)

6. Under the "Build Settings" tab, select filter "All" and "Combined", and set the value "ONLY_ACTIVE_ARCH" to "No".   
![Screenshot 2020-07-07 at 13 57 06](https://user-images.githubusercontent.com/62422880/86779858-51325a00-c05c-11ea-8d35-e846f638b0a5.png)

7. Build the SDK: "Product -> Build".   
![Screenshot 2020-07-07 at 14 23 57](https://user-images.githubusercontent.com/62422880/86781344-0ca7be00-c05e-11ea-9988-671cd4ad0f32.png)

8. "libsdk.a" will be generated under "Products", in "Project navigator" tab.  
![Screenshot 2020-07-07 at 14 26 59](https://user-images.githubusercontent.com/62422880/86781423-29dc8c80-c05e-11ea-981e-0e2d00602cc3.png)    
  - Note: The actual file location is not inside the project folder, but a place in user directory.
  - The actual file location on my side: "Users/[username]/Library/Developer/Xcode/DerivedData/Cardboard-[hash]"/Build/Products/Debug-iphoneos/"
  - You can get the file by right click on the file in Project navigator, and click "Show in Finder".
### Steps to build 'libsdk.a' - iOS native Cardboard plugin for Unity3D:

1. Download/Clone the official Google Cardboard SDK - > https://github.com/googlevr/cardboard
`git clone https://github.com/googlevr/cardboard.git`
2. Open SDK project in Xcode - '⁨cardboard⁩/⁨sdk/sdk.⁩xcodeproj'
/Users/rohantipare/Desktop/1.png
3. Set the active scheme to 'Generic iOS Device'
/Users/rohantipare/Desktop/2.png
4. Select 'Architectures' in Build settings.
/Users/rohantipare/Desktop/3.png
5. Add the architectures by clicking '+' as follows: armv7, armv7s, arm64, arm64e
/Users/rohantipare/Desktop/4.png
6. Make sure 'Architecture' contains explicit references for new architectures.
/Users/rohantipare/Desktop/5.png
7. Build the SDK: 'Product -> Build
8. 'libsdk.a' is generated under 'Products'
/Users/rohantipare/Desktop/6.png
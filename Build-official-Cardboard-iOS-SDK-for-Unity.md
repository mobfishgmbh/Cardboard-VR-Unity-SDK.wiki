### Steps to build 'libsdk.a' - iOS native Cardboard plugin for Unity3D:

1. Download/Clone the official Google Cardboard SDK -  https://github.com/googlevr/cardboard
`git clone https://github.com/googlevr/cardboard.git`
2. Open SDK project in Xcode - '⁨cardboard⁩/⁨sdk/sdk.⁩xcodeproj'
![1.png](https://user-images.githubusercontent.com/22829245/81307007-c524a600-909d-11ea-8424-293f678ab65f.png)
3. Set the active scheme to 'Generic iOS Device'
![2.png](https://user-images.githubusercontent.com/22829245/81307004-c48c0f80-909d-11ea-9569-877b4dc2fb37.png)
4. Select 'Architectures' in Build settings.
![3.png](https://user-images.githubusercontent.com/22829245/81307001-c3f37900-909d-11ea-9529-e8dafb82a852.png)
5. Add the architectures by clicking '+' as follows: armv7, armv7s, arm64, arm64e
![4.png](https://user-images.githubusercontent.com/22829245/81306998-c35ae280-909d-11ea-8abd-1af96cf5eeb6.png)
6. Make sure 'Architecture' contains explicit references for new architectures.
![5.png](https://user-images.githubusercontent.com/22829245/81306992-c229b580-909d-11ea-863e-29945adcc5f6.png)
7. Build the SDK: 'Product -> Build
8. 'libsdk.a' is generated under 'Products'
![6.png](https://user-images.githubusercontent.com/22829245/81306977-be962e80-909d-11ea-89bf-4e109755b050.png)
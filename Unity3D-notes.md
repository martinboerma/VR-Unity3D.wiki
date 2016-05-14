### Configuration Unity 5.3

*Oculus installation for Unity3D*

* Download and run [Oculus Runtime for OSX](https://developer.oculus.com/downloads/pc/0.5.0.1-beta/Oculus_Runtime_for_OS_X/)

* Download and copy paste folders from [Oculus OVRPlugin](https://developer.oculus.com/downloads/game-engines/1.3.2/OVRPlugin_for_Unity_5/)
    1. Show package contents Unity application
    2. Go to folder VR/Oculus and replace folders with folders from OVRPlugin 

* _Optional_ : Install [Oculus Utilities](https://developer.oculus.com/downloads/game-engines/1.3.2/Oculus_Utilities_for_Unity_5/) The Oculus Utilities Unity Package includes assets, scripts, and sample scenes to assist with development. 

_Create Oculus Signature file_

* An Oculus Signature file has to be included in every Unity project folder located in assets/plugins/android/assets/
* The OSIG file can be generated at [OSIG](https://developer.oculus.com/osig/)
* The Device ID of the phone is needed. I haven't found any apps that provide the correct device ID. I used Unity itself. During the build it addresses the phone and shows an ID. That's the correct ID.

*Unity3D VR config*

### General
* Unitypackes can be made part of the standard assets folder. Cope Unitypackages downloaded from Asset store to /users/martin/library/unity/assetstore to applications/unity/standard assets.

* Easy Movie Texture needs a beta update for playing movies in the editor. Can be downloaded from te reviews section.

* The video sphere needs AlphaTexture as a material (supplied with EasyMovieTexture). Otherwise objects placed inside sphere will not be visible. A video placed inside the sphere needs AlphaTexture as well. Other object don't.

### Interactive GameObjects
* Every interactive GameObject needs and "Selecable" component added to it.
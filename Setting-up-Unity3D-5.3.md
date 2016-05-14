## Install Oculus for Unity3D 5.3

* Download and run [Oculus Runtime for OSX](https://developer.oculus.com/downloads/pc/0.5.0.1-beta/Oculus_Runtime_for_OS_X/)

* Download and copy paste folders from [Oculus OVRPlugin](https://developer.oculus.com/downloads/game-engines/1.3.2/OVRPlugin_for_Unity_5/)
    1. Show package contents Unity application
    2. Go to folder VR/Oculus and replace folders with folders from OVRPlugin 

* _Optional_ : Install [Oculus Utilities](https://developer.oculus.com/downloads/game-engines/1.3.2/Oculus_Utilities_for_Unity_5/) The Oculus Utilities Unity Package includes assets, scripts, and sample scenes to assist with development. 

## Create Oculus Signature file

* An Oculus Signature file has to be included in every Unity project folder located in assets/plugins/android/assets/
* The OSIG file can be generated at [OSIG](https://developer.oculus.com/osig/)
* The Device ID of the phone is needed. I haven't found any apps that provide the correct device ID. I used Unity itself. During the build it addresses the phone and shows an ID. That's the correct ID.

## Basic Unity3D VR config

* In Build Settings choose player settings / other settings and set "Virtual Reality Supported".
* For Android set a correct build identifier e.g. "com.AppetiteDesign.VR360".
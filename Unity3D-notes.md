### Configuration

* An Oculus Signature file has to be placed in assets/plugins/android/assets/
* The OSIG file can be generated at [OSIG](https://developer.oculus.com/osig/)
* The Device ID of the phone is needed. I haven't found any apps that provide the correct device ID. I used Unity itself. During the build it addresses the phone and shows an ID. That's the correct ID.

### General
* Unitypackes can be made part of the standard assets folder. Cope Unitypackages downloaded from Asset store to /users/martin/library/unity/assetstore to applications/unity/standard assets.

* Easy Movie Texture needs a beta update for playing movies in the editor. Can be downloaded from te reviews section.

* The video sphere needs AlphaTexture as a material (supplied with EasyMovieTexture). Otherwise objects placed inside sphere will not be visible. A video placed inside the sphere needs AlphaTexture as well. Other object don't.

### Making object interactable
* Every interactive GameObject needs and "Selecable" component added to it.
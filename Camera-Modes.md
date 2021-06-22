# Camera setup

## Campath


## Camera modes
 
* Orbital actor camera : Camera is behind, and follows, the actor object, and can rotate around the actor.  
![Orbital cam](https://raw.githubusercontent.com/ABelliqueux/blender_io_export_psx_mesh/main/gif/cam/orbital.gif)
* Fixed camera position with actor pointing : The camera is set in a fixed position and keeps the actor object in the center of the frame. 
![Actor tracking](https://raw.githubusercontent.com/ABelliqueux/blender_io_export_psx_mesh/main/gif/cam/track.gif)
* Fixed camera, no actor pointing : The camera position and angle is fixed.  
![Actor tracking](https://raw.githubusercontent.com/ABelliqueux/blender_io_export_psx_mesh/main/gif/cam/fixed.gif)
* Flycam with actor tracking, cinematic mode : The camera position interpolates between "keyposes" set in your blender scene, always keeping the actor in the middle of the frame, but with no regards as to where the actor is in the scene.  
![Actor tracking](https://raw.githubusercontent.com/ABelliqueux/blender_io_export_psx_mesh/main/gif/cam/campath.gif)
* Camera on rail with actor pointing : Same as above, except the camera "waits" for the actor, ala "Crash Bandicoot" side levels.  
![Actor tracking](https://raw.githubusercontent.com/ABelliqueux/blender_io_export_psx_mesh/main/gif/cam/follow.gif)
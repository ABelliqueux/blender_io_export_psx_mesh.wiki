There are some issues and limitations that are currently known :  

 - **Wrong context message error** : You will sometimes get a wrong context message error on export. Change the context by getting out of edit mode or switching to the 3D view, then retry.
 - **Error message about an object that is not in the graph scene anymore** : It looks like in some circumstances, the graph scene is not actualized and you'll get an error about a missing object you know you removed from your scene. In this case, save then reload your file to get rid of the issue.
 - **Color displays as black if Horizon color is too low** :  If Horizon color is < 100 (0.10 in blender), the corresponding channel color will be black. Might be an error in the [linear to RGB](https://github.com/ABelliqueux/blender_io_export_psx_mesh/blob/c3522939f5e8d36d7e4122a125a8cb22d8f9f6cb/io_export_psx_tmesh.py#L596) conversion function. Also could be due to psyq dpq calculation. See [LibRef47.pdf](http://psx.arthus.net/sdk/Psy-Q/DOCS/LibRef47.pdf), p.450 and [LibOver47.pdf](http://psx.arthus.net/sdk/Psy-Q/DOCS/LibOver47.pdf), p.133, "Light Source Calculation" :
```
LLV = LLM * v0
LC = BK + LCM * LLV
v2 = (1 - p) * v1 * LC + p * FC
```
 
Ideally, these issues will be investigated and fixed...Feel free to submit a PR if you know what is causing them !
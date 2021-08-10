# Available Flags

**Remember this is WIP, so these might change !**

Flags are custom properties set in the 'Data' tab of the blender objects.  

![Flags](https://wiki.arthus.net/assets/flags.jpg)

## 3dcam-helper

A [small blender addon](https://github.com/ABelliqueux/blender_io_export_psx_mesh/blob/main/3dcam-engine-helper.py) is provided that facilitates setting and copying [flags](https://github.com/ABelliqueux/blender_io_export_psx_mesh/wiki/Flags) between several objects in your scene.

### Setting flags

Available flags are listed in a panel in the object's data tab : 

![Setting an object's flags](https://wiki.arthus.net/assets/3dcam-helper-flags.gif)  

### Copying flags between objects

![Copying flags](https://wiki.arthus.net/assets/3dcam-helper-copy.gif)  

First select the objects you want to copy the flags to, then the object that has the flags you want copied, then access the functionality via the Space bar menu, `Object` menu in the 3D viewport, or use the `Shift+P` keyboard shortcut.

## Objects flags

### Physics

<table>
<tr><th>Flag</th><th>Default value</th><th>Value type</th><th>Desc.</th></tr>
<tr><td>isRigidBody   </td><td>          0        </td><td>      boolean      </td><td>Object can collide with actor.</td></tr>
<tr><td>isRound  </td><td>          0        </td><td>      boolean      </td><td>Object should roll when pushed.</td></tr>
<tr><td>isStaticBody  </td><td>          0        </td><td>      boolean      </td><td>Object does not collide with actor.</td></tr>
<tr><td>isLevel       </td><td>          0        </td><td>      boolean      </td><td>Designate the level planes. Used for BSP and collisions.</td></tr>
<tr><td>isWall       </td><td>          0        </td><td>      boolean      </td><td>Designate the level walls. Used for collisions.</td></tr>
<tr><td>mass          </td><td>          1        </td><td>      integer      </td><td>Object's mass</td></tr>
<tr><td>restitution   </td><td>          0        </td><td>      integer      </td><td>Object's restitution</td></tr>
</table>

### Animation

<table>
<tr><th>Flag</th><th>Default value</th><th>Value type</th><th>Desc.</th></tr>
<tr><td>isAnim        </td><td>          0        </td><td>      boolean      </td><td>Use object's animation data. Use more memory, less cpu </td></tr>
<tr><td>lerp          </td><td>          0        </td><td>      boolean      </td><td>Use lerp for animating. Only keyframes are exported, lerping is done in real time. Less memory, more cpu </td></tr>
</table>

### Effects

<table>
<tr><th>Flag</th><th>Default value</th><th>Value type</th><th>Desc.</th></tr>
<tr><td>isPrism       </td><td>          0        </td><td>      boolean      </td><td>Uses current frame buffer as texture, resulting in a <a href="https://wiki.arthus.net/?tr2_not_shaders">pseudo-transparency effect</a>.</td></tr>
<tr><td>isSprite      </td><td>          0        </td><td>      boolean      </td>Objet will always face camera<td></td></tr>
</table>

### Engine

<table>
<tr><th>Flag</th><th>Default value</th><th>Value type</th><th>Desc.</th></tr>
<tr><td>isProp        </td><td>          0        </td><td>      boolean      </td><td>Object is moveable/pushable and is not actor. This is used for BSP.</td></tr>
<tr><td>isActor       </td><td>          0        </td><td>      boolean      </td><td>Object is the actor or player. Camera will follow it.</td></tr>
<tr><td>isBG          </td><td>          0        </td><td>      boolean      </td><td>If set, will be rendered as pre-calculated.</td></tr>
</table>


## Camera flags

<table>
<tr><th>Flag</th><th>Default value</th><th>Value type</th><th>Desc.</th></tr> 
<tr><td>exclude       </td><td>          0        </td><td>      boolean      </td><td>Exclude camera from camera path.</td></tr>
<tr><td>isDefault     </td><td>          0        </td><td>      boolean      </td><td>Use as default camera.</td></tr>
</table>

## Other

<table>
<tr><th>Flag</th><th>Default value</th><th>Value type</th><th>Desc.</th></tr> 
<tr><td>isPortal </td><td>          0        </td><td>      boolean      </td><td>Is a <a href="https://github.com/ABelliqueux/blender_io_export_psx_mesh/wiki/Portals">portal object.</a></td></tr>
</table>

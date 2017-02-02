**Installing the plugins**  
1. Download the zipped version of the source code (https://github.com/sbobovyc/CM2Tools/archive/master.zip)  
2. Unzip  
3. Zip io_scene_mdr directory, then follow instructions on installing Blender addons from here:
https://docs.blender.org/manual/en/dev/preferences/addons.html

**Exporting checklist**  
1. MDR format requires that a vertex is assigned only one texture coordinate  
2. MDR format requires that parent/child relationship exists between meshes  
3. Empty arrow objects should be used for anchor points (muzzle, ejection, etc)  
4. Every object must have a material with a texture  
5. Texture files names must be lower case  
5. Before exporting, select the root object
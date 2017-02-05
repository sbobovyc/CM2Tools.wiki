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

**Materials**  
Combat Mission uses OpenGL fixed function lighting model to render most objects.  
FinalColor = I_ambient + I_diffuse + I_specular = I_a * K_a + I_d * K_d + I_s * K_s(R * V)^n  
Where:  
K_a = GL_AMBIENT  
K_d = GL_DIFFUSE  
K_s = GL_SPECULAR  
n = GL_SHININESS  

The exporter script sets K_a to (1,1,1,1), K_d to Blender's Diffuse color, K_s to Blender's Specular color, and maps Blender's Specular Hardness to n. Specular Hardness maps 0 to most glossy and 511 is most dull.  

**Tagged textures**  
Normal maps
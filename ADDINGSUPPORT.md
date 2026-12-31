# Adding support for new formats
This document walks you through extending the codebase with support for new formats. I suggest using an ide like Pycharm (community version 2023.3.7), so you can find functions easier.

## Reading data to blender

### New game with existing model format 
This covers adding support for a new game that uses an existing format. For example, a game that didn't have explicit support, but is a `.gno` file.\
Internally every game has a string used to refer to it, e.g. `SonicAndTheBlackKnight_G`. Functions use that string to get the right flags for that format. That means you will need to define the string and the flags that the format uses.
\
Things you need to change:

#### io/nn_import_data.py
Required to register the game format
- Add your game to the listing for its format (e.g. `gn_list`).
  1. Find the listing for your format (`*n_list`) and add your game to it. There is a guide in the file on the correct syntax, please refer to that when you add your game.
- Add your games bone scale information for blender (`determine_bone`).
  1. Navigate to the `determine_bone` dictionary and add your game to the listing.
  2. You can set this to 1 and come back to it later after you successfully import a model, it exists to make models visible over the bones in blender.

#### modules/nn/object_assets/materials.py
Required to read material data
- Add your game to listing for the model format (`format_dict`).
  1. In the `Read` class in the file, there are functions for each format, using the name of the model format. (e.g. `zno`). Please go to your formats function.
  2. Find the function called `_*no_texture`, called in that function, and navigate to that function (e.g. `_gno_texture`).
  3. You'll see functions named similarly to the game strings, followed by a dict called `format_dict`. Add a function for your format, named similarly to the games string, and add that to the dictionary.

#### modules/nn/object_assets/vertices.py
Required to read vertex data
- Add your game to listing for the model format (`format_dict`).
  1. In the `Read` class in the file, there are functions for each format, using the name of the model format. (e.g. `zno`). Please go to your formats function.
  2. Find the function called `_*no_vertices`, called in that function, and navigate to that function (e.g. `_zno_vertices`). Please note that some formats don't need this change, so they won't have the dictionary (`gno`, `lno`, `sno`).
  3. You'll see functions named similarly to the game strings (might need to scroll a bit though), followed by a dict called `format_dict`. Add a function for your format, named similarly to the games string, and add that to the dictionary.

#### modules/blender/model_assets/mesh.py
This is only needed if your game imports with some extra geometry, like faces without area (seems to occur on some sno and uno games).
- Add your game to the set of formats to clean strictly
  1. In the `make_mesh` function, within the `build_mesh` function, there is an if statement that runs `model_util.clean_mesh_strict(obj)`. Find that if statement, and add your game string to the set that is compared against.


## Supporting things blender can't

### Material data
Custom material nodes are required to allow the user to set all possible material options. Please try to make things render similarly to how they would in game when possible.

#### modules/nn/object_assets/materials.py
Required to read / write material data from file
- Add any missing information needed for your material
  1. In the `Read` class in the file, there are functions for each format, using the name of the model format. (e.g. `zno`). Please go to your formats function.
  2. Please add functions to read and store the data you need. Refer to `xno` and `gno`'s material information to see some common structures.
  3. Add an `_*no_flags` function if the format has a pointer to that block. If it does not have a pointer it is stored with some other data.
  4. Add a new `*noRender` dataclass to the `Read` class to store rendering data that was read from the file.
  5. If texture data is missing, add the missing data to the `Texture` dataclass of `Read`.
- Add code to write the read material information
  1. In the `Read` class in the file, there are functions for each format, using the name of the model format. (e.g. `xno`). Please go to your formats function.
  2. Please add functions to write the data you need. Refer to `xno` and `gno`'s material information to see some common structures.

#### modules/blender/model_assets/node_groups.py
Required to have the material logic function
- Make node groups for blender and export them out
  1. Download my [node group extractor](https://github.com/Argx2121/misc_blender_scripts/tree/master/node_to_code), the usage guide is in the read me.
  2. Make your node groups. You can base them off an existing node by changing `bpy.data.node_groups.new('.NN_*'` to `bpy.data.node_groups.new('NN_*'` (removing the dot). You can then add it to a scene via blenders node group menu.
  3. After you have made your node, use the script from you downloaded to export the group to a file.
- Add the node groups to this file (`modules/blender/model_assets/node_groups.py`)
  1. Make a new function for your node group in the `MakeGroups` class. Ensure you have set a name for the node group (`tree = bpy.data.node_groups.new(...)`), and that you have `tree.use_fake_user = True`. 
  2. Add your function to the class `MakeGroups`'s function `execute`.

#### modules/blender/model_assets/nodes.py
Required to have functioning ui for the material nodes
- Make a blender node and register it
  1. The easiest way to make a node would be to copy an existing class that is most similar to what you need, and modify it to meet your materials requirements. e.g. `ShaderNodeXNOShader`.
  2. Rename your copied class, and rename its `bl_label` and `bl_idname`.
  3. Change the functions and variables of the class to fit the formats material requirements.
  4. Add your class name to the `classes` tuple at the end of the file.

#### modules/blender/model_assets/materials.py
Required for blender to use the materials in a model
- Add your node to the `material_accurate` function for writing to blender
  1. Find the `material_accurate` function in the file.
  2. Add your node to the appropriate sections where its needed.
- Add your node to the `get_materials` function for writing to a file
  1. Add Missing shading data to the `MegaShader` dataclass.
  2. Find the `get_materials` function in the file.
  3. Add your node to the appropriate sections where its needed.

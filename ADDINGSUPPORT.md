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


# Sega NN Tools Architecture
This document covers the tools' directory tree.

## Directory Tree 


```text
Sega_NN_tools/                             # project root
├── extract/                               # file extractors
│   ├── __init__.py                        #
│   ├── amb.py                             # sonic 4 extractor
│   ├── bnk.py                             # bank (used for a variety of games) extractor
│   ├── gosgts.py                          # ghost squad extractor
│   ├── pkg.py                             # sega superstars extractor
│   ├── sfr.py                             # sonic free riders extractor
│   ├── sms.py                             # bleach shattered blade extractor
│   ├── srgc.py                            # sonic riders gamecube extractor
│   ├── srpc.py                            # sonic riders pc extractor
│   └── srzg.py                            # sonic riders zg extractor
├── io/                                    # primarily information required by blender for file import / export 
│   ├── nn/                                #
│   │   ├── __init__.py                    #
│   │   ├── custom_nn.py                   # custom properties needed to store nn information that blender has no equivalent for
│   │   ├── export_nd.py                   # blender operator for exporting cameras
│   │   ├── export_no.py                   # blender operator for exporting models
│   │   ├── import_nd.py                   # blender operator for importing cameras
│   │   ├── import_nf.py                   # blender operator for importing morph anims
│   │   ├── import_ng.py                   # blender operator for importing morphs
│   │   ├── import_ni.py                   # blender operator for importing lights
│   │   ├── import_nm.py                   # blender operator for importing bone anims
│   │   ├── import_no.py                   # blender operator for importing models
│   │   ├── import_nv.py                   # blender operator for importing material anims
│   │   └── optimise_no.py                 # operator to validate and prepare a model for exporting
│   ├── other/                             #
│   │   ├── __init__.py                    #
│   │   ├── import_collision.py            # blender operator for importing collision from sonic riders
│   │   ├── import_objects.py              # blender operator for importing objects from sonic riders
│   │   ├── import_pathfinding.py          # blender operator for importing pathfinding from sonic riders
│   │   └── import_splines.py              # blender operator for importing splines from sonic riders
│   ├── __init__.py                        #
│   ├── import_util.py                     # common functions used by the importers 
│   └── nn_import_data.py                  # listing of supported nn formats and games, and information on those games
├── modules/                               #
│   ├── blender/                           # files relating to putting data in or taking it out of blender
│   │   ├── model_assets/                  # components used for models
│   │   │   ├── pyffi_tstrip/              # triangle stripper for exporting models
│   │   │   │   ├── __init__.py            #
│   │   │   │   ├── trianglemesh.py        #
│   │   │   │   ├── trianglestripifier.py  #
│   │   │   │   └── tristrip.py            #
│   │   │   ├── __init__.py                #
│   │   │   ├── armature.py                # reading / writing bone information in blender 
│   │   │   ├── materials.py               # reading / writing material information in blender
│   │   │   ├── mesh.py                    # reading / writing mesh information in blender
│   │   │   ├── model_util.py              # common functions used by other files in this folder
│   │   │   ├── node_groups.py             # node group information to be used in nodes
│   │   │   └── nodes.py                   # custom nodes that blender makes for materials
│   │   ├── __init__.py                    #
│   │   ├── animation.py                   # handles making all animation types
│   │   ├── camera.py                      # makes cameras in blender
│   │   ├── light.py                       # makes lights in blender
│   │   ├── model.py                       # makes models in blender, uses data from model_assets
│   │   └── morph.py                       # makes morphs in blender
│   ├── game_specific/                     # game specific file extractors
│   │   ├── sfr/                           # sonic free riders
│   │   │   ├── __init__.py                #
│   │   │   └── extract_image.py           # extract images from sonic free riders archives
│   │   ├── sr/                            #
│   │   │   ├── __init__.py                #
│   │   │   ├── extract_image.py           # extract images from sonic riders pc/gc
│   │   │   └── read_archive.py            # read archive info for sonic riders pc/gc
│   │   ├── srzg/                          #
│   │   │   ├── __init__.py                #
│   │   │   └── extract_image.py           # extract images from sonic riders zg
│   │   └── __init__.py                    #
│   ├── nn/                                # files relating to reading data or writing data to a nn file
│   │   ├── object_assets/                 # model assets
│   │   │   ├── __init__.py                #
│   │   │   ├── bones.py                   # reads or writes bone information
│   │   │   ├── faces.py                   # reads or writes triangle information
│   │   │   ├── materials.py               # reads or writes material information
│   │   │   ├── meshes.py                  # reads or writes mesh information
│   │   │   ├── model_data.py              # reads or writes model information
│   │   │   ├── obj_util.py                # common functions
│   │   │   └── vertices.py                # reads or writes vertex information
│   │   ├── __init__.py                    #
│   │   ├── nn.py                          # manages reading and writing nn files
│   │   ├── nn_camera.py                   # reads or writes a N*CA block
│   │   ├── nn_effects.py                  # reads or writes a N*EF block
│   │   ├── nn_end.py                      # reads or writes a NEND block
│   │   ├── nn_file_name.py                # reads or writes a NFN0 block
│   │   ├── nn_information_file.py         # reads or writes a N*IF block
│   │   ├── nn_light.py                    # reads a N*LI block
│   │   ├── nn_morph.py                    # reads a N*MT block
│   │   ├── nn_motion.py                   # reads a motion block (N*MO, N*MM, N*MC, N*ML, M*MA)
│   │   ├── nn_node_names.py               # reads or writes a N*NN block
│   │   ├── nn_object.py                   # reads or writes a N*OB object block
│   │   ├── nn_offset_file.py              # reads or writes a NOF0 block
│   │   ├── nn_texture_library.py          # reads or writes a N*TL block
│   │   └── nn_unknown.py                  # reads an unknown nn block
│   ├── other/                             #
│   │   ├── collision/                     # reads a collision file and writes it to blender
│   │   │   ├── __init__.py                #
│   │   │   ├── sfr.py                     # collision for sonic free riders
│   │   │   ├── srgc.py                    # collision for sonic riders gamecube
│   │   │   ├── srpc.py                    # collision for sonic riders pc
│   │   │   └── srzg.py                    # collision for sonic riders zg
│   │   ├── objects/                       # reads an objects file and writes it to blender
│   │   │   ├── __init__.py                #
│   │   │   ├── sfr.py                     # objects for sonic free riders
│   │   │   ├── srgc.py                    # objects for sonic riders gamecube
│   │   │   ├── srpc.py                    # objects for sonic riders pc
│   │   │   └── srzg.py                    # objects for sonic riders zg
│   │   ├── pathfinding/                   # reads a pathfinding file and writes it to blender
│   │   │   ├── __init__.py                #
│   │   │   ├── sfr.py                     # pathfinding for sonic free riders
│   │   │   ├── srgc.py                    # pathfinding for sonic riders gamecube
│   │   │   ├── srpc.py                    # pathfinding for sonic riders pc
│   │   │   └── srzg.py                    # pathfinding for sonic riders zg
│   │   ├── splines/                       # reads a splines file and writes it to blender
│   │   │   ├── __init__.py                #
│   │   │   ├── sfr.py                     # splines for sonic free riders
│   │   │   ├── srgc.py                    # splines for sonic riders gamecube
│   │   │   ├── srpc.py                    # splines for sonic riders pc
│   │   │   └── srzg.py                    # splines for sonic riders zg
│   │   └── __init__.py                    #
│   ├── __init__.py                        #
│   └── util.py                            # common read and write functions
├── ui/                                    # ui elements for blender
│   ├── __init__.py                        #
│   ├── menus.py                           # blender menus
│   ├── operators.py                       # blender operators 
│   ├── panels.py                          # blender panels
│   └── preferences.py                     # blender preferences
├── ARCHITECTURE.md                        #
├── LICENSE                                #
├── README.md                              #
└── __init__.py                            # registers addon and its classes to blender
```

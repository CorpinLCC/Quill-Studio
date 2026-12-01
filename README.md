QUILL STUDIO - vector graphics editor
=====================================

BUILD THE .EXE (Windows)
  1. Keep all files from this folder together.
  2. Double-click build.bat.
     It downloads Python (if missing), installs pyinstaller / pillow / numpy,
     generates the icon and builds QuillStudio.exe next to the script.
  An internet connection is needed the first time.

RUN WITHOUT BUILDING
  pip install pillow numpy
  python quill.py

FILES
  quill.py      main application (UI, tools, import/export)
  imgfx.py      image adjustments, 50 filters, 93 effects
  geom3d.py     3D solids, extrusion, OBJ/STL/PLY/OFF import, projection
  cursors.py    custom mouse cursors (generated as .cur files)
  make_icon.py  generates icon.ico / icon.png
  build.bat     one-click EXE builder

KEY FEATURES
  * Tools: select, pan, zoom, eyedropper, line, arrow, rectangle, rounded
    rectangle, ellipse, triangle, polygon, star, pen, text, eraser,
    3D shapes, 3D rotate
  * Photoshop-style rotation: drag just outside a corner of the selection frame
    (Shift = 15-degree steps); 8 scaling handles work on rotated objects too
  * Right mouse button: context menu (drag = pan the view)
  * Images: import, crop (aspect ratios), 12 adjustments, 50 filters,
    93 effects with adjustable parameters and a live preview
  * 3D: 8 solids, "Convert to 3D" for 2D objects (extrusion / textured plate),
    import OBJ (+MTL colors), STL, PLY, OFF, export OBJ
  * 3D objects can be stretched and shrunk with the handles like photos - the
    model itself is lengthened along its axes (Shift = proportional); exact
    Stretch X/Y/Z fields and the W/H fields in the 3D / Position tabs
  * Text: any font installed on the system (Style tab -> Font: searchable list,
    popular fonts first), bold / italic; works in SVG and PNG export
  * 3D stretching: drag any selection handle to lengthen or shorten the model
    along that axis (Shift = keep proportions). Also available as the W / H
    fields (Position tab) and the Stretch X / Y / Z fields (3D tab, "1:1" resets)
  * Import: images, SVG, 3D models, projects (.quill), clipboard (Ctrl+V)
  * Export: SVG, PNG, OBJ; projects are saved as .quill

SHORTCUTS
  V select   H pan   Z zoom   D eyedropper   L line   A arrow   R rectangle
  Q rounded rectangle   E ellipse   Y triangle   G polygon   S star
  B pen   T text   X eraser   3 3D shapes   O rotate 3D
  Ctrl+N/O/S new/open/save   Ctrl+I import image   Ctrl+V paste
  Ctrl+Z/Y undo/redo   Ctrl+D duplicate   Del delete   Tab next object
  PgUp/PgDn order   +/- zoom   Ctrl+0 fit   # grid

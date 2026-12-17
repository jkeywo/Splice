# Splice

[Open the 3D kitbash editor](https://jkeywo.github.io/Splice/)

Splice runs in a desktop browser with WebGL 2. The editor processes models and textures locally. The published site contains the editor and a procedurally generated motor. It has no asset upload service.

## Start a kitbash

Import static FBX, GLB, glTF, OBJ, STL, PLY, DAE, 3DS and 3MF files. Select any external textures, material files and buffers with the model. You can also choose a folder or select source meshes from a classic Unity package. Native Unity prefabs and compiled game files need conversion first. For Unreal content, export GLB from the Unreal Editor.

Choose **Texture folders** to remember the images in a pack. The editor searches subfolders and asks if matches are ambiguous. Use **Auto-repair mesh** on open surfaces to try capped cuts and fusion. You can revert to the original at any time.

| Control | Action |
| --- | --- |
| Space or W / E / R | Cycle the widgets or choose move, rotate or scale |
| V | Drag a vertex to one on another part, or click two vertices |
| C | Add and select a plane |
| B | Click a face to align the plane and keep the face intact |
| Esc | Leave snapping or return from plane editing to the part |
| F | Frame the visible parts |
| Ctrl + D | Duplicate the selected part |
| Ctrl + Z / Ctrl + Y | Undo or redo |
| ? | Show the controls |

Pick a plane by its title or its guide. Its eye hides the guide. The checkbox controls whether it cuts. Scale changes the size of the guide. **Surrounding textures** estimates a finish for the cut face from its rim.

## Save your work

- **Save** and **Save as** write small `.splice` projects with links to local assets, transforms, visibility, repairs and planes. Keep the source files. Use **Open** to revisit a project.
- Edge and Chrome support remembering file handles in the current browser profile. You may be asked to renew access. Other browsers download projects and may need you to locate files again.
- Use the download arrow next to **Save as** to make a portable backup with the geometry and textures embedded.
- **Fuse & export** combines visible solids into a mesh and bakes base colour, normal, metallic and roughness maps. Choose GLB or FBX. An open surface that cannot be repaired stays open.

This repository contains the static distribution. The site runs from `index.html` without a server-side build. [Third-party notices](LICENSES.txt).

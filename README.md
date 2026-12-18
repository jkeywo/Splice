# Splice

[Open the 3D kitbash editor](https://jkeywo.github.io/Splice/)

Splice runs in a desktop browser with WebGL 2. The editor processes models and textures locally. The published site contains the editor and a procedurally generated motor. It has no asset upload service.

## Camera views

Click **X**, **Y** or **Z** at the top left of the viewport for right, top or front orthographic views. Right-drag to pan, scroll to zoom and press **F** to frame the scene. Click **Perspective** (**P** in narrow windows) to return to the previous orbit angle.

## Select, group and cut

Hold **Shift** or **Ctrl** and click objects in the viewport or Scene list to build a selection. **Ctrl+A** selects visible top-level objects. Move, rotate and scale the selection from its common centre.

Press **Ctrl+G** to keep the selection as a named group. **C** adds one shared plane to the group. On a multiple selection, **C** groups the objects and cuts them in one step. Existing cuts on each member stay editable.

Click a grouped part in the viewport to select the whole assembly. With the group selected, click any member to edit it separately. **Double-click** a part to select it directly, even inside nested groups. The Scene tree opens the path to that part. **Esc** or the parent name in the Inspector takes you up one level.

If a translucent cut guide covers a grouped part, click once to select the guide or double-click to select the part behind it.

**Ctrl+Shift+G** separates the members and copies the shared cuts onto each one. Grouped projects use version 4 and need an updated editor. Earlier projects still open.

### Scene tree

Drag a part or group by its name onto a folder to join it, or onto **Move to Scene** above the list to leave all groups. Drop on the upper or lower half of a part to place the selection before or after it. Dragging a selected row moves the selection together.

World position, orientation and scale stay fixed. Parts keep their own cuts and inherit the new group's visibility and shared cuts. Empty folders disappear. **Ctrl+Z** undoes the entire move.

Folders show the total part count. The orange lines trace the path to your selection. Hover over a name to see its full path. Drag the right edge of Scene to give long names more room, or double-click the edge to reset it.

Click an arrow to fold or expand a group. **Alt+click** includes its subgroups. The double arrows by Scene fold or expand the entire tree. Folding keeps your selection and leaves the models visible. Projects remember folded groups.

With the tree focused, **Up** and **Down** select rows. **Right** opens a group or enters it. **Left** folds a group or selects its parent. **H** toggles visibility.

## Browse your library

Press **A** or choose **Assets**, then point Splice at a folder of extracted models. Search by name or narrow the list by folder and format. Drag a thumbnail to the grid or a visible surface. Double-click to place the model beside the assembly. Your first addition replaces the untouched sample motor and can be undone.

Drag the upper edge to resize the browser. Previews are made locally as you scroll. Refresh after changing files. **Forget folder** clears the selected library and its thumbnail cache. Browser permissions may need renewing when you return.

## Start a kitbash

Import static FBX, GLB, glTF, OBJ, STL, PLY, DAE, 3DS and 3MF files. Select any external textures, material files and buffers with the model. You can also choose a folder or select source meshes from a classic Unity package. Native Unity prefabs and compiled game files need conversion first. For Unreal content, export GLB from the Unreal Editor.

Choose **Texture folders** to remember the images in a pack. The editor searches subfolders and asks if matches are ambiguous. Use **Auto-repair mesh** on open surfaces to try capped cuts and fusion. You can revert to the original at any time.

| Control | Action |
| --- | --- |
| A | Open or close the asset browser |
| Shift-click or Ctrl-click | Add or remove an object from the selection |
| Ctrl + G / Ctrl + Shift + G | Group / ungroup the selection |
| Space or W / E / R | Cycle the widgets or choose move, rotate or scale |
| Hold Shift while dragging | Move in whole units, rotate in 15° steps or scale all axes proportionally |
| V with a part selected | Drag a vertex to one on another part, or click two vertices |
| V with a plane selected | Click a vertex to move the plane through it at its current angle |
| C | Add a plane to a part or group, or group and cut the selection |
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

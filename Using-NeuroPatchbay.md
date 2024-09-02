# Dependencies
In it's current iteration, NeuroPatchbay does not require any additional toolboxes outside of the standard MATLAB license.

# Opening the Application
1. Open an instance of MATLAB and navigate to the folder containing NeuroPatchbay
2. Right-click on NeuroPatchbay.mlapp and select 'Run', or type 'NeuroPatchbay' into the command window

# Application Parts

![An example of NeuroPatchbay with an example Patchbay layout](https://github.com/adkinson/NeuroPatchbay/blob/main/docs/NeuroPatchbayPaletteExample.png)

## Panels
NeuroPatchbay is made of just two primary panels: the Components Panel and the Patchbay Palette.
* The Components Panel houses all of the available components that can be included into the Patchbay Palette.
* The Patchbay Palette is where you can lay out and connect the various components of your specific system. Individual components can be moved around the palette and connected to other components.
## Component Icons
Component icons added into the palette have special 'connector nodes' which allow you to connect to other components in the palette. Each node is associated with some type of plug on the device it represents for sending/receiving signals.
* Connector Nodes on the top of the icon are associated with signals 'exiting' that component
* Connector Nodes on the bottom of the icon are associated with signals 'entering' that component
* If a component has multiple top and/or bottom nodes, the leftmost nodes are associated with the lower numbered labels on that device.
## Connecting Edges
Component icons can be connected to each other with edges to denote the path of a signal through the various components within a layout.
Two rules are followed when connecting components:
1. The top nodes of one component can only connect to the bottom nodes of another component, and vice-versa.
2. A component cannot connect to itself.

# How to use NeuroPatchbay
## Adding Components to the Palette
To add new components to the palette, navigate through the various items found in the components panel. Once the desired component is found, double-click on that item. An instance of that component will be added to the palette as an icon with a instance name.

![Adding a component](https://github.com/adkinson/NeuroPatchbay/blob/main/docs/AddingComponents.gif)

## Palette Controls
### Viewing components
***PAN***: Two Methods:
1. Hold SHIFT and left-click and drag to pan across the palette
2. Press and hold the middle (scroll) button on the mouse and drag

***ZOOM***: Slide the scroll wheel up/down to zoom in/out on components on the palette

Right-clicking into empty space on the palette reveals a context menu with some viewing options:
1. Reset View: The palette returns to the center of the palette at its original zoom level
2. View All Objects: The palette repositions and adjusts zoom level so that all components are fitted into the palette
3. Cleanup Layout: Based on the components on the palette and how they are all connected, the application makes a best-guess of where each component should be repositioned
>[!NOTE]
>Cleanup Layout is a work in progress. If you're having trouble with this command, try moving your components further apart and rerunning this option.

### Moving components
To move a component, left-click on the given icon and drag to the desired location.
To move multiple components, first select multiple icons, which can be accomplished in two ways:
1. While holding CTRL on the keyboard, left-click on the desired icons.
>[!TIP]
>While holding CTRL, left-clicking an icon again will deselect it. 
2. Left-clicking and dragging an empty portion of the palette will draw a selection box. Drag the selection box over the desired components to select them all.
>[!NOTE]
> The selection box must completely surround a component for it to be properly selected.
Once the components are selected, left-click on one of the selected icons and drag them all to the desired location.
Left-clicking an empty portion of the palette will deselect all of the selected components.

### Deleting components
Selected components can be deleted by either right-clicking the component and selecting 'Delete' from the context menu or by hitting the DELETE key on your keyboard
>[!NOTE]
>Any edges connected to the component being deleted will also be deleted from the palette.

### Adding Edges/Connections
To add a connection between two components, simply click on one of the nodes of the desired component. This will create an interactive edge that moves with your mouse. Clicking on a node in a different component will terminate that edge and create the connection.
>[!NOTE]
>Clicking onto an empty space while the interactive edge is active will delete the interactive edge.
>[!IMPORTANT]
>Attempting to make connections that do not follow the rules will either delete the interactive edge or restart the interactive edge from the newly selected node.

## Saving/Loading Patchbays
Once you are satisfied with the layout of your components and their connections, Patchbays can be stored for future use by selecting 'File>Save Patchbay'. The stored data is a .mat file holding a list of components used in your Patchbay and the provided connections between components.

To load previously created Patchbays, select 'File>Load Patchbay', and select the previously saved Patchbay when prompted.
>[!IMPORTANT]
>The stored Patchbay does not store the original positioning of components and attempts to make a best-guess of where to place components relative to the network of connections. Loaded Patchbays often look like a jumbled mess. Currently, the best work-around is to 'spread out' the components well enough and use the 'Cleanup Layout' option found on the context menu when right-clicking an empty portion of the palette.
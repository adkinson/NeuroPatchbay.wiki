NeuroPatchbay was designed with the intention for new Components to be easily added by users. All Components are made of two files:
1. A PNG icon that represents the component
2. A JSON file describing information about the component such as the number in incoming and outgoing connections and the internal connections of that component
>[!NOTE]
>The component icon is optional but recommended. A default icon exists in the assets folder when the component icon does not exist or cannot be found.

## The Assets Folder
Each newly added component to NeuroPatchbay can be found within the 'assets>Components' folder. Within this folder, directories can be created for groups of components. Inside each of these folders is a list of JSON files associated with that group of components and a folder 'Icons', which contains the PNG files for these components. Note that the JSON file and its respective PNG file should have the same name and only differ by file extension.
>[!TIP]
>Currently, components are organized by product manufacturers. However, other organizing strategies are possible if a similar folder layout is maintained. 

## The Component Icon
Component icons can be created using any drawing software. I personally like Inkscape. It's light, open-source, vector-based drawing software that doesn't cause 'application bloat' like some other software.

Created icons can be exported as PNG and placed within the 'assets>Components>[ComponentGroup]>Icons' folder.

>[!TIP]
>To get the scale of component icons to be similar to others, I recommend exporting your PNGs as 1024x1024. Yes, they are rather large, but that allows sufficient visual clarity when loaded onto the Patchbay Palette

## The JSON File
JSON file format was used as it is highly portable, light-weight, text-based format for storing properties of an object. Click [here](https://www.json.org/) for details on the JSON format.

The image below is an example JSON file for a component that has all currently utilized features including a name, incoming and outgoing signals, internal connections, plus some optional properties (in orange boxes) that provide helpful information about the product and could be utilized in future iterations of the application.
![JSON Example](https://github.com/adkinson/NeuroPatchbay/blob/main/docs/JSONExample.png)
1. Name is self-explanatory. Note that the entry for name should also be the name of the JSON file and its respective PNG icon
2. Connections is a structure containing the Inputs, Outputs, and Map substructures. Each of these substructures contains a Neural substructure, which relates to those signal pathways associated with neural data. 
    * For Inputs and Outputs, the Neural substructure must have the Number and SignalsPerConnector fields. 
    * For the Map substructure, the Neural field acts as a graph data structure, where each tuple represents a connection between one of the inputs and one of the outputs. 

In the above example, the input connections are labeled as 1 to 4 and the outputs are labeled 5 and 6, so inputs 1 and 3 are both connected to output 5 and inputs 2 and 4 are connected to output 6. 
>[!NOTE]
>Why the unusual connection in the above example? This specific component normally acts as a pass-through for the neural signal but has two additional input ports allowing the option to tie in a neurostimulation device and avoid complicated rewiring of equipment to accomplish such a task.











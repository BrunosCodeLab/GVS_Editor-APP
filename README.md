# GVS Editor Application

This software is a specialized XML editor for 3DEXPERIENCE GVS files, enabling users to visually edit, add, or remove nodes like beams, plates, and stiffeners, reset defaults, and save changes with automatic logs for efficient and transparent design management.

<div align="center">
    <img src="https://raw.githubusercontent.com/BrunosCodeLab/Images/refs/heads/main/GVS_Editor-APP/splashScreen.png" alt="Photo" width="500" />
</div>

# Overview and Purpose

Generative View Styles (GVS) in 3DEXPERIENCE defines how 3D geometry is displayed graphically and symbolically in 2D drawings. Its main purpose is to automate the creation of drawings using consistent visual styles and to ensure compliance with company or industry drafting standards. 
Previously, GVS files contained several thousand lines of XML that had to be modified manually in Notepad++, requiring users to locate and adjust specific lines by hand. Now, this editor enables a user to load the XML structure, modify node values through an intuitive interface, and save any changes directly back into the original position within the file.
<br>
<br>


# Workflow

When the GVS Editor is first opened, the user needs to choose the version of the GVS Reference file as well as the Reference file itself.

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/BrunosCodeLab/Images/refs/heads/main/GVS_Editor-APP/version.png" alt="Photo" width="400" />
</div>
<br>

The program comes bundled with a folder containing these files. This approach ensures the application remains futureproof, as new reference files can be supported simply by placing them into the appropriate version directory. The organization of these files is straightforward:

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/BrunosCodeLab/Images/refs/heads/main/GVS_Editor-APP/folderStructure.png" alt="Photo" width="400" />
</div>
<br>


After choosing the version and reference files and confirming with the “Enter” button, the application loads all necessary data and becomes ready for use. A new window then appears, offering options in the top left corner to either "Select GVS" or "Create GVS". The "Select GVS" function allows the user to open an existing GVS (.xml) file stored locally. In contrast, "Create GVS" generates a new .xml file that includes all required initial settings. 

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/BrunosCodeLab/Images/refs/heads/main/GVS_Editor-APP/selectORcreate.png" alt="Photo" width="400" />
</div>
<br>

By selecting or creating a GVS, a dropdown menu appears at the bottom left. It displays a list of nodes, indicating with a checkmark which ones are active and saved in the .xml file, and which are not.

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/BrunosCodeLab/Images/refs/heads/main/GVS_Editor-APP/nodesList.png" alt="Photo" width="250" />
</div>
<br>

If the user wants to Add or Remove a specific node (referred to from this point as a category) they can select the desired category and click the corresponding Add or Remove button. When choosing Add, a prompt appears asking whether to add the entire category or only selected subnodes. Selecting No leads to a screen for modifying nodes, although that process will be explained in more detail later.

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/BrunosCodeLab/Images/refs/heads/main/GVS_Editor-APP/popup_fullNode.png" alt="Photo" width="400" />
</div>
<br>

Let’s consider the Structure category. Above it, all its subnodes are displayed. The Structure node is the only category specifically designed for a more visually appealing layout, as its first subnode (StructureObjects), which contains all other subnodes, is hidden from view. For all other categories, the tree structure is generated recursively.

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/BrunosCodeLab/Images/refs/heads/main/GVS_Editor-APP/main.png" alt="Photo" width="400" />
</div>
<br>

Clicking the Modify button opens a new window that displays the structure of the selected category along with all its subnodes. When the user clicks a checkbox, it automatically deselects all nodes nested under that parent node. To select all descendant nodes at once, they can right-click on the node name and choose "Select All descendants".

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/BrunosCodeLab/Images/refs/heads/main/GVS_Editor-APP/modify.png" alt="Photo" width="400" />
</div>
<br>

The Add Custom Node feature is designed to work in conjunction with the Modify window. In this context, right-clicking gains new functionality. After the user enters a name for the new custom node, they should right-click on a specific node within the Modify window.

For example, right-clicking on Stiffener reveals two additional options:

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/BrunosCodeLab/Images/refs/heads/main/GVS_Editor-APP/customNodeOptions.png" alt="Photo" width="250" />
</div>
<br>

In GVS, everything revolves around precise positioning. The user must choose a sibling node, which essentially defines the hierarchical level at which the new node will be created. Nodes such as Stiffener, StiffenerOnFreeEdge, Beam, Plate, and Opening all exist at the same depth level. Once a sibling is set, it becomes possible to copy subnodes from one of the reference nodes into the custom node.


<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/BrunosCodeLab/Images/refs/heads/main/GVS_Editor-APP/customNode.png" alt="Photo" width="400" />
</div>
<br>

By clicking the Add button, the user creates the Custom Node. It’s important to note that only Custom Nodes display a trash can icon beside them. This is because standard nodes can be toggled on or off at any time, as they can always be recreated by retrieving them from the reference file. A Custom Node, however, is created once and can only be deleted if no longer needed. To have a different custom configuration, the user must create a new Custom Node from scratch. Additionally, the subnodes of a Custom Node cannot be checked or unchecked individually, because once they are deleted, they cannot be restored from any reference source.

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/BrunosCodeLab/Images/refs/heads/main/GVS_Editor-APP/customNodeSnippet.png" alt="Photo" width="250" />
</div>
<br>

In the Modify window, the user can click Apply Changes to make the new node visible and ready for editing in the GVS Editor. However, at this stage, the node is not yet saved in the .xml file. To store the changes permanently, the user must click Save changes.

<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/BrunosCodeLab/Images/refs/heads/main/GVS_Editor-APP/customNodeShowcase.png" alt="Photo" width="400" />
</div>
<br>


Now that the basics have been explained, it’s worth noting that in the top right corner of the GVS Editor, there are four icons. Hovering over each icon reveals its purpose. From left to right, these icons represent Logs, Manual, Verify XML, and Change Version. 


Here's a representation of how logs look like, they are basically cleaned XML comments:


<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/BrunosCodeLab/Images/refs/heads/main/GVS_Editor-APP/logs.png" alt="Photo" width="800" />
</div>
<br>


---

<p align="center">Closed-source project - no source code available.</p>

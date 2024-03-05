<!-- PySTIXView documentation master file, created by
sphinx-quickstart on Tue Mar  5 20:37:27 2024.
You can adapt this file completely to your liking, but it should at least
contain the root `toctree` directive. -->

# Welcome to PySTIXView’s documentation!

<a id="module-pystixview"></a>

### *class* pystixview.PySTIXView(height: str, width: str, notebook: bool = False, select_menu: bool = False, filter_menu: bool = False, style: str = 'square-flat')

Class to create a graph representing STIX objects and relationships

* **Parameters:**
  * **height** – Height of the graph section in px
  * **width** – Width of the graph section in px
  * **notebook** – If True render the graph in a Jupyter Notebook
  * **style** – Style of node icons. It can be one of the following             square-flat (default)
    square-dark
    square-lite
    noback-flat
    noback-dark
    round-flat

#### add_bundle(bundle: Bundle | dict | str)

Add a Bundle to the graph

* **Parameters:**
  **bundle** – Bundle object to add to the graph.
* **Returns:**
  True if the object was added successfully
* **Raises:**
  **TypeError** – If an invalid Bundle object is provided

#### add_custom_stix_type(custom_type: str, node_icon: str = None, node_color: str = None)

Define a custom STIX object type by assigning an icon or a color to the node.
One of icon or a color must be provided.

* **Parameters:**
  * **custom_type** – Name of the custom type to define
  * **node_icon** – URL or local path to the image to use as node icon
  * **color** – Color to assign to the node in hex rgb format
* **Raises:**
  **ValueError** – If an attempt is made to add a custom type that is already defined.

#### add_node(sdo: AttackPattern | Campaign | CourseOfAction | Identity | Indicator | Infrastructure | IntrusionSet | Location | Malware | MalwareAnalysis | Note | ObservedData | Opinion | Report | ThreatActor | Tool | Vulnerability | str | dict, is_custom: bool = True, node_icon: str = None, color: str = None)

Add a node to the graph

* **Parameters:**
  * **sdo** – STIX Domain Object to add to the graph
  * **is_custom** – Set to True to add a custom STIX Object (one of node_icon or color must be provided)
  * **node_icon** – URLs or local path to the image to use as node icon
  * **color** – Color to be assigned to the node in place of the image. Hex RGB format is accepted
* **Returns:**
  True if the node was added correctly
* **Raises:**
  * **KeyError** – If a custom type does not have any image or color for the node
  * **TypeError** – If an invalid STIX Domain Object is provided

#### add_relationship(relationship: Relationship | str | dict)

Add a Relationship object to the graph

* **Parameters:**
  **relationship** – STIX Relationship Object to add
* **Returns:**
  True if the relationship is added successfully
* **Raises:**
  **TypeError** – If an invalid Relationship object is provided

#### save_graph(name, show_physics_buttons: bool = False, show_node_buttons: bool = False, show_edge_buttons: bool = False, graph_option: str = None)

Generate and save HTML file containing the graph.

* **Parameters:**
  * **name** – Name of the file to save the graph as
  * **show_physics_buttons** – Set to True to show graph physics options menu
  * **show_node_buttons** – Set to True to show graph node options menu
  * **show_edge_buttons** – Set to True to show graph edge options menu
  * **graph_option** – 

#### show_graph(show_physics_buttons: bool = False, show_node_buttons: bool = False, show_edge_buttons: bool = False, graph_option: str = None)

Generate and return HTML code to render the graph. 
In case of Jupyter Notebook, the graph is rendered via IPython.display.HTML.

* **Parameters:**
  * **show_physics_buttons** – Set to True to show graph physics options menu
  * **show_node_buttons** – Set to True to show graph node options menu
  * **show_edge_buttons** – Set to True to show graph edge options menu
  * **graph_option** – 
* **Returns:**
  HTML code representin the graph. 
  If execute in a Jupyter Notebook, an IPython.display.HTML object is returned

#### to_json()

Get graph data in JSON format

* **Returns:**
  JSON representation of the graph

# Indices and tables

* [Index](genindex.md)
* [Module Index](py-modindex.md)
* [Search Page](search.md)

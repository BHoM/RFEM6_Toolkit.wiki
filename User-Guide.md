# Getting Started

Before starting to use the RFEM6_toolkit, a little preparation is required.

1. [BHoM Installer](https://bhom.xyz/)

2. Prepare RFEM6

:warning: To effectively use the RFEM6_Toolkit, it is crucial to have access to both an RFEM6 license and a [WebService and API license](https://www.dlubal.com/en/solutions/online-services/webservice-and-api). Be aware that the RFEM6_Toolkit does NOT use the gRPC API provided by Dlubal. While it is possible to access the RFEM6 API to a certain extent with just a valid RFEM6 license, this would significantly limit the user in terms of the actions they can perform and the quantity of elements that can be pushed into RFEM6. :warning:

## BHoM Installation
At this stage, the RFEM6_Toolkit is only available within the BHoM alpha version, which is only accessible internally at BH. To ensure that the RFEM6_Toolkit is available in your BHoM version, please make sure you are on the BHoM alpha version **231218_BuroHappold_BHoM_v7.0.alpha** or later. However, the RFEM6_Toolkit will presumably also be available within the BHoM beta version and will be freely available to those outside of BH by the end of February or beginning of March 2024.

The installation itself is quite straightforward. If open, please close all Excel, Revit or Rhino windows and simply run the installer.

## Prepare RFEM6
Open RFEM6. Navigate to 'Options' > 'Program Options & Settings'.

<div style="text-align:center">
    <img width="209" height="152" alt="image" src="https://github.com/user-attachments/assets/d2c57a21-fa01-42e0-b1e5-9103d7964d0d" />"
</div>


<img width="900" height="842" alt="image" src="https://github.com/user-attachments/assets/139c3514-af89-44d9-8858-8eec64ea878c" />



The following window will appear. Under the 'Options' tab at the very bottom, you will find the 'WebService' section. Please select 'Start the server automatically with the application' and apply the changes.

* :warning: This step might require administrative rights on your machine. :warning:  


# Current Capabilities 

This section aims give an overview of the RFEM6_Toolkit's current capabilities, supported objects/types, and limitations, and to potentially share some useful tips and tricks for using the RFEM6_Toolkit 💡. For a brief overview of its current stage of development, please see [here](https://github.com/BHoM/RFEM6_Toolkit/wiki/Feature-Overview).

In the following sections, the objects covered are classified into two different categories. The first category is Geometry, which includes geometrical features such as Nodes, Edges, and Members, along with the Properties necessary for defining these elements (Materials, Sections, Surface Properties), and Constraints (e.g., Nodal Supports, Line Support).

## Pushing/Pulling Structural Elements

### Push/Pull Process
Before you get started please make sure that exactly one RFEM6 project has been opend. 


For both actions, an adapter is required; in this case, the RFEM6 Adapter. When performing a push, an additional push component is needed, whereas a pull operation requires a pull component. An example of a setup for both push and pull operations is illustrated below. The geometry intended for pushing should be input into the 'objects' section of the Push component. In contrast, the Pull component requires an additional 'FilterByBHoMType' component, as well as a 'Type' component corresponding to the BHoM Type that is intended to be pulled.  
To initiate the process, simply activate both the Adapter and the Push/Pull component. 

<div style="text-align:center">
    <img width="801" height="537" alt="image" src="https://github.com/user-attachments/assets/e36060a0-a084-4659-a66a-0761144499c5" />
</div>

### Nodes + Nodal Supports
When transferring points from BHoM into RFEM6, the appropriate BHoM object to use is Node. Nodes in BHoM not only contain attributes that describe geometrical properties, but also an attribute for nodal support. This support input is provided via an object of the type Constraint6DOF (see image below). If no support is required, you can simply omit the support input for the Nodes.

<div style="text-align:center">
    <img width="660" height="295" alt="image" src="https://github.com/user-attachments/assets/ac7f45b5-99ef-4440-a14f-283885311f6f" />
</div>


### Edges + Line Supports
The transfer of lines into RFEM6 requires the use of BHoM objects of the type 'Edge.' Similar to Nodes, Edges have an attribute representing a geometrical component, in this case, a Curve, and a support. The process of defining Edges is analogous to that of Nodes. However, it's worth noting that only polylines, circles, or arcs can be pushed into RFEM6. Generally, Lines and Polylines are preferred over other curve types.

<div style="text-align:center">
    <img width="606" height="537" alt="image" src="https://github.com/user-attachments/assets/4d08a03c-b0ab-44a0-a7aa-1025326eb2a3" />
</div>

### Bar + Hinge + Nodal Support
When creating BHoM Bars, they require an appropriate section. In the example below, this is a steel section from the internal BHoM datasets, although it is also possible to define custom sections.
In addition to the section, Bars must be assigned a line—alternatively, they can be defined by specifying a start and end point.
Releases define how Bars are connected and correspond to hinges in RFEM6.

<div style="text-align:center">
   <img width="1070" height="401" alt="image" src="https://github.com/user-attachments/assets/7c557987-240a-4c24-87a1-be94cfbee2db" />
</div>

### Panel + Opening + Line Support
When preparing a panel for pushing into RFEM6, this can be achieved by first defining its outlines. The 'property' parameter, which is an object itself, must also be defined. Currently, only properties of the 'ConstantThickness' type are supported. These properties additionally require a numerical value to define the panel thickness, as well as a material. It is possible to use a predefined BHoM dataset of different materials, although currently, only Concrete and Steel of different grades are supported.

In cases where the Panel outlines should be reinforced with Line support, Edges defined by curves matching the Panel outlines need to be established and equipped with the desired support (see [here](https://github.com/BHoM/RFEM6_Toolkit/wiki/User-Perspective#edges--line-supports)).


<div style="text-align:center">
    <img width="666" height="317" alt="image" src="https://github.com/user-attachments/assets/750e53bf-e47c-480e-bf10-4a39d8c30bc6" />
</div>


## Pushing/Pulling Loads

### Two Stage Push

When pushing loads from BHoM into RFEM6, it's important to follow a specific pattern, slightly different from the standard push process, to ensure successful execution. This method can be referred to as a 'two-stage push', meaning that the push process is divided into two distinct stages. The first stage involves pushing geometric features, as discussed above. The second stage deals with pushing various Load Cases and Loads. An example of this two-stage push is illustrated in the image below. It's crucial to ensure that the first push always includes the geometry intended for RFEM6.
  
<div style="text-align:center">
    <img width="673" height="637" alt="image" src="https://github.com/user-attachments/assets/c56afb30-1f47-4dee-a39c-9074fc520eba" />
</div>


### Load Case

When pushing Loads into RFEM6, the ability to push Load Cases is a critical feature. However, it's important to note that the definition of Load Cases in BHoM and the Load Case definition in RFEM do not align perfectly, meaning there isn't a direct one-to-one relationship between them (see images below)

![image](https://github.com/BHoM/RFEM6_Toolkit/assets/104030973/ea003b09-8a57-4921-abf9-6c541a88b6d8)
![image](https://github.com/BHoM/RFEM6_Toolkit/assets/104030973/ad8cba8f-b859-4a3a-afe9-1bdc27370609)

Below is a table showing the corresponding Load Cases between BHoM and RFEM6:

|BHoM                    | RFEM6                 | Correspondence |
| ---------------------- | --------------------- | -------------- |
| Dead                   | Permanent             | Exact match    |
| SuperDead              | Permanent/Imposed     | Exact match    |
| Live                   | Imposed loads - A     | First option   |
| Wind                   | Wind                  | Exact match    |
| Seismic                | Seismic Action        | Exact match    |
| Temperature            | Temperature(non Fire) | Exact match    |
| Snow                   | Finnland, Iceland...  | First option   |
| Accidental             | Accidental Action     | Exact match    |
| Prestress              | Prestress             | Exact match   |

**Note:** When pushing Load Cases into RFEM, a 'Static Analysis Setting' will be created automatically. This setting is of the type 'Geometrically linear'.

### Point Load
When defining Point Loads for pushing into RFEM6, there are several important considerations. Firstly, RFEM6 does not support Point Loads that apply both forces and moments to the same point. However, it is possible to push both by inputting vectors into the corresponding fields of the 'PointLoad' BHoM component (refer to the image below).

Moreover, the definition of Point Loads requires a 'LoadCase' and a 'BHoMGroup' of the Node type, which hosts the Location(s) of the defined Node. As a practical tip, it can sometimes be beneficial to add only one node to each 'BHoMGroup'. This approach results in numerous 'BHoMGroups', each with a single referenced node, rather than one 'BHoMGroup' containing multiple referenced 'Nodes'. This method is demonstrated in the image below by simply grafting the element input of the 'BHoMGroup'. 

<div style="text-align:center">
    <img width="1319" height="589" alt="image" src="https://github.com/user-attachments/assets/ac7f45b5-99ef-4440-a14f-283885311f6f" />
</div>



### Bar Load

The process of defining Bar Loads in BHoM is quite similar to that of Point Loads (refer to the image below and compare with the previous section). However, there are some nuances in the definition of force and moment vectors. Currently, RFEM6 only accepts loads oriented parallel to the X, Y, or Z axis. Therefore, if loads in different directions are required, it would be necessary to deconstruct the force/moment vector into multiple vectors that meet this orientation criterion. Similar to Point Loads, it is also not possible to push Bar Loads that have both forces and moments attached to them. Presently, only uniformly distributed loads can be pushed.

Upon closer examination of the definition of a Bar Load, which in BHoM is called 'BarUniformlyDistributedLoad', it can be observed that, as mentioned earlier, it appears very similar to the Point Load. However, it has additional inputs, of which 'axis' can currently be ignored. In contrast, the 'Projections' input allows the user to apply the load directly on the Bar in its corresponding orientation or in a projected manner (refer to the images below).

<img src="https://github.com/user-attachments/assets/65307e2b-793f-42f8-ad77-49d1e5a39141" width="400">
<img src="https://github.com/BHoM/RFEM6_Toolkit/assets/104030973/f1f382b5-a15c-4959-a576-5c6a4626ae8a" width="350">

### Line Load
In RFEM6, at least two types of Line Loads are defined: 'Line Loads' and 'Free Line Loads'. However, both types are always applied to at least one Panel (or a line of a panel).

#### Free Line Loads
The image below illustrates the definition of a Free Line Load. The corresponding BHoM component representing Line Loads (Free or non-Free) is the 'GeometricalLineLoad'. In the case of Line Load, the RFEM6_Toolkit supports trapezoidal-shaped loads (where ForceA and ForceB, or Moments, differ in magnitude). As with the Bar Load, here too, Force or Moment vectors should always be parallel to the X, Y, or Z axis. Also, Moments and Vectors should not be combined in the same 'GeometricalLineLoad'. Note that the 'GeometricalLineLoad' also requires input objects. This is a 'BHoMGroup' of type 'IAreaElement' (Note: Not Type Panel!!!), representing the Panels on which the Load will be placed. This input is not mandatory; if objects are not defined, the load will simply be defined on all panels. In general, it is recommended to always define the corresponding Panels. 

<img width="608" height="435" alt="image" src="https://github.com/user-attachments/assets/46ec53cf-9a88-45f1-9e14-d12c4f40b57d" />

<img src="https://github.com/BHoM/RFEM6_Toolkit/assets/104030973/f630923d-0ab6-42d1-9db9-f8abc3ec5fc3" width="400">

Note that in order to work with GeometricalLineLoads in combination with the RFEM6_Toolkit, it is necessary to apply a Fragment to the Line Load (please see section 'Add Fragment to GeometricalLineLoad'). 

#### Line Load (Non Free)
The definition of a Line Load works similarly to that of a Free Line Load. The main difference is that it is not necessary to assign any Panel to the 'GeometricalLineLoad', and it is essential that the input of the location is a line located on the outline of a Panel. Except for this, the definition of the Line Load works analogously to that of a Free Line Load, which also includes the addition of a Fragment (please see section 'Add Fragment to GeometricalLineLoad').  
<img src="https://github.com/user-attachments/assets/2035de7a-42ac-45d0-866f-dc7c52debe1f" width="700">


Below are two examples of pushed Line Loads: one with a trapezoidal load and one without.

<img src="https://github.com/BHoM/RFEM6_Toolkit/assets/104030973/ccc1154d-e249-4814-807f-1086cea3be15" width="350">
<img src="https://github.com/BHoM/RFEM6_Toolkit/assets/104030973/bb55074a-c96e-4f48-af8f-7f621a27b5bd" width="350">

#### Add Fragment to GeometricalLineLoad

Since BHoM does not inherently have classes that represent the concept of a free line load or distinguish between line loads and free line loads, it was necessary to introduce additional information into the 'GeometricalLineLoad'. This additional information allows for the distinction between the two types of line loads (free and non-free). This distinction has been achieved by defining a Class and Enum, which now must be added to the initial 'GeometricalLineLoad' to enable users to define both types of line loads.

An example of how this can be done is shown in the image below. In addition to the 'GeometricalLineLoad', the user will need three additional BHoM components: an 'AddFragment' component, an 'RFEM6GeometricalLineLoadTypes' component, and an Enum of type 'GeometricalLineLoadTypesEnum'. To locate these components, it is recommended to use the BHoM browsing option (press Shift+Ctrl+B).

After assembling all components as illustrated below, the resulting IBHoMObject represents the modified 'GeometricalLineLoad' and can, if modeled correctly, be pushed into RFEM6.

<img width="1397" height="280" alt="image" src="https://github.com/user-attachments/assets/6581ef6c-c51e-4e10-9134-f1c07bc7e9be" />

### Free Area Load

The definition of area loads in BHoM is accomplished using the class 'AreaUniformlyDistributedLoad'. As the name suggests, it is currently only possible to push uniformly distributed area loads into RFEM6 using the toolkit.

An example of a setup for an 'AreaUniformlyDistributedLoad' is shown in the image below. The setup appears very similar to previous load definitions. The pressure is a vector (currently, only vectors in the Z direction are supported). Load cases and objects are defined as previously seen, using a BHoMGroup of type 'IAreaElement'. The 'Axis' input can be ignored. The pushing of area loads can be performed as either projected or non-projected loads using a toggle button.


<img src="https://github.com/user-attachments/assets/89c7843e-0b1c-42aa-95b9-6e9c3faa6bb4" width="400">

<img src="https://github.com/BHoM/RFEM6_Toolkit/assets/104030973/515ec6a0-4bc0-41bd-b098-ec1bd9ef28a8" width="400">

### Free Polygonal Load
Free Polygonal Loads work almost exactly like the definition and push of Free Area Loads. The only difference is that an additional attribute must be added to the AreaUniformlyDistributedLoad BHoM object (see image below).
This added attribute is a BHoM Polygon (BH.oM.Geometry.Polygon) object—note that it must not be a simple Grasshopper Polyline.
Adding this attribute may trigger a warning (see the yellow-colored GH node below), but this should not affect your workflow.

<img width="1209" height="503" alt="image" src="https://github.com/user-attachments/assets/373b0314-d8bb-4195-a174-bc716518b8ff" />

## Pull Results


### Nodal Results

An example of how to pull Nodal results can be seen in the example below.  
The NodeResultRequest requires the ResultType, while for now only NodeReaction has been defined.  

It requires the Case, which refers to the LoadCase.  
In addition to that, the corresponding Node object needs to be referenced by using the id of the corresponding object.  

The pulled object now shows the forces and moments in the corresponding directions, plus object ids and the case id.  
The timesteps, orientation and mode number are not used during the pull process.

<img width="1047" height="613" alt="image" src="https://github.com/user-attachments/assets/5979e7f9-c2c6-4750-b36b-381a0aea0694" />


### Bar Result

An example of how to pull Bar results can be seen in the example below.  
Only the ResultTypes for BarForce, BarDeformation, BarStress, BarStrain and BarDisplacement have been implemented.  

The Division input has no effect as the Adapter will use the RFEM6 default Division for the Bar.  

The pulled result should now have components in each direction for forces and moments.  
It has an attribute pointing to the object id and the position, where the position refers to the relative position on the corresponding Bar.  

<img width="1235" height="341" alt="image" src="https://github.com/user-attachments/assets/e40a3f5b-9807-46f6-adf8-879ca81a2a5e" />


# Good to know 💡

## Summary Load Features
Ass it is easy to lose track of the differnt specific features of the differnt Load types here a table with a brief suppery. 

| Name/Type   | M/F Mixed  |  X,Y,Z Parallel  | Trapez. Option | UDL         | Uses Fragments |
|:------------|:-----------|:-----------|:--------------|:------------|:---------------|
| Point Load  | ✓          | ✗          | ✗             | ✗           | ✗              |
| Bar Load    | ✓           | ✗           | ✗             | ✓           | ✗              |
| Line Load   | ✗          | ✓          | ✓             | ✓           | ✓              |
| Area Load   | ✗*        | ✓†         | ✗             | ✓           | ✗              |
| Free Polygonal Load   | ✗*        | ✓†         | ✗             | ✓           | ✗              |


-  \*  : Area Load only allows Forces and does not support Moments
-  †  : Area Load only permits force vectors to be parallel to the Z-axis.

## About BHoM Class Names
Since the naming conventions for different geometry classes can sometimes be confusing, this table [here](https://github.com/BHoM/RFEM6_Toolkit/wiki/Feature-Overview) is designed, among other purposes, to help you keep track of them. The 'Semantic' row provides information about the content of each row, while the adjacent cells indicate the BHoM Class used to define each object, or the corresponding RFEM6 Type.

## General
There are usually multiple ways to define objects in BHoM. For example, most objects can typically be created either by using a class constructor or an engine method. It's important to understand that all the definitions discussed here are not the absolute truth. Typically, you will have numerous options for defining different geometrical, load, or any other type of object within BHoM.

An example file, which includes the examples discussed here, will be provided in the near future!




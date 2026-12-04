# Supported versions

| | |
|:---|:---|
| RFEM | **6.15.x** only. Older RFEM6 versions used the Dlubal Web Service API, which Dlubal no longer maintains, and are not supported by the current installer. |
| Dlubal API | Dlubal API II (gRPC) through the `Dlubal.Api.NetFramework` package. Requires an API key, see [User Guide](https://github.com/BHoM/RFEM6_Toolkit/wiki/User-Guide#prepare-rfem6). |
| Host | Built for .NET Framework 4.8. Tested in Rhino 8 / Grasshopper. |

# Geometry + Constraints + Properties

Push uses `PushType.CreateOnly`: objects are created in RFEM6 and existing RFEM6 objects are never updated or deleted, with the exception of user-defined materials whose properties differ from the pushed ones. Objects that already exist in the model are reused instead of duplicated (see [Reuse of existing objects](#reuse-of-existing-objects)).

## Geometry

| Semantic | BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Node | Node | Node | Point + Constraint | <ul><li>[x] Create</li><li>[x] Read |
| Edge | Edge | Line | Line, Polyline, Arc and Circle curves only. Polylines are split into one RFEM line per segment. | <ul><li>[x] Create</li><li>[x] Read |
| Member | Bar | Member | Orientation angle is pushed and pulled. | <ul><li>[x] Create</li><li>[x] Read |
| Panel | Panel | Surface | Planar surfaces. Boundary edges are snapped into a closed loop on pull. | <ul><li>[x] Create</li><li>[x] Read |
| Opening | Opening | Opening | Openings of panels | <ul><li>[x] Create</li><li>[x] Read |

## Constraints

| Semantic | BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Nodal Support | Constraint6DOF | Nodal Support | Only pushed as `Node.Support`. Supports with the same stiffnesses are shared. | <ul><li>[x] Create</li><li>[x] Read |
| Line Support | Constraint6DOF | Line Support | Only pushed as `Edge.Support`. | <ul><li>[x] Create</li><li>[x] Read |
| Line Release | Constraint4DOF | Line Release | Only pushed as `Edge.Release`. | <ul><li>[x] Create</li><li>[x] Read |
| Hinges | Constraint6DOF | Member Hinge | Only pushed as `Bar.Release`. Fully fixed ends get no hinge. | <ul><li>[x] Create</li><li>[x] Read |
| Surface Support | Constraint6DOF | Surface Support | | <ul><li>[ ] Create</li><li>[ ] Read |

DOF types other than free, fixed and spring are pushed as fixed, with a warning.

## Properties

| Semantic | BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Material | IMaterialFragment | Material | BHoM dataset materials are created from the RFEM6 catalogue by name. Other isotropic materials (and MaterialsUSA lightweight concrete) are created as user-defined materials from their properties. | <ul><li>[x] Create</li><li>[x] Read |
| Section Properties | ISectionProperty | Cross-Section | Catalogue sections by name. Sections without a catalogue name are created from their dimensions as parametric I, RHS, rectangle (R_M1) or circle (CIRCLE_M1) sections. Other shapes are pushed with a simplified definition and a warning. | <ul><li>[x] Create</li><li>[x] Read |
| Surface Properties | ConstantThickness | Thickness | Uniform thickness only. | <ul><li>[x] Create</li><li>[x] Read |

# Loading

## Load Case

| Semantic | BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Load Case | Loadcase | Load Case | There is no 1:1 relationship between BHoM and RFEM6 load case natures, see [User Guide](https://github.com/BHoM/RFEM6_Toolkit/wiki/User-Guide#load-case). Load case 1 is always pushed as permanent. A geometrically linear static analysis setting is created if the model has none. | <ul><li>[x] Create</li><li>[x] Read |
| Load Combination | LoadCombination | Load Combination | | <ul><li>[ ] Create</li><li>[x] Read |

## Loads

| Semantic | BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Nodal Load | PointLoad | Nodal Load | Forces and moments in global axes. | <ul><li>[x] Create</li><li>[x] Read |
| Line Load | GeometricalLineLoad | Free Line Load / Line Load | Use the `RFEM6GeometricalLineLoadTypes` fragment to choose between free and non-free line loads. Without it the load is pushed as a free line load. Free line loads carry forces only and are placed by their XY coordinates. Non-free line loads must lie on a straight RFEM6 line, matching its start and end in the same direction. Trapezoidal loads are supported. | <ul><li>[x] Create</li><li>[x] Read |
| Bar Load | BarUniformlyDistributedLoad | Member Load | Uniform loads over the full member length. | <ul><li>[x] Create</li><li>[x] Read |
| Area Load | AreaUniformlyDistributedLoad | Surface Load / Free Polygon Load | Uniform forces only. Add a `Polygon` to push a free polygon load, which must lie in a plane parallel to XY, XZ or YZ. | <ul><li>[x] Create</li><li>[x] Read |

Bar, line and area loads in any direction are pushed as one RFEM6 load per non-zero X, Y and Z component.

# Results

Reading results is not available in the current version. It was part of the Web Service implementation and has not been migrated to Dlubal API II yet.

| Semantic | BHoM Request Type | Implementation |
|:---|:---|:---|
| Nodal Results | NodeResultRequest | <ul><li>[ ] Read</li> |
| Bar Results | BarResultRequest | <ul><li>[ ] Read</li> |

# Reuse of existing objects

To avoid duplicates when pushing into a model that already has content, the adapter matches pushed objects to existing RFEM6 objects:

| BHoM type | Matched when |
|:---|:---|
| Node | An RFEM6 node is at the same position, to the millimetre. |
| Edge | An RFEM6 line has the same definition nodes, arc control point or circle. |
| Bar | The RFEM6 line of the bar already carries a member. The existing member is kept unchanged. |
| Panel / Opening | An RFEM6 surface or opening has the same boundary lines. |
| Material | An RFEM6 material has the same name. User-defined materials are updated if their properties differ. |
| Section Property | An RFEM6 cross-section has the same name. |
| Surface Property | An RFEM6 thickness has the same material, thickness and name. |

New objects are numbered from the first free RFEM6 number of their type.

# Limitations

## Not supported

| Feature | Status |
|:---|:---|
| Update and Delete | Not implemented. Push only creates objects. |
| Results | Not migrated to Dlubal API II yet. |
| Load combinations | Pull only. |
| Surface supports | Not implemented. |
| Standalone push of `RFEMNodalSupport`, `RFEMLineSupport` or `RFEMHinge` | Push supports and hinges through `Node.Support`, `Edge.Support`, `Edge.Release` and `Bar.Release` instead. |
| Curves other than Line, Polyline, Arc and Circle | Rejected with an error. |
| Local axes for loads | Point loads with a local axis are pushed in global axes, and projected loads in local axes are pushed unprojected, with a warning. |
| Non-uniform bar and area loads | Only uniformly distributed bar and area loads are supported. |

## Known issues

* **Other Rhino plug-ins loading gRPC.** Plug-ins that ship their own `Grpc.Core` or `Google.Protobuf` (for example SOFiSTiK or IDEA StatiCa) can make the Dlubal API client fail to load. The adapter loads its own copies from `C:\ProgramData\BHoM\Assemblies\RFEM6_Client` first, which resolves most cases. With the **IDEA StatiCa** plug-in loaded in Rhino on .NET Framework, push and pull still fail. Run Rhino on .NET 8 or unload the plug-in.
* **Dlubal Grasshopper plug-in.** It can conflict with the toolkit and should be uninstalled.
* **Several RFEM6 instances.** RFEM6 moves its API server off port 9000 when that port is taken. The adapter searches ports 9000 to 9010 and connects to the first running RFEM6. Use the adapter with a `port` input to choose an instance.
* **Licence limits.** API access depends on the RFEM6 licence. Demo licences limit the model size.
* **Material density.** RFEM6 derives the mass density of user-defined materials from the specific weight using the gravitational acceleration set in the model. The adapter reads that value from the model, so pushed and pulled densities match.

# Usage

```csharp
// Leave apiKeyName empty to use the "default" entry in config.ini
RFEM6Adapter adapter = new RFEM6Adapter(filePath: "", active: true);
adapter.Push(objects);
IEnumerable<object> nodes = adapter.Pull(new FilterRequest { Type = typeof(Node) });
```

`adapter.Wipeout()` deletes every object in the active RFEM6 model.

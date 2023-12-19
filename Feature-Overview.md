# Geometry + Constraints + Properties

## Geometry

| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Node | Node | Point | Point + Constraint | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Edge | Edge | Line | Curve + Constraint | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Member| Bar  | Member | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Panel| Panel| Surface | Plane Surface| <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Opening| Opening  | Opening | Opening of Panels| <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Constraints 

| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Nodal Support| Constraint6DOF| NodalSupport| Can Only be Pushed in combination with a node push | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Line Support| Edge | Line | Curve + Constraint | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Area Support| Edge | Line | Curve + Constraint | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Hinges| Edge | Line | Curve + Constraint | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Properties

| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Material| ISectionProperty| Section| Mainly focussin on Steel and Concrete | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Section Properties| ISectionProperty| Section| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Surface Properties| ISurfaceProperty| Thickness| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></u> |

# Loading

## Load Case
| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Load Case| Loadcase | Load Case| Comparing the BHoM LC with the RFEM6 LC ther is not 1:1 relationship between them. Users should be carfull when pushing Load case when it comes to imposed or snow loads.    | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Loads
| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Nodal Load| NodalLoad| Nodal Load| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Line Load| GeometricalLineLoad | Free/Line Load| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
|Bar Load| BarUniformlyDistributedLoad| Member Load| Applied loads need to be either in X,Y or Z direction | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></u> |
| Area Load| AreaUniformlyDistributedLoad| Surface Load| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
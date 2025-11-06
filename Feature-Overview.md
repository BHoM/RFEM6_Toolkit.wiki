# Geometry + Constraints + Properties

## Geometry

| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Node | Node | Point | Point + Constraint | <ul><li>[x] Create</li><li>[x] Read | 
| Edge | Edge | Line | Curve + Constraint | <ul><li>[x] Create</li><li>[x] Read  | 
| Member| Bar  | Member | | <ul><li>[x] Create</li><li>[x] Read   | 
| Panel| Panel| Surface | Plane Surface| <ul><li>[x] Create</li><li>[x] Read   | 
| Opening| Opening  | Opening | Opening of Panels| <ul><li>[x] Create</li><li>[x] Read   | 

## Constraints 

| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Nodal Support| Constraint6DOF| Nodal Support| Can Only be Pushed in combination with a node push | <ul><li>[x] Create</li><li>[x] Read | 
| Line Support| Constraint6DOF| Line Support | Can Only be Pushed in combination with a Edge push | <ul><li>[x] Create</li><li>[x] Read  | 
| Surface Support| Constraint6DOF | Surface Support|  | <ul><li>[ ] Create</li><li>[ ] Read   | 
| Hinges| Constraint6DOF| Hinge| Can Only be Pushed in combination with a Bar push | <ul><li>[x] Create</li><li>[x] Read   | 

## Properties

| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Material| ISectionProperty| Section| Mainly focussin on Steel and Concrete | <ul><li>[x] Create</li><li>[x] Read  | 
| Section Properties| ISectionProperty| Section| | <ul><li>[x] Create</li><li>[x] Read  | 
| Surface Properties| ISurfaceProperty| Thickness| | <ul><li>[x] Create</li><li>[x] Read |

# Loading

## Load Case
| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Load Case| Loadcase | Load Case| Comparing the BHoM LC with the RFEM6 LC ther is not 1:1 relationship between them. Users should be carfull when pushing Load case when it comes to imposed or snow loads.    | <ul><li>[x] Create</li><li>[x] Read  | 
| Load Combination| LoadCombination| load_combination|   | <ul><li>[ ] Create</li><li>[x] Read  | 

## Loads
| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Nodal Load| NodalLoad| Nodal Load| | <ul><li>[x] Create</li><li>[x] Read   | 
| Line Load| GeometricalLineLoad | Free/Line Load| | <ul><li>[x] Create</li><li>[x] Read   | 
|Bar Load| BarUniformlyDistributedLoad| Member Load| Applied loads need to be either in X,Y or Z direction | <ul><li>[x] Create</li><li>[x] Read  |
| Area Load| AreaUniformlyDistributedLoad| Surface Load/Free Polygonal Loads| | <ul><li>[x] Create</li><li>[x] Read   | 

# Results
| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
|Nodal Results| BarUniformlyDistributedLoad| Member Load| Applied loads need to be either in X,Y or Z direction | <ul><li>[x] Create</li><li>[x] Read  |
| Bar Results| AreaUniformlyDistributedLoad| Surface Load/Free Polygonal Loads| | <ul><li>[x] Create</li><li>[x] Read   |

# Geometry + Properties

## Geometry

| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Node | Node | Point | Point + Constraint | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Edge | Edge | Line | Curve + Constraint | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Member| Bar  | Member | Default is a ThickBeam| <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Panel| Panel| Surface | Plane Surface| <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Opening| Opening  | Opening | Opening of Panels| <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Properties

| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Section Properties| ISectionProperty| Section| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Surface Properties| ISurfaceProperty| Thickness| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></u> |

# Loading

| Sematic |BHoM type | RFEM type | Notes | Implementation |
|:---|:---|:---|:---|:---|
| Line Load| GeometricalLineLoad| Lineload/Freelineload| 'GeometricalLineLoad' can be pushed as either 'Line Loads' or 'Free Line Loads'| <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
|Bar Load| BarUniformlyDistributedLoad| Member Load| Applied loads need to be either in X,Y or Z direction | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></u> |
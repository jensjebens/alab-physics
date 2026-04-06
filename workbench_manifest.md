# Workbench Entity Manifest

## Key Findings
- 543 total rigid bodies in workbench assembly
- 537 have valid entity files
- Circuit board components (resistors, diodes, capacitors, etc.) have 32+ neighbors within 10cm — they're mounted ON circuit boards, not loose objects
- Counter surface at ~Y=98-101cm
- Most shelf boards lack collision shapes — objects fall through

## Entities by Surface Height
- Y=0-5: Floor objects (bottle caps, bench seat, small screws)
- Y=17-26: Lower shelves (shelf02, shelf05, shelf08, shelf10, shelf13)
- Y=39-47: Mid shelves (shelf04, shelf07, shelf10, shelf12)
- Y=59-65: Upper shelves (shelf01, shelf03, shelf06, shelf09, shelf11)
- Y=80-90: Camera rig
- Y=95-137: Counter surface + items on counter (benchtop01/02/03)
- Y=111-174: Wall shelving (shelf01, shelf02)

## Problem Entities (should NOT be physics bodies)
- Circuit board components (proc_dev_circuit_*): 32+ neighbors, mounted on boards
- These should either have RigidBody stripped or be excluded from settling

## Next Steps
1. Strip RigidBody from circuit board component entities (they're glued to boards)
2. Settle remaining entities per-surface-level
3. Add collision to shelf boards at each height

---
tags:
  - datatype
---
# `AdvPath`

<!--dt-desc-start-->
Displays that status of various settings in MQ2AdvPath
<!--dt-desc-end-->

## Members
<!--dt-members-start-->
/// member | bool Active
Plugin Loaded and ready
///

/// member | string CheckPoint
Checkpoint name
///

/// member | int CustomPaths
Gives a count filtered by CustomSearch
///

/// member | string CustomSearch
contains value used for filtering CustomPaths and /play listcustom
///

/// member | string Direction
N/R, Normal or Reverse
///

/// member | string Flag#
Can access flags 1 through 9
///

/// member | bool Fleeing
///

/// member | bool Following
Following spawn
///

/// member | int Idle
Idle time when following and not moving
///

/// member | float Length
Estimated length off the follow path
///

/// member | spawn Monitor
spawn you are following
///

/// member | int NextWaypoint
Number of NextWayPoint
///

/// member | string Path
Returns closest path
///

/// member | bool Paused
///

/// member | bool Playing
///

/// member | bool Pulling
///

/// member | bool Recording
///

/// member | int State
FollowState, 0 = off, 1 = Following, 2 = Playing, 3 = Recording
///

/// member | int Status
Status 0 = off , 1 = on , 2 = paused
///

/// member | bool WaitingWarp
///

/// member | int Waypoints
Total Number of Waypoints
///

/// member | string X[name/#]
Checkpoint name or Waypoint number, returns LOC or checkpoint name
///

/// member | string Y[name/#]
///

/// member | string Z[name/#]
///

<!--dt-members-end-->

<!--dt-linkrefs-start-->
[bool]: ../macroquest/reference/data-types/datatype-bool.md
[float]: ../macroquest/reference/data-types/datatype-float.md
[int]: ../macroquest/reference/data-types/datatype-int.md
[spawn]: ../macroquest/reference/data-types/datatype-spawn.md
[string]: ../macroquest/reference/data-types/datatype-string.md
<!--dt-linkrefs-end-->

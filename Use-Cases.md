The mc-logalizer is designed as an allround minecraft log analization tool and can be used for many applications.

This article refers to layer 1 of the [layer model](Layer-Model).

Currently covered are the following use cases:

  - cumulative online time between two points * (eg for backup optimazation)
  - server up/downtimes*
  - currently online players and their session length/login times
  - online times for a time range*
  - ...

All this data can be output as text, and the items marked with * also as timeline graph (or punchcard).

Desired graph drawing options:
  - fill modes
    - fill empty spaces to match defined time range exactly (standard?)
    - clip off empty spaces at left and right
    - clip every empty space (with minimal spacing between to activity ranges)
  - dimensions: height and/or width (standard: height is fixed to eg 100px and width automatic)
  - colors (including alpha)
    - background
    - labeling
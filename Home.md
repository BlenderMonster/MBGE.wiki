# Welcome to the MBGE wiki!

## MBGE

MBGE is short for Monster's Blender Game Engine. It is not a different engine. It is a different API to the BGE. It wraps around the current BGE API. The purpose is to provide a cleaner API as the BGE currently is providing. 

## MUTIL

MUTIL combines calls to the MBGE to some often used functions. For example it performs sensor checks or activates all actuators. This enables you to focus on your game logic rather than writing general purpose utility functions.

## Documentation

MBGE and MUTIL come with Python documentation. 

<pre>
import mutil
print( help(mutil) )
</pre>

You can find detailed online descriptions of each sub-module at the right navigation bar -->

Checkout https://github.com/BlenderMonster/MBGE

The repository includes a few demonstration files. 

## Distribution

### Python packages

MBGE and MUTIL can be placed in your Python folders or in separate folders. You link them to your .blend files via group: `\src\main\python\LinkedPythonFolder.blend\Group\LinkedPythonFolder`. You do not need to instantiate the group, but it would be saver to keep one at an hidden layer. With that linked group the Python packages `mbge` and `mutil` are available in the Python search path.
<pre>
import mbge
import mutil
</pre>

This is the preferred way to use MBGE and MUTIL. It offers easy update on both package via GIT.

Be aware to include the folders when distributing your game. When you do that ensure the paths of your .blend files are relative.


### Single blend file

In case you want to distribute a single blend file, you do not need to manually copy all Python files into your .blend file. 

You can append the group `src\main\blender\MBGE.blend\Group\MUTIL`. It includes `mbge`. Just in case you do not want `mutil` you can append group `src\main\blender\MBGE.blend\Group\MBGE`.

Be aware updating your file with new versions of MBGE or MUTIL can cause some additional work.
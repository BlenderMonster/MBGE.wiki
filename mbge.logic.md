Provides access to the game logic settings.

;maxFrames
:The maximum number of logic frames per render frame..

;frameRate
:The logic update frequency per second.

;exitKey
:The key code of the key used to exit the game session.

;averageFrameRate
:The estimated average frame rate in frames per second (readonly).

;renderNextFrame()
:Forces the renderer to render the current frame

----
Example
<pre>
mbge import logic
from mutils import sensors

def demonstrateMutil():
    if not sensors.onePositive:
        return

    print("The wanted frame rate is", logic.frameRate)
    print("The average frame rate is", logic.averageFrameRate)
</pre>
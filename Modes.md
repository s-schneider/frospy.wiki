![modes](https://user-images.githubusercontent.com/11460098/105144293-50937980-5afd-11eb-8642-4dda71780ef7.png)

Normal mode information, such as center frequencies, Q values and other user-defined information, such as sensitivity to shear or compressional wave velocity can be found in the two classes `Mode` and `Modes`.
`Modes` are list-like objects which contain multiple `Mode` objects.

`Mode`'s are dict-like objects that contain information about the specific mode, which can be accessed by keyword.

To import the mode catalog and select mode <img src="https://render.githubusercontent.com/render/math?math=_0S_2"> you can use the following lines of code, which creates a `Modes` object, containing only the mode
<img src="https://render.githubusercontent.com/render/math?math=_0S_2">:
```
from frospy.core.modes import read as read_modes
allmodes = read_modes()
modes = allmodes.select(name='0S2')
mode = modes[0]

>>> print(mode.n, mode.type, mode.l)
0 S 2
>>> print(mode.freq, mode.Q)
0.30928 509.684
>>> print(mode.qcycle)
503.54622923492565
```
Accessing the information in a dict style, using `mode['n']`, `mode['type']` etc. works too.

It is also possible to create new Mode objects and give your own values as an input:
```
from frospy.core.modes import Mode
mode = Mode(n=0, type='S', l=2, freq=0.309, Q=509)
>>> print(mode.n, mode.type, mode.l)
0 S 2
>>> print(mode.freq, mode.Q)
0.309 509
>>> print(mode.qcycle)
503.3261416756563
```

[sourcecode](https://github.com/s-schneider/frospy/blob/main/frospy/examples/modes.py)
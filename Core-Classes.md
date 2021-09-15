## [Modes](modes)
![modes](https://user-images.githubusercontent.com/11460098/105144293-50937980-5afd-11eb-8642-4dda71780ef7.png)


Import mode catalog
```
from frospy.core.modes import read as read_modes
allmodes = read_modes()
m = allmodes.select(name='0S2')
```
Create new modes
```
from frospy.core.modes import Mode
m = Mode(n=0, type='S', l=2, freq=0.309, Q=509.684)
```
## [Spectrum](spectrum)
Spectrum ..
## [Set and Splittingfunc](splittingfunc)
Splittingfunc ..
## [Segment and Pick](segment-and-pick)
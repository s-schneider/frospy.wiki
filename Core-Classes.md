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
![segment](https://user-images.githubusercontent.com/11460098/105144300-51c4a680-5afd-11eb-9f85-996bf07fabd5.png)
![pick](https://user-images.githubusercontent.com/11460098/105144297-512c1000-5afd-11eb-8ff0-ad4ce3e7035e.png)




Create pick of frequency window
```
from frospy.spectrum.controllers import get_pick
spec = Spectrum(Input for Spectrum)
pick = get_pick(spec, [freq1, freq2], mode, weighting-method, eventname)
```
## [Set and Splittingfunc](splittingfunc)
Splittingfunc ..
## [Segment and Pick](segment-and-pick)
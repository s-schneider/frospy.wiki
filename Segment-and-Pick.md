![segment](https://user-images.githubusercontent.com/11460098/105144300-51c4a680-5afd-11eb-9f85-996bf07fabd5.png)
![pick](https://user-images.githubusercontent.com/11460098/105144297-512c1000-5afd-11eb-8ff0-ad4ce3e7035e.png)




Create pick of frequency window
```
from frospy.spectrum.controllers import get_pick
spec = Spectrum(Input for Spectrum)
pick = get_pick(spec, [freq1, freq2], mode, weighting-method, eventname)
```
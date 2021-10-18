![pick](https://user-images.githubusercontent.com/11460098/105144297-512c1000-5afd-11eb-8ff0-ad4ce3e7035e.png)
Auxiliary input data for splitting function measurements can be added using the `Segment` and `Pick` classes.
Segments are list-like objects which contain multiple `Pick` objects, i.e. frequency and time windows with additional information such as the weight, modes within the frequency window and event or source name.

The following example demonstrates how to create `Pick` object of a frequency window for a given [Spectrum]() object
```
from frospy.spectrum.controllers import get_pick
spec = Spectrum(Input for Spectrum)
pick = get_pick(spec, [freq1, freq2], mode, weighting-method, eventname)
```

![segment](https://user-images.githubusercontent.com/11460098/105144300-51c4a680-5afd-11eb-9f85-996bf07fabd5.png)

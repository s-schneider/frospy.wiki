![spectrum](https://user-images.githubusercontent.com/11460098/105144305-525d3d00-5afd-11eb-9061-a3f02f1bdc21.png)

```
from obspy.core import read
from frospy.core import Spectrum

st = read('my_file')
tr = st[0]
hours_start = 5
hours_end = 50
S = Spectrum(tr, hours_start, hours_end)
S.plot(1, 1.2)
```
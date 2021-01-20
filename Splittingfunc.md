![set](https://user-images.githubusercontent.com/11460098/105144304-525d3d00-5afd-11eb-98eb-e9d146b9b262.png)

![splittingfunc](https://user-images.githubusercontent.com/11460098/105144309-52f5d380-5afd-11eb-95e5-cc99ce9d531e.png)

Load cst coefficients from database
```
from frospy.splitting.load import loadmodel
SF = loadmodel(modes='0T4', format='SAS')
SF.plot()
SF.plot_map()
```


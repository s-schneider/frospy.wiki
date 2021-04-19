![set](https://user-images.githubusercontent.com/11460098/105144304-525d3d00-5afd-11eb-98eb-e9d146b9b262.png)

![splittingfunc](https://user-images.githubusercontent.com/11460098/105144309-52f5d380-5afd-11eb-95e5-cc99ce9d531e.png)

Load cst coefficients from database
```
from frospy.splitting.load import loadmodel
SF = loadmodel(modes='0T4', format='SAS')
SF.plot()
SF.plot_map()
```

To plot a branch of modes
```
from frospy.splitting.load import load
from frospy.plot.branch import coeffs_per_mode

SF = load(format='RR', modes=['0T4', '0T5', '0T6', '0T7', '0T8'], return_set=True)

coeffs_per_mode(SF_in=SF, degree=0, plot_f_center=True, mode='t', n=0)
```
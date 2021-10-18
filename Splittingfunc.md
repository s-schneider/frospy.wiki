![set](https://user-images.githubusercontent.com/11460098/105144304-525d3d00-5afd-11eb-98eb-e9d146b9b262.png)

![splittingfunc](https://user-images.githubusercontent.com/11460098/105144309-52f5d380-5afd-11eb-95e5-cc99ce9d531e.png)

Splitting functions are depth weighted averages of how a particular mode sees the Earth. In Frospy, we provide a database of splitting function observations (cst), which were performed using real earthquake data. In order to load the cst coefficients for a particular mode from the database you have to select the mode and the name of the 
```
from frospy.splitting.load import load
SF = load(modes='0T4', format='SAS')
```

To see which elastic coefficients (cst) and which anelastic coefficients (dst) are loaded type
```
SF.cst
SF.dst
```

To see the errors associated to the elastic coefficients (cst) and which anelastic coefficients (dst) type
```
SF.cst_errors
SF.dst_errors
```
To plot the coefficients and their uncertainties of each per degree type

```
SF.plot()
```

To plot the associated splitting function map type
```
SF.plot_map()
```
The minimum and maximum degree plotted can be indicated for both plots using smin and smax. The zero degree contribution (s=0) is not plotted in plot_map

To plot a branch of modes
```
from frospy.splitting.load import load
from frospy.plot.branch import branch

SF = load(format='SAS', modes=['0T4', '0T5', '0T6', '0T7', '0T8'], return_set=True)

branch(SF_in=SF, degree=0, plot_f_center=True, mode='t', n=0)
```
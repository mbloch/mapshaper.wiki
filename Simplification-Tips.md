### Deciding which simplification method to use

I usually use the modified Visvalingam method (`--modified` option in the cli) for making maps, because it generally does a better job of removing details that are too small to be displayed clearly. These screengrabs illustrate the difference between modified Visvalingam and Douglas-Peucker. (mbloch)

Ex. 1: Natural Earth 10m coastlines, simplified with modified Visvalingam at 5% point retention.
![image](http://mapshaper.org/images/simplification-mod2.png)

Ex 2: Same file using Douglas-Peucker, also 5% simplification%.
![image](http://mapshaper.org/images/simplification-dp.png)

Ex 3: Zoomed-in view of Norwegian coastline at 5% simplification; left: modified Visvalingam, right: Douglas-Peucker.
![image](http://mapshaper.org/images/simplification-detail.png)
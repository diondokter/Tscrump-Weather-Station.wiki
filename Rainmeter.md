## Rainmeter
# The choices
We choose a tipping bucket type rainmeter. We primarily chose this type, because this is the
type that has the most available information. There are other types, but these are simply less
popular. Most rainmeters, both professional and made by hobbyists, are based on the
tipping bucket model. It also seems to be one of the easier types to make, keeping time
constraints in mind. We will be building our own rainmeter, as it has proven to be remarkably
difficult to buy one, and the few models that are for sale tend to cost several hundreds of
euros.
#The mechanics
![](https://www.weathershack.com/images/tipping-bucket-rain-gauge.gif)
Rainwater enters a funnel, which moves it to a “double bucket”. When one bucket becomes
too heavy with rain water, it tips to the other side. This causes a magnet to move past a reed
switch and create a closed circuit. This allows us to detect when the the bucket tips, from
which we can deduce how much water has just fallen into the device. Calibration screws can
be used to determine the maximum amount of water that can be in the bucket, and
influences when the bucket actually tips over, influencing its sensitivity.

Model and measurements of the double bucket aren’t calculated, but are a kind of wet-finger
model roughly based on two other projects[2](http://www.allaboutcircuits.com/projects/build-a-wireless-tipping-bucket-rain-gauge-part-1assembling-the -base/ http://www.edcheung.com/automa/rain.htm). It should work well enough like this. We’re not
mechanical engineers, and don’t know all the necessary formulas for calculating an exact
behaviour, so we had to make do with rough estimates based on other people’s work.
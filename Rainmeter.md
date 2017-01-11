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

![](https://i.imgur.com/cVlEG6M.png)

The material we’ll be using is 3mm thick polycarbonate. We will build a double bucket that
has a length of 84mm and has a width of 31mm. There will be a 9mm thick separator in the
middle. This thickness is to accommodate a 5 mm hole, which will be made inside the
double bucket to function as a pivot. The location of this hole has been determined
experimentally, by using two needles and seeing if the bucket tips when a reasonable
amount of water is inside. A Lego axle will be inserted into this hole, with Lego bricks as its
suspension, since Lego uses very tight tolerances, resulting in a very stable system with
minimal friction. On the side of the bucket, at the top, a magnet will be placed. The
movement of this magnet will activate a reed switch when the double bucket is full. This
setup will then be placed inside a watertight food container, with holes drilled in the bottom
for water to get out, and one hole in the lid above the double bucket, in which a funnel is
placed. Screws will be used as legs to raise the container from the ground, and two
calibration screws are placed beneath the buckets.
The funnel used is a generic funnel from the Gamma with a 18 cm diameter at the top. This
equals a surface of 254,5 cm². When 1 mm of rain falls, this will equal 25,45 mL. For
calibration, we will have to check by experimentation how much water equals how many
bucket tips. This way, we get an amount of water per tip, from which we can construct a
resolution for the tipping bucket rain gauge, expressed in mm/tip, by dividing the amount of
water per tip (in mL) by 25,45. It is possible to use screws in the container
The Lego suspension with the double bucket and will be placed in a simple plastic food
container, along with a small pillar with the electronics on it (using melting glue to cover the
electronics and keep them safe from the weather, as well as to keep them stuck). A hole will
be made in the top, above the bucket, in which the funnel will be glued stuck. The bottom of
the container will have some holes in it, so that rainwater can leak out, and bolts can be put
in as legs. The top will be made waterproof. The only way water gets in is through the funnel,
and water gets out through the bottom holes.

#Properties and limitations of the implementation
After building the device, calibration was performed. The buckets were calibrated to tip at 6,5
mL of water. In practice, it seemed like this happened between 6,5 mL and 7,35 mL We will
assume a tip to be equal to 6,9 mL, which is roughly in the middle of these numbers. This
will give us 6,9 mL per bucket tip, or about 0,27 mm per tip. This may mean that that
measurements are up to 6% off. We consider this error acceptable. It means that in 16 mm
of rain, our measurement may be off by 1 mm (and possibly less). After pouring 500 mL of
water into the system in 2 minutes, the system seemed to still work within this range of
precision. This would equal 250 mL, or close to 10 mm, per minute. This equals a fairly
heavy cloudburst. It may be possible for the system to count even more rainfall before it
becomes less precise or accurate, but the upper limits were not tested.
There are also some limitations and issues that are associated with tipping bucket rain
meters, irrespective of the details of the design. One issue that tipping bucket systems are
known for is that there is always a bit of water left over in the bucket when the rain stops. As
a result, the amount of rain that’s measured can be inaccurate, both because the water
that’s left in the bucket after the rain shower isn’t measured, and because water from the
previous rain shower is added. This problem can become less significant by making the
resolution higher, which can be done by using a bigger funnel. In our case, the resolution is
0,27 mm per tip, which also means that at the most, a measurement may be off by 0,27 mm.
The system is also heavily dependent on calibration. Through more accurate engineering,
the system may be more predictable out of the box, but it may still require calibration for
better accuracy. It’s also possible for accuracy to slowly deteriorate, especially if water
enters the pivot and possibly leaves residue inside. Again, better engineering can make this
less of an issue, but the system may need occasional maintenance or even recalibration.
We’re also mixing water and electronics. While most of the electronics are fairly simple, and
are kept in a separate container inside the primary one, it’s difficult to engineer a waterproof
electric system.

#The electronics
Bucket tips will be registered by a reed switch, which closes when a magnet (attached to the
top of the bucket) passes in front of it. This will create a closed circuit, which the Arduino can
detect as a signal. The chosen switch is a RI-03A, a fairly generic reed switch.
There will be a signal for a relatively long time (several iterations of the Arduino’s program),
as the reed switch won’t open again immediately after closing the circuit. If this is not
accounted for, this can cause the Arduino to read the same signal several times, and count
each time as a separate signal.
![](https://www.arduino.cc/en/uploads/Tutorial/button_sch.png)
The switch will be attached to +5v, a 10k resistor, and the GND pin. A wire is placed
between the switch and the resistor, which acts as the input so the Arduino can detect
whether the switch is open or closed.
An SR latch was considered, which could function as a memory in case the Arduino doesn’t
check in time if the reed switch is closed, but it was decided that this would make the circuit
much more complicated, while being merely an insurance against a fringe case.

#The code
The Arduino needs to detect if the magnet passes in front of the reed switch. This is the case
as long as the switch is closed. It does need to remember if the switch was previously closed
as well, as a single pulse shouldn’t be counted as multiple pulses every time the code inside
the Arduino loop is executed. This results in the following Arduino code, based on code from
the Arduino website (StateChangeDetection tutorial):
`const int switchPin = 2; // the pin that the reed switch is
attached to
int tipCounter = 0; // counter for the number of bucket tips
int switchState = 0; // current state of the switch
int lastSwitchState = 0; // previous state of the switch
void setup () {
// initialize the button pin as a input:
pinMode (switchPin, INPUT );
}
void loop () {
// read the switch input pin:
switchState = digitalRead (switchPin);
// compare the buttonState to its previous state
if (switchState != lastSwitchState) {
// if the state has changed, increment the counter
if (switchState == HIGH ) {
// if the current state is HIGH then the button
// wend from off to on:
tipCounter ++;
}
// Delay a little bit to avoid bouncing
delay (20);
}
// save the current state as the last state,
//for next time through the loop
lastSwitchState = switchState;
}`

It should be noted that this code has no reset function yet. It just keeps counting into infinity.
Eventually an integer overflow will occur. To prevent this, the tipCounter variable should be
set back to 0 every now and then. The best thing would be to do it every time information is
sent to the server database. This way, we will end up sending the amount of rain that has
fallen since the last update. We will send the value of tipCounter to the server, which will
have to multiply it with the amount of rain (expressed in mm) that one bucket tip equals to
(currently assumed to be 0,27 mm). This allows for easy adjustment of this value without
having to reprogram the microcontroller of the weather station, in case its precision is found
lacking or in case the device has been recalibrated.
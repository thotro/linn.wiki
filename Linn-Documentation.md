Example outputs
---------------

[BasicExample.java](https://github.com/thotro/linn/blob/master/linn.examples/src/main/java/linn/examples/BasicExample.java): Single rule `H ---> + F H` with `+` being a one radian rotation of yaw (i.e. around the axis that initially points out of your computer screen) and axiom `H`:

![](https://github.com/thotro/linn/blob/master/linn.examples/out/BasicExample.png) 

[SierpinskiExample.java](https://github.com/thotro/linn/blob/master/linn.examples/src/main/java/linn/examples/SierpinskiExample.java): Two rules, namely `A ---> B - A - B` and `B ---> A + B + A` (both `A` and `B` reflect `F` productions) with `+` and `-` being a 60 degrees rotation of yaw and axiom `A`:

![](https://github.com/thotro/linn/blob/master/linn.examples/out/SierpinskiExample.png) 

[IslandsAndLakesExample.java](https://github.com/thotro/linn/blob/master/linn.examples/src/main/java/linn/examples/IslandsAndLakesExample.java): Two rules, namely `A ---> A + B - A A + A + A A + A B + A A - B + A A - A - A A - A B - A A A` and `B ---> B B B B B B` (`A` reflects an `F` production and `B` reflects an `f` production) with `+` and `-` being a 90 degrees rotation of yaw and axiom `A + A + A + A`:

![](https://github.com/thotro/linn/blob/master/linn.examples/out/IslandsAndLakesExample.png) 



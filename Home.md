## List of games with their compatibility status
----

**Excess cpu usage** games cause a single core to max out. This can be taken care of using `cpulimit -l XX` where XX is the % of single core CPU usage.

eg: for Asphalt6 which has excess CPU usage

`$> cpulimit -l 70 java -jar freej2me-sdl.jar /home/saket/jsdl/Asphalt6.320x240.jar 320 240`

---

Screenshots : https://imgur.com/a/2vAeC

| Game Name | Resolution | Crashes | Not Playable | Playable | Minor bugs | Full | Excess CPU Usage |
|:----|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|Shadow Walker              |240 x 320    |_|_|_|_|✓|_|
|Medal of Honor Airborne    |240 x 320    |_|_|_|_|✓|_|
|PoP Two Thrones            |240 x 320    |_|_|_|_|✓|✓|
|Zombie Infection           |240 x 320    |_|_|_|_|✓|✓|
|Brothers in Arms           |240 x 320    |_|_|_|_|✓|_|
|Contra 4                   |240 x 320    |_|_|_|_|✓|_|
|Asphalt 4 Elite Racing 2D  |240 x 320    |_|_|_|_|✓|✓|
|Counter Strike 3D          |240 x 320    |_|_|_|_|✓|_|
|Moto GP                    |240 x 320    |_|_|_|_|✓|_|
|Asphalt 6                  |320 x 240    |_|_|_|_|✓|✓|
|Prince of Persia           |320 x 240    |_|_|_|_|✓|✓|

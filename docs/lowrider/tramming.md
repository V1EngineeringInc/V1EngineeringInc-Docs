# Tramming Your LowRider Router

Tramming means making the router and endmill perpendicular to the X and Y planes of the CNC. If the router leans a little, the bit is cutting at a slight angle instead of straight down. This angle can cause walls not to be 90 degrees from the surface, or leave small surface imperfections on your final part.

Tramming is not the same as [Z leveling](index.md#z-leveling). Z leveling makes the beam level with your table by setting the endstops. Tramming makes the router square to the beam, by shimming the router in the mount. Both affect how flat your surfacing comes out, but they are separate adjustments.

## Do you actually need a perfect tram?

Maybe not. Before spending an afternoon on this, think about what you plan to cut.

Tram matters very little for:

* Signs, cutouts, and profile cuts
* Most pocketing in plywood and sheet goods
* Foam, and general "cut a shape out of a sheet" work
* Cutting parts for the machine itself, like your strut plates
* Shallow cuts
  
Perfect tram matters more for:

* Surfacing a spoil board or a slab with a large bit
* Parts that slot or press into each other (finger joints, inlays, dados)
* Anything with tall walls that need to be perpendicular to the work surface
* Deep cuts

A tilt you can barely see in a surfaced board is usually fine for cutting. Start with a reasonable tram, make something, and only go further if the results tell you to.

## Measuring your tram

If you realize your build is out of tram and you require more accuracy, you have to find in the angle your router is actually out of tram. Using a simple tool you are looking to see at which point the probe is closest to the work surface to determine the tilt.

A printed tool attaches to the spindle shaft or collet and has a printed nub, screw, or probe at a large distance from the spindle, this easily shows in which plane the router is tilted when it is rotated. These tools work on a simple principal of multiplying the error. The larger the circle we sweep the more the error / tilt is amplified. This is also why surfacing with a large diameter router bit is a bad idea, tiny tiny errors are amplified, at the sake of a slightly faster surfacing operation.

**Official tools**

* [Makita 700 CNC tramming tool](https://www.printables.com/model/191192-makita-700-cnc-tramming-tool)
* [DeWalt DW660 CNC tramming tool](https://www.printables.com/model/20914-dewalt-dw660-cnc-tramming-tool)

**From forum members**

* [Kobalt tramming tool](https://www.printables.com/model/833329-kobalt-tramming-tool)


## Before you start

* **Square the machine and level Z first.** Finish the [Initial Calibration](index.md#initial-calibration), including Z leveling. If the beam is not level to the table, tramming will chase the wrong problem.
* **Check the router is seated well in the tool mount** and the mount bolts are snug. A loose router will not hold any tram you set.
* **Check bearing tension on the core.** A tilted core can come from the bottom bearings. Make the top bearings equidistant from the braces, then set the bottom tension so both sides feel equal. Don't over tighten: too much tension can bend the rails.
* **Use Shallow passes** The first surfacing pass should be shallow to remove any major high spots. A 0.2mm pass is usually more than enough.

### Use a smaller bit

Large bits make tram problems worse, not better. A wide surfacing bit or fly cutter reaches far out from the center of the spindle, this amplifies the error, so even a tiny tilt error leaves a visible step or ridge at the edge of the cutter. large bits also needs more power and rigidity than a hobby router on a LowRider can easily supply.

* **We recommend a 1/2" dovetail bit for most people.** It is a good all-round choice for surfacing and leaves a decent finish without demanding a perfect tram.

## Adjusting tram: shim the router with tape or shim stock

Once you identify the tilt angle fixing it is easy but takes a little guess and check. Small adjustments go a long way. The simplest fix for most LowRider's is adding thin shims between the tool mount and the core.

1. **Loosen the tool mount** clamp bolts enough to slide the router out of the way.
2. **Slide the router up** so you can reach the area you want to shim.
3. **Put a piece of tape** on the router body or behind the tool mount. Painter's or masking tape is roughly 0.1 mm per layer, and one strip about 1-2" long is often enough.
4. **Slide the router back down** into the mount and tighten the bolts evenly.
5. **Measure again.** Change one thing at a time. If the error got worse, move the tape to the opposite side. If it improved but is not there yet, add another layer.
6. Repeat until your measurement or surfacing test is good enough for your project.

Tips:

* A shim at the **top** bracket tilts the router so the back of the tool tilts up (under the core), and a shim at the **bottom** bracket tilts it the other way, tilts the router to raise the front of the tool raises up. If that is unclear give it a try and you will quickly see the changes.
* You can put your shim more to the right or left as well. 
* If one layer of tape is too much, try a thinner shim, such as a piece of paper or a strip cut from an aluminum can.
* You should only ever shim the top or bottom tool mount, never both.

## Final check

1. Tighten everything, then surface a patch of your spoilboard with your normal surfacing bit.
2. A uniform surface with no visible ridge means you are done.
3. If you see a ridge, give the tramming tool another try. Remember anything over 1/2" in diameter is making this too hard on yourself. 

If tape and re-measuring still don't get you close, check for a cracked or skewed tool mount core, worn bearings, or a router that isn't seated square in the mount. A cracked or skewed printed part cannot hold a tram, and the fix is to reprint it.

## Need help?

Post your measurements, the bit you are using, and a photo of the surfacing pattern on the [V1 Engineering Forum](https://forum.v1e.com). The community has been through this many times.

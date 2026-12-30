# Tramming Your LowRider Router

Tramming means making the cutting tool **perpendicular to the plane the gantry travels in**. If the router leans a little, the bit is cutting at a slight angle instead of straight down.

Tramming is not the same as [Z leveling](index.md#z-leveling). Z leveling makes the beam level with your table. Tramming makes the router square to the beam. Both affect how flat your surfacing comes out, but they are separate adjustments.

## Do you actually need a perfect tram?

Maybe not. Before spending an afternoon on this, think about what you plan to cut.

Perfect tram matters most for:

* Surfacing a spoilboard or a slab with a large bit
* V-carving and other fine detail work where depth must stay consistent
* Parts that slot or press into each other (finger joints, inlays, dados)
* Anything with tall walls that need to be straight

Tram matters very little for:

* Signs, cutouts, and profile cuts
* Most pocketing in plywood and sheet goods
* Foam, and general "cut a shape out of a sheet" work
* Cutting parts for the machine itself, like your strut plates

A tilt you can barely see in a surfaced board is usually fine for cutting. Start with a reasonable tram, make something, and only go further if the results tell you to.

## Use a smaller bit

Large bits make tram problems worse, not better.

A wide surfacing bit or fly cutter reaches far out from the center of the spindle, so even a tiny tilt leaves a visible step or ridge at the edge of the cutter. It also needs more power and rigidity than a hobby router on a LowRider can easily supply.

* **We recommend a 1/2" dovetail bit for most people.** It is a good all-round choice for surfacing and leaves a decent finish without demanding a perfect tram.
* A 1/2" flat cutter is about as large as we normally recommend. Going bigger needs a more exact tram and a router with enough power to drive it.
* If you are chasing small ridges with a large cutter, try a smaller bit before you try to re-tram.

Forum members measured how bit size changes the result. With the same tilt, a 16 mm surfacing bit showed about 0.21 mm between its edges, while an 8 mm bit showed about 0.1 mm.

## Before you start

* **Square the machine and level Z first.** Finish the [Initial Calibration](index.md#initial-calibration), including Z leveling. If the beam is not level to the table, tramming will chase the wrong problem.
* **Set the beam as close to the spoilboard plane as you can.** Then the first surfacing pass removes less material.
* **Check the router is seated well in the tool mount** and the mount bolts are snug. A loose router will not hold any tram you set.
* **Check bearing tension on the core.** A tilted core can come from the bottom bearings. Make the top bearings equidistant from the braces, then set the bottom tension so both sides feel equal. Don't overtighten: too much tension can bend the rails.

## Measuring your tram

You are looking for a difference in height across the router, in both the X direction and the Y direction. Any of these methods work, so pick one you have the parts for.

### Surface and look (no tools)

Surface a patch of scrap or spoilboard with a small flat bit. Faint parallel lines or a ridge down one side show which side is cutting deeper. This is also the final check no matter which other method you use.

### Printed tramming tools

A printed tool holds a screw or probe at a known distance from the spindle, so you can compare the height of the router at several points around the circle. Use it with a touch probe or a feeler gauge.

**Official tools**

* [Makita 700 CNC tramming tool](https://www.printables.com/model/191192-makita-700-cnc-tramming-tool)
* [DeWalt DW660 CNC tramming tool](https://www.printables.com/model/20914-dewalt-dw660-cnc-tramming-tool)

**From forum members**

* [Tramming tool](https://www.printables.com/model/1551627-tramming-tool)
* [Kobalt tramming tool](https://www.printables.com/model/833329-kobalt-tramming-tool)
* **TramNinja**, a three-legged tripod tool by Peter H (bitingmidge). Get close using the three legs, then mark one leg and rotate it for the final reading. The STLs were posted in the forum thread [LR3 tramming X and Y direction](https://forum.v1e.com/t/lr3-traming-x-and-y-direction/39335), in [post 61](https://forum.v1e.com/t/lr3-traming-x-and-y-direction/39335/61) and [post 80](https://forum.v1e.com/t/lr3-traming-x-and-y-direction/39335/80). Direct downloads:
    * [TramNinja, 1/4" center hole](https://forum.v1e.com/uploads/short-url/4Bsa7w4qXyusXp7PLSGaaVeVL0q.zip)
    * [TramNinja, 8 mm center hole](https://forum.v1e.com/uploads/short-url/7zVKwFlxeUOz7oQr6vSLdGeMrjR.zip)
* Cam adjustable tool mounts (**LR3 only**, there is no LR4 version). These replace the stock tool mount and have built-in cam adjusters, so you can tram without shimming:
    * [Makita 700 series cam adjustable tool mount](https://www.printables.com/model/593229-makita-700-series-cam-adjustable-tool-mount)
    * [Kobalt cam adjustable tool mount](https://www.printables.com/model/634137-kobalt-cam-adjustable-tool-mount)

More discussion and variations are in the forum thread [LR3 tramming X and Y direction](https://forum.v1e.com/t/lr3-traming-x-and-y-direction/39335).

### Probe across the table

Lay a straight aluminum ruler along the X axis to cancel out any bow in your table. Probe the ruler at each end of the beam travel and compare the readings. This also checks Z leveling, so keep the two jobs separate: fix Z leveling by changing the endstop pull-off, and fix tram by shimming the router.

### Digital level or indicator

A digital level on a straight 1/8" or 1/4" rod chucked in the collet shows the angle of the spindle directly. It also reveals runout. Compare readings along each axis.

!!! tip "How much is too much?"
    One degree of tilt is about 2 mm of height difference per 100 mm of separation. Most projects never need better than about 0.1 mm across the tool. Don't chase numbers smaller than your machine can actually cut.

## Adjusting tram: shim the router with tape

Small adjustments go a long way. The simplest fix for most LowRiders is adding thin shims between the router and the tool mount.

1. **Loosen the tool mount** clamp bolts enough to slide the router.
2. **Slide the router up** so you can reach the area you want to shim.
3. **Put a piece of tape** on the router body, on the low side. Painter's or masking tape is roughly 0.1 mm per layer, and one strip about 3" long is often enough.
4. **Slide the router back down** into the mount and tighten the bolts evenly.
5. **Measure again.** Change one thing at a time. If the error got worse, move the tape to the opposite side. If it improved but is not there yet, add another layer.
6. Repeat until your measurement or surfacing test is good enough for your project.

Tips:

* A shim at the **top** bracket tilts the router one way, and a shim at the **bottom** bracket tilts it the other way. Experiment to learn which direction you need.
* If one layer of tape is too much, try a thinner shim, such as a piece of paper or a strip cut from an aluminum can.
* If two shim points make the router sit unevenly, use three points arranged like a tripod. Peter H suggests about the 12, 4, and 8 o'clock positions on the router face.
* Spread the pressure out and re-tighten the mount evenly. Don't leave the router resting on a wad of material in one spot.

!!! note
    Not everyone likes tape shims. They work, but tape can compress and shift over time, and tightening the mount a bit differently each time changes the result. If you find yourself redoing it often, ask on the forum for ideas. A community cam-adjust mount exists for the LR3, but there is no LR4 version.

## Final check

1. Tighten everything, then surface a patch of your spoilboard with your normal surfacing bit.
2. A uniform surface with no visible ridge means you are done.
3. If you see a ridge, note which side is cutting deeper and adjust the shim a little at a time.

If tape and re-measuring still don't get you close, check for a cracked or skewed tool mount core, worn bearings, or a router that isn't seated square in the mount. A cracked or skewed printed part cannot hold a tram, and the fix is to reprint it.

## Need help?

Post your measurements, the bit you are using, and a photo of the surfacing pattern on the [V1 Engineering Forum](https://forum.v1e.com). The community has been through this many times.

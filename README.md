# Unity Bullet Tracers & Smoke Trails VFX Asset (Demo)

#### To view the asset on the official Unity Asset Store Page: [Unity Asset Store Link](https://assetstore.unity.com/packages/vfx/particles/bullet-tracers-smoke-trails-vfx-421028)

A basic bullet tracer system for Unity URP, built for first and third person shooters. This asset aims to provide free visual effects for different weapons that are not hard to implement and provide a solid end result.

<img width="1950" height="1300" alt="ebdacce1-3019-4f4e-93a9-fd0cc7e050ff" src="https://github.com/user-attachments/assets/77373119-21d3-4b5a-bc5d-4dcae6166f3e" />

## About
This asset was made to solve common issues that occur with bullet tracers, such as desync between shooting and player movement, where the tracers "lag" behind, and tracer spawns that don't follow the muzzle during weapon recoil.

It also handles problems at different frame rates, where tracers can behave differently, such as not appearing on screen at close range because of how fast they travel, or losing their shape and colour, which can make a tracer seem to appear more than once in a single frame.

Bullet Tracers & Smoke Trails VFX solves these issues while preserving gameplay and staying performance-friendly, and also includes muzzle smoke, muzzle sparks, muzzle flash and basic smoke trails, which can be used on any weapon type.

## Try the Demo
- **Browser (WebGL):** [WebGL Demo Link](https://davem97.github.io/fpcc/assets/bulletsvfx/demo)
- **Windows:** Code → Download ZIP → open `BulletTracers_Demo` → run the Bullet Tracers & Smoke Trails VFX Demo.exe
  (If Windows shows "Windows protected your PC", click More info → Run anyway.)
- Controls: mouse to aim, left click to fire, Escape to free the cursor, Alt+F4 to quit

## How the Tracers Work


### Visible at any distance
The end result at a bare minimum appears like the following:
<img width="800" alt="2026-12-1017-56-29-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/fecffe87-e1fd-48f6-b21e-4f0ff8e13719" />

<img width="800" alt="minScreenPixels setting" src="https://github.com/user-attachments/assets/fd824b7a-f774-4f9b-9924-963c7526858f" />

<img width="800" alt="ResolveWidthMultiplier method" src="https://github.com/user-attachments/assets/c62a12c7-96d1-43b4-9437-4c2467b00d9e" />

A real-scale tracer hundreds of metres away is thinner than a single pixel, so it disappears before it lands. Each frame, the tracer works out how big one pixel is at its current distance and never gets thinner than that, so long shots stay visible all the way out.

### Close shots vs long shots
<img width="800" height="495" alt="2026-12-1018-06-17-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/711d5794-09fd-4d29-b7a5-7c1a09a8e12f" />

<img width="563" height="225" alt="Close and long range speed logic" src="https://github.com/user-attachments/assets/818ec774-2685-4333-8ead-7e8e44794793" />

At real bullet speed, a close shot crosses the screen before a single frame is drawn, so you never see it. Close shots cross in a fixed fraction of a second instead, while long shots switch to a slower speed so you can watch them travel.

### Stable while you move
<img width="800" height="497" alt="2026-12-1018-11-22-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/c4e309b7-5fca-4231-ab0b-21858410d451" />

<img width="661" height="173" alt="Camera LateUpdate" src="https://github.com/user-attachments/assets/628d15e6-a282-446a-81bd-dcd75b3a1512" />

<img width="600" height="188" alt="VisualTracer execution order" src="https://github.com/user-attachments/assets/d9a7df18-5018-495f-b6f3-15c0141019b3" />

The player moves and turns in `Update`, the camera follows in `LateUpdate`, and the tracer updates last of all thanks to its high execution order. That way the tracer always reads the camera and muzzle positions after both have finished moving, so it never lags a frame behind the gun.

<img width="652" height="198" alt="image" src="https://github.com/user-attachments/assets/985c25db-e8f2-4aae-9e6d-7ef21fcbe20c" />

Close-range tracers used to swing back and forth when strafing, because the tail was placed by two rules that disagreed. Logging every frame showed the tilt rising to **7.1°** and snapping back. One consistent rule brought it down to about **1.8°**, changing smoothly.

### Built for rapid fire
<img width="664" height="192" alt="Tracer pool setup" src="https://github.com/user-attachments/assets/9e1c5193-0e04-4130-b647-9fec886611de" />

<img width="503" height="161" alt="Firing a tracer from the pool" src="https://github.com/user-attachments/assets/3426165f-edd2-4655-98df-ab27afc2b4f4" />

<img width="564" height="242" alt="Tracer returning itself to the pool" src="https://github.com/user-attachments/assets/b723fabb-115f-4b43-81f5-330383c526e2" />

Full-auto can fire ten or more tracers a second. Instead of creating and destroying a new object every shot, which causes stutters from garbage collection, tracers come from a pool and hand themselves back when they finish. Without a pool, they simply clean themselves up.

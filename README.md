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
<img width="886" height="77" alt="image" src="https://github.com/user-attachments/assets/fd824b7a-f774-4f9b-9924-963c7526858f" />

<img width="658" height="338" alt="image" src="https://github.com/user-attachments/assets/c62a12c7-96d1-43b4-9437-4c2467b00d9e" />

A real-scale tracer hundreds of metres away is thinner than a single pixel, so it disappears before it lands. Each frame, the tracer works out how big one pixel is at its current distance and never gets thinner than that, so long shots stay visible all the way out.

### Close shots vs long shots
(GIF) (<img width="563" height="225" alt="image" src="https://github.com/user-attachments/assets/818ec774-2685-4333-8ead-7e8e44794793" />
) 2–3 sentences.

### Stable while you move
(GIF before/after) (<img width="661" height="173" alt="image" src="https://github.com/user-attachments/assets/628d15e6-a282-446a-81bd-dcd75b3a1512" />
) 
<img width="600" height="188" alt="image" src="https://github.com/user-attachments/assets/d9a7df18-5018-495f-b6f3-15c0141019b3" />

2–3 sentences + your numbers.

### Built for rapid fire
(<img width="664" height="192" alt="image" src="https://github.com/user-attachments/assets/9e1c5193-0e04-4130-b647-9fec886611de" />
) 

<img width="503" height="161" alt="image" src="https://github.com/user-attachments/assets/3426165f-edd2-4655-98df-ab27afc2b4f4" />
2–3 sentences.

<img width="564" height="242" alt="image" src="https://github.com/user-attachments/assets/b723fabb-115f-4b43-81f5-330383c526e2" />

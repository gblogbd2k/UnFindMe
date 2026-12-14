# UnFindMe
Location spoof app with realistic driving that simulates speed changes, slowing down for turns and stopping at traffic lights.
Meet UnFindMe, the location spoof app that actually drives like a human.

Your fake location no longer teleports around or cruises at a perfectly smooth, perfectly suspicious 60 mph. UnFindMe simulates realistic driving:

Varies the speed: natural speed changes instead of robotic cruise control

Adds random stops: pauses along the way like real traffic

Slows for turns: brakes into corners instead of drifting through them

Random red lights: sometimes you hit them, sometimes you don't

Road-aware speeds: separate minimum and maximum speeds for surface roads and interstates

Pick your traffic: choose Light, Normal or Heavy congestion

Locus uses the MIT-licensed idevice FFI to talk to Apple’s DVT location simulation over an on-device developer tunnel (the same class of mechanism Xcode uses)
Also install LocalDevVPN (loopback tunnel, default 10.7.0.1), then sideload Locus.

Start a teleport on Wi‑Fi first; the session can keep working on cellular afterward.

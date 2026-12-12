Build Zootopia, the city of animals from the Disney film, as a stylized voxel scene that builds itself, as ONE self-contained file named game.html, using three.js (load it from https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js, no other libraries, no external images, models or fonts). Do not ask questions.

It will be recorded as a 30 second video in a wide strip of 1080x360 pixels, placed next to the same scene built by other AI models. Make yours the one people pick.

THE SCENE
- Non-realistic, chunky, colourful voxel style, like a toy diorama made of blocks. Not photoreal.
- It must be instantly recognizable as Zootopia, not a generic modern city or a generic island. Zootopia is a bright, sunny, modern metropolis of animals built around a central downtown, Savanna Central, surrounded by climate districts that sit right next to each other, separated by huge climate walls with giant fans and vents that blow hot or cold air: Sahara Square (desert), Tundratown (snow and ice), and the Rainforest District (giant trees and mist).
- Savanna Central is the landmark: a cluster of curvy, colourful glass skyscrapers around a big central plaza with fountains, the classical City Hall with columns, the ZPD police headquarters, and the train station where the train arrives from the countryside.
- Sahara Square is a sandy desert district with sand-coloured domed buildings and the giant Palm Hotel, a tall tower shaped like a palm tree, with palm-leaf shaped tops, under bright hot sun.
- Tundratown is covered in snow, with icy blue buildings, a frozen lake, snowflakes falling and snow cannons blasting snow over the wall.
- The Rainforest District is a forest of enormous artificial trees with platforms, rope bridges and walkways, sprinklers spraying mist, and rain.
- Little Rodentia is a tiny town of miniature houses for mice inside a fenced area, with a tiny train.
- The scene has distinct, readable areas the camera will fly through: Savanna Central and City Hall, Sahara Square and the Palm Hotel, Tundratown, the Rainforest District, and Little Rodentia.
- At 0 s it is mostly bare ground beside the water with the first foundations, the climate walls starting to rise and construction already happening. Over the 30 seconds it grows into the full city: foundations and roads first, then the climate walls and districts, then the towers of Savanna Central, then the Palm Hotel, the giant rainforest trees and the snow of Tundratown, then City Hall and the finished skyline. Construction must be clearly visible (scaffolding, cranes, blocks floating or dropping into place, sparks, welding light), not objects just popping in. The tallest Savanna Central tower rises floor by floor through the video.
- At least 5 building types, plus street lamps, cars, the train, signs and street detail. Animals of very different sizes walk in the streets (big ones like elephants and giraffes, small ones like rabbits, foxes and mice), small cars and a police cruiser with flashing lights drive the roads, the train crosses the districts, the giant fans on the climate walls spin, snow falls in Tundratown and mist drifts in the Rainforest District.
- Day turns into a warm sunset and then evening: during the final hero shot the city lights glow, the windows light up, the Palm Hotel and the towers of Savanna Central are lit, and the whole skyline sparkles.
- The tallest Savanna Central tower is completed near the end.
- A small HUD in the top left corner: YEAR, ANIMALS, BUILDINGS, DISTRICTS. The numbers follow what happens on screen.

TIMING AND CAMERA
- 0 to 6 s: the whole city, all the districts, the climate walls and the water are in frame, the camera orbits slowly over the skyline. Building is already going on at 0 s.
- 6 to 10 s: the camera swoops down into Savanna Central towards City Hall and the central plaza.
- 10 to 15 s: fly over the climate wall into Sahara Square and past the Palm Hotel.
- 15 to 20 s: cross into Tundratown, low over the snow and the frozen lake.
- 20 to 25 s: fly through the giant trees of the Rainforest District, then dip down over the tiny houses of Little Rodentia.
- 25 to 30 s: finish on the final hero reveal of the whole finished city at sunset into evening, all districts lit up, ending on the skyline of Savanna Central with its tallest tower complete.

TECHNICAL RULES
- The page fills the window. Draw only the scene and the HUD: no titles, buttons or captions.
- Keep the top right corner (530x80 px, inset 70 px from the right edge) and the bottom left corner (490x120 px, inset 70 px from the left edge) free of the HUD, labels will be placed there.
- Expose window.setTime(t), t in seconds from 0 to 30. It sets the whole scene (construction, cars, trains, animals, camera, particles, snow, mist, light, HUD) for that moment. The same t must always give the same picture: simulate with a fixed time step and a seeded random generator, with no dependence on real time. It must work when called with increasing t in steps of 1/30.
- When setTime is not being called, play automatically and loop.

CHECK YOUR WORK
Run `python shot.py 0 6 10 15 20 25 29.9` in this folder. It renders game.html at those moments into shots/ and prints console errors. Look at the pictures, fix what is broken, ugly, hard to see, unrecognizable or empty, and check again. Stop when you are satisfied.

Everything not written above is your decision: art style details, colours, sky, lighting, effects, animation, extra life in the scene. Make it as detailed, colourful and polished as you can.

Your scene will look different from mine. Each run gives a new result.

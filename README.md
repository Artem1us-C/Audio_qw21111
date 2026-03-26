
Audio_qw211111 is a lightweight, standalone visual overlay designed as a hobby project to assist gamers with hearing difficulties or spatial positioning challenges. It captures your system's stereo audio and translates it into a simple 2D visual pointer.

Adaptive Noise Learning ("Warm-up"): The engine constantly learns the background noise of your game (wind, engine hum, ambient fans) and filters it out. It highlights only critical sound spikes like footsteps or reloads.
Software Pinna (HRTF) Emulation: Decodes standard stereo into a 2D space. By analyzing high frequencies, the algorithm guesses if the sound is coming from the front or behind (simulating how a human ear muffles sound).
Smart Lerp Physics: Markers follow smooth trajectories instead of flickering, allowing your eyes to track the general movement of a sound source.
Draggable Interface: Simply click and drag the radar anywhere on your screen during gameplay.

🛠 How it Works (The Math)
The Burst Engine: Instead of showing raw volume, the app calculates the difference between current audio and the learned background level.
Frequency Analysis: It checks for "brightness" in the sound. High-pitched sounds (clear) move the pointer to the top (Front), while muffled sounds move it to the bottom (Back).
Dynamic Inertia: Sudden loud sounds (gunshots) make the pointer react instantly, while steady sounds cause it to move smoothly.

Disclaimer: This is a hobby project created for general assistance. It is a visual pointer, not a high-precision tactical tool.

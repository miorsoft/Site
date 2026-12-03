This is a simulation of living beings.
It simulates a small, evolving ecosystem.
Brief explanation:
Each creature moves based on the inputs and outputs of its own neural network.
The neural network's inputs are derived from the creature's field of vision, supplemented by its current energy level, stomach fullness, and whether it is currently "under attack" or "pregnant."
The field of vision is divided into sectors, each indicating the amount of food (meat or plant matter) present, as well as the presence of other creatures (male or female).
The neural network's outputs determine the creature's speed and direction (steering).
Creatures are capable of reproduction.
There are males (yellow) and females (pink).
When a male and a female come into contact, the female may become pregnant (a state indicated by a highlight and a "swollen" appearance).
After a certain period, if a pregnant female has more than 2/3 of her maximum energy, she produces offspring; the offspring's genes are a combination of those from the mother and the father. If the female is pregnant but her energy drops below 1/3, the pregnancy is terminated.
The mother transfers a portion of her own energy (determined by a specific gene) to her offspring.
Minor mutations may occur in the genes of the offspring.
Creatures consume energy as they move, which they can replenish by feeding.
When a creature's energy runs out, it dies and turns into food (meat), which eventually decomposes into plant based food.
Plant based food grows autonomously.
If the total amount of plant matter falls below a certain threshold, new plants are added at random locations.
In addition to speed and direction, the neural network's outputs also determine a creature's aggression (indicated by red eyes) and its attack behavior.
If the genetic difference between two creatures (of the same sex) that come into contact exceeds a certain threshold (defined by a gene) and the neural network's "attack" output is active, the aggressor creature will inflict damage upon the other.

Created by Miorsoft - Roberto Mior
_


How to run it on Windows:
Unzip and Run Ecosystem.exe
Please report Errors or Suggestions to the Author: reexre@gmail.com

2026-10-28
I’ve revamped this game (2020). This 2026 version features numerous updates, performance improvements, bug fixes, sound effects, and much more.

Tips:
- If you start with "primitive" creatures, keep in mind that it takes some time to see evolutionary results; be patient during the initial stages. (In the new version, a set of already-evolved creatures—randomly selected from the "Creatures" folder—is loaded upon startup.)
- To run the simulation at full speed, select "Full Speed" and minimize the window. Bring it back to full screen after a few minutes to monitor the progress. However, if you're not using full speed and aren't viewing the screen, minimizing the window is recommended to significantly reduce CPU usage.
- After a long session, save the "oldest" creatures (those that have gone through the most generations) or any others you prefer. (You can reuse them later, or in a different session, by using the "Add Creature" or "Repopulate" buttons, which will retrieve them from the "Creatures" folder.)
- You can load or save the entire current simulation pool at any time. (This uses subfolders within the "POOLS" directory.)
- Use the mouse wheel to zoom in or out.
- To move a creature, hold down the right mouse button and drag.




*********************
DOWNLOAD and UPDATES:
*********************
https://miorsoft.itch.io/ecosystem-evolution
https://github.com/miorsoft/Site/raw/master/ECOSYSTEM.zip

WEBPAGE:
https://miorsoft.github.io/Site/index.html


CHANGELOG:

2026-12-03 (V12.96)
- The size of the morsels has been reduced.
- Improved interaction between creatures and bushes: (collision detection is performed by approximating the creature's shape as a capsule and taking the height of the bushes into account)
- Change to the naming convention for creatures: the name now comes first, followed by two "surnames" derived from the given names of the father and the mother. Previously, the full name of the creatures consisted first of a surname -derived from the father’s given name- followed by their own given name.
- A change has been made to the crossover process: the selection of the more significant parent now involves a greater degree of randomness, whereas previously, the older parent was predominantly chosen as the more significant one.
- Stats button: added Warning Message. (This feature is unstable and may crash)
- Bug fix: the program no longer crashes if you click "Clone this" without having selected any creature.


2026-11-30 (V12.0)
- Completely revamped user interface (buttons, checkboxes, drop-down menus, etc.). Controls remain consistent with previous versions.
- Rendering of the brain (neural network) and "status" refined.
- Food: The algorithm that determines where new "bushes" are planted has been modified (the chosen locations were never 100% random). This change results in lower CPU usage compared to the previous method.
- In the context of neural networks brains (NEAT): a new method for identifying the "signature" of hidden neurons. (based just on their input connections).
- When loading a new population, the system first consolidates the "signature" (innovation number) of the neurons within that population, and subsequently updates the Genetic Distance Table. It is a more accurate approach than the one used in previous versions. (This process runs at about every 1 minutes 22 secs)
- [Speeded up computation of Genetic Distance Table using "SortConnsByInnovID"]: Since the connections between neurons in the brain can undergo a reordering of their indices (due to various optimizations designed to calculate the Genetic Distance Table more quickly), it can happen that, when a "Creature" is cloned, it ends up with a different appearance and name (which are based on the sequence of connection weights), even though its brain functionality and other characteristics remain identical. This is the price to be paid.


2026-11-23 (V11.1421)
- Process Priority from IDLE to BELOW_NORMAL.
- Bug fixed (hopefully): runtime error 10: "This array is fixed or temporarily locked" 


2026-11-22 (V11.1404)
- Check for updates upon exit.
- Less damage taken when hit.
- It is no longer possible to hit an "underage" creature.
- Added "Most Beaten Creature (/Age)" in creature selector.
- Speeded up and refined the bushes drawing process.
- Brain Changes: Activation Function changed from TANH (Hyperbolic Tangent) to ELU (Exponential Linear Unit). This only applies to hidden neurons. TANH is retained for output neurons.
This sometimes causes poor backward compatibility with Creatures from previous versions, especially those with complex brains (with many hidden nodes). However, as far as non-complex brains (with few hidden nodes) are concerned, backward compatibility remains good. (Since most connections are input-to-output, and the activation function of the outputs, as mentioned, has remained unchanged (TANH).)
I initially considered creating two versions, one for Tanh and one for ELU, but after doing some testing, I noticed that even some Creatures with complex brains react well to the new Activation Function. Furthermore, having two versions would have complicated things too much. So, precisely, since many creatures, even if generated by training with TANH, respond quite well with ELU, I decided to maintain a single version of ECOSYSTEM anyway.


2026-11-12 (V11.1268)
- Added a graph for creatures (showing how their various states change over time).
- Added "Most Beaten Creature Now" in creature selector.
- Pregnant creatures now appear "swollen".
- Adjusted the brain clock frequency from 12.5 Hz to 8.33 Hz.
- Reduced Energy consumption for larger creatures.
- Sounds volume attenuated based on distance from the center of the screen.
- Added a vignette effect to the screen.
- Changed behavior of the ResetCamera button.
- Saving and loading of creatures and populations now uses a binary format, with automatic detection of old format during the loading process.
- Various adjustments, such as digestion speed, strength, and energy limits during pregnancy, as well as the calculation of metabolism, energy, health, and strength (the thrust applied for movement).


2026-11-07 (V11.1125)
- Names length based on brain complexity.
- Deformation of the shape of beaten creatures.
- Minor adjustments to the creature shape generation algorithm.
- Force applied for movement [Strength](and consequent energy consumption) depends on health status.
- Improvements and bug fixes in the statistics section.


2026-10-28
- I’ve revamped this game. This 2026 version features numerous updates, performance improvements, bug fixes, sound effects, and much more.

2021-xx-xx
- Increased maximum distance of the field of view.
- ADDED INTERNAL STATES  (not published yet)
Internal states are values that are fed into the neural network.
These values increase or decrease a little according to the outputs of the NN referred to them.

2021-03-20 (V6):
- Newest vbRichClient (RC6).
- Improved Legs Movement

2020-11-17 (V6):
- Faster (Newest vbRichClient version)

2020-03-20 (V6):
- Added Creatures NRG Decay setting.

2020-01-29 (5):
- Added other Creature's NN parameters settings.
- Bug fix on Creature Info Display
- Process priority from Idle to Below normal.
- Now children can't Attack.

2020-01-20 (4):
- Added Turbo Button (Maximize speed)
- Removed a part of the eyes input that distinguished between vegetable food and meat.
- Added new input to the neural net: Health
- Added new output: WillToHaveSon, so a new child is born only when the sum of these outputs of the 2 touching creatures of different sex is greater than 1.(This output is represented by a heart drawn on the top)
- Improvements in speed and changed NN layers topology.
- Added Tweakable Settings (Just few for now)

2020-01-07 (3):
- Added Mass Gene.
- If N of Females < 5 then add a Random Creature
- Added blood effect
- Included BIN folder. Now no need to download/register RC5.

2020-01-03:
- New walk method with corrected leg shadows.
- Fix Vision Bug (did not rotate when no food in vision field).
- NRG waste by Speed^2.








THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL MiorSoft/"Roberto Mior" BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.



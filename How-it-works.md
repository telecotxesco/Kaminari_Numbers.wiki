**KAMINARI NUMBERS** is based on these mechanics:
* Each character, number or letter, is a **rectangular mesh** which texture defined is the character with transparency.
* A **list of different identification numbers** is defined and the script generates the **group of all meshes** (children) that are included to the model.
* The **group of meshes contains all the identification numbers available**. i.e. if 20 numbers are generated, each model contains the 20 numbers superposed on the same coordinates.
* The group of meshes are linked to a very slow **loop forever animation** where only one of the generated numbers at a time is on the defined coordinates, and **the rest of the numbers are slighty backward (a few centimeters), so they are hidden inside the model**.
* All the animations and materials are dinamically created. **First load time may take some time** but these files are preserved so next time less time is spent loading the savegame.

With these tricks the user have the **sensation** that only one number is shown at a time, and because of the continuous loop animation after some time the units starts showing different numbers (even if two units are build at the same time).

![](https://raw.githubusercontent.com/telecotxesco/Kaminari_Numbers/main/img/252_mercancias.gif)
---
### Next section 👉 [[How to use it|how-to-use-it]]
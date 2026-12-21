# Theremin
This project is making a theremin. It is a musical instrument that I have wanted to mess around with for a while, and when this week popped up, I knew that it would be an epic project. A theremin is a musical instrument that uses capacitance to change the pitch and volume of the sound. It is really cool because you don't have to touch it to play it.

<img width="1510" height="1104" alt="image" src="https://github.com/user-attachments/assets/31ccea3a-637d-495f-83df-33a4904a28f1" />
<img width="1053" height="1023" alt="image" src="https://github.com/user-attachments/assets/c1148fed-f4e0-4141-a6db-aad5cc9b96e6" />
This second image is the work I have completed after my second session. I had to learn how to make new symbols because the part I want to use doesnt have a built in one.
<img width="2154" height="1206" alt="image" src="https://github.com/user-attachments/assets/5e1e1fd4-ddad-4c98-bc35-0a1454c6c4c9" />
This is the schematic so far, it is almost done. I learned how to make my own symbols for the parts KiCAD didnt have. It is going very well but I have a lot of work ahead. 2026-10-23

<img width="1827" height="1236" alt="image" src="https://github.com/user-attachments/assets/b0c4970e-eb98-4c1a-9098-fa35eec1d1ee" />
I finished the schematic, it is by far the larges ont I have made. 2026-10-24
<img width="1809" height="1494" alt="theremin_3d_rayt" src="https://github.com/user-attachments/assets/3b916182-3412-47cf-be46-1023898ffe11" />
<img width="1071" height="1080" alt="theremin_pcb" src="https://github.com/user-attachments/assets/26f72733-2846-46a6-82bf-5c23aae5d3af" />
I finished the PCB for the theremin.

Here is the 3d box I made to hold it.
<img width="1305" height="1311" alt="image" src="https://github.com/user-attachments/assets/dc2f254c-eba1-466c-939f-b7e34504ff4e" />
<img width="1278" height="1041" alt="image" src="https://github.com/user-attachments/assets/b7255dbb-512a-42b9-8be8-f582ec72b1d6" />
<img width="1473" height="1233" alt="image" src="https://github.com/user-attachments/assets/e955a80c-f1bb-4010-9b13-f4e87a94c698" />


The big idea about how a theremin works is this. There are two main circuits in a theremin. The first controls the frequency (your pitch) and the second controls the volume, and they work in two different ways.

Pitch works like this. Your hand makes a capacitor with the antenna. This capacitance is only a few picofarads and gets larger as you move your hand closer. That capacitance changes one of the radio oscillators, and a second oscillator running at a fixed rate is compared to it by a mixer. The difference between them is how you get your pitch.

A third oscillator works for the volume. It compares the capacitance of your hand and the plate with one other oscillator, and depending on the difference, that becomes signal strength. That's how you control the volume.

There's a speaker amp and a jack, and it runs off a 12 V wall adapter.

The process was mostly finding the schematic, replicating it, making the case for it, and then making the BOM CSV and everything else.

What I supply myself

The grant doesn't cover everything. I'm paying for the PCB from JLCPCB myself. It runs off a 12 V wall adapter I already have. The antenna and the volume plate are made from scrap metal I have lying around, and I'm using my own soldering iron and tools to build it.

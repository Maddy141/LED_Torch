# LED Torch PCB Design

## Overview

This repository contains the **Gerber files for a compact LED Torch PCB** designed using KiCad.
The PCB is intended to drive an LED to function as a portable torch/flashlight using a simple electronic circuit.

The Gerber files included in this repository can be directly uploaded to a PCB manufacturer for fabrication.

---

## Project Objective

The goal of this project is to design a **simple and compact LED torch circuit PCB** that can be manufactured and assembled easily.
It demonstrates the fundamentals of **PCB design, Gerber generation, and hardware prototyping**.

---

## Tools Used

* KiCad (PCB design and layout)
* Gerber file generation for manufacturing

---

## Repository Contents

gerber_for_led_torch/

* **F_Cu.gtl** – Top copper layer
* **B_Cu.gbl** – Bottom copper layer
* **F_Mask.gts** – Top solder mask
* **B_Mask.gbs** – Bottom solder mask
* **F_Silkscreen.gto** – Top silkscreen layer
* **B_Silkscreen.gbo** – Bottom silkscreen layer
* **Edge_Cuts.gm1** – Board outline
* **PTH-drl.gbr** – Plated drill holes
* **NPTH-drl.gbr** – Non-plated drill holes
* **job.gbrjob** – Gerber job configuration

These files are required by PCB manufacturers to fabricate the board.

---

## How to Manufacture the PCB

1. Download the repository or the Gerber ZIP file.
2. Go to any PCB fabrication service (for example PCBWay or JLCPCB).
3. Upload the **Gerber ZIP file**.
4. Confirm the board specifications.
5. Place the order for manufacturing.

---

## Applications

* LED torch or flashlight circuit
* Learning PCB design
* Electronics prototyping
* Educational embedded hardware projects

---

## Future Improvements

* Add battery charging circuit
* Improve LED brightness control
* Integrate switch and battery holder on the PCB
* Make a rechargeable portable torch module

---

## Author

Designed as part of an electronics hardware learning project focusing on **PCB design and manufacturing workflow**.

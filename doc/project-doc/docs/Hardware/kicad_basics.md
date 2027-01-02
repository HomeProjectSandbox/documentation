---
sidebar_position: 1
---

# kicad basics
open: https://localhost:3051
[kicad doc - getting started](https://docs.kicad.org/10.0/en/getting_started_in_kicad/getting_started_in_kicad.html)

The typical workflow in KiCad consists of two main tasks: drawing a schematic and laying out a circuit board. KiCad has separate windows for drawing the schematic ("Schematic Editor"), laying out the board ("PCB Editor"), and editing symbols and footprints ("Symbol Editor" and "Footprint Editor"). KiCad comes with a large library of high quality, user contributed symbols and footprints, but it is also simple to create new symbols and footprints or modify existing symbols and footprints.

Typically, the schematic is drawn first. This means adding symbols to the schematic and drawing the connections between them. Custom symbols may need to be created if appropriate symbols are not already available. At this stage footprints are also selected for each component, with custom footprints created as necessary. 

## Create new project
change the dir to -> /projects
![create project](../../static/img/kicad-basics/01_create_project.png)
project template should be default.

This will create your project files in a new subfolder with the same name as your project.
- `.kicad_pro` -> project
- `.kicad_sch` -> schematic file
- `.kicad_pcb` -> board file

## Schematic
- left side: basic display settings

Before drawing anything in the schematic, set up the schematic sheet itself. Click File → Page Settings. Give the schematic a title and date, and change the paper size if desired.

- Adding symbols to the schematic
- Selecting and moving objects
    - rotate - R hotkey
- Wiring the schematic
    - w hotkey
    - Next, add power and ground symbols to the schematic (vcc, gnd). While not strictly necessary in such a simple schematic, these make it easier to understand large schematics.
        - Power symbol library.
    - Finally, add a label to the wire between the LED and resistor.
        Note that labels and power symbols with the same name are connected together. Another GND symbol or wire labeled led on this schematic page would be shorted to the existing one, even without wires visually connecting them.
![wiring](../../static/img/kicad-basics/02_wiring.png)

- Annotation, symbol properties, and footprints
    - Annotation: Each symbol needs a unique reference designator assigned to it. This process is also known as annotation. (R?? -> R42 on the up side -> automatic anotation)
    - Symbol properties
        - setup values: Select the LED, right-click, and select Properties - change the Value field to be red, This project will use a 3V lithium coin cell battery, so change the Value field of BT1 to 3V. Change the resistor’s value to 1k.
    - Footprint assignment
        - footprint assignment tool

        ```
        BT1 - Battery:BatteryHolder_Keystone_1058_1x2032
        D1 - LED_THT:LED_D5.0mm
        R1 - Resistor_THT:R_Axial_DIN0309_L9.0mm_D3.2mm_P12.70mm_Horizontal
        ```

    - Electrical rules check (ERC) (top bar)
        - check for some common connection issues such as unconnected pins, two power outputs shorted together, or a power input that isn’t powered by anything. 
        - 2 error -> You can exclude individual violations or ignore entire classes of violations by right clicking on each error message. However, it’s usually worth addressing the violations, even if they aren’t actual design errors, in order to get a clean ERC report and avoid missing real problems.
        - Power symbols are set up to require a power output pin, such as the output of a voltage regulator, on the same net; otherwise KiCad thinks the net is undriven. To a human, it is obvious that VCC and GND are driven by the battery, but it’s necessary to explicitly show that in the schematic.
        - PWR_FLAG symbol in the Power symbol
![pwr flags](../../static/img/kicad-basics/03_pwr_flags.png)

- Bill of materials (optional)
Tools → Generate Bill of Materials…​.

## circuit board
- PCB editor basics
    - Before designing the board, set the page size and add information to the title block. Click File → Page Settings…​, then choose an appropriate paper size and enter a date, revision, and title.
    - Next, go to File → Board Setup…​ to define how the PCB will be manufactured.
        - phisical stackup -> copper layers: 2 (not complicated project)
    - Next, go to the Design Rules → Constraints page
        - The settings on this page specify the overriding design rules for everything in the board design. For the purposes of this guide, the defaults are fine. However, for a real project these should be set according to the capabilities of the PCB fab house so that the PCB design is manufacturable.
    - Finally, open the Design Rules → Net Classes page
        - Track width and spacing can be managed manually by the designer during layout, but net classes are recommended because they provide an automatic way to manage and check design rules.
        - For example a board might have a High Current netclass with wide tracks, or a 50 ohm netclass with specific width and clearance rules for 50 ohm controlled-impedance tracks.
        - Increase the Default net class’s Track Width from 0.2 mm to 0.4 mm
    - Importing changes from schematic
        -  click Tools → Update PCB from Schematic…​, or press F8. There is also a button update pcb from sch 24 in the top toolbar.

    - Drawing a board outline
        - The board is defined by drawing a board outline on the Edge.Cuts layer.
        - Switch to a coarse grid by selecting 1mm in the Grid dropdown menu above the canvas.
        - To draw on the Edge.Cuts layer, click Edge.Cuts in the Layers tab of the Appearance panel at right. Choose the rectangle tool add rectangle 24 in the right toolbar, click on the canvas to place the first corner, then click again to place the opposite corner so that the rectangle roughly surrounds the three footprints.
        - The lighter grey color inside the outline indicates the interior of the board.
    - Placing footprints
        - Some footprints may have exact requirements for their locations, such as connectors, indicators, or buttons and switches.
        - Some components may need to be placed according to electrical considerations. Bypass capacitors should be close to the power pins of the associated IC and sensitive analog components should be far from digital interference.
        Almost all components have a "Courtyard" (or two if both Front and Back are defined). Generally courtyards should not intersect.
        - Otherwise components should be positioned for ease of routing. Connected components should generally be close together, and arranged to minimize routing complexity. The ratsnest (the thin lines indicating connections between pads) is useful for determining how best position footprints relative to other footprints.

        - Start by moving the battery holder BT1 onto the back side of the board.
            - right click -> change side /flip
            - right click -> move
            - It now appears mirrored and its pads have changed from red to blue. (also if selected the layer is visible on the left side)
            - All PCB layers are viewed from front side of the board. Footprints on the bottom of the board are therefore upside down and appear mirrored.
            - Each PCB layer has a unique color
    - Routing tracks
        - change the active layer to F.Cu in the Layers tab of the Appearance panel
        - D1 has through hole pads that can connect to tracks on both the front and back. 
        - Through hole pads are one way to make a connection between multiple layers.
        - Another way to make a connection across layers is with a via. Start routing at the VCC pad of BT1 on the back of the board. Press V and click halfway between BT1 and R1 to insert a via, which also switches the active layer to F.Cu. Complete the track on the top side of the board by clicking on the VCC pad of R1.
    - Placing copper zones
        - Copper zones are regions of copper with an associated net.
        - Add a GND zone on the bottom of the board by switching to the bottom copper layer and clicking the Add a filled zone button add zone 24 in the right toolbar. Click on the PCB to place the first corner of the zone.
        - In the Copper Zone Properties dialog that appears, select the GND net from the Net name dropdown and make sure that the B.Cu layer is selected. Click OK, then click to place the other three corners of the zone. Double click when placing the last corner to complete the zone.
        just click the corner -> setting (gnd...)- then ok and click the corners
        - The zone outline is displayed on the canvas, but the zone is not yet filled 
        - Fill the zone with Edit → Fill All Zones

    ![pwr flags](../../static/img/kicad-basics/04_copper_zones.png)


    - Design rule checking
        - Run a DRC check with Inspect → Design Rules Checker

- Fabrication outputs
    - With the board design finished, the final step is to generate fabrication outputs so the board can be manufactured.
    - Open the Plot dialog with File → Plot…​. This dialog can plot the design in several formats, but Gerber is usually the right format for ordering from a PCB fabricator.
    - Specify an output directory so that the plotted files will be collected in a folder. Otherwise, the default settings are fine, but make sure all the necessary layers are checked
        - Copper layers (*.Cu).
        - Board outline (Edge.Cuts).
        - Solder mask (*.Mask).
        - Silkscreen (*.Silkscreen).
        - Solder paste (*.Paste). This layer is needed for manufacturing solder paste stencils, but is otherwise optional.
    - Click Plot to generate the Gerber files.
    - Also click Generate Drill Files…​ and then Generate Drill File to create files specifying the location of all holes that will be drilled in the board. Finally, close the Plot dialog. The design is finished.



TODO: custom symbols and footprints
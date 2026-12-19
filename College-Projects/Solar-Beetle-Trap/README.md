# Solar beetle trap

Community project for arecanut and coconut farms in coastal Karnataka. Three designs explore how to mount a solar panel and lamp above a funnel and removable collection cup.

**Start with design A, revision 5** · [Fusion archive](Solar_Beetle_Trap_A_R5.f3d) · [STEP geometry](Solar_Beetle_Trap_A_R5.step)

<img src="R5_Assembly.png" width="440" alt="Fusion view of design A, revision 5, with the panel above the hood and the cable runs down the mast to the controller enclosure">

## Assemblies

Choose F3D to edit the design history in Autodesk Fusion. Use STEP to open the assembled solids in another CAD application. Dimensions are in millimetres.

| Design | Revision | Design features | Fusion | STEP |
| --- | --- | --- | --- | --- |
| A | **R5** | Cable passages, solar and LED harnesses, controller and battery leads | [F3D](Solar_Beetle_Trap_A_R5.f3d) | [STEP](Solar_Beetle_Trap_A_R5.step) |
| A | R4 | Upper rail, lamp socket, clear vanes and solar panel rack | [F3D](Solar_Beetle_Trap_A_R4.f3d) | [STEP](Solar_Beetle_Trap_A_R4.step) |
| A | R3 | Revised funnel cradle and rail support | [F3D](Solar_Beetle_Trap_A_R3.f3d) | [STEP](Solar_Beetle_Trap_A_R3.step) |
| A | R2 | Conical rain hood and straight funnel | [F3D](Solar_Beetle_Trap_A_R2.f3d) | [STEP](Solar_Beetle_Trap_A_R2.step) |
| A1 | R2 | Wider, curved rain hood | [F3D](Solar_Beetle_Trap_A1_R2.f3d) | [STEP](Solar_Beetle_Trap_A1_R2.step) |
| A2 | R2 | Integrated solar roof, bell funnel and shorter collector | [F3D](Solar_Beetle_Trap_A2_R2.f3d) | [STEP](Solar_Beetle_Trap_A2_R2.step) |

## R2 individual parts and disassembled layouts

Each ZIP includes one STEP file per component occurrence, a parts list and two full-size layouts in F3D and STEP. Open the **Components** layout to see the parts grouped as designed. Open **Bodies** to inspect each solid separately. The two layouts show the same parts. Use the item numbers in the CSV maps to identify them.

| Download | Components | Solid bodies |
| --- | ---: | ---: |
| [A · Original](Parts_A_R2.zip) | 47 | 86 |
| [A1 · Wide hood](Parts_A1_R2.zip) | 47 | 86 |
| [A2 · Integrated roof](Parts_A2_R2.zip) | 49 | 90 |

For later changes to design A, use the corresponding assembly above. The parts packs reflect R2.

## Fit samples

Open the [collar spacer](07_Collar_spacer.stl), [lure hook](13_Lure_hook.stl) and [cable guard](23_Cable_guard.stl) in millimetres. These meshes are for checking size and access. The spacer is unthreaded. The designs are prototypes and have no verified field performance or weather rating.

## Design history

[Early drafts](Archive_Pre-R2.zip) include the three superseded Fusion assemblies, their component exports and the original shared meshes. The early A2 roof support had two interferences. Use A2 R2 for the revised geometry. Three empty whole-assembly STEP exports were omitted.

To check a downloaded copy, run `shasum -a 256 -c SHA256SUMS.txt` from this folder on macOS.

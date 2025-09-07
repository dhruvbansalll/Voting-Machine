**VOTING MACHINE DESIGN USING VERILOG**

This project implements a simple 4-candidate digital voting machine using Verilog HDL.
It includes modules for vote validation (debounce & timing), vote counting, and result display.
This system is designed to work in two modes: Voting Mode and Result Display Mode.

The system ensures:
- Only valid, stable button presses are considered as votes.
- Votes are counted correctly for each candidate.
- Results are displayed only in Result Mode.
- Synthesis-ready for FPGA implementation.

**MODULES INCLUDED**

1. **buttonControl**
   - Debounces and validates a button press.
   - Only if a button is held down continuously for a fixed time (counter reaches 10),
     it registers a `valid_vote`.

2. **voteLogger**
   - Counts and stores the number of valid votes for each of the 4 candidates.
   - Only logs votes when `mode == 0` (Voting Mode).

3. **modeControl**
   - Controls LED output based on the current mode:
     - In Voting Mode: Shows feedback (all LEDs ON when a vote is cast).
     - In Result Mode: Displays the vote count for each candidate when the corresponding
       button is pressed.

4. **votingMachine (Top Module)**
   - Integrates the above modules into a complete system.
   - Takes 4 vote buttons, a mode switch, reset and clock input.
   - Outputs vote results through an 8-bit LED display.

**INPUTS & OUTPUTS**

INPUTS:
- clock          : System clock signal
- reset          : Asynchronous reset (active high)
- mode           : Mode selector (0 = Voting Mode, 1 = Result Mode)
- button1-4      : Buttons for each of the 4 candidates

OUTPUTS:
- led[7:0]       : 8-bit LED output to show voting activity or results

**FUNCTIONAL DESCRIPTION**

MODE 0: VOTING MODE
- Users can vote by holding a candidate button.
- A vote is considered valid only if the button is held for a short duration (debounce logic).
- Once validated, the vote count for the candidate is incremented.
- LEDs briefly turn ON to indicate that a vote has been cast.

MODE 1: RESULT DISPLAY MODE
- Pressing any candidate's button displays their vote count on the LED output.
- Only one candidate's vote count is shown at a time depending on the button pressed.

RESET:
- Clears all vote counts and resets the entire system.

**POSSIBLE IMPROVEMENTS**

- Add voter ID system to prevent duplicate voting
- Introduce time-limited voting session control



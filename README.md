Nia PowerTech Academy Digital Trainer
Build and test digital circuits in a browser. Use the panel to wire gates and flip-flops, step a clock, read hexadecimal displays, and follow signals on an eight-channel logic analyzer. The simulated Arduino Due lets you implement the same logic in a short sketch.
Open the trainer
Open Nia-PowerTech-Digital-Trainer.html in your browser. The simulator runs from this single file and works offline. It opens with a wired Hex counter · 00 to FF. Choose Run clock to watch the right digit advance. After 0F comes 10. Choose Step edge to pause and advance one clock edge at a time. The counter advances on a falling edge.
Wire your first gate
Build an AND gate that lights an indicator only when two switches are on.
1. If you want to keep your current circuit, choose Export circuit. Select Clear wires and make sure the panel power is on.
2. In the AND bank, use the first gate. Click the S0 output terminal, then input A on that gate. Connect S1 to input B the same way.
3. Connect VCC to inputs C and D. This gate has four inputs. Holding the other two HIGH lets you test A and B independently.
4. Connect output Y to the L0 indicator input. Flip S0 and S1 through the four combinations. L0 should light only when both switches are on.
To compare your wiring with the built-in circuit, select 02 · AND gate and choose Load example. Loading an example replaces the current circuit.
Read the displays and analyzer
Hex displays. Each digit has four data terminals labeled 1, 2, 4, 8 and an active-low /EN terminal. Connect /EN to GND to enable the digit. To display A, drive 8 and 2 HIGH and 4 and 1 LOW. Eight plus two is ten, or hexadecimal A. Try 07 · Dual hex display to set both digits with switches.

Logic analyzer. Connect signals to CH1–CH8. For the AND experiment, patch S0 to CH1, S1 to CH2, and Y to CH3. Toggle the switches and look for the intervals where both input traces are HIGH. The output should be HIGH over those same intervals. Use Hold analyzer to freeze the traces for inspection.

Wiring tools. Right-click a wire to remove it, or use Undo wire. Choose Cable colors to distinguish individual leads. In Trace one net, point at a connected terminal to highlight its connections. The logic probe shows 1 for HIGH, 0 for LOW, Z for a floating terminal, and X for an unknown or conflicting value.
Program the simulated Arduino Due
The eight digital inputs are A, B, C, D, E, F, G, H. The six digital outputs are U, V, W, X, Y, Z. The sketch editor supports digital logic with pinMode, digitalRead, and digitalWrite.

Load 08 · Arduino Due half-adder. Its wiring connects S0 and S1 to inputs A and B, output U to L0, and output V to L1. Choose Edit Due sketch, enter the program below, and select Apply & run.
void setup() {
  pinMode(A, INPUT);
  pinMode(B, INPUT);
  pinMode(U, OUTPUT);
  pinMode(V, OUTPUT);
}

void loop() {
  bool a = digitalRead(A);
  bool b = digitalRead(B);
  digitalWrite(U, a && b);  // Carry
  digitalWrite(V, a ^ b);   // Sum
}
Turn on just one switch. L1 lights for a sum of one. Turn on both switches. L1 goes out and L0 lights for the carry. Analyzer channels 1 through 4 show A, B, U, and V in that order.
Explore, save, and share
The panel has four gates in each bank. AND, NAND, OR, and NOR each have four inputs per gate. XOR and XNOR each have two. NOT and BUFFER each have one. For sequential logic, load the JK flip-flop, Four-bit counter, or NAND memory latch experiment and follow its guide.

Choose Export circuit to save a JSON file containing the wiring, switch settings, clock settings, flip-flop states, and applied sketch. Choose Import circuit to restore it. To share a lab, send the trainer HTML and the exported JSON together. The recipient opens the HTML, then imports the JSON.

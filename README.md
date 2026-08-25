# basys3-calculator-verilog or FPGA Digital Abacus (BASYS 3)
A hardware-based digital calculator implemented in Verilog for the BASYS 3 FPGA board.

A complete hardware-based digital calculator implemented on the Xilinx Artix-7 FPGA (BASYS 3 board). It performs real-time arithmetic operations and displays dynamically updated user inputs and results on a multiplexed 7-segment display.

# Features
- **Real-time UX:** Displays Input A and Input B dynamically on the 7-segment display when idle.
- **Arithmetic Operations:** Supports Addition, Subtraction (with negative sign indicator), Multiplication, and Division.
- **Hardware-level Safety:** Includes a Divide-by-Zero error indicator (LED0).
- **Double Dabble Algorithm:** Utilizes the Shift-and-Add-3 algorithm for highly efficient Binary to BCD conversion.

## Hardware Requirements
- Digilent BASYS 3 FPGA Board
- Vivado Design Suite

## Pin Assignments
- **Inputs (A & B):** Slide Switches (SW0 to SW13)
- **Operations:** Push Buttons (Up: Add, Down: Sub, Left: Mul, Right: Div)
- **Output:** 4-digit 7-Segment Display & Error LED (LED0)

## How to Use
1. Set Input A using the rightmost 7 switches (SW0-SW6).
2. Set Input B using the left 7 switches (SW7-SW13).
3. Press and hold any operation button to see the calculated result on the display.

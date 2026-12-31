# Daniel Meneses

Electrical engineering student at the **University of Florida** (BSEE, May 2029) focused on **digital hardware design**: RTL in Verilog, verification with self-checking testbenches, and embedded prototyping.

Looking for a **Summer 2027 internship**. More about me and my projects on my website: **[dannymeneses9.github.io](https://dannymeneses9.github.io)**

## Projects

| Project | Description | Tools |
|---|---|---|
| [Order book](https://github.com/dannymeneses9/order-book) (in progress) | Tracks every open order in one stock from my parser's messages. Orders are kept in block RAM, and a 256-bit priority encoder finds the best price without searching order by order. The whole book works in simulation, checked against a reference model with 5,000 random messages, and running it on the Basys 3 is next | Verilog, Icarus Verilog, GTKWave |
| [Market data parser](https://github.com/dannymeneses9/market-data-parser) | Decodes Nasdaq TotalView-ITCH 5.0 messages sent from a PC into fields like side, shares, stock and price, running on a Basys 3 with the price on the 7-segment display | Verilog, Vivado, Python, Icarus Verilog, GTKWave |
| [UART](https://github.com/dannymeneses9/verilog-projects/tree/main/uart) | Transmitter and receiver at 115200 baud with mid-bit sampling, a loopback test over all 256 bytes, and an echo test running on a Basys 3 | Verilog, Vivado, Icarus Verilog, GTKWave |
| [Vending machine FSM](https://github.com/dannymeneses9/verilog-projects/tree/main/vending-machine) | Moore state machine with a rising-edge detector, so each coin counts once | Verilog, Icarus Verilog, GTKWave |
| [ALU](https://github.com/dannymeneses9/verilog-projects/tree/main/alu) | Parameterized ALU with carry, overflow, zero and negative flags, exhaustively tested against a reference model | Verilog, Icarus Verilog, GTKWave |
| [Button debouncer](https://github.com/dannymeneses9/verilog-projects/tree/main/debouncer) | 2-flip-flop synchronizer and counter-based filter that turn a bouncing button into one clean signal | Verilog, Icarus Verilog, GTKWave |

Each design has a self-checking testbench and a Makefile flow. All except the order book and the parser are in my [Verilog projects](https://github.com/dannymeneses9/verilog-projects) repo.

## Skills

- **HDL and verification:** Verilog, self-checking testbenches, Icarus Verilog, GTKWave
- **FPGA:** Vivado, Basys 3 (Artix-7)
- **Languages:** C++, Python
- **Tools:** Git, Linux (WSL), MATLAB, LTspice
- **Hardware:** soldering, breadboard and perfboard prototyping

## Latest

I'm building an [order book](https://github.com/dannymeneses9/order-book) on top of my market data parser.

My market data parser now runs on a Basys 3 FPGA board, decoding Nasdaq-format messages sent from a PC ([how it runs](https://github.com/dannymeneses9/market-data-parser#running-on-the-basys-3)).

## Contact

[Website](https://dannymeneses9.github.io) · [LinkedIn](https://www.linkedin.com/in/menesesdaniel1) · menesesdaniel@ufl.edu

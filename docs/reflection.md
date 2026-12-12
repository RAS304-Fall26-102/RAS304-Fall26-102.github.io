# Reflection

## Lessons Learned

1. **Agree on the message format in code, not just in a table.** The proposal described a framed message with named commands, but the format that mattered was the one in the main Nano's code: one raw byte per joint. Driver boards were adjusted to match it late in the project. Writing a short shared header file (baud rate, byte meaning, pin numbers) early would have saved that rework.

2. **Test every link by itself before joining the system.** Sending single bytes from a PC to one driver board, and checking the driver's reply, found most firmware problems before the full system was connected. When the full system failed, those bench results showed quickly which side to look at.

3. **Loopback tests find wiring faults fast.** Jumpering a board's own TX to its RX, first at the test points and then at the far end of the ribbon, proved the receive path and the cable in a few seconds and narrowed a "no data" problem down to the rest of the chain.

4. **Connectors and contacts cause more failures than circuits.** A Curiosity Nano not fully seated in its socket, a poorly seated jumper shunt and a disturbed daisy-chain ribbon each looked like a firmware or circuit fault. Reseating parts and checking continuity should be the first step, not the last.

5. **Floating inputs create phantom data.** An unplugged UART input floated and produced stray bytes that moved a motor. Every input that can be disconnected needs a defined idle level, either a resistor on the board or an internal pull-up.

6. **Fine-pitch parts need the right tools.** The DRV8833 in an HTSSOP package with a thermal pad failed after solder bridges and rework. Parts should be chosen with the lab's assembly tools in mind, and a backup plan (here an L298N module) should be ready.

7. **Check footprints against the actual part.** The fuse-clip footprint did not match the clips' pins, and a wire had to be added. Printing the PCB at 1:1 and placing the real parts on the paper before ordering would have caught it.

8. **Plan for parts the lab does not stock.** An 820 Ω resistor was not available, so a parallel pair was used. Designing with values from the lab's stock list avoids that.

9. **Keep the documentation honest and current.** Recording what was actually built (the as-built changes, test results and open items) made the final write-up and the schematic update much easier than trying to remember them at the end.

10. **Give the team the same test points and tools.** Having test points on every important net (UART lines, rails, motor outputs) and a simple PC monitor for the data each board sends made it possible to debug another teammate's link without reading their code.

## Recommendations for Future Students

1. Write and share the inter-board message format (bytes, baud rate, pin numbers) as a small code file in the first week of software work, and have every board's firmware use it.
2. Bring up each board on its own with a PC standing in for the other boards before connecting the full system, and keep that test setup working until the demo.
3. Use keyed, shrouded connectors and avoid daisy-chaining signals through other teammates' boards; give each link its own cable.
4. Choose parts that can be hand-soldered in the lab, and order a backup module for any part that is hard to rework.
5. Leave time before the demo for a full system rehearsal, because problems with cables, connectors and power show up only when everything is connected together.

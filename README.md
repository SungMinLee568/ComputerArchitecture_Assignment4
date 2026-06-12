For Problem 1, I added bne support by detecting opcode 000101 in the Decode stage.
The branch condition was modified so that beq branches when the operands are equal, while bne branches when the operands are not equal.

For Problem 2, the bne instruction depends on the values produced by the previous addi instructions.
Therefore, branch hazard handling and forwarding/stall logic are required.
The hazard unit prevents the bne instruction from comparing stale register values.

The test program sets $t0 = 10 and $t1 = 5.
Since $t0 != $t1, the bne instruction is taken and the PC branches back to address 0x00000000.
The canary instruction addi $t2, $0, 0x99 should not execute.

In the simulation, ALU Result 153 does not appear, and no ERROR message for $t2 = 0x99 is printed.
Therefore, $t2 never reaches 0x99.

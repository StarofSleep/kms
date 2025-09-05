![[Pasted image 20250904215103.png]]
The IAS computer has 21 instructions (listed above). The opcode portion (first 8 bits)  specifies which of the 21 instructions is to be executed. The address portion (remaining 12 bits) specifies which of the 4,096 memory locations is to be involved in the execution of the instruction.

- Data transfer: Move data between memory and ALU registers or between two ALU registers.

- Unconditional branch: Normally, the control unit executes instructions in sequence from memory. This sequence can be changed by a branch instruction, which facilitates repetitive operations.

- Conditional branch: The branch can be made dependent on a condition, thus allowing decision points.

- Arithmetic: Operations performed by the ALU.

- Address modify: Permits addresses to be computed in the ALU and then inserted into instructions stored in memory. This allows a program considerable addressing flexibility.
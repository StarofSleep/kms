	Architecture: attributes of a system available to programmer 
	Organizaton:Operational units & interconnections that realize the architectural specifications


Architectural Attributes: Instruction set, num. of bits used to represent data types, I/O mechanisms, techniques for addressing memory

Organizational Attributes: Hardware details transparent to programmer, control signals, interfaces between computer and [[Peripheral devices|peripherals]], memory technology used


Computer architecture can also be called Instruction Set Architecture (ISA)

Example of uses: 
It is an **architectural design** issue whether a computer will have a multiply instruction.

It is an **organizational issue** whether that instruction will be implemented by a special multiply unit or by a mechanism that makes repeated use of the add unit of the system.

*NB:* The organizational decision may be based on the anticipated frequency of use of the multiply instruction, the relative speed of the two approaches, and the cost and physical size of a special multiply unit

This is important to note for common instances like manufacturers having a family of models with the same architecture but different organizations which leads to differences in price and more importantly performance characteristics, *architecture can remain consistent over many years with its organization changing each time* 
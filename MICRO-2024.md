# <mark>General</mark>
Darren's opinions: 
1. Attending many of the presentations at MICRO 2024 felt like the either the research topic or storytelling of the research was uninspiring at time. Part of this could be due to my own lack of knowledge in the specific field but the motivation was unclear at times. The presentations felt very result driven or process driven. There were very few that proposed a problem and genuinely showed an 'inspiring' change. In our recapped conversation, part of this could be due to student not knowing full problem background, presentation skills, slide flow, or too broad problem. Just a though.
2. High value in networking with new folks. Reflecting, need to catch up on literature and gain an understanding of each Professor's area of expertise. At times, it was difficult to ask/share details of work in which I am not an expert in. 🤔

Zhichen's notes:
You can check the notes from my notion [link](https://www.notion.so/GPU-compiler-ML-1306f2783e1680e599b6e2edd473c489?pvs=4)

# <mark>Workshops & Tutorials</makr>
## ChipYard, Aurora, FireSim - Darren, Jingqun
1. `Chipyard` is a SoC framework that leverages Chisel, Easy to implement components into RTL. 
2. `Aurora` allows for multi-tenant runtimes for virtualized accelerator orchestration.

3. `FireSim` is a FPGA accerlerated cycle accurate simulator that trys to emulate accuracte memory stalls. Can consume other RTL or integrated with ChipYard

## AHA - Darren, Ang
1. `Halide + Clockwork` = Dense Compiler
2. `Custard` = Sparse Compiler
3. `SAM`, Sparse Abstract Machine, is a dataflow representation of a DFG with HW aware abstractions. Ingests data format, Tensor Index Notation, and a Schedule. Uses primitives to define full graph. Examples include: Level Scanner, Level Writer, Repeater, etc. <br>
*Extra: Matrix > CGRA Size graph?*
4. `MetaMapper` ingests Dataflow Graph from either `Clockwork` or `Custard` and leverages SMT solver to transform into PE graph
5. `Cascade/PnR` does Global Placement then Detailed Placement. Leverages Heat Annealing algorithm and has Register Insertion, Post-Placement, to break critical paths, increasing pipelineing leading to higher Clock Freq. Static Timing Analysis at end of WorkFlow to generate a pessimistic Clock Freq.

# <mark>Talks</mark> (No Particular Order)
1. `TACOS: Topology-Aware Collective Algorithm Synthesizer for Distributed Machine Learning` propose a TEN representation, Time-expanded Networks, to synthesize topology and link aware synchronizations for a collection pattern. 

2. `SambaNova SN40L: Scaling the AI Memory Wall with Dataflow and Composition of Experts` cool 

3. `FuseMax: Leveraging Extended Einsums to Optimize Attention Accelerator Design` proposes a new reprentation for Sparse Matrices and a HW to support the new format.

4. `Sparsepipe: Sparse Inter-operator Dataflow Architecture with Cross-Iteration Reuse` HW to support efficient sparse Matrix Mulitply whereby only calculating occupied Matrix Elements.

5. `ThreadFuser: A SIMT Analysis Framework for MIMD Programs` converts MIMD programs to run on SIMT GPU.

# <mark>People</mark>
Cheng Tan - Darren, Jiayi <br>
`CGRA-Flow + DFVS` could be a cool tool to play around with for DORA and beyond. `CGRA-Mapper` could be an initial starting point for Mapper to see algorithms leveraged for CDFGs and PnR.

Nathan Beckman - Darren, Ang, Jinqun <br>
`Compiler` works better with MLIR whereas LLVM requires lots of hacking. MLIR used for Mapping and past experiences in synthesis was difficult and abandoned.

Let’s take a look at the Hub example in detail. 

The code listing below shows the program for the Hub example written in NetASM.

``` haskell
module Apps.Hub.Code where

import Utils.Map
import Core.Language
import Core.PacketParser

----------
-- Hub ---
----------

-- Topology code for hub
c = [ OPF("outport", "inport", Xor, _1s) 
    , HLT]
```

Almost every program in NetASM, starts by importing three modules: 

* **Utils.Map:** provides utility functions for operating on maps (i.e., [key, value] pairs)
* **Core.Language:** contains definitions of the syntax and semantics of the NetASM language
* **Core.PacketParser:** not used in this code, but provides helping functions for generating sample headers. 

    > Note: in actual system, based on FPGA or any other network device, this header information will be passed on to NetASM from the packet parser.

A code `c`, shown in the latter half of the program above, is an ordered list of NetASM topology instructions. The code `c` contains two instructions: `OPF` and `HLT`. The `OPF` instruction performs an `Xor` operation on the `inport` field with a vector of all 1s and stores its result in the `outport` field of the header. The `Xor` operation sets all bits of the `outport` field (which is a bitmap) to 1s except the bit for the incoming port, effectively performing a flood operation. A brief description and usage of `OPF` and `HLT` instructions are provided in the [Appendix](NetASM-Instruction-Set).

### Running the Hub program

To run the Hub program, we have written another program, `Run.hs`, which generates a series of input packet headers and executes the Hub code on them in the order in which they arrived. The following code listing shows the body of the `Run.hs` program.

``` haskell
module Apps.Hub.Run where

import Utils.Map
import Core.Language
import Core.PacketParser
import Apps.Hub.Code

----------
-- Hub ---
----------

-- Test header (a.k.a packet) stream
h0 = genHdr([("inport", 1), ("outport", 0)])
h1 = genHdr([("inport", 2), ("outport", 0)])

-- Input sequence
is = [HDR(h0),
      HDR(h1)]

-- Emulate the code
emulateEx :: [Hdr]
emulateEx = emulate([], is, c)

-- Profile the code
profileEx :: String
profileEx = profile([], is, c)

-- Main
main = do
        putStrLn $ prettyPrint $ emulateEx
        putStrLn $               profileEx
```

* As in the Hub program, the first thing we do in the `Run.hs` program is to import the three primary modules, this time also importing the Hub code. 
* We use the `genHdr` function (defined in the `Core.PacketParser` module) to generate two headers `h0` and `h1`. The `genHdr` function takes a list of key value pairs (i.e., header description with default values) as input and returns a header object `Hdr` (as defined in the `Core.Language` module).
* We create a test input sequence `is`, containing the two headers, with `h0` being the first header to be executed.
* We then create two wrapper functions, `emulateEx` and `profileEX`, for emulating and profiling the Hub code, respectively. These functions take *initialization code* (an empty list in this case), input sequence, and the program code as arguments. The `emulate` and `profile` functions are defined in the `Core.Language` module.
* Finally, `main` executes these two functions.

To test the Hub program:

* Change to NetASM-haskell root directory
    ``` bash
    $ cd ~/NetASM-haskell
    ```

* Run the program
    ``` bash
    $ runhaskell Apps/Hub/Run.hs
    ```

### Analyzing output of the Hub program

```
[[("PID",(1,True)),("DRP",(0,True)),("inport",(1,True)),("outport",(2147483646,True))]
[("PID",(1,True)),("DRP",(0,True)),("inport",(1,True)),("outport",(2147483645,True))]]

"Instructions executed: 2" 
```

The output is an updated list of headers, `h0` and `h1`. The Hub code sets the outport field (bitmap) to all ones except the incoming port, effectively, flooding the packet on all ports except the incoming one. Also, notice that there are two extra fields in the header: `PID` and `DRP`. These are special fields and can’t be modified by the programmer, directly. The `PID` field contains the `ID` of the current instruction that is processing the header. The `DRP` field indicates whether the packet is to be dropped or not. The last line shows the number of assembly instructions executed during this run.

> The `outport` field is a 31-bit wide bitmap, where each bit corresponds to an egress interface. If all bits are set to 1 then, in hex, it’s shown as: `7FFFFFFF`, meaning send packets to all egress interfaces. Now, in the case of flood, when the packet comes in from the first input port then the flood value for `outport` field will be: `7FFFFFFE` i.e., last bit set to 0 which in decimal notation is shown as `2147483646`.
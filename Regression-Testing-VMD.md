# VMD Regression Testing
The VMD blobulator needs to periodically be compared to the python blobulator code to ensure both algorithms behave the same.
This repo contains two files needed to run this regression test.
```
blobCheck.tcl
compare_to_blobulator.py
```

## Steps to use regression scripts
1. Load a protein into VMD.
2. Blobulate the protein using the VMD plugin.
3. To save the output of blobulation of the VMD plugin's blobulation algorithm, run `source blobCheck.tcl` from VMD's tk console.
4. Retrieve the sequence for the pdb, and assign it to the sequence variable in `compare_to_blobulator.py` (line 149, replace alpha synuclein's sequence with the protein you're testing).
5. Run `python3 compare_to_blobulator.py` and it'll confirm any mismatched and identify the index of the mismatch.

### Example sequence
compare_to_blobulator.py by default contains the FATSA sequence for alpha synuclien:https://www.rcsb.org/structure/1XQ8
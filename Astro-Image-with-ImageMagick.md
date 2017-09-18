To make a median of a collection of files (e.g. Black, Offset, Flats):
convert *.tif -evaluate-sequence median Flat.tif

To substract two images:

To divide two images:

To align a collection of files:

- Export all files in TIFF without processing.
- Generate the Master_Bias:
  convert *.tif -evaluate-sequence median Bias.tif
- Subtract the Master Bias from the Darks. --> Corrected Darks
- Substract the Master Bias from the Flats. --> Corrected Flats
- Substract the Master Bias from the Ligths. --> Corrected Ligths
- Make the Median of the Corrected Darks and Flats --> Master Dark and Master Flat
- (Lights - MasterDark)/(MasterFlat)

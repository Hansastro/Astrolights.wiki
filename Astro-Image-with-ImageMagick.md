To make a median of a collection of files (e.g. Black, Offset, Flats):
convert *.tif -evaluate-sequence median Flat.tif

To substract two images:

To divide two images:

To align a collection of files:

- Export all files in TIFF without processing.

- Generate the Master_Bias:
  convert IMG*.tif -evaluate-sequence median Bias.tif

- Subtract the Master Bias from the Darks. --> Corrected Darks
  for i in IMG*.tif; do echo $i; convert ../Astro/Bias.tif $i -evaluate-sequence subtract M`basename $i`;done

- Make the median of the Corrected Dark --> MasterDark
  convert M*.tif -evaluate-sequence median MasterDark.tif

- Subtract the Master Bias from the Flats. --> Corrected Flats
  for i in IMG*.tif; do echo $i; convert ../Astro/Bias.tif $i -evaluate-sequence subtract M`basename $i`;done

- Make the median of the Corrected Flats --> MasterFlat
  convert M*.tif -evaluate-sequence median MasterFlat.tif

- Substract the Master Bias from the Ligths. --> Corrected Ligths
  for i in IMG*.tif; do echo $i; convert ../Astro/Bias.tif $i -evaluate-sequence subtract M`basename $i`;done


- (Lights - MasterDark)/(MasterFlat)

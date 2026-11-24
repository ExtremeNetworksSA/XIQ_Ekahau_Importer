# Ekahau Importer
### XIQ_Ekahau_Importer.py

_The software is provided as-is and [Extreme Networks](http://www.extremenetworks.com/) has no obligation to provide maintenance, support, updates, enhancements, or modifications. Any support provided by [Extreme Networks](http://www.extremenetworks.com/) is at its sole discretion._

_Issues and/or bug fixes may be reported on in the Issues for this repository._

> [!NOTE]  
> The latest versions the script has been tested with:
> 
>   Ekahau AI Pro: 11.8.6 (requires 10 or later)
>
>   ExtremeCloud IQ 25.16

## Information
There is now native functionality to import Ekahau files directly in the ExtremeCloudIQ UI. Information on how to use this can be viewed here. [Extreme Ekahau Import](Documentation/Extreme%20Ekahau%20Import.pdf)

## Recent Updates
**Wall Type & Wall Import**: The script now imports wall types and wall placements from Ekahau files. Wall construction types are automatically created in XIQ if they don't already exist, and wall positions are accurately placed on each floor based on the Ekahau survey data. 
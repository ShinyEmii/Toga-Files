# Directories
## [PackageAnalysis](PackageAnalysis/)
This directory includes info about every UPK in game.
This info includes:
- Header Info
- AES key
- Names
- Imports
- Exports
## [PackageDecrypted](PackageDecrypted/)
This directory is deprecated. Instead use this [UEViewer](https://github.com/ShinyEmii/UEViewer) fork that handles Rocket League packages.
## [EWEMDecrypted](EWEMDecrypted/)
This directory is deprecated.
# Files
## [meta.txt](meta.txt)
Info about the build.
## [aes.txt](aes.txt)
Every AES key currently used in game.
## [sorted_aes.txt](sorted_aes.txt)
Every AES key sorted by how often they are used with an encrypted file.
## [missed_packages.txt](missed_packages.txt)
List of UPK files that are currently unavailable to be analyzed.
## [found_ewem.txt](found_ewem.txt)
List of every AES key and ewem file that uses it.
## [missed_ewem.txt](missed_ewem.txt)
List of EWEM files that are currently unavailable to be decrypted.
## [products.csv](products.csv)
CSV file with info about every product.
This info includes:
- ID
- Name
- Label
- Slot
- Quality
- Unlock method
- Folder
- Package
- AES key for the package
## [hitbox.csv](hitbox.csv)
CSV file with every body with its hitbox next to it.
## [maps.csv](maps.csv)
CSV file with info about every maps.
This info includes:
- Name
- Label
- Variant Of
- Weight
- AES key
## [soundtracks.csv](soundtracks.csv)
CSV file with info about every soundtrack.
This info includes:
- ID (this matches wem or ewem file name)
- Artist
- Label

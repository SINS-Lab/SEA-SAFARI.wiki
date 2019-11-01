# This is a discussion of how nearby sites are selected for interaction.

The sites in the lattice are organized in a way to allow for quick lookups of sites near the ion, in a way to minimize the amount of searching and sorting required

## Site Organization structure

Sites are arranged in Cells, which are 5x5x5 Å<sup>3</sup> volumes, when the lattice is being generated, it assigns the sites to the relevant cell. These cells are then put in a hashmap, where the key is a hash of the position to the nearest 5Å. This allows for quickly locating any cell near to a location.

## Search Algorithm

At each location, the ion can locate nearby cells, by first finding the nearby cells, the default settings check the 125 nearest cells (or whatever corresponds to the max cell distance in the input file), starting the search from the centre, and moving outwards in cubic shells. All sites in the cells, which are within max distance, will be added to the array of known sites.

After collecting all sites within the specified distance (max distance in input file), the list is then sorted by distance to the ion. This list is only re-populated whenever the ion changes the cell it is in.

Whenever the ion moves more than a specified distance (1/10 of the search distance, or 1/3 the distance to the nearest site, whichever is larger), the ion will re-sort the nearby sites list.
TDU's cameras.bin file contains many camera sets. A set contains generally 4 driving views, matching the most important angles (to be customized upon vehicle mods) : Hood, Cockpit and their respective back view option. Each set has a unique identifier, often matching exactly identifier exactly (but not always), and can be attached to many vehicle slots at the same time (bad practice, though).

Some sets contain a single view; those are limited and I don't recommend using them.

Below are described all TDUF CLI commands to take control over vehicle cameras, used when driving:

## Available camera sets (TDUF >= 1.9.0)
Will simply give you the list of all camera sets contained in specified cameras.bin file.

## Get info about a camera set (TDUF >= 1.9.0)
Makes it possible to get view properties for a particular camera set (you have to specify identifier of this set).

## Clone an existing set (TDUF >= 1.8.0)
Very useful to create a brand new camera set with its own identifier, using same properties as the original.

## Clone many existing sets (TDUF >= 1.8.0)
Similar to previous operation, but allows copying set properties of many cameras in one shot.

## Adjust view settings (TDUF >= 1.9.0)
Gives control over known view settings of a given camera set.

## Use particular view (WIP)
Imports settings from another view (belonging to another camera) to replace current view settings.


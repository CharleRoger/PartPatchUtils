# 1.2.0
- Added probe part tagging.
# 1.1.0
- Moved patch ordering much earlier (mostly `000_PartPatchUtils`).
- Added `ppuTankMassFactor` which multiplies the computed tank mass (runs at `001_PartPatchUtils`).
- Added compatibility with Bluedog Design Bureau balloon tanks.
- Added crew mass computation.
# 1.0.3
- Fixed base volume being incorrectly added to B9Partswitch subtypes without a tank type set.
# 1.0.2
- Fixed volume computation for LqdHydrogen tanks.
# 1.0.1
- Fixed recognition of fuel tanks which don't contain Oxidizer.
# 1.0.0
- Initial release.
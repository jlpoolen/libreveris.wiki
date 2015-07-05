[omr.grid.LinesRetriever]

**horizontalVipSections**           String                =                               	(Debug) Comma-separated list of VIP sections

**ledgerThickness**                  Ratio                =      1.2                      	Ratio of ledger thickness vs staff line MAXIMUM thickness

**maxLengthRatio**                   Ratio                =      1.5                      	Maximum ratio in length for a run to be combined with an existing section

**maxLengthRatioShort**              Ratio                =      3.0                      	Maximum ratio in length for a short run to be combined with an existing section

**maxStickerExtension**       LineFraction (Line)         =      1.2                      	Maximum vertical sticker extension from line

**maxStickerGap**             LineFraction (Line)         =      0.5                      	Maximum vertical gap between sticker and closest line side

**maxThinStickerWeight**      AreaFraction (Interline**2) =      0.06                     	Maximum weight for a thin sticker (w/o impact on line geometry)

**minRunLength**                  Fraction (Interline)    =      1.0                      	Minimum length for a horizontal run to be considered

**printWatch**                     Boolean                =      false                    	Should we print out the stop watch?

**showCombs**                      Boolean                =[???] true                     	Should we show staff lines combs?

**showHorizontalLines**            Boolean                =      true                     	Should we display the horizontal lines?

**showTangents**                   Boolean                =[???] true                     	Should we show filament ending tangents?

**stickerThickness**                 Ratio                =      1.0                      	Ratio of sticker thickness vs staff line MAXIMUM thickness

**tangentLg**                     Fraction (Interline)    =      1.0                      	Typical length to display tangents at ending points

**topRatioForSlope**                 Ratio                =      0.1                      	Percentage of top filaments used to retrieve global slope

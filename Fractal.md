This will turn your world into a fractal. To use this, use any of the FractalWorld Modes that are listed below.

FractalWorldSet ColorPallet: Changes the colors used for painting a fractal.

FractalWorldSet Fractal_Preset: Changes the fractal equation used.

FractalWorldSet FractalSeed: Used for changing seeded fractals, like the Julia set or Mandelbox. Give it a complex plane coordinate and it will use that as a starting point for creating the new fractal.

FractalWorldSet FractalOffset: Changes where the center of the world is to a new complex plane coordinate.

FractalWorldSet Mode: (Any combination of all these work together)

-Fractal_HeightGenerator: Makes the fractal into a terrain generator. The number of iterations (color) will determine how high the world is moved. If the column is stable (colored black) then it will call the ColumnClearer to do something.

-Fractal_WorldPainter: Paints the highest block of the world to the fractal based on what ColorPallet is being used.

-Fractal_WorldPainterFullHeight: Paints the entire column of blocks to the fractal based on what ColorPallet is being used.

-Fractal_InvertedHeight: Changes the HeightGenerator to make valleys instead of mountains.

-Fractal_AutoZoomScroller: Automatically zooms in on the world for you. Fly up to zoom out, fly down to zoom in.

FractalWorldSet Setting:

-Fractal_Max_Iterations: Any block with more iterations to calculate than Max_Iterations is stable. (Colored black or ColumnClearer). For 3d fractals, it will just become an air block.

-Fractal_Min_Iterations: Any block with less iterations to calculate than Min_Iterations is stable. (ColumnClearer). For 3d fractals, it will just become an air block.

-Fractal_Scale: Changes the size of the fractal.

-Fractal_Smoothing_Value: Groups together the iterations on the fractal to make it less chaotic.

-Fractal_Power3d: Used for 3d fractals like the mandelbulb. I don't even understand how this works, but it was part of the math, so I added it lol

-Fractal_Initial_Height_Offset: Used for HeightGenerator to determine how high the terrain starts at. The height is Offset + iterations.

FractalWorldFind:

-MinecraftCoords: Takes in 2 complex coordinates and translates them to Minecraft coordinates.

-ComplexCoords: Takes in 2 Minecraft coordinates and translates them to Complex coordinates.

-TpToScale: Teleports you to a different scale proportional to where you currently are.

FractalWorldGet Settings: puts all of your relevant fractal settings in chat to you which you are using.

FractalWorldGet Mode: puts the combination of fractal modes in chat to you which you are using.

FractalWorldCreateRandom Fractal_Settings: sets all of your relevant fractal settings to random numbers and calls FractalWorldGet Settings.

FractalWorldCreateRandom Fractal_Preset: sets all of your Fractal Preset to a random one.
FractalWorldSet ColorPallet: Changes the colors used for painting a fractal.

FractalWorldSet Fractal_Preset: Changes the fractal equation used.

FractalWorldSet FractalSeed: Used for changing seeded fractals, like the Julia set or Mandelbox. Give it a complex plane coordinate and it will use that as a starting point for creating the new fractal.

FractalWorldSet FractalOffset: Changes where the center of the world is to a new complex plane coordinate.

FractalWorldSet Mode: (Any combination of all these work together)

-Fractal_HeightGenerator: Makes the fractal into a terrain generator. The number of iterations (color) will determine how high the world is moved. If the column is stable (colored black) then it will call the ColumnClearer to do something.

-Fractal_WorldPainter: Paints the highest block of the world to the fractal based on what ColorPallet is being used.

-Fractal_WorldPainterFullHeight: Paints the entire column of blocks to the fractal based on what ColorPallet is being used.

-Fractal_InvertedHeight: Changes the HeightGenerator to make valleys instead of mountains.


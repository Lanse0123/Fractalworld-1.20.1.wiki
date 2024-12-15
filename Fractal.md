FractalWorldSet ColorPallet: Changes the colors used for painting a fractal.

FractalWorldSet Fractal_Preset: Changes the fractal equation used.

FractalWorldSet FractalSeed: Used for changing seeded fractals, like the Julia set or Mandelbox. Give it a complex plane coordinate and it will use that as a starting point for creating the new fractal.

FractalWorldSet FractalOffset: Changes where the center of the world is to a new complex plane coordinate.

FractalWorldSet Mode: (Any combination of all these work together)

-Fractal_HeightGenerator: Makes the fractal into a terrain generator. The number of iterations (color) will determine how high the world is moved. If the column is stable (colored black) then it will call the ColumnClearer to do something.

-Fractal_WorldPainter: Paints the highest block of the world to the fractal based on what ColorPallet is being used.

-Fractal_WorldPainterFullHeight: Paints the entire column of blocks to the fractal based on what ColorPallet is being used.

-Fractal_InvertedHeight: Changes the HeightGenerator to make valleys instead of mountains.

FractalWorldSet Setting:

-Fractal_Max_Iterations: Any block with more iterations to calculate than Max_Iterations is stable. (Colored black or ColumnClearer). For 3d fractals, it will just become an air block.

-Fractal_Min_Iterations: Any block with less iterations to calculate than Min_Iterations is stable. (ColumnClearer). For 3d fractals, it will just become an air block.

-Fractal_Scale: Changes the size of the fractal.

-Fractal_Smoothing_Value: Groups together the iterations on the fractal to make it less chaotic.

-Fractal_Power3d: Used for 3d fractals like the mandelbulb. I don't even understand how this works, but it was part of the math, so I added it lol

-Fractal_Initial_Height_Offset: Used for HeightGenerator to determine how high the terrain starts at. The height is Offset + iterations.
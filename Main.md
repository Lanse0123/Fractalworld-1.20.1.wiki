FractalWorldOn: Turns the mod on.

FractalWorldOff: Turns the mod off.

FractalWorldReset: Clears all of the loaded chunks from the array, and resets the queue of chunks preparing to be loaded.

FractalWorldSet Mode ColumnClearer: Changes how a column gets cleared.

-void: destroys every block in that column.

-xray: destroys all common blocks in that column so it looks like an xray texturepack.

-ocean: destroys all blocks above FractalOffset, and everything below that is water.

-lava_ocean: destroys all blocks above FractalOffset, and everything below that is lava.

-monolith: raises that column super high, to act like a monolith.

-randomize: raises that column by a random amount.

-none: does nothing to the column.

FractalWorldSet Setting Main_column_loading_speed: Processes that many columns per tick. This is the speed the mod does stuff. Default is 50.

FractalWorldSet Setting Main_render_distance: This is the maximum render distance that the mod will try editing the world.

FractalWorldSet Permasave: Places structure voids at the top of the world so the mod knows the chunks were processed, even if you use FractalWorldReset.
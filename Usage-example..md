### Best Tile Extraction

The `BestTile` module is designed to automatically extract the most informative and detailed tiles from input images. It can be used to prepare high-quality samples for training or analysis by selecting regions with the highest structural complexity.

#### Example usage:

```python
from pepedp.enum import ProcessType
from pepedp.scripts.utils.best_tile import BestTile
from pepedp.scripts.utils.complexity.laplacian import LaplacianComplexity
# from pepedp.scripts.utils.complexity.ic9600 import IC9600Complexity

bt = BestTile(
    in_folder="input_folder",            # Path to the folder containing source images
    out_folder="output_folder",          # Path where selected tiles will be saved
    tile_size=512,                       # Tile size in pixels (square: 512x512)
    process_type=ProcessType.THREAD,     # Processing type (e.g., multithreading)
    scale=1,                             # Downscale factor used during tile search (1 = no scaling)
    dynamic_n_tiles=True,                # If True, multiple tiles can be extracted from a single image if it's large enough
    threshold=0.0,                       # Minimum quality score (e.g., Laplacian) to keep the tile
    image_gray=True,                     # Whether to convert input images to grayscale
    func=LaplacianComplexity(median_blur=5),  # Complexity estimation method (here: Laplacian with median blur)
)

bt.run()
```

#### Complexity Functions

The `func` argument defines the complexity evaluation strategy used to rank and select tiles. Available options include:

* `LaplacianComplexity`: evaluates detail richness using a Laplacian filter with optional blurring;
* `IC9600Complexity`: utilizes a neural network model to detect areas rich in fine-grained details.

These methods help ensure that only the most structurally informative tiles are selected for downstream tasks.

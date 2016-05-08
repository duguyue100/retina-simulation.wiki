This page is the documentation of `simretina` package.

### `dataset` Module

+ `dataset.get_lenna(color=True, size=True)`
   ```
    Get Lenna image.

    Parameters
    ----------
    color : bool
        if color is True then return a color frame with BGR encoding.
        if color is False then return a grey scale frame.
    size : bool
        if size is True then return the size of the frame.
        if size is False then just return the frame

    Returns
    -------
    frame : numpy.ndarray
        a frame that contains
    size : tuple
        size of the frame
   ```
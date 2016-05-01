This page summarised the paper _"Using Human Visual System modeling for
bio-inspired low level image processing"_

A general overview of retina model presented in the paper (Open the image
in new tab for better view.)

[[images/retina-model.png]]

## Photoreceptor

[[images/photoreceptors-equation.png]]

where `C(p)` is the adjusted luminance of the photoreceptor `p`, `R(p)` is
current luminance. `R_0(p)` is compression parameter which is linearly
linked to the local luminance `L(p)` of the neighborhood of
the photoreceptor `p`. `V_0` is in `[0,1]`, the value range can be adjusted
between 0.60 and 0.99 for optimal results with eight or more bits per pixel
pictures. `V_max` represents the maximum allowed pixel value in the image.

## OPL

[[images/opl-equation.png]]

OPL layer can be modeled with a _non-separable spatio-temporal filter_.
`f_s` is the spatial frequency and `f_t` is the temporal frequency.


## IPL and Parvo channel

## IPL and Magno channel

[[images/ipl-magno-equation.png]]
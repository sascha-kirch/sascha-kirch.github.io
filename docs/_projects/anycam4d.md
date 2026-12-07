---
title: "AnyCam4D: Ray-Based 4D Gaussian Rendering for Arbitrary Camera Models"
order: 12
image: anycam4d_social.jpg
hidden: false
external_url: https://sascha-kirch.github.io/anycam4d/
---
Most dynamic Gaussian splatting methods assume a pinhole camera, so fisheye and wide-angle video gets undistorted first and loses field of view and quality. AnyCam4D trains native 4D Gaussians directly on that footage with ray-based rasterization. A numerically stable square root of the 4D covariance makes this work, and the trained scene renders through other camera models, with rolling shutter, depth of field or chromatic aberration. Comes with Dynopsis, a synthetic multi-view dataset with exact camera models. Paper, code and dataset are on the project page.

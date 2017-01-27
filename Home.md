This fork was used to contribute a pull request to [scikit-image](http://scikit-image.org/) implementing a morphological thinning algorithm originally published by [Guo and Hall (1989)](http://dl.acm.org/citation.cfm?id=62074).

I attempted to follow skimage's [community guidelines](http://scikit-image.org/docs/stable/contribute.html) for contributing features.

The original PR is [here](https://github.com/scikit-image/scikit-image/pull/1858), it was later closed and re-requested as [this PR](https://github.com/scikit-image/scikit-image/pull/2294) due to a technical mistake I made while preparing the pull request.

The pull request was merged and the implementation is available in version 0.13 of scikit-image in the
"skeletonize" module ([code](https://github.com/scikit-image/scikit-image/blob/47eb64d6d85d137154d97dd4ebc1a58263caca65/skimage/morphology/_skeletonize.py#L105))

This algorithm is also implemented  in [octave-image](https://octave.sourceforge.io/image/index.html) ([documentation](https://octave.sourceforge.io/image/function/bwmorph.html))
([code](https://sourceforge.net/p/octave/image/ci/default/tree/inst/bwmorph.m))

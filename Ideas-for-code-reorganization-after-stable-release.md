This document is a storage point for code reorganization ideas after release:

Make some of the enums/parameters list or callable in basic cases:

- partition* ensemble classifiers should be able to use clusterer when an object is passed but detect that a list is passed and employ it without a fixed clusterer

- classifier chains should either take a chainmaker class or run a list, similarly

- igraph clusterer should also be able to take a callable maybe?

- make a lot of stuff pararellable

- check where to put random seed fixing support

- cleanup meka and make sure mlbaseclassifier does not use require_dense anywhere
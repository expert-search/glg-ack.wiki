The `Grail QA` dataset contains a test partition which is not labeled, so we were not able to use that for supervised testing.  We training the model on the train partition, and treated the development partition as test data.

| Dataset | # of Domains/Classes | # of Training Samples | # of Testing Samples | Accuracy |
| -- | -- | -- | -- | -- |
|GrailQA (unmapped) | 76 | 44,377 | 6,763 | 22.52% |
|GrailQA (mapped to `healthcare` and `technology`) | 2 | 8,725 | 713 | 99.86% |
|GrailQA (mapped to `healthcare`, `technology`, and `other`) | 3 | 11,975 | 1,063 | 91.16% |  
These results use the BERT model trained on the training partition of the `GrailQA` dataset.  The model is not trained on any `Yahoo QA` data, and thus is out-of-distribution.

| Training Epochs | # of Domains/Classes | # of Test Cases | Accuracy |
| -- | -- | -- | -- |
| 2 | 2 (`healthcare` & `technology`) | 22,928 | 90.44% |
| 2 | 3 (`healthcare`, `technology`, & `other`) | 33,928 | 70.27% |
| 5 | 3 (`healthcare`, `technology`, & `other`) | 33,928 | 74.38% |

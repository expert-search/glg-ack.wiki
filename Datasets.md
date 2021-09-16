# Classification Model
- Training & Testing:
  - [Grail QA](https://huggingface.co/datasets/grail_qa)
    - 76 domains (mapped to 3 for our model)
    - 44,337 training examples
    - 6,763 test examples
- Testing Only:
  - [Yahoo Answers QA](https://huggingface.co/datasets/viewer/?dataset=yahoo_answers_qa)
    - 21 domains (mapped to 3)
    - 33,928 test cases
    - Serves as out-of-distribution test data 

# NER Models
- Training & Testing:
  - [NER Drugs](https://github.com/explosion/projects/tree/v3/tutorials/ner_drugs) (a digested & annotated subset of the [Reddit Comments Dataset](https://files.pushshift.io/reddit/comments/))
  - [Kaggle Annotated Corpus for Named Entity Recognition](https://www.kaggle.com/abhinavwalia95/entity-annotated-corpus)

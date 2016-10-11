## Requirements ##
- Python 2.7
- Numpy
- scikit-learn
- [bsddb](https://docs.python.org/2/library/bsddb.html)
- [PyCNN](https://github.com/clab/cnn/)

## Usage Instructions ##

1. Clone the repository or download the scripts. The repository contains the following directories:
⋅⋅* common - the knowledge resource class, which is used by other models to save the path data from the corpus.
⋅⋅* corpus - code for parsing the corpus and extracting paths.
⋅⋅* dataset - the datasets used in the paper.
⋅⋅* train - code for training and testing the LexNET model, and pre-trained models for the datasets (TBD).

2. Get a parsed corpus, by either:
⋅⋅* Downloading the corpus used in the paper: We used the English Wikipedia dump from May 2015 as the corpus. We computed the paths between the most frequent unigrams, bigrams and trigrams in Wikipedia (based on [GloVe](http://nlp.stanford.edu/data/glove.6B.zip) vocabulary and the most frequent 100k bigrams and trigrams). The files for the Wiki corpus are available [here](https://drive.google.com/folderview?id=0B0kBcFEBhcbhdXBTOVRRbThOVDg&usp=sharing).
⋅⋅* Creating a custom parsed corpus: run the script `parse_wikipedia` and then `create_resource_from_corpus`. The first script creates a triplet file of the paths, formatted as: `x\ty\tpath`. The second script creates the .db file under the resource_prefix directory + prefix. Use the -h or --help option for more information (or see the [Detailed Guide](https://github.com/vered1986/LexNET/wiki/Detailed-Guide)).

3. Get a dataset:
The following datasets are used in the paper, and are available in the datasets directory. Each dataset is split to train, test and validation sets.

⋅⋅* K&H+N ([Necsulescu et al., 2015](http://www.aclweb.org/anthology/S15-1021))
⋅⋅* BLESS ([Baroni and Lenci, 2011](http://www.aclweb.org/anthology/W11-2501))
⋅⋅* EVALution ([Santus et al., 2015](http://www.aclweb.org/anthology/W15-4208))
⋅⋅* ROOT09 ([Santus et al., 2016](http://arxiv.org/abs/1603.08702))

Alternatively, you can provide your own dataset. The directory needs to contain 3 files, whose names end with '_train.tsv', '_val.tsv', and '_test.tsv' for the train, validation, and test sets respectively. Each line is a separate entry, formatted as `x\ty\trelation`.

- Train the model with the following command:

`train_integrated.py [corpus_prefix] [dataset_prefix] [model_prefix_file] [embeddings_file] [num_hidden_layers]`
The script trains several models, tuning the word dropout rate and the learning rate using the validation set. The best performing model on the validation set is saved and evaluated on the test set.
Use the -h or --help option for more information (or see the [Detailed Guide](https://github.com/vered1986/LexNET/wiki/Detailed-Guide)).

Since the datasets we used in this work differ from each other, we recommend training the model rather than using pretrained models. If you prefer using our pretrained models, some are available [here](https://drive.google.com/folderview?id=0B0kBcFEBhcbhQ3h6VDV2NFQ0SGc&usp=sharing).
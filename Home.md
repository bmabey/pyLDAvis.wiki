Welcome to the pyLDAvis wiki!

# Using Gensim Models

Have you ever looked around for a good example of using a model from [gensim](https://radimrehurek.com/gensim/index.html) with pyLDAvis ? Just make sure you read [this](https://radimrehurek.com/gensim/tut1.html) tutorial - then as long as you have the corpus, dictionary, and model, you can use `pyLDAvis.gensim.prepare`. An example from [here](https://github.com/bmabey/pyLDAvis/issues/5) is listed below:

```
def gensim_output(modelfile, corpusfile, dictionaryfile): 
    """Displaying gensim topic models"""
    ## Load files from "gensim_modeling"
    corpus = corpora.MmCorpus(corpusfile)
    dictionary = corpora.Dictionary.load(dictionaryfile) # for pyLDAvis
    myldamodel = models.ldamodel.LdaModel.load(modelfile)    

    ## Interactive visualisation
    import pyLDAvis.gensim
    vis = pyLDAvis.gensim.prepare(myldamodel, corpus, dictionary)
    pyLDAvis.display(vis)
```
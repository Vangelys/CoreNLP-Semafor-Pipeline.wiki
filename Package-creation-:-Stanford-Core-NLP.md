# Stanford Core NLP

## INSTALLATION

1. download the [StanfordCoreNLP](https://stanfordnlp.github.io/CoreNLP/index.html#download) as well as the language package if needed

2. extract the elements from the StanfordCoreNLP archive and place them in a "CoreNLP" folder at the root of Semafor

3. Put the linguistic .jar in the `stanford-corenlp-full-[DATE_VERSION]` folder 

StanfordCoreNLP is ready to use.

-------------------------------------------------- --------------
## USE PARSER:

To use StanfordCoreNLP, there are two methods: either use command lines or use scripts. Here is an example of a "basic" command:


`java -cp "*" -Xmx1g edu.stanford.nlp.pipeline.StanfordCoreNLP -props StanfordCoreNLP-english.properties -annotators tokenize, ssplit, pos, depparse -file test1.txt`


I will detail here all the elements of the order:


1. `java`: indicates that the code is a java application

2. `-cp "\*"`: indicates the CLASSPATH of the classes to use. Here, we use \* to mean that we import all the .jar present in the file

3. `-Xmx1g`: Specifies the ram memory allocated for the JVM. Here we have allocated 1g

4. `edu.stanford.nlp.pipeline.StanfordCoreNLP`: class path to launch

5. `-props StanfordCoreNLP-french.properties`: Required to work on a language other than English. it is in the linguistic .jar, and specifies which classes to use according to the language

6. `-annotators tokenize, ssplit, pos, depparse`: we find in annotators the different functions we want to apply. Here we have:
	1. tokenize : tokenization of the text
	2. ssplit : separating text into sentence
	3. pos : POS-Tagging text
	4. depparse : parser depending on dependencies, this is the function that interests us. **CAUTION** : this function needs the previous 3 to work.

7. `-file test1.txt`: file path to be processed

-------------------------------------------------
## USE TRAINER:

You can train / retrain some annotators from Stanford Core NLP. Each of them has a different method, all informations are in specific documentation:

1. **Dependency parser** : click [here](https://stanfordnlp.github.io/CoreNLP/depparse.html), category *Training a model*;

2. **Named Entity Recognition** : click [here](https://stanfordnlp.github.io/CoreNLP/ner.html), category *Training or retraining new models*;

3. **Coref** : click [here](https://stanfordnlp.github.io/CoreNLP/coref.html), category *Training New Models
*.

-------------------------------------------------
## Appendix 1: useful websites

[Official documentation](https://stanfordnlp.github.io/CoreNLP/index.html)

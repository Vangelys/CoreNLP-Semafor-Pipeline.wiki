# Semafor

## INSTALLATION

Semafor is no longer maintained since 2012, but it remains the most efficient solution in terms of results. The installation can be laborious:

1. Download the contents of the git deposit of Semafor

2. use Maven to compile the project (with the `mvn package` command)

3. download the [following models](http://www.ark.cs.cmu.edu/SEMAFOR/semafor_malt_model_20121129.tar.gz) and place the contents of the archive in a "models" folder at the root of Semafor

From there, 2 cases of figures:

1. If it compiles well, so much the better, Semafor is ready to be used!

2. Otherwise, one solution is to install all the dependencies by hand, since the repository of [maven](https://repo.maven.apache.org/maven2/). When done, restart the maven command (see appendix 1)

-------------------------------------------------- --------------
## USE PARSER

SEMAFOR requires a CONLLU input file (for format conversion, see USEFUL SITES). It is possible to couple it with a parser producing this type of file, here the StanfordCoreNLP. Its use is via a script, present in the bin folder of Semafor.

1. Place your document in the folder `data` (this document must be a CONLLU file);

2. Open a terminal in CoreNLP-Semafor-Pipeline;

3. Run this command :`./bin/runSemafor.sh [input] [output] [number of threads] [language]`, with :
	
	1. `[input]` = name of your document (exemple : `test.txt`);

	2. `[output]` = path and name of your output (exemple : `data/test.out.json`). **CAUTION** : this document must be in `.json` and it must not exist;

	3. `[number of threads]` = number of threads used in the process, usually at least 2;

	4. `[language]` = language of the document, with `[a=arabic] [c=chinese] [e=english] [f=french] [g=german] [s=spanish]`. **CAUTION** : the language package must be download before the process, usually during the install.

This process need 2MiB of free RAM, else it will not work.

**Example** : `./bin/runSemafor.sh arabic.txt data/arabic.out.json 2 a`

-------------------------------------------------- --------------
## USE TRAINER

If you want to retrain Semafor, you will find all informations [here](https://github.com/Noahs-ARK/semafor/blob/master/training/README.md).

--------------------------------------------------
## INPUT FORMAT

Semafor take a CONLLU file for input. For more informations about this format, click [here](http://universaldependencies.org/format.html).

-------------------------------------------------- --------------
## Appendix 1: Installing the maven dependencies

Here is the list of instructions to repeat until the project compiles correctly:

1. Run the `mvn package` command at the root of Semafor, to obtain a missing dependency

2. search for it in the official repository of [maven](https://repo.maven.apache.org/maven2/), then go up the tree given by the error (example: org / apache / maven / plugins / maven-dependency-plugin / 2.8)

3. Copy all the documents on the page into the corresponding folder (default /home/[user]/.m2/repository/[arborescence]/[names]/[version]/)

4. check that the dependency is registered in the document pom.xml, at the root of Semafor:

`<Dependency>
<GroupId> [tree] </ groupId>
<ArtifactId> [om] </ artifactId>
<Version> 2.2.0 </ Version>
</ Dependency> `

If it is not there, copy this syntax and place it between the `<dependencies>` tags

-------------------------------------------------
## Appendix 2: useful websites

[Github repository](https://github.com/Noahs-ARK/semafor)

[Format conversion tools](https://github.com/UniversalDependencies/tools)
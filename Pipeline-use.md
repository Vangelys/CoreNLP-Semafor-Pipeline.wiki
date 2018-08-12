# Pipeline use

## Setup

1. Clone the repository ([link](https://github.com/Vangelys/CoreNLP-Semafor-Pipeline.git));

2. Open a terminal in CoreNLP-Semafor-Pipeline;

3. Run this command : `./bin/install.sh [language]` with `language = [a=arabic] [c=chinese] [e=english] [f=french] [g=german] [s=spanish]`;

4. Check environnements variables in `bin/config.sh`;

The pipeline is ready !

## Use

1. Place your document in the folder `data` (this document must be a plain text file);

2. Open a terminal in CoreNLP-Semafor-Pipeline;

3. Run this command :`./bin/runSemafor.sh [input] [output] [number of threads] [language]`, with :
	
	1. `[input]` = name of your document (exemple : `test.txt`);

	2. `[output]` = path and name of your output (exemple : `data/test.out.json`). **CAUTION** : this document must be in `.json` and it must not exist;

	3. `[number of threads]` = number of threads used in the process, usually at least 2;

	4. `[language]` = language of the document, with `[a=arabic] [c=chinese] [e=english] [f=french] [g=german] [s=spanish]`. **CAUTION** : the language package must be download before the process, usually during the install.

This process need 2MiB of free RAM, else it will not work.

## Report

After the process of the pipeline, who will find 2 reports at the root of the repository : 

1. A markdown report with some statistics on the primary corpus and on the semantic analysis;

2. A LateX-formated report with the aligned data (sentence per sentence) and all the sentences with at least one recognized frame.
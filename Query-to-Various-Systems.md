Now using 'qa-pairs.csv', questions can be asked to various system to get answer files for each system. These answer files will be used later to compare the performance among each other.

## 1. Query Watson(WEA):

        themis answer wea <qa-pairs.csv> <answers.wea.csv> <qa-pairs.csv>

    here, ‘qa-pairs.csv’ is the file extracted from previous step. The answers are written to `answers.wea.csv`., ‘qa-pairs.csv’ appears twice on the command line above because it is used as a source of both questions and answers. All answers in `answers.wea.csv` comes from usage log with the assumption that each question has unique answer.

## 2. Query Solr:

    First import the corpus file using the example `solr/schema.xml`

        themis answer solr qa-pairs.csv answers.solr.csv http://localhost:8983/solr/test

    The answers are written to `answers.solr.csv`.

## 3. Query NLC:

    First signup on Bluemix and create NLC instance on Bluemix by following steps on [Natural Language Classifier](https://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/doc/nl-classifier/get_start.shtml)

    After creating NLC instance note credentials such as url, username and password.

    ### 3a. train NLC:

        themis answer nlc train <url> <username> <password> <truth.csv> <model-name>

    here, url, username and passwords are the credentials from NLC instance on bluemix. Truth.csv is file downloaded in the preprocessing steps from XMGR. And Model name is the optional name for the training model.

    This command will generate ‘classifier id’ which will be used in the testing step.

   ###  3b. test NLC:

        themis answer nlc use <url> <username> <password> <qa-pairs.csv> <answers.nlc.csv> <classifier id> <corpus.csv>

    here, classifier id is the id generated in the previous training step. Wait for training to be completed which can be checked on the Bluemix dashboard with respective model name.

    This command will generate ‘answers.nlc.csv’ with NLC answers to the questions in the ‘qa-pairs.csv’.


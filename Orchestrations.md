# Combining two or more question-answering systems:

To quantify theoretical upper limit which is composed of question-answering systems, oracle experiment can be performed. The purpose of performing this experiment is to provide upper bound on the estimate of how well a combination of these two systems could be made to perform. In this experiment, answers from two systems are taken and based on the correctness and confidence score best answer is selected. If both systems gets incorrect answer then it would reflected as wrong answer in this combined system experiment.

## Oracle experiment:

    themis analyze oracle <collated.csv> <system1> <system2> > <collate_agree.csv>

here 'colalted.csv' is the combined file of all systems in this experiment. It contains answers from each system along with confidence, judgement, purview, frequency etc for all questions in the test set. system1 and system2 are the name of systems to be combined into single collated file. 

This command will generate output file as 'collate_agree.csv' which will have unique answers for each question in the test set with best Answering System. 

Note: this combination command is applicable for more than two systems as well.

## Three orchestration scheme:

'collate_agree.csv' from oracle experiment serves as an input in three orchestration schemes to determine which system will answer a question posted by user. It is assumed that only two systems are considered for this orchestrations.

### Fallback:

### Voting:

### NLC as a router: 

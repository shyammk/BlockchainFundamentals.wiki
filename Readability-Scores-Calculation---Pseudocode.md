########################################################
########   Readability Scores Calculation - Pseudocode   ########
#######################################################

Key Objective: The input should be parsed only once.

[1] Read the input text & store it.

[2] Apply Sentence Tokenization to the whole input text.
		--> Returns a list of sentences.
		--> Capture the length of the list - No. of Sentences (TSe)
		
[3] Iterate over the obtained list of sentences, pick each sentence and apply Word Tokenization to it.
		--> Check if the token is a stopword or a punctuation. If not, append to the list of words.
		--> Returns the list of tokens.
		--> Capture the length of the list - No. of Words (TW)
		
[3] Iterate over the list of tokens, pick each token & count the no. of syllables in it.
		--> If there are 3 or more syllables in a word, append it to the list of Complex Words. Else, append it to the list of Easy Words.
				--> Length of the list of complex words gives us the parameter TCW & the length of the list of easy words gives us the parameter TEW.
		--> Every time a syllable is found, keep incrementing a counter which to get the value of the parameter TSy.
		--> For every alphanumeric character in the token, keep incrementing a counter to get the value of the parameter TCh.
				
[4] Calculate the readability scores using each of the identified methods.
		--> Calculate the values of ES, FKGL, GFI, ARI, SMOG, CLI, LWS, IS & FRY, using the corresponding formulae.
		
		
Queries:
=======

[A] Should we be lemmatizing the tokens? 
		--> Ideally we shouldn't be as it would get us the nouns & verbs for most of the words, which would make our readbility scores go for a toss.
		--> The question is, do we have any other 'features' in mind for which lemmatization/POS-tagging etc would be required?

[B] What are the additional features that we must be implementing? Need to create this list, as there are several softwares available for calculation of readability scores.


Good Reads:
===========
https://kleiber.me/blog/2018/02/25/top-10-python-nlp-libraries-2018/
https://nlpforhackers.io/libraries/

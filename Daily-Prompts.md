# Summary
This collection of functions handles the generating, storing, displaying, and scheduling of draw-able prompts.

## The ability for the user to:
* see their prompt while accessing the whiteboard
* understand the words given in the prompt
* access the prompt at a random interval each day between certain times

<img width="373" height="647" alt="image" src="https://github.com/user-attachments/assets/b29719cc-1192-4a7a-94d9-38068c51d06b" />
<img width="380" height="694" alt="image" src="https://github.com/user-attachments/assets/518e2a31-61a7-41f7-a176-b56265157f48" />


## Classes, Objects, and Composable Functions
* WordFetch
* WordNetProvider
* PromptActivity
* DailyPromptWorker
* ScheduleDailyPrompt
* App

## Prompter
Functions in this package are in charge of initializing the wordnet dictionary, creating the prompt itself through a weighting algorithm, fine tuning the prompt to become human readable, and displaying it to the user.

### WordFetch
This class is the backbone of the prompting system, and the idea this app runs off of. It uses an open source database called WordNet, which is a collection of every word in the English language divided into senses and lemmas, which are synonyms/similar words and parts of speech respectively. The basic idea of creating a prompt is to take an adjective or verb and combine it with a noun. These words will be trimmed using a weighting algorithm to select recognizable words and a blacklist to cut out undesirable words, before being passed through a function that adjusts the words to be grammatically correct in sentence form. In order to create these prompts, we imported the library extJWNL, which is an open source serialized dictionary of WordNet that comes with various configuration files and functions. There are 5 functions that make up this script, being:

**1. getRandomWord**
     This is the main function, which uses a synsetIterator to iterate over the words in the dictionary. It is a two pass algorithm, which first calculates the weight and second uses the weight to select a word. For the first pass, we declare a total weight variable that tracks the weight of the candidates, an arbitrary max weight value, and a list of validCandidates that are selected. 

**2. getDrawingPrompt**
**3. makeVerbReadable**
**4. isBlacklisted**
**5. getGoodWord**

### WordNetProvider
This is a singleton that initializes the WordNet dictionary lazily, which delays this until it is necessary and helps the algorithm be more efficient. It is a singular object that uses extJWNL to achieve this goal. This dictionary is passed into WordFetch to be used for prompts.

### PromptActivity



## Daily Prompt Scheduler

### DailyPromptWorker

### ScheduleDailyPrompt

### App







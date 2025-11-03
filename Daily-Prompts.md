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
* SchedulerConfig
* BackendWordFetcher

## Prompter
Functions in this package are in charge of initializing the wordnet dictionary, creating the prompt itself through a weighting algorithm, fine tuning the prompt to become human readable, and displaying it to the user.

### WordFetch
This class is the backbone of the prompting system, and the idea this app runs off of. It uses an open source database called WordNet, which is a collection of every word in the English language divided into synsets and lemmas, which are synonyms/similar words and parts of speech respectively. The basic idea of creating a prompt is to take an adjective or verb and combine it with a noun. These words will be trimmed using a weighting algorithm to select recognizable words and a blacklist to cut out undesirable words, before being passed through a function that adjusts the words to be grammatically correct in sentence form. In order to create these prompts, we imported the library extJWNL, which is an open source serialized dictionary of WordNet that comes with various configuration files and functions. There are 5 functions that make up this script, being:

**1. getRandomWord:**

This is the main function, which uses a synsetIterator to iterate over the words in the dictionary. It is a two pass algorithm, which first calculates the weight and second uses the weight to select a word. For the first pass, we declare a total weight variable that tracks the weight of the candidates, an arbitrary max weight value, and a list of valid candidates. The synsetIterator goes through every synset, and filters out multi word phrases and any words with a use count under 5. This serves to get rid of run on prompts or prompts that use unrecognizable words. It then takes the use count of the word and compares it with max weight. If the use count is under max weight, it is used as the words weight, otherwise it defaults to max weight. The word is then added to the list of valid candidates and total weight is updated. This system makes sure only widely used words are selected for the prompt while capping the weight, in order to prevent common words from taking precedent every time. This can be tweaked over time in order to fine tune prompts. For pass two, it creates a random value that is less than total weight to serve as the cutoff. The algorithm then iterates through the words in valid candidate, and once it reaches a value greater than the cutoff, it returns the word. This basically functions as a number line, where every word is given a space on the line equivalent to its weight. Higher weight means a higher chance the cutoff point falls within its space, which means higher selection chance. 

**2. makeVerbReadable**

This function will detect when a word is a verb, and then modify it to fit sentence grammar. This will convert prompts such as "die bear" and "chop firefighter" to "dying bear" and "chopping firefighter." It accounts for various edge cases in the english language in order to make sure the prompt is as comprehensive as possible. 

**3. isBlacklisted**

This is a simple blacklist function, that contains a list of words that we do not want to be select-able for prompts. This includes numbers, person, thing, etc.

**4. getGoodWord**

This function will try up to 10 times to get a nonblacklisted word from isBlacklisted, using getRandomWord with a given part of speech. It returns the word on success and null on failure.


**5. getDrawingPrompt**

This function will create the final prompt, by first selecting a noun with getGoodWord, then selecting either an adjective or verb with a 50% chance for each. If the word is a verb, it runs makeVerbReadable on the word. Upon getting both the descriptor and the noun, it outputs the string "Draw: descriptor noun." this is the final prompt and it is what the user will draw.

### WordNetProvider
This is a singleton that initializes the WordNet dictionary lazily, which delays this until it is necessary and helps the algorithm be more efficient. It is a singular object that uses extJWNL to achieve this goal. This dictionary is passed into WordFetch to be used for prompts.

### PromptActivity
This is a test activity that has a single button, which is used to generate and display prompts on command.


## Daily Prompt Scheduler

### BackendWordFetcher
This is a kotlin wrapper that allows the backend to interact with the prompt generator. It accomplishes this task getting a prompt with the condition "runBlocking," which allows java to call a kotlin suspend function as a simple blocking function. This is a very simple spring boot helper class.

### ScheduleDailyPrompt

### App







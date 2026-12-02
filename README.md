Build the Dictionary

Milestone 1 

Write a function build_emoji_dict() that asks the user for words and their emoji, and returns a dictionary from each word to its emoji.

Start with an empty dictionary.

Ask for a word. Then ask for that word's emoji, and add the pair to your dictionary.

Keep going until the user presses enter without typing a word. Then return the dictionary.

Lowercase each word, so that Pizza and pizza are the same word.



Print how many words the dictionary has. You can do that inside build_emoji_dict or in main. len works on dictionaries just like it works on lists. Your starter code already prints the welcome message, and when you are ready to test, uncomment the line in main that calls build_emoji_dict().

Let's build your emoji dictionary! Press enter when you are done.
Word: pizza
Emoji for pizza: 🍕
Word: love
Emoji for love: ❤️
Word: cat
Emoji for cat: 🐱
Word:
Words in your dictionary: 3

Milestones 2

Show the Dictionary
Write a function print_emoji_dict(emoji_dict) that prints every word in the dictionary next to its emoji. When you loop over a dictionary with for, you get its keys one at a time. Once you have a key, you can look up its value.



Call print_emoji_dict in main, right after you print how many words there are. Important note: make sure that you returned your dictionary from build_emoji_dict() so that you can pass it into print_emoji_dict(emoji_dict)!



Here is example output:

Let's build your emoji dictionary! Press enter when you are done.
Word: pizza
Emoji for pizza: 🍕
Word: love
Emoji for love: ❤️
Word: cat
Emoji for cat: 🐱
Word:
Words in your dictionary: 3
pizza: 🍕
love: ❤️
cat: 🐱

Work on this one

Milestone 3

3. Translate a Sentence
   
Now for the fun part. Write a function translate(sentence, emoji_dict) that returns the sentence with every word that has an emoji swapped for its emoji.

Start with an empty string for the result.

Loop over the words in the sentence. sentence.split() gives you the words as a list.

If a word is in the dictionary, add its emoji to the result. If it is not, add the word itself. Either way, put a space after it. A space at the end of the line is fine, since the checker ignores it.

The words in your dictionary are lowercase, but the user might type Pizza. Lowercase each word before you check whether it is in the dictionary. If it has no emoji, add it to the result the way the user typed it.



In main, after you print the dictionary, ask for one sentence and print its translation. Here is an example run:

Let's build your emoji dictionary! Press enter when you are done.
Word: pizza
Emoji for pizza: 🍕
Word: love
Emoji for love: ❤️
Word:
Words in your dictionary: 2
pizza: 🍕
love: ❤️
Enter a sentence: I love Pizza
I ❤️ 🍕

Milestone 4

4. Keep Translating
   
One sentence is not enough. Change main so that it keeps asking for sentences and printing their translations until the user presses enter without typing anything.

Here is example output:

Let's build your emoji dictionary! Press enter when you are done.
Word: pizza
Emoji for pizza: 🍕
Word: love
Emoji for love: ❤️
Word: cat
Emoji for cat: 🐱
Word:
Words in your dictionary: 3
pizza: 🍕
love: ❤️
cat: 🐱
Enter a sentence: I love pizza
I ❤️ 🍕
Enter a sentence: my cat loves tea
my 🐱 loves tea
Enter a sentence:



Look at your main function. It doesn't say anything about how to build a dictionary, print one, or translate a sentence. Those jobs are each tucked inside a function with a name that says what it does, which is beautiful!

What is VimScripting? It's basically the process of writing plugins for Vim. And why would we like to learn it? Well, writing your own plugins seems redundant at first, but some simple plugins make it much more convenient to use Vim. This also improves the ability to customize Vim manyfold.

Let me try and explain with an example I've written. Do note that there might be much more efficient ways to accomplish what I've done here, because VimScript, Vim's own scripting language, as I've mentioned before, is very extensive. It is a fully-featured, Turing complete, object-oriented language at that. However, for my purposes, my way gets the job done.

I felt the need to write this code because I noticed that in various programming contests I had been doing, I had to write 'for' statements (in C++) quite frequently. And 'for' statements require a lot of keystrokes to write in general. For instance,

                                              for(int i=0; i<n; i++)

requires 25 keystrokes. For a statement that has to be written this frequently, 25 keystrokes is a huge number of keystrokes. 

Because of this, I wondered whether I could write my own snippets for 'for' statements that I could expand later that would make my work easier. I found that a simple regular expression based matching did the job better than I could have hoped. This page is going to explain what I have done.

First, a bit of background.

**Vim Search and Replace**
Vim has a very powerful search and replace feature. This feature has incredible depth, but for the purpose of this article, only the very basics are required.
The normal mode command

                                              :%s/hello/Hello/g

replace all occurrences of the string 'hello' with the string 'Hello'.

The '%' in this command is the range of this search; '%' in Vim in most places it occurs refers to the current source file. Thus this '%' tells Vim to perform the search and replace across the entire file. If the search and replace needed to be performed only in the lines between line 3 and line 7 (both included) then the command would be

                                              :3,7s/hello/Hello/g

The 's' is the command for search and replace.

The 'g' at the end stands for global. It means that all occurrences of the string in the given line must be replaced. In its absence, only the first occurrence of the search string in each line would be replaced.

All these options, though generally used, are not default. Thus, the search

                                              :s/hello/Hello

would only replace the first occurrence of 'hello' in the current line with 'Hello'.

There is one more option that might be of use, the 'e' option. Vim, by default, informs the user if it doesn't find the search string. This is generally useful, as it indicates that a spelling mistake or such and the like may have been made. However, there are times when this turns out to be a nuisance, for example, the code given below in the coming few sections.
In this case, the 'e' option can be used to silence Vim prompts stating that the search pattern hasn't been found. The 'e' has to be appended at the end of the search and replace. For instance

                                               :%s/hello/Hello/ge

**Regular expressions in Vim**
Vim search and replace draws its true power from regular expressions. Regular expression based pattern matching and replacing is extremely powerful, and it is what makes Vim search and replace so famous.
Again, the topic is very extensive in general, and only a very few subtopics are required for this article. These are

_1) Character classes and the ._
In a regular expression in Vim, the '.' represents any non-whitespace character. So, the command

                                               :%s/hello./Hello/g

replaces strings like 'hello1', 'helloa', 'hello<', 'hello'' and so on.

A character class represents a set of characters. It is denoted by a set of characters in between '[' and ']' (eg [abc]). It represents any one of the characters in it. For instance, [abc] represents any of 'a', 'b' and 'c'. The pattern hello[abc] represents any of the strings 'helloa', 'hellob' or 'helloc'. The character class [a-z] represents any of the lower case alphabet ('a', 'b', ... 'z'). Alphanumeric characters are commonly represented by the class [a-zA-Z0-9].

The '\+' represents the previous character repeated one or more times. The pattern a\+ represents 'a', 'aa', 'aaa' and so on. The pattern [abc]\+ represents 'a', 'b', 'c', 'ab', 'ac', 'ba', 'bc', 'aa', 'abc', 'abb' and so on. .\+ represents any sequence of non whitespace characters.

_2) Capture groups_
If there is a part of a pattern that needs to be replicated elsewhere, capture groups come in handy. For instance, while trying to capitalize the first letter of all words that start with 'h', the rest of the word can be included in a capture group. The sequence of characters to be captured has to be mentioned in the pattern between '\(' and '\)'. Capture groups are named '\1', '\2', '\3' and so on, in increasing order from left to right in the pattern.

                                               :%s/ h\([a-z]\+\)/ H\1/g

capitalizes all words starting with 'h'. The search pattern h\([a-z]\+\) works as follows:
The space shows that its a word to match.
The h is the first character of the words we are trying to capitalize.
[a-z] is any letter after the h, and the \+ says that the word can have as many letters after the h as needed. Thus, this pattern matches any words starting with h and because of the \( \) captures all the trailing characters after the h. The text used to replace has the capital 'H' as its first character, and uses whatever was captured earlier (through \1) as the rest of the word.
Thus, the pattern matches the string 'hello', captures the 'ello', appends it to H and replaces the original match. It does the same for a word like 'hand', 'hover', 'hallow', 'herring', 'hounding', 'harrowing', etc. 

Do note this is a very roundabout way of doing things. The easier way to accomplish this is to use the following command

                                               :%s/\<h/H/g

The '\<' command only matches the following text if it appears at the beginning of a word. So \<h matches all 'h' that appear at the beginning of a word. It then replaces these with 'H', thus accomplishing the same job. A much more effective use of capture groups is shown below with snippets.
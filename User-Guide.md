# How can I query RNC with the program?

There are two scenarios of the use of the program. If a query is relatively simple (e.g. it does not concern setting a custom subcorpus and so forth), it is quite practical to use a text query window (the first one). If you have to form a subcorpus, you should input your query in a window on the second tab which processes URLs. Below are the manuals for both use cases.

## Program query language

On opening the program, you should see the following:

```corpora: main, dialect

lex: {"прихлебывая"}

distfrom: 1 distto: 1

lex: {пиво} semflags: {}```

Let's study the query language through this example.

As you can see, the first line lists the corpora you want to get output from. You should type a word `corpora` followed by a colon, and than specify the names of subcorpuses dividing them with a comma. Whitespaces are ignored, so you can use them if you like.
There is a list of subcorpuses available:
* main
* paper
* spoken
* accent
* dialect
* school
* orthlib

As you can see, the program cannot work with a syntactic and a multimedia corpuses.
The next line is `lex: {"прихлебывая"}`. It obviously represents a word; what's less obvious, it represents a group of search fields concerning a word in a corpus. This means that you can specify all the parameters of a word here:
lex: {here should be specified a lemma you are looking for, or, if quoted, a wordform}
gr: {list grammatical tags just the same way you do in on the RNC web site}
add: {}
form: {}
semflags: {}

You should combine all the parameters you need on a line and separate then with commas.
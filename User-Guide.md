# How can I query RNC with the program?

There are two scenarios of the use of the program. If a query is relatively simple (e.g. it does not concern setting a custom subcorpus and so forth), it is quite practical to use a text query window (the first one). If you have to form a subcorpus, you should input your query in a window on the second tab which processes URLs. Below are the manuals for both use cases.

## Program query language

On opening the program, you should see a window with the following text:

```
corpora: main, dialect
lex: {"прихлебывая"}
distfrom: 1 distto: 1
lex: {пиво} semflags: {}
```

It is an example of the use of a program's query language. Let's study it through this example.

As you can see, the first line lists the corpora you want to get output from. You should type a word `corpora` followed by a colon, and than specify the names of subcorpuses dividing them with a comma. Whitespace is ignored, so you can use it arbitrarily if you like.
There is a list of subcorpuses available:
* main
* [paper](http://www.ruscorpora.ru/search-paper.html) — a corpus consisting of texts from periodical mass media
* [accent](http://www.ruscorpora.ru/search-accent.html) — a corpus of texts with accentuation specified
* [spoken](http://www.ruscorpora.ru/search-spoken.html)
* [dialect](http://www.ruscorpora.ru/search-dialect.html)
* [school](http://www.ruscorpora.ru/search-school.html)

As you can see, the program cannot work with a syntactic, and a multimedia corpuses, and with a corpus of texts in Church Slavonic.

The next line is `lex: {"прихлебывая"}`. It obviously represents a word; what's less obvious, it represents a group of search fields concerning a word in a corpus. A line `lex: {пиво} semflags: {}` is also a word -- with another set of parameters specified.

Thus, a word line if equivalent to a word frame on the RNC search page. You can combine fields in an arbitrary order, but do not forget to separate them with commas. Empty fields do not affect anything. Available fields are: 

```
lex: {here should be specified a lemma you are looking for, or, if quoted, a wordform}
gr: {list grammatical tags just the same way you do in on the RNC web site}
add: {...}
form: {...}
sem: {...}
semflags: {}
```

Generally, a bracketed text except for the field `semflags` should be exactly the same as if you used the web version of RNC.

## Getting the output by a raw URL
If your needs are too complex to be covered with the query language described above you can use a URL of the first search page of the RNC web version as a query. Just copy it to the second window and choose some additional settings on a panel on the left. (Note that some settings available if you use the main tab cannot go here as they may contradict the main query).
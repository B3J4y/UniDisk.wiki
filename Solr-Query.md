
# Scoring 

http://www.openjems.com/solr-lucene-score-tutorial/

## Regular Expression Queries
Till [Commit b62dba2](https://github.com/B3J4y/UniDisk/commit/b62dba2015132af7f8636b27483d1f87a3880346) the aim was to change the queries to regular expression. Regular Expression have some parts which could be generated to any Stichwort, for example the Stichwort could be anywhere in a word: [a-zA-Z]*stichwort[a-zA-Z]. Furthermore regex are very powerful. With good practices you can maybe ignore compounded words in german if you just want to find the given Stichworte in the text. Regex have an answer for man problems and maybe the users are familiar and can create their regex by their own.
But in Solr (at least till Solr 6.4) there is no scoring function for regex queries. The scoring is just 1.0 if the regex matches the content. That is not what we need if UniDisk tries to give a qualitative result about quantitative data.
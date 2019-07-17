I would like to explain how to recognise the human name from a text.

Even though spacy can recognise name and the entity label which matches as PERSON will be extracted easily but inn all cases it won't work.

The following is a simple example of how to recognise a name from a text  

`import spacy`
`en = spacy.load('en')`

`sents = en(open('input.txt').read())`

`people = [ee for ee in sents.ents if ee.label_ == 'PERSON']`

It may not work in all cases so consider a example like you have to extract the human name from the answer of the question **What is your name?**

The difficulties that I encountered were if the name is in small letters and what if someone replied in a funny way like "in english" 

So the better way is to consider  the POS tagging  for the first case and dependency grammar concept for the second case 

Before going in detail for the both cases above I would like to mention about how to choose the language model for the code.

spacy 2.1.x is providing 3 models for language english itself like `en_core_web_sm` , `en_core_web_md` , `en_core_web_lg` and since the small model is easy to load there is a chance of using that model but while considering the dependency grammar concept the medium model is more recommended than the small.



  
The jupyter notebook page is added for reference to the code

By [Edison Macabebe](edmacabebe@gmail.com) || [look me up in my linkedin](https://www.linkedin.com/in/edison-macabebe-31709b35/)

The second use-case that we wanted achieved is how to leverage Lexicons in order to setup a vocabulary of words that belong to a set of stop words that my client do not want included in their search term. This list contains not less than a hundred plus sorted words.

Prior to solving this problem, I'm faced with several choices in order to solve this. Having the list stored in an array variable in my server-side code is one way of attacking it, however, the potential dilemma with this approach is, programmatic pain. This if we foresee this early that nothing will change from the business end to modify the list. We can never tell. So, in order to avoid that, we should allow the client some flexibility to update the list, and voila, with just a fee seconds re-index, the list should already be available.

I then rummage through the [MarkLogic indexing reference](https://docs.marklogic.com/guide/concepts/indexing), but once more, the Field Range index came to my rescue, because it is the most fitting solution when indexing word lexicons is the object, and given that stop-words is a kind of lexicon, seems like I'm hitting it right in the eye. 

Before anything else, I have to decide where and how to contain the stop-words list. Since we are mostly are into JSONs, a document envelope may be most apt. Let's say, I'll contain it in a document called stop-words.json and place it in the "constants" cabinet or folder where the final database URI can be "/constants/stop-words.json", and it may look like this,
```
{
  "header": { "uri":"/constants/stop-words.json" },
  "stopwords": ["SW0","SW1", ... , "SWn"] 
}
```
Make sure to create a .options first which may contain the ff:
```
import
-input_file_path
constants/*.json
-output_collections
constants
-output_permissions
${app-role},read,${app-role},update
-output_uri_replace
".*/constants/,'/constants/'"
```
Then we load via roxy/mlcp or curl, whichever is most convenient to you. Let's try the former by invoking this,
```
./ml local mlcp -options_file constants.options
```






[Prev:]()  <<------->> [Next:]()
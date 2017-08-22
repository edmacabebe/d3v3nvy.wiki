By [Edison Macabebe](edmacabebe@gmail.com) || [look me up in my linkedin](https://www.linkedin.com/in/edison-macabebe-31709b35/)

The second use-case that we wanted achieved is how to leverage Lexicons in order to setup a vocabulary of words that belong to a set of stop words that my client do not want included in their search term. This list contains not less than a hundred plus sorted words.

Prior to solving this problem, I'm faced with several choices in order to solve this. Having the list stored in an array variable in my server-side code is one way of attacking it, however, the potential dilemma with this approach is, programmatic pain. This if we foresee this early that nothing will change from the business end to modify the list. We can never tell. So, in order to avoid that, we should allow the client some flexibility to update the list, and voila, with just a fee seconds re-index, the list should already be available.

I then rummage through the [MarkLogic indexing reference](https://docs.marklogic.com/guide/concepts/indexing), but once more, the Field Range index came to my rescue, because it fits as a solution when indexing Lexicons, since stopwords is a kind of lexicon. 







[Prev:]()  <<------->> [Next:]()
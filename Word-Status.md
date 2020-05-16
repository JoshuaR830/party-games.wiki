There are multiple statuses a word can have:
- [Permanent](https://github.com/JoshuaR830/party-games/wiki/Word-Status#permanent)
- [Temporary](https://github.com/JoshuaR830/party-games/wiki/Word-Status#temporary)
- [Suffix](https://github.com/JoshuaR830/party-games/wiki/Word-Status#suffix)
- [DoesNotExist](https://github.com/JoshuaR830/party-games/wiki/Word-Status#doesnotexist)

***

# Permanent
A word will be marked as permanent if the user adds the word to the dictionary
A word will be marked as permanent if a user updates an existing definition
When a word has a permanent definition but status is DoesNotExist, if the user toggles it to exist it should be set to permanent

# Temporary
A word will be marked as temporary if the word definition is generated from a dictionary because some words are questionable
When a word has a temporary definition but status is DoesNotExist, if the user toggles it to exist it should be set to temporary

# Suffix
A word will be marked as suffix if it has been identified as a word that exists in the singular form with no existing definition.
For example, if you have the word boxes the dictionary file is likely to only contain the word box, therefore if you confirm the word box exists, a best guess from the data we already have is box.
The temporary definition of the word will be set to this definition but the status will be set to suffix. This reduces data storage but also allows different behavior when processing it.
 
# DoesNotExist
- If a user doesn't think a word exists it can be toggled in the game
- When the user taps a word that doesn't exist it should be set to not exist
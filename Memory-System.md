## Purpose
The Memory System remembers previous user responses so repeated statements can be identified.
## Data Storage
Responses are stored using an unordered_map<string, int>, where the key is the user's input and the value represents the number of occurrences.
## Functionality
The component checks whether the current response has already been entered. If it has, the chatbot asks the user to provide a different response. Otherwise, the response is stored for future comparison.

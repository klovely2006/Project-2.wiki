## Purpose
***
The Chatbot Controller manages the overall flow of the conversation. It reads user input, calls the utility functions to clean the text, checks whether the response has already been entered, requests a response from the Pattern Matching component, and displays the chatbot's reply.
***
## Data Storage
***
This component maintains instances of the PatternMatcher and Memory classes. It temporarily stores the current user input as a string while processing each conversation.
***
## Functinality
***
The run() function continuously accepts user input using getline(). The input is cleaned, checked for the keyword "bye", tested for repeated responses, and then passed to the Pattern Matching component to generate a reply.
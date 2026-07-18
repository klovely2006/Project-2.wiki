## Purpose
The Input Processing component standardizes user input before pattern matching occurs. This improves the accuracy of regular expression matching.
## Data Storage
No permanent data structures are maintained. Input is temporarily stored as strings while utility functions modify the text.
## Functionality
This component uses helper functions to remove punctuation, convert text to lowercase, and remove extra spaces before the sentence is analyzed by the Pattern Matching component.
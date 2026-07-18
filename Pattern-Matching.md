## Purpose
The Pattern Matching component analyzes user input using C++ regular expressions and selects the most appropriate response.
## Data Storage
Regular expressions and responses are stored inside a vector<pair<regex, string>>. Each entry contains one regular expression and one associated response.
## Functionality
The component uses regex_match(), regex_search(), and regex_replace() to analyze user input. The first matching pattern returns its corresponding response. If no patterns match, a default response is returned.

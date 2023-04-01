Conventions for adding APIs to LTDT is as follows:

The collection of API calls should have a separate bash script that can be included via sourcing.  The name of the bash script for the API should be relevant to the API provider.  For example, for OpenAI, it is `openai.sh`.  

To avoid conflicts between API provider functions, all functions in the bash script should be prefixed with the same name used in the API file.   For example, the function for generating completions from the openai API is `openai_completion()`.  

There will be an API provider neutral "interface" called interface.sh which will essentially conditionally call the correct API provider's functions depending on switching conditions.

For example, say we have `openai_completion()` and `bing_completion()` defined and both provide completions based on a prompt, the `completion()` function defined in interface.sh will be told either through explicit param or environment variable which underlying AI to call.  This will allow the calling code to be agnostic to which underlying API provider is used.  It may be the case that SOME completions are OpenAI and others are from Bing, so the scheme must allow the sourcing of both an `openai.sh` and a `bing.sh` without conflict. 
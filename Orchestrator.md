An Orchestrator role is a little like the Director in a movie production.  They are responsible for interpreting source material, choosing the production staff and generally running the production from start to end.

In LTDT, the Orchestrator takes an initial prompt provided to it and sets about creating an entire production including setting, characters, etc with the goal of producing a Generative Seed; or a package containing everything necessary to hand off to a creative team to produce a game. 

The Orchestrator at this point in development takes the form of a shell script called [generate_seed_assets.sh](https://github.com/rl337/ltdt/blob/main/generate_seed_assets.sh). 

This script takes the initial user provided prompt and uses ChatGPT to fill in all context needed to produce a storyline.  The flow goes a little like this:

1. Take user provided prompt and appends that to a "main context preamble" which forces ChatGPT to create a setting and initial cast of characters; the main context.
2. Take the initial context and add a "character list preamble" which forced ChatGPT to create a concrete list of characters, with personal characteristics such as name, age, their part in the story, etc.
3. For each character in the character list, append the Main Context with the entry from the Character List to produce individual Character Contexts.  This is a detailed description of the character, their life before the story takes place and what they do in the story. 
4. For each Character Context create a detailed physical description including any important possessions the character may have on them as well as clothing preferences.  This is called the Character Detail
5. Produce portrait images of the characters. 
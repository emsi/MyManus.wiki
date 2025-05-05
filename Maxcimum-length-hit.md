When you hit the hard limit of tokens for a given conversation:
![image](https://github.com/user-attachments/assets/94e66c9a-4bf5-4b62-82e1-c51c7d8171a9)

Your only option is to **cleverly** start a new conversation.

Use the original prompt with something like this: "_You are in the middle of this..._ (put your original prompt here, you may need to modify it slightly or chop down to mage grammatical sens). _Look for artifact files in the folders ... to understand where in the process you are and resume/continue from where you've left off_".

You may be more creative of course. The idea is that model will read the TODO files it crated as well as other artifacts it made during previous run and understand the current situation and the context and resume the operation from this point.

It always worked for me but your mileage may vary. Especially if there's a lot of content and you already resumed the conversation in the past.

Sometimes you may even want to do something like this on purpose to steer the process in specific direction.
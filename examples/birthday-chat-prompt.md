# Example: the question round on a chat prompt

A real reply from PromptSharper. By default it asks before rewriting: the fewest questions that would change the result, each with a default, plus an "Also missing" line for the rest.

## The draft

> make this better: 'give me some ideas for my sister's 30th birthday party'

## PromptSharper's reply

The draft doesn't say anything about your sister, so as written it will get a generic list of party ideas that would fit anyone. Three questions will fix that:

**1. What kind of ideas do you want?**
- (a) Themes or concepts for the party
- (b) Activities and entertainment for the day
- (c) A full plan: venue, food, decorations and a rough schedule

*Otherwise I'll assume (a) themes, each with a couple of matching activities.*

**2. What is she like, and what vibe fits her?** Give a few words on her interests, then pick one:
- (a) A low-key dinner or gathering with close friends
- (b) A big, lively party
- (c) An experience, like a weekend trip, a class or a group outing

*Otherwise I'll assume (b) with around 15–20 guests, and I'll leave a slot in the prompt for her interests.*

**3. What are the budget and the setting?** A rough total or per-person figure, and whether it's at home, at a rented venue or out somewhere (plus the city, if it matters).

*Otherwise I'll assume a moderate budget and a party at home.*

Also missing: whether it's a surprise (I'll assume it isn't), and the output format (I'll ask for 5–7 ideas, each a short paragraph saying why it suits her and roughly what it costs).

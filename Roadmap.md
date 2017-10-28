# Roadmap

Here summarization of way how I plan to move forward with this bot.

## Planned things
* [ ] First of all, I think theres shoud two parts of the system - bot framework and bot itselft. The bot framework should allow create bots faster. In order to optimize for that, probably good idea is to create couple of difffernet bots, and share framework.
* [ ] Separate low-level management functions from bot policy. I think any complicated operations should be able to be suspended, so policy could intervene and stop execution policy for some time. For example when attack happens.
* [ ] Provide management framework for high-level operation from chat. It is good to make high-level functions operate by execution of middle-level operations which could be invoked from command line. For example add task for creation of attack team.
* [ ] Create list of reasonable operation which I want bot to be able to make. When create actions there should be planned how they would be invoked from command line.
### Request To Chat GPT

`native RequestToGPT(const prompt[], playerid)`
> ### Parameters:
> * **prompt** is the input prompt from the player.
> * **playerid** is the playerid of who is requesting GPT.**
> ### Return Value:
> * returns 0 on success.
> * returns 1 on fail if prompt is empty.

### Set API Key

`native SetAPIKey(const apiKey[])`
> ### Parameters:
> * **apiKey** is the personal API KEY for accessing GPT API.
> ### Return Value:
> * returns 0 on success.
> * returns 1 on fail if apiKey is empty.

### Get Data from an existing Shared Memory Segment

`native SetSystemPrompt(const systemPrompt[])`
> ### Parameters:
> * **systemPrompt** is the system prompt used for contextualize Chat GPT to your purpose.
> ### Return Value:
> * returns 0 on success.
> * returns 1 on fail if system prompt is empty.
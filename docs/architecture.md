# Conversation flow

[Back to the showcase](../README.md)

![Conceptual message flow](../assets/flow.png)

## Two kinds of context

**Recent turns** explain what a short question refers to. In the photo walk example, the destination and the one-hour limit belong to the current conversation.

**Saved details** can carry a preference into a later conversation when memory is enabled. For example, someone might prefer quiet streets. Saving that preference is a separate decision from remembering the last question.

## From message to reply

1. The Flutter client collects the message and the recent turns needed to interpret it.
2. The app checks the memory preference before selecting relevant saved details. Corrections and removals matter when selecting context.
3. The app requests a reply through a server-side service. The mobile UI handles the waiting state.
4. The conversation shows the answer or offers a path to recover if the request fails.

## The trade-off

Too little context forces the user to repeat themselves. Too much history can bring back outdated details and increase request size. I kept the recent conversation bounded and treated saved preferences separately.

This diagram describes the user-facing flow. It omits deployment details, private instructions and internal data structures.

[Engineering decisions](engineering.md)

![Luvr — Conversational AI in Flutter by Hanzla Waheed](assets/cover.png)

# How Luvr follows a conversation

“What if I only have an hour?” makes sense if you know the person is planning a photo walk in Lahore. In Luvr, I worked on how the app keeps that context, chooses what to remember and lets the user change their mind.

**Hanzla Waheed** · Mobile engineering · Flutter, Dart, Firebase Cloud Functions

[Conversation flow](docs/architecture.md) · [Engineering decisions](docs/engineering.md) · [Portfolio](https://mhanzla80.github.io/) · [LinkedIn](https://www.linkedin.com/in/mhanzla80/)

## A photo walk in Lahore

The first question establishes a place and an activity. The second adds a time limit. By the third turn, “What time should I go?” refers to the same walk. The suggested time fits the goal of taking photos.

<p align="center"><img src="assets/light.png" alt="Light theme with a sample Lahore photo walk conversation" width="43%"> &nbsp; <img src="assets/dark.png" alt="Dark theme with a reply to a specific message in progress" width="43%"></p>

*Flutter UI with sample messages. The dark screen shows a reply in progress. Both views use the same conversation to make the interaction easy to compare.*

## My engineering work

**Conversation context.** I limited the amount of recent chat sent with a request. This keeps short follow-ups useful without sending the entire conversation each time.

**Memory controls.** I worked on how Luvr selects relevant saved details and handles corrections. A user can turn memory off or remove a detail. A deleted fact should stay deleted when the app reads older messages.

**Reply quality.** I worked on repeated responses and on handling empty replies and network errors. The chat needs a clear way to recover when a request fails.

## How a reply comes together

![Conceptual flow from Flutter through context selection to the AI service and back](assets/flow.png)

[Read the architecture notes](docs/architecture.md) · [Explore three test scenarios](docs/engineering.md)

---

**Source availability** · This case study contains sample screens and engineering notes. Luvr’s application code and backend remain private. [Usage notice](NOTICE.md)

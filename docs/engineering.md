# Engineering decisions and test scenarios

[Back to the showcase](../README.md)

These examples describe expected behavior using fictional inputs. They are review scenarios, not a live model evaluation.

## 01 · A short follow-up

**Try it.** Plan a photo walk near Delhi Gate, then ask “What if I only have an hour?”

**Expected behavior.** The answer should narrow the route, keep the location and avoid asking which city the user means.

**Why it matters.** This tests whether recent conversation turns supply enough context on their own.

## 02 · A corrected preference

**Try it.** Save a preference for morning walks. Change it to evening walks, then remove it. Reopen the conversation.

**Expected behavior.** The correction takes priority while it is saved. After removal, the previous preference should not reappear as a saved fact.

**Why it matters.** A correction and a deletion have different meanings. Both need to survive a new session.

## 03 · An interrupted reply

**Try it.** Interrupt a request and retry after connectivity returns.

**Expected behavior.** The loading indicator should clear, the message should remain visible and a retry should avoid duplicate replies.

**Why it matters.** A slow connection should not leave someone guessing whether to send the same message again.

[Conversation flow](architecture.md)

# One brain, separate graphs

[Product design](DESIGN.md) · [Project overview](README.md)

**Architecture proposal for discussion.** One brain could contain several graphs with different privacy and access rules. A graph connects things people care about, such as a saved place, a trip, a vote and a reservation. A board is how people organize what they see. The same cabin can appear in two boards without creating two reservations.

The open design choice is who owns the brain and how far its connections can reach. The diagrams show logical boundaries. They leave the database and hosting choices open.

## A concrete example

Two people have chosen a cabin. One has a private appointment on Tuesday. Both have agreed to share times when they can meet. The app can offer Wednesday at 7 pm to book together without disclosing either calendar's event titles, locations or attendees.

```mermaid
flowchart TD
    A["Partner A · private graph"] -->|Approved free times| S["Shared planning graph"]
    B["Partner B · private graph"] -->|Approved free times| S
    C["Shared board · cabin and trip dates"] --> S
    S --> D["Suggest Wednesday at 7 pm to book"]
    D --> E["Partners agree on a time"]
    E --> F["Booking session scheduled"]
    F --> G["Open the chosen listing"]
    G --> H{"Booking confirmed?"}
    H -->|Yes| I["Record reservation"]
    H -->|No| J["Keep booking open"]
```

A simpler first test could let each partner mark available slots manually. It exercises the same decision without needing calendar access.

## Three ways to organize the graphs

| Option | Where information lives | What happens when a friend group joins? | Main trade-off |
| --- | --- | --- | --- |
| **One brain per relationship** | A couple's brain contains separate private graphs and a shared planning graph. | A friend group gets its own brain. | Clear separation. Reusing a personal preference across groups takes an explicit copy or link. |
| **One personal brain per user** | Each person owns their private graph and contributes approved information to shared relationship graphs. | A person can share the same preference with a new group on purpose. | Personal information travels well. The app must track which groups received each contribution and handle revocation. |
| **One application-wide brain** | A common graph system holds separate personal, relationship and planning graphs. Each connection has an audience. | Another group adds a new set of access rules to the same system. | Easier to connect related records. An incorrect cross-group query could expose another group's information. |

### Where the choice matters

Suppose a partner saves a hotel as a private birthday surprise. Later, a friend group starts a trip to the same city. In all three designs, the surprise should stay out of group search, suggestions and notifications. Even a message like “someone already saved this hotel” could spoil it.

The following safeguards are proposed for every option.

- **Separate viewing from use.** Sharing a free slot for one trip does not authorize the app to reuse it for another group.
- **Filter before making suggestions.** Give the planner only the records and connections permitted for that audience. Check the audience again before sending a reminder.
- **Make memory correctable.** Show why an idea surfaced. Let people correct a preference, remove a shared contribution or disconnect a calendar. Recheck queued suggestions after a permission change.
- **Keep commitments explicit.** A heart expresses interest. A vote records a choice. A calendar event records a meeting. Only confirmation from a person or booking provider marks a stay as booked.

## What to borrow from Brain Starter

[Brain Starter](https://github.com/Danservfinn/brain-starter) keeps original notes and [generates a graph](https://github.com/Danservfinn/brain-starter/blob/main/src/llm_brain_kit/cli.py#L464-L510) from links, headings and tags. Its [agent workflow](https://github.com/Danservfinn/brain-starter/blob/main/src/llm_brain_kit/skills/brain-agent-loop/SKILL.md) identifies unfinished work and verifies the result.

For this app, keep the original listing, each partner's choices and the confirmed outcome as records. Use the graph to find connections across boards. Track the next unfinished action separately so rebuilding the graph cannot create duplicate invitations or lose a booking.

Brain Starter's [privacy exclusions](https://github.com/Danservfinn/brain-starter/blob/main/docs/PRIVACY.md) control what enters its index. The app still needs to check what each person can read, change and use in suggestions.

## Questions for review

1. If a person leaves a shared space, which decisions and existing reservations should each person retain?
2. Should sharing a preference create a snapshot for that trip or a live link that follows future changes?
3. Which connection across boards would earn the extra complexity of a graph? Try matching a saved restaurant to a trip by location and date, then compare that with a simple list of nearby places.

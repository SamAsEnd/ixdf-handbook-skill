# Engineering philosophy

The values behind these conventions — the *why* the concrete rules in the other
reference files serve. Use this as the lens when writing or reviewing code.

> Adapted from the IxDF "Zen Code" (handbook.ixdf.org).

## Writing code

- Care about long-term quality: maintain, improve, and grow features rather than bolting on. Don't compromise quality for short-term speed.
- Improve in an action-based way: first do it, then do it right, then do it *better*.
- Follow the boy-scout rule: always leave the code cleaner than you found it.
- Apply the broken-windows theory: fix anything broken as soon as you see it.
- Write code clear enough that no one needs a separate document to understand it.
- Let automated tests act as the missing documentation of production code.
- Finish what you start; don't stop at "works on my machine."
- Treat constant learning and refactoring as fundamental to clean code.

## Reviewing code

- Review frequently and keep reviews constructive — the goal is shared learning, not gatekeeping.
- Communicate with care: *how* you say something matters as much as *what* you say.
- Welcome critique; treat mistakes as material to learn from.
- Surface potential problems as early as possible so others can adjust.

## Product & architecture

- The codebase exists to serve the product and its users.
- Hold the codebase to high standards — only a solid codebase is good enough.
- Reshape the architecture as user needs change; solid architecture keeps changing requirements from turning into spaghetti.

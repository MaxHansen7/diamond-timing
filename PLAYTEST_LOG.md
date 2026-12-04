# Diamond Timing – Playtest & Fix Log

## Playtesters
- Donavon
- Zach

## Initial Feedback
Both testers enjoyed the game but thought it was too easy.

## One-Shot V1 Evaluation
The original AI-generated game included working gameplay,
scoring, strikes, and a baseball field. However, the
difficulty needed improvement.

## Fix Cycle 1 – Difficulty
Problem: Both testers thought hitting was too easy.
Before: 250-millisecond hitting window.
Change: Reduced the hitting window to 180 milliseconds.
After: The game felt slightly harder during my retest.
Status: Passed.

## Fix Cycle 2 – Visual Feedback
Problem: Successful hits lacked noticeable visual effects.
Before: Only a HIT message appeared.
Change: Added a green field animation. The first animation
was difficult to see, so I increased its visibility and
duration to 0.7 seconds.
After: Added a more noticeable visual effect and a
reduced-motion accessibility setting.
Status: Completed.

## Fix Cycle 3 – Replayability
Problem: Players could not track their personal best.
Before: Only the final score was displayed.
Change: Added a persistent high score using localStorage.
After: Players can track their best score across games.
Status: Completed after retesting.

## Conclusion
The game became more challenging, provided better visual
feedback, and encouraged players to improve their scores.
AI helped implement the changes while I tested the game
and made design decisions based on feedback.

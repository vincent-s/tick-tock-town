# Tick Tock Town

A game built for an 8-year-old to learn to tell the time on an analogue clock, one step at a time.

**Play it live: https://vincent-s.github.io/tick-tock-town/**

Or open `index.html` directly in a browser. It's a single self-contained file.

![Tick Tock Town home screen, showing the nine levels with a mini clock on each](screenshot.png)

## How it teaches

The nine levels follow the order schools teach analogue time, each building on the last:

1. O'clock
2. Half past
3. Quarter past and quarter to
4. Minutes past (in fives)
5. Minutes to (in fives)
6. Any five minutes
7. To the exact minute
8. Time puzzles: what time will it be in 25 minutes?
9. a.m. and p.m.: is breakfast at 7:30 a.m. or p.m., and what happens when the clock passes 12 midday?

Every level starts with a short tip and a clock to play with, then 10 questions of three kinds:

- **Read the clock**: pick the right time, in words ("quarter to four") or digital (3:45)
- **Set the clock**: drag the hands to show a time. The short hand moves with the long hand, like a real clock.
- **Match**: find the digital time that matches the words, or the other way round

The wrong answers are the mistakes children really make, such as reading the hour too early, reading the long hand on the 9 as "9 minutes", or mixing up "past" and "to". Choosing one shows the tip that fixes it.

## Features

- A voice reads each question, the answer your child taps, and the tips, with "Hear again" to replay. It picks an Australian female voice when the device has one (Microsoft Edge has the best free ones).
- A helper that shows minute numbers around the outside and shades the "past" and "to" halves of the clock (on for levels 3 to 6, can be switched off)
- Missed questions come back at the end of the level, with 1 to 3 stars per level
- 60-second challenge for speed, unlocked after level 3
- Practice clock to explore freely, in five-minute or one-minute steps
- Grown-up settings: unlock all levels, sound effects, voice on or off, choice of voice and speed, reset progress
- Works on phones and tablets and respects reduced-motion settings

## Tech

Single self-contained `index.html` with no build step and no dependencies. Speech uses the browser's built-in voices, and progress is saved in that browser only.

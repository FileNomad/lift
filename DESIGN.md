# Lift: Design

## 1. Purpose and Principle

Lift is a fullstack application which allows users to track the progress of their training in a fun and motivating way.

In lift, levels reflect accomplishment as they are a grind to achieve, but rewarding in the long run. The levelling system reflects the philosophy that long term progress is better than short term satisfaction. Users compete with themselves to be better than they were on the last workout.

Lift differs from other applications out there as it does not exploit psychology in an unhealthy way - if users don't make progress on a given day, the consequences aren't dramatic. Lift recognises that progress is non-linear, and people must be kind to themselves and their bodies if they are to remain consistent and create a healthier lifestyle.

## 2. v1 features:
- Logging lifts (exercise, weight, reps)
- Daily check-ins, notifications and rest day options
- Streaks
- Notes/reflections
- XP and levelling system
- Motivating reminders if the user doesn't hit their goals on a training day

## 3. XP Rules:
- Flat XP for checking in, scaled by a streak multiplier that caps at around 14 days
- Lift XP: small for regressing, medium for maintaining, a bonus for a PR
- A small amount for writing a note, capped at once per day

## 4. Streak Rules:
- A rest day pauses the streak, up to N times per week
- A missed day resets the streak (maybe just pushes the streak back by one to keep motivation)

## 5. Levels
- A levelling curve. Early levels quick, later ones slower
- Levels 0 to 10 are "beginner" with graduation summary at level 10.
- A "wrapped" style summary for each level after level 10 so the user can view their trends

## 6. Key decisions and why
- No body or person data: you compete only with yourself, not population benchmarks
- Store raw events and calculate XP from them, making summaries and future features easier
- Server calculates XP and enforces the rules, for data integrity
- Backend in Node/Express for v1, possible rewrite using Spring Boot in the future

## 7. Open Questions
- How to measure progress
- XP per set, per exercise or per session?
- What counts as 'today' (timezones, late-night sessions)
- First log of an exercise, should that be a baseline?
- Rest day cap number
- When the level summary appears
- What extends a streak (is it logging in, writing a note, logging a lift etc)

## 8. Later ideas
- Strength and hypertrophy XP bars
- Goals and rep ranges
- Unlocks
- Steps and cardio
- Social features and friend leaderboards
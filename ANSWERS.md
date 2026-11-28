# React Quiz Arena: Answers

Name:
GitHub username:

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, it appears twice
P2: B, there is no 404 code status
P3: A, because the mispelled action type does not match any case 
P4: A, wrong answer so red is my answer green is correct faded answers are also wrong, score remains zero
P5: A, no errors
P6: B, The status becomes finished, App stops showing timer, and React runs the effect's cleanup.
P7: B, React Strict Mode runs effects twice
P8: B, Custom hooks share logic, not state
P9: A, because useMemo only re-runs when the leaderboard dependency changes, so typing in the name input re-renders the component without re-sorting
P10: B, because Header was moved outside SettingsContext.Provider, so useContext returns the default value null, causing a crash when trying to read difficulty

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1: The page went blank with a "Too many re-renders" error because onClick={giveBonus()} called the function during render instead of passing a reference (onClick={giveBonus}`).
Bug 2: The input lost focus after each letter because NameField was defined inside PlayerCard and remounted on every render, so I moved the input directly into PlayerCard's JSX.
Bug 3: Clicking Bonus only added 1 XP because setXp(xp + 1) batched the same old xp value five times, which I fixed using setXp((prev) => prev + 1).
Bug 4: Badges appeared late because badges.push(...) mutated state directly without triggering a re-render, so I replaced it with a new array using setBadges([...badges, 'Badge ' + (badges.length + 1)])
Bug 5:  lone 0 appeared below the buttons because 0 && ... renders 0 in React, which I fixed by changing the condition to {badges.length > 0 && (.


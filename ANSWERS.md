# React Quiz Arena: Answers

Name: Jethro Salindato

GitHub username: Harukino1

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, to be honest this was just a randomly picked answer so I can't really explain why I choose this. Actually: When the page is reloaded it showed 2 json file in the network tab.

P2: B, because of the spelling mistake it can't load/fetch the actual "questions.json" and also its in the code if there's an error. Actually: The correct answer is B, after reloading it, the page showed a "Could not load the questions".

P3: C, because of the spelling mistake, and if we trace it in the code especially in the "quizReducer.js" there are 3 cases and since "strat" isn't one of the cases it will throw an unknown error hence it is an Uknown Action. Actually: The answer is really C, and because it goes blank and throws an error because it loaded to an unknown action as supposedly the "Questions.jsx". And you can see it in the "App.jsx" in the return Header, the page is ready and when it dispatched it didn't count as "active" because it is a unknown action.

P4: A, because tracing it back in the "Questions.jsx" the choosen answer that is wrong turns red and the correct one turn teal/green? and other options fade or the opacity gets lowered. Actually: The answer is A and the explantion is the same.

P5: B, because the second "nextRef.current.focus()" is redundant and since there's already a value that is hold on the first focus, and the second one doesn't have any value then it throws an null because the second focus is not focused or simply because the focused button is "null" as stated in the "Question.jsx". Actually: The answer is B, but one thing I noticed in the DevTools it says that I didn't state in my explanation of the answers is "Cannot read properties of null" so that is why it will throw an error.

P6: B, because if we trace it in the "Timer, FinishScreen, App.jsx" the timer has the clearInterval but the quizReducer doesn't have one and why it stops itself because it is in the "App.jsx" the line "timesup" and we can also see that it is under the FinishScreen, that is also why it cleans itself up. Actually: My explanations for the answer is still the same and in my opinion as I can't really say the B is "real" correct answer but B is the correct answer.

P7: B, because it doesn't have any return clearinterval or just skips it and make a 2 rounds of 1000 miliseconds which is equals to 2 seconds. Actually: The correct answer is B because each tick takes away 2 seconds.

P8: B, because each useLocalStorage runs its own useState, so each of the components call its own state whenever adding a score. Acutally: The answer is B and the explanation is the same.

P9: C, because when you type the word "Ana" and it has 3 letters and each typed letter re-renders the leaderboard and the Strict Mode renders it twice so that is its 6. Actually: The answer is C because of the strict mode it re-renders it twice so basically 3 x 2 = 6.

P10: B, because if the "SettingsContext.js" uses the code "createContext(null)" then "Header.jsx" will be be out of bounds from its provider and the context returns null. Actually: The answer is B and yes the page turned blank because it cannot read the difficulty and it shows a blank because there is no difficulty choosen then it cannot show a questions.

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:  I saw: A blank page with a console error in the DevTools.
        Why: There was a parenthesis on the code making the code run, it rendered again and again.
        Fix: Removed the parenthesis.

Bug 2:  I saw: When typing in the input field it causes a cursor jump making it unavailable to input text normally.
        Why: Because of the hierarchy of the functions it caused an error, and also the code run from top to bottom.
        Fix: Moved the function at the top of the function "PlayerCard" and then passed "name, setName" as props.

Bug 3:  I saw: Clicking the +5 XP button doesn't add 5 but instead 1.
        Why: We can see it in the code and especially inside the loop the xp stayed locked to current render snapshot value.
        Fix: We will pass an updater function to the setXp function instead of passing the current value of xp.

Bug 4:  I saw: Clicking the "Earn a badge" button did not update the screen until another action triggered a re-render.
        Why: The "badges.push(...)" mutated the existing array in place. Because "setBadges(badges)" received the exact same array reference, React assumed nothing changed and skipped re-rendering.
        Fix: By creating a brand-new array copy with the spread operator "(setBadges([...badges, 'Badge ' + (badges.length + 1)]))" so now react can now detect a new reference and re-renders it immediately. Also remove the "badges.push(...)" and "setBadges(badges)" lines.

Bug 5:  I saw: There's a random "0" showing up in the PlayerCard when the player has no badges.
        Why: Because when badges is empty, badges.length evaluates to "0". JavaScript's "&&" operator short-circuits and returns 0, which JSX renders as visible text.
        Fix: Added a check for "badges.length > 0" so that the <ul> is only rendered when there are badges to show.
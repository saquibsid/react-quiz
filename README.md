# React Quiz App (about the project)

In this application, we developed one small quiz, basically to understand the concept of useReducer hook and also used json-server to consume the fake api, all questions are coming from questions.json

1. each time one question will display with 4 options
2. you need to select one option if it is correct then color will be change as blue background, and you will get score 10 points.
3. and then next button will display to go to for next question.
4. in the end when you are on last question then after choosing that , you will see a finish button.
5. after clicking on finish button , you will see how much score you did on the basis of correct and wrong answers.
6. and also we have one timer in which we configured 30 seconds for each question , once timer completed then quiz will automatically finished.

## how you will run this app

1. run npm install
2. run npm start (http://localhost:3000)
3. npm run server (to make json server running) (http://localhost:8000/questions)

Note: if anything is running on the above ports so you can explicitly mention to run on different port like: npm start --PORT={portNumber}

## Concept Covered:

1. I implemented useReducer hook in this how we can define reducer function and handle different type of actions there.

2. when we have complex state or states related to each other we should use useReducer hook.

3. also developer timer using setInterval in useEffect hook and how cleanup function matter in this case , suppose if you did not provide clean up method then in that case you interval always running in background.

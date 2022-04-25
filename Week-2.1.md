# Real Time Web 
## Online Chatroom
In week 1 heb ik met behulp van een voorbeeld een Online chatroom gemaakt.
Hierbij kunnen mensen van overal real time met elkaar chatten.
## Hangman
Het idee is dat gebruikers van de chatroom kunnen meedoen aan een galgje spelletje. Voor het spel heb ik als voorbeeld [deze code](https://codepen.io/eviedescendants/pen/jObgaZa) gebruikt en een beetje aangepast zodat die samenwerkt met socket.io.
* Het spel bestaat uit de volgende stappen:
1. Hangman itself is written with a svg file (afbeelding 1)
1. Pick random a word out of the array of words 
1. Show how long the word is with '_ _ _ _ _ _'
1. Show in the online chat what guesses were made
1. Wrong guess = show piece of hangman
1. Good guess = show letter at the '_ _ a _ _'
1. Total wrong guesses = 6. If lives reaches zero show 'GAME OVER'
1. If answer is correct show 'CONGRATS'

## Deel van de code
![2022-04-25 (1)](https://user-images.githubusercontent.com/97689634/165068227-62c0aa6e-a946-4a43-a199-68640098f18a.png)
## Bouwen van het project
### Hangman
Hangman is uitgewerkt in een svg file. Deze staat in index.js. De hangman-svg bestaat uit een hoofd, bovenlijf, linker arm/been en rechter arm/been. In totaal heeft de chatroom 6 levens om het woord te raden. 
``` 
{
// SVG FILE HANGMAN
var parts = ["head", "torso", "arm-l", "arm-r", "leg-l", "leg-r"];
// WORD ARRAY
var words = ["test", "cheese", "dog"];
console.log(words);
// SHOW the 'words'
    window.alert(words);
}
```
![2022-04-25 (16)](https://user-images.githubusercontent.com/97689634/165079204-0553bd86-d4c6-4305-abcc-290e32b3e746.png)
### Pick a random word out of the array of words
Voor dit schrijven we het volgende: 
```
{
var selectedWord = words[Math.floor(Math.random() * words.length)];
console.log(selectedWord);
}
```
![2022-04-25 (22)](https://user-images.githubusercontent.com/97689634/165083436-8ee5c513-4941-4067-b2a7-901a257d73b3.png)
### Het aantal letters met '_ _ _ _'
Voor het galgje spel een '_ _ _ _' zetten dat gaat weergeven hoeveel letters er zijn van het gekozen woord.
```
{
// Nu wordt er door het woord (selectedWord.length) geloopt. Voor elk letter van het woord zet het een ' _ '
for (var i = 0; i < selectedWord.length; i++) {
  letters[i] = "_";
  console.log(letters[i]);
}
```
![2022-04-25 (27)](https://user-images.githubusercontent.com/97689634/165088968-cd74865c-a541-4488-9263-cea2925a78cb.png)

## Bronnen
[window.alert -methode](https://sebhastian.com/display-javascript-variable-html/)
[.length](https://www.w3schools.com/jsref/jsref_length_string.asp)







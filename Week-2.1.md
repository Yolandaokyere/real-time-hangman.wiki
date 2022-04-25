# Real Time Web 
## Online Chatroom
In week 1 heb ik met behulp van een voorbeeld een Online chatroom gemaakt.
Hierbij kunnen mensen van overal real time met elkaar chatten.
## Hangman
Het idee is dat gebruikers van de chatroom kunnen meedoen aan een galgje spelletje. Voor het spel heb ik als voorbeeld [deze code](https://codepen.io/eviedescendants/pen/jObgaZa) gebruikt en een beetje aangepast zodat die samenwerkt met socket.io.
* Het spel bestaat uit de volgende stappen:
1. Hangman itself is written with a svg file (afbeelding 1)
1. Pick random a word out of the array of words (afbeelding 2)
1. Show how long the word is with '_ _ _ _ _ _'
1. Show in the online chat what guesses were made
1. Wrong guess = show piece of hangman
1. Good guess = show letter at the '_ _ a _ _'
1. Total wrong guesses = 6. If lives reaches zero show 'GAME OVER'
1. If answer is correct show 'CONGRATS'

## Deel van de code
![2022-04-25 (1)](https://user-images.githubusercontent.com/97689634/165068227-62c0aa6e-a946-4a43-a199-68640098f18a.png)
![2022-04-25 (3)](https://user-images.githubusercontent.com/97689634/165068358-f4121dc0-1243-4e32-a310-716d8cf06935.png)

## Bouwen van de code
![2022-04-25 (4)](https://user-images.githubusercontent.com/97689634/165075186-cc473f65-024a-447f-b991-cdd19dbe65d4.png)
![2022-04-25 (11)](https://user-images.githubusercontent.com/97689634/165077357-8b7f5049-cccb-4865-8d5c-c6066cd1d83b.png)





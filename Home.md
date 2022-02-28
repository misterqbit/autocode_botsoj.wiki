Welcome to the autocode_botsoj wiki!

sojdle

algorithm


n* ormalize input
* build 1st text line with input put in emojis

* read gsheet E:H
* gamenbr ++
* intentnbr ++
* if input is 'new' Then update gsheet E:H with new gamenbr and sojid, reset intentnbr
* Else Then update gsheet E:H with new intentnbr

* read gsheet A:C to get word to be guessed
* build the answer
* update gsheet A:C with playedNbr
* if 'win' Then
*            update gsheet E:H with new gamenbr and sojid, reset intentnbr
*            read gsheet A:C to get new word to be guessed




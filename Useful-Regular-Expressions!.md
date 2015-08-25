Useful RegX

`To find ends of sentences: \.\s[A-Z]`
`Same with capturing groups: (\.)\s([A-Z])`

`Replace with: \1</s><s>\2`


`Some tips:`

`1. Select the text of the transcription (so the regex is not applied to the header)`
`2. Open the find and replace dialogue (Ctrl + F) and select “Selected lines only”`
`3. Find: (\.|:|/|\?)\s`
`4. Replace with:  \1</cl>\n<cl>`
`5. Add a <cl> just after the <p> element and delete the <cl> before the paragraph clossing tag </p>`
`6. Indent and format the file so it is easier to read: Ctrl + Shift + P , or “Format and indent” bottom in the oXygen tool bar.`

`(heb: I've been tagging the “ending” speech milestone before any punctuation mark (if there is one closing it) and that way I get the identification of the clauses correctly. However, this means that when I have a question mark, I tag it: `
`mas por qué lo preguntáis<milestone unit="said" ana="end"/>?`
`So after the regex I get: `
`<cl>mas por qué lo  preguntáis<milestone unit="said" ana="end"/>?</cl>`

`<cl[>]`
`<cl xml:id="M21_c/1">`

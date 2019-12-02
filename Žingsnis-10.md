Šiame žingsnyje komponente **AddFeedbackForm** sukonstruosime vartotojo vertinimo įvedimo formos laukus.

## 10.01 AddFeedbackForm įvedimo laukai

Iš Material UI importuokime šiuos komponentus: [IconButton](https://material-ui.com/api/icon-button/), ThumbUpIcon, ThumbDownIcon, [TextField](https://material-ui.com/api/text-field/), [Button](https://material-ui.com/api/button/) ir pridėkime į render.

Pridėjus minimalų išvardintų komponentų kodą **AddFeedbackForm.js** komponentas atrodo taip:

> failas: `src/components/AddFeedbackForm.js`
```diff
import React from 'react';
import Dialog from '@material-ui/core/Dialog';
import DialogActions from '@material-ui/core/DialogActions';
import DialogContent from '@material-ui/core/DialogContent';
import DialogTitle from '@material-ui/core/DialogTitle';
+import IconButton from '@material-ui/core/IconButton';
+import ThumbUpIcon from '@material-ui/icons/ThumbUp';
+import ThumbDownIcon from '@material-ui/icons/ThumbDown';
+import TextField from '@material-ui/core/TextField';
+import Button from '@material-ui/core/Button';

export default function AddFeedbackForm({ onCancel, onSubmit }) {
  return (
    <Dialog
      open
      onClose={onCancel}
      aria-labelledby="form-dialog-title"
      maxWidth="sm"
      fullWidth={true}
    >
      <DialogTitle id="form-dialog-title">Add Feedback</DialogTitle>
      <DialogContent>
        <div>
-         *** Vertinimo forma ***
+         <IconButton color={undefined} aria-label="Like">
+           <ThumbUpIcon />
+         </IconButton>
+         <IconButton color={undefined} aria-label="Dislike">
+           <ThumbDownIcon />
+         </IconButton>
        </div>
+       <TextField
+         label="Name"
+         fullWidth
+         margin="normal"
+       />
+       <TextField
+         label="Your comments"
+         placeholder="Can add multiline text here"
+         multiline
+         fullWidth
+         margin="normal"
+         helperText="comments are optional"
+       />
      </DialogContent>
      <DialogActions>
-       *** Valdymo mygtukai ***
+       <Button color="default">
+         Cancel
+       </Button>
+       <Button color="primary" variant="contained">
+         Submit
+       </Button>
      </DialogActions>
    </Dialog>
  );
}
```

## 10.02 vertinimo įvesties atvaizdavimas

Panaudokime `useState` deklaraciją, kuri leistų keisti `score` būsenos kintamojo reikšmes.

> failas: `src/components/AddFeedbackForm.js`
```diff
-import React from 'react';
+import React, { useState } from 'react';
```

Tada parašykime komponento logikos kintamuosius bei funkcijas, kurios padėtų realizuoti UI pasikeitimus.

> failas: `src/components/AddFeedbackForm.js`
```diff
-export default function AddFeedbackForm({ onCancel, onSubmit }) {
+export default function AddFeedbackForm({ onCancel, onSubmit, initialValues = {} }) {
  
+ const [score, setScore] = useState(initialValues.score);

+ function handleLikeClick() {
+   setScore(1);
+ }

+ function handleDislikeClick() {
+   setScore(-1);
+ }

+ const likeClicked = score && score > 0;
+ const dislikeClicked = score && score < 0;

  return (
    // ...
  );
}
```

Tada render dalyje 
> failas: `src/components/AddFeedbackForm.js`
```diff
// ...
return (
  // ...
   <DialogContent>
     <div>
-      <IconButton color={undefined} aria-label="Like">
+      <IconButton 
+        aria-label="Like" 
+        color={likeClicked ? "primary" : undefined}
+        onClick={handleLikeClick}
+      >
         <ThumbUpIcon />
       </IconButton>
-      <IconButton color={undefined} aria-label="Dislike">
+      <IconButton 
+        aria-label="Dislike" 
+        color={dislikeClicked ? "primary" : undefined}
+        onClick={handleDislikeClick}
+      >
         <ThumbDownIcon />
       </IconButton>
     </div>
     <TextField    
   // ...
);
```

Iš naujo atidarę modalą pamatysite, kad pasirinkus atitinkamą vertinimą jis nusispalvina "primary" spalva.

## 10.03 tekstų įvesties atvaizdavimas

Tuo pačiu principu turime realizuoti ir tekstinės informacijos - _vardo_ (`name`), _komentaro_ (`text`) įvedimą.

Sukurkime papildomas deklaracijas naudodami `useState`, kuri leistų keisti papildomus komponento būsenos kintamuosius. Ir keletą pagalbinių funkcijų.

> failas: `src/AddFeedbackForm.js`
```diff
export default function AddFeedbackForm({ onCancel, onSubmit, initialValues = {} }) {
  
  const [score, setScore] = useState(initialValues.score);
+ const [name, setName] = useState(initialValues.name || '');
+ const [text, setText] = useState(initialValues.text || '');

  function handleLikeClick() {
    setScore(1);
  }

  function handleDislikeClick() {
    setScore(-1);
  }

+ function onNameChange(event) {
+   setName(event.target.value);
+ }

+ function onTextChange(event) {
+   setText(event.target.value);
+ }

  // ...

  return (
  // ...
  );
}
```

Tada render dalyje galime susieti funkcijas su reikšmėmis.

> failas: `src/AddFeedbackForm.js`
```diff
// ...
  <TextField
    label="Name"
    fullWidth
    margin="normal"
+   value={name}
+   onChange={onNameChange}
  />
  <TextField
    label="Your comments"
    placeholder="Can add multiline text here"
    multiline
    fullWidth
    margin="normal"
    helperText="comments are optional"
+   value={text}
+   onChange={onTextChange}
  />
// ...
```

Po šio pakeitimo, komponentas **AddFeedbackForm** savo būsenos kintamuosiuose saugoja vartotojo įvestas reikšmes, tačiau jų niekur neperduoda. Tai sekantis žingsnis.

## Svarbūs momentai
* Accessibility - formos valdymas klaviatūra
* [React hooks](https://reactjs.org/docs/hooks-intro.html)
* Functional component
* Events: onClick, onChange. [Event handlers in functional components](https://www.robinwieruch.de/react-function-component)

---
[SEKANTIS ŽINGSNIS &rarr;](https://github.com/saulyz/event-voter-workshop/wiki/%C5%BDingsnis-11)
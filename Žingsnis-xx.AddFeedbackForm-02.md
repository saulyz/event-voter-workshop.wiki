Šiame žingsnyje realizuosime vartotojo duomenų įvedimą AddFeedbackForm viduje, surinktus duomenis užregistruosime programėlės duomenų saugykloje (kol kas tai `feedbackList` masyvas).

## 09.01 vertinimo įvedimas ir vaizdavimas

Tam, kad galėtume surinkti vartotojo įvedimo informaciją **AddFeedbackForm** komponente turime susikurti ir valdyti vidinę komponento būseną. Tam naudosime [React hooks](https://reactjs.org/docs/hooks-intro.html).

**Kai vartotojo įvedimas bus baigtas ir validus, surinktus duomenis perduosime į aukštesnį komponentą.**

**AddFeedbackForm.js** pakeiskime React importą

> failas: `src/AddFeedbackForm.js`
```javascript
import React, { useEffect, useState } from 'react';
```

Sukurkime deklaraciją naudodami `useState`, kuri leistų keisti komponento būsenos kintamuosius. 

Tada komponento logikos kintamuosius bei funkcijas, kurios padėtų realizuoti UI pasikeitimus.

Pirmiausia - _vertinimo_ (`score`) reikšmei.

> failas: `src/AddFeedbackForm.js`
```javascript
export default function AddFeedbackForm({initialValues = {}}) {
  const [score, setScore] = useState(initialValues.score);

  function handleLikeClick() {
    setScore(1);
  }

  function handleDislikeClick() {
    setScore(-1);
  }

  const likeClicked = score && score >= 0;
  const dislikeClicked = score && score < 0;

  return (
    // ...
  );
}
```

Turėdami šias priemones (funkcijas ir kintamuosius), prijunkime į render dalį:

> failas: `src/AddFeedbackForm.js`
```javascript
// ...
return (
  <div>
    <div>
      <IconButton 
        aria-label="Like" 
        color={likeClicked ? "primary" : undefined}
        onClick={handleLikeClick}
      >
        <ThumbUpIcon />
      </IconButton>
      <IconButton 
        aria-label="Dislike" 
        color={dislikeClicked ? "primary" : undefined}
        onClick={handleDislikeClick}
      >
        <ThumbDownIcon />
      </IconButton>
    </div>
    // ...
  </div>
);
```

Turėtume galėti formoje pasirinkti "Like" arba "Dislike" reikšmę.

## 09.02 tekstų įvedimas ir vaizdavimas

Tuo pačiu principu turime realizuoti ir tekstinės informacijos - _vardo_ (`name`), _komentaro_ (`text`) įvedimą.

Sukurkime papildomas deklaracijas naudodami `useState`, kuri leistų keisti papildomus komponento būsenos kintamuosius. 

> failas: `src/AddFeedbackForm.js`
```javascript
const [name, setName] = useState(initialValues.name || '');
const [text, setText] = useState(initialValues.text || '');
````

Tada render dalyje galime pridėti sąsajas: reikšmei rodyti, reikšmės pokyčio nustatymui:

> failas: `src/AddFeedbackForm.js`
```javascript
// ...
  <TextField
    label="Name"
    fullWidth
    margin="normal"
    value={name}
    onChange={e => setName(e.target.value)}
  />
  <TextField
    label="Your comments"
    placeholder="Can add multiline text here"
    multiline
    fullWidth
    margin="normal"
    helperText="comments are optional"
    value={text}
    onChange={e => setText(e.target.value)}
  />
// ...
```

## 09.03 patvirtinimas ir duomenų perdavimas

Įvedimo duomenis surinkus, reiktų juos patikrinti ir perduoti aukštesniam komponentui.

Mūsų atveju, **validacija** turėtų tikrinti ar yra įvestas vertinimas `score`. O neįvestą vardą forma turėtų pakeisti į "Anonymous".

Komponento **AddFeedbackForm** render dalyje pakeiskime prijungdami keletą naujų funkcijų:

> failas: `src/AddFeedbackForm.js`
```javascript
// ...
  <Button onClick={onCancel} color="default">
    Cancel
  </Button>
  <Button
    onClick={handleFormSubmit}
    color="primary"
    variant="contained"
    disabled={score == null}
  >
    Submit
  </Button>
// ...
```

Funkcijos `onCancel` ir `handleFormSubmit` yra callback funkcijos.

`onCancel` priimkime iš komponento parametrų. `handleFormSubmit` - susikursime patys.

**Atkreipkite dėmesį**, kad `Submit` mygtukas turi UX validaciją. Neįvedus vertinimo `score` jis yra neaktyvus. Tai išpildo validacijos reikalavimą.

Dabar turėtume sukurti ir aprašyti funkcijas, kurias ką tik panaudojome. Taip pat pridedame galimybę komponentui gauti parametrus.

> failas: `src/AddFeedbackForm.js`
```javascript
export default function AddFeedbackForm({onCancel, onAddFeedback, initialValues = {}}) {
// ...

  function handleFormSubmit() {
    const DEFAULT_NAME = 'Anonymous';
    onAddFeedback({
      score, 
      name: name || DEFAULT_NAME, 
      text});
  }
// ...
```

Paspaudus "Submit" mes įvykdome funkciją `onAddFeedback`, kurią mums perduos tėvinis komponentas. Taip išsiųsime įvestus duomenis.

Komponente **App** turime sukurti funckcijas, kurias perduodame į **AddFeedbackForm** komponentui.

Taigi, **App.js** komponente prisidėkime `useState`, kad galėtume turėti būsenos kintamąjį.

> failas: `src/App.js`
```javascript
import React, { useEffect, useState } from 'react';
```
ir 

> failas: `src/App.js`
```javascript
function App() {
  const initialFeedbackList = [
    { id: '01', name: 'Jonas', datetime: 'YYYY-MM-DD', score: 1, text: 'komentaras kaip vertina Jonas'},
    { id: '02', name: 'Aldona', datetime: 'YYYY-MM-DD', score: -1, text: 'komentaras kaip vertina Aldona'},
  ];

  const [feedbackList, setFeedbackList] = useState(initialFeedbackList);

  function addFeedback(feedbackInput) {
    const now = new Date();
    const newEntry = {
      id: Math.random(), 
      name: feedbackInput.name, 
      datetime: now.toUTCString(), 
      score: feedbackInput.score, 
      text: feedbackInput.text
    };
    setFeedbackList(prevFeedbackList => [newEntry, ...prevFeedbackList]);
  };

  function cancelFeedback() {
    console.log('feedback canceled');
  }
// ...
```

Belieka, pakeisti render dalyje susiejimą:

> failas: `src/App.js`
```javascript
<AddFeedbackForm onCancel={cancelFeedback} onAddFeedback={addFeedback}/>
```

Taigi, dabar viskas veikia. **App** komponento funkcionalumas `addFeedback` ir `cancelFeedback` perduodamas į **AddFeedbackForm** komponentą.

Matosi, kad naują vartotojo vertinimą pridėsime į masyvo pradžią.

## Svarbūs momentai
* Accessibility - formos valdymas klaviatūra
* Vartotojo įvesties validacija
* [React hooks](https://reactjs.org/docs/hooks-intro.html)
* Functional component
* Events: onClick, onChange. [Event handlers in functional components](https://www.robinwieruch.de/react-function-component)
* [Update state for array](https://www.robinwieruch.de/react-state-array-add-update-remove)
Šiame žingsnyje atliksime vartotojo įvesties validaciją ir formos duomenų perdavimą.

## 11.01 įvesties validacija ir duomenų perdavimas

Įvedimo duomenis surinkus, reiktų juos patikrinti ir perduoti aukštesniam komponentui.

**Mūsų atveju, _validacija_ turėtų tikrinti ar yra įvestas vertinimas `score`. O neįvestą vardą forma turėtų pakeisti į "Anonymous".**

Komponento **AddFeedbackForm** render dalyje pakeiskime prijungdami keletą naujų funkcijų ir logikos:

> failas: `src/components/AddFeedbackForm.js`
```diff
// ...
- <Button color="default">
+ <Button
+   onClick={onCancel}
+   color="default"
+ >
    Cancel
  </Button>
- <Button color="primary" variant="contained">
+ <Button
+   onClick={handleFormSubmit}
+   color="primary"
+   variant="contained"
+   disabled={score == null}
+ >
    Submit
  </Button>
// ...
```

Tada komponento **AddFeedbackForm** viršuje pridėkime `handleFormSubmit()` funkciją.

> failas: `src/components/AddFeedbackForm.js`
```diff
export default function AddFeedbackForm({ onCancel, onSubmit, initialValues = {} }) {
  // ...
  
  function handleDislikeClick() {
    setScore(-1);
  }

+ function handleFormSubmit() {
+   const DEFAULT_NAME = "Anonymous";
+   onSubmit({
+     score,
+     name: name || DEFAULT_NAME,
+     text
+   });
+ }
  
  const likeClicked = score && score > 0;
  const dislikeClicked = score && score < 0;

  render (
    // ...
  );
}
```

Po šio pakeitimo formos validavimas veiks, tačiau kol kas neturime aprašę `onSubmit()` funkcijos, kuri gauna perduotas reikšmes.

## 11.02 duomenų išsaugojimas

Paspaudus "Submit" mes įvykdome funkciją `onSubmit`, kurią mums perduos tėvinis komponentas. Taip išsiųsime įvestus duomenis.

Komponente **App** turime sukurti funkcijas, kurias perduodame į **AddFeedbackForm** komponentui.

Taigi, **App.js** komponente prisidėkime `useState` deklaraciją, kad galėtume turėti būsenos kintamąjį.

> failas: `src/App.js`
```diff
function App() {
- const feedbackList = [
-   { id: '01', name: 'Jonas', datetime: 'YYYY-MM-DD', score: 1, text: 'komentaras kaip vertina Jonas'},
-   { id: '02', name: 'Aldona', datetime: 'YYYY-MM-DD', score: -1, text: 'komentaras kaip vertina Aldona'},
-   { id: '02', name: 'Aldona', datetime: 'YYYY-MM-DD', score: -1, text: 'komentaras kaip vertina Aldona'},
- ];
+ const initialFeedbackList = [];
  const eventId = 'xwFMtkbumxM';

+ const [feedbackList, setFeedbackList] = useState(initialFeedbackList);
  const [feedbackFormVisible, setFeedbackFormVisible] = useState(false);

+ function addFeedback(feedbackInput) {
+   const now = new Date();
+   const newEntry = {
+     id: Math.random(), 
+     name: feedbackInput.name, 
+     datetime: now.toUTCString(), 
+     score: feedbackInput.score, 
+     text: feedbackInput.text
+   };
+   setFeedbackList(prevFeedbackList => [newEntry, ...prevFeedbackList]);
+   hideFeedbackForm();
+ };

  function hideFeedbackForm() {
    setFeedbackFormVisible(false);
  }

  function showFeedbackForm() {
    setFeedbackFormVisible(true);
  }

  return (
  // ...
  );
}
```

Tada belieka render dalyje komponentui **AddFeedbackForm** perduoti `addFeedback` funkciją į `onSubmit` property.

> failas: `src/App.js`
```diff
// ...
  <PageControls buttonAction={showFeedbackForm}/>
    {feedbackFormVisible && (
-     <AddFeedbackForm onCancel={hideFeedbackForm}/>
+     <AddFeedbackForm onCancel={hideFeedbackForm} onSubmit={addFeedback}/>
    )}
// ...
```
funkcijų iškvietimo tvarka ir perduodami duomenys:

```
handleFormSubmit() {sukūrėme objektą} -> onSubmit(objektas) -> 
-> addFeedback(objektas) {objektą pridedam į feedbacklist}
```

**Sveikiname!** Pagrindinis vertinimo funkcionalumas yra realizuotas.

Įvedus vertinimus, galite pamatyti kaip keičiasi **Dashboard** komponente vaizduojamas rezultatas.

## Svarbūs momentai
* [React hooks](https://reactjs.org/docs/hooks-intro.html)
* Callbacks
* [Update state for array variable](https://www.robinwieruch.de/react-state-array-add-update-remove)

---
[SEKANTIS ŽINGSNIS &rarr;](https://github.com/saulyz/event-voter-workshop/wiki/%C5%BDingsnis-12)
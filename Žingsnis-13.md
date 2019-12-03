Šiame žingsnyje prisijunkime prie serverio ir konkrečiam renginiui užtikrinkime vertinimo rezultatų surinkimą.

## 13.01 galimybė pakeisti renginį

Panaudokime `useEffect` hook konstrukciją, kad startuojant programėlę galėtume nuskaityti renginio info. Renginio ID (`eventId`) nuskaitysime iš programėlės URL adreso.

> failas: `src/App.js`
```diff
-import React, { useState } from 'react';
+import React, { useEffect, useState } from 'react';
// ...

+const DEFAULT_EVENT_ID = 'xwFMtkbumxM';

function App() {
  const initialFeedbackList = [];
- const eventId = 'xwFMtkbumxM';

  const [feedbackList, setFeedbackList] = useState(initialFeedbackList);
  const [feedbackFormVisible, setFeedbackFormVisible] = useState(false);
+ const [eventId, setEventId] = useState(DEFAULT_EVENT_ID);

+ useEffect(() => {
+   const pathEventId = window.location.pathname.replace('/', '');
+   if (pathEventId) {
+     setEventId(pathEventId);
+   }
+ }, []);
  
  // ...
```
Galima pabandyti į naršyklės adresą pridėti šį adresą - `http://localhost:3000/x7cQ3mrcKaY` arba `https://jusuadresas.csb.app/x7cQ3mrcKaY`. Matysime, kad tą padarius pasikeičia **VideoStream** komponento rodomas vaizdas, t.y. vertinamas renginys.


## 13.02 backend prijungimas, išsaugotų renginio vertinimų įkėlimas

Pasinaudosime šiame projekte iš anksto sukurtu Firebase servisu. Tai:

* Leistų išsaugoti didelį kiekį vartotojų vertinimų, įvairiems renginiams.
* Suteiktų galimybę įdiegti serveryje ir suteikti viešą prieigą.

Pridėjus šį servisą, reiktų atlikti optimizaciją dėl vertinimo `score` skaičiavimo.

Tada pridėkime papildomus funkcionalumus į **App** komponento logikos dalį.

> failas: `src/App.js`
```diff
// ...
import AddFeedbackForm from './components/AddFeedbackForm';
+import * as feedbackStorage from './service/feedbackStorage';

import './App.css';

const DEFAULT_EVENT_ID = 'xwFMtkbumxM';

function App() {
- const initialFeedbackList = [];
- const [feedbackList, setFeedbackList] = useState(initialFeedbackList);
+ const [feedbackList, setFeedbackList] = useState([]);
  const [feedbackFormVisible, setFeedbackFormVisible] = useState(false);
  const [eventId, setEventId] = useState(DEFAULT_EVENT_ID);

  useEffect(() => {
+   feedbackStorage.initialize();
    const pathEventId = window.location.pathname.replace('/', '');
    if (pathEventId) {
      setEventId(pathEventId);
    }
  }, []);

+ useEffect(() => {
+   feedbackStorage.listenForListChanges(eventId, newList =>
+     setFeedbackList(newList)
+   );
+ }, [eventId]);

  // ...
```

Galite pastebėti, kad mums pavyko nuskaityti Firebase serveryje saugomus vertinimus. Tačiau perkrovus programėlę, nauji vertinimai nėra išsaugoti.

Aptarkime kaip tas įvyko.


## 13.03 score optimizacija

Jeigu turėtume didelius vertinimų kiekius, susidurtume su performance problema.

Todėl verta padaryti optimizaciją, perkelti `score` skaičiavimą į backend, o programėlėje jį tik gauti ir vaizduoti apskaičiuotą. 

> failas: `src/App.js`
```diff
function App() {
  const [feedbackList, setFeedbackList] = useState([]);
  const [feedbackFormVisible, setFeedbackFormVisible] = useState(false);
  const [eventId, setEventId] = useState(DEFAULT_EVENT_ID);
+ const [score, setScore] = useState({ dislikeCount: 0, likeCount: 0 });

  // ...

  useEffect(() => {
    feedbackStorage.listenForListChanges(eventId, newList =>
      setFeedbackList(newList)
    );
+   feedbackStorage.listenForScoreChanges(eventId, newScore =>
+     setScore(newScore)
+   );
  }, [eventId]);

  // ...
  render (
  // ...
-    <Dashboard feedbackList={feedbackList}/>
+    <Dashboard score={score}/>
  // ...
  );
}
```

Turėtume perdaryti rezultato skaičiavimą **Dashboard** komponente.

> failas: `scr/components/Dashboard.js`
```diff
-export default function Dashboard({ feedbackList = [] }){
+export default function Dashboard({ score = {likeCount: 0, dislikeCount: 0} }){
- const likes = feedbackList.filter(feedback => feedback.score > 0).length;
- const dislikes = feedbackList.filter(feedback => feedback.score < 0).length;

  // ...
  
  return (
  // ...
- <DashboardScore likes={likes} dislikes={dislikes}/>
+ <DashboardScore 
+    likes={score && score.likeCount}
+    dislikes={score && score.dislikeCount}
+ />
  // ...
  );
}
```

Nuskaitymas iš serverio vėl veikia. Tačiau neveikia naujo vertinimo išsaugojimas.

## 13.03 vertinimo išsaugojimas

Turėtume pakeisti ir `addFeedback()` funkciją **App** komponente.

> failas: `src/App.js`
```diff
function App() {
  // ...

  function addFeedback(feedbackInput) {
-   const now = new Date();
-   const newEntry = {
-     id: Math.random(), 
-     name: feedbackInput.name, 
-     datetime: now.toUTCString(), 
-     score: feedbackInput.score, 
-     text: feedbackInput.text
-   };
-   setFeedbackList(prevFeedbackList => [newEntry, ...prevFeedbackList]);
+   feedbackStorage.addFeedback(eventId, feedbackInput);
    hideFeedbackForm();
  };

  // ...
```

Galime pastebėti, kad pridėjus naują vertinimą rezultatų komponentas kiek suvėluoja, tačiau tiek laiko reikia, kad informacija nukeliautų į serverį, ten būtų apskaičiuota, ir grįžtų atgal.

Aptarkime kaip pasikeitė feedback būsenos saugojimas.

funkcijų iškvietimo tvarka ir perduodami duomenys:
```
handleFormSubmit() {sukūrėme objektą} -> onSubmit(objektas) -> 
-> addFeedback(objektas) {objektą perduodam į feedbackStorage.addFeedback} ->
-> feedbackStorage.listenForListChanges() {objektą perduoda į setFeedbackList} -> nustatoma nauja būsena
```

Taigi, dabar programėlė dinamiška ir gali išsaugoti visą vertinimų istoriją.

**DĖMESIO**
Pakeiskite savo programėlės URL adresą į kitą, kuriame: `https://jusuadresas.csb.app/XXXXXXXXXXX` pažymėtoji dalis yra jūsų unikalus Youtube LiveStream kodas. Štai ir turite savo unikalų renginį, kurį galite kviesti vertinti bičiulius.

---
[SEKANTIS ŽINGSNIS &rarr;](https://github.com/saulyz/event-voter-workshop/wiki/%C5%BDingsnis-14)
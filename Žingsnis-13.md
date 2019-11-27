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
Galima pabandyti į naršyklės adresą pridėti šį adresą - `http://localhost:3000/x7cQ3mrcKaY`. Matysime, kad tą padarius pasikeičia **VideoStream** komponento rodomas vaizdas, t.y. vertinamas renginys.


## 13.02 backend prijungimas, renginio išsaugotų vertinimų įkėlimas

--
Pasinaudosime šiame projekte iš anksto sukurtu Firebase servisu. 


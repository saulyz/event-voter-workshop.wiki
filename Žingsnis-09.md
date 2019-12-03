Šiame žingsnyje sukurkime vertinimo įvedimo modal langą ir susijusius elementus.

## 09.01 PageControls

Kataloge `src/components` sukurkime naują komponentą **PageControls.js**.

> failas: `src/components/PageControls.js`
```javascript
import Fab from '@material-ui/core/Fab';
import AddIcon from '@material-ui/icons/Add';
import React from 'react';

import './PageControls.css';

export default function PageControls({ buttonAction }) {
  return (
    <div className="page-controls">
      <Fab color="primary" aria-label="add" onClick={buttonAction}>
        <AddIcon />
      </Fab>
    </div>
  );
}
```

Callback funkciją `buttonAction` apibrėšime (sukursime) vėliau. Ji bus suvykdoma paspaudus mygtuką.

Tame pačiame kataloge susikurkime **PageControls.css** ir jame pridėkime stiliaus taisykles:

> failas: `src/components/PageControls.css`
```css
.page-controls {
  margin: 0;
  top: auto;
  right: 20px;
  bottom: 20px;
  left: auto;
  position: fixed;
}
```

Šį komponentą reiktų panaudoti viduje **App**.

App.js komponente padarykime pakeitimus:

> failas: `src/App.js`
```diff
// ...
import Dashboard from './components/Dashboard';
+import PageControls from './components/PageControls';

import './App.css';

function App() {
// ...
  return (
    <>
      <CssBaseline />
      <div className="main-content">
        // ...
      </div>
+     <PageControls/>
    </>
  );
}
```

Galime pastebėti, kad dešiniam apatiniam kampe atsirado apvalus mygtukas, kol kas jis nieko nedaro.


## 09.02 vertinimo formos modal langas

Kataloge `src/components` sukurkime naują komponentą **AddFeedbackForm.js**.

Importuokime [Dialog](https://material-ui.com/components/dialogs/) komponentus iš Material UI.

> failas: `src/components/AddFeedbackForm.js`
```javascript
import React from 'react';
import Dialog from '@material-ui/core/Dialog';
import DialogActions from '@material-ui/core/DialogActions';
import DialogContent from '@material-ui/core/DialogContent';
import DialogTitle from '@material-ui/core/DialogTitle';

export default function AddFeedbackForm() {
  return (
    <Dialog
      open
      aria-labelledby="form-dialog-title"
      maxWidth="sm"
      fullWidth={true}
    >
      <DialogTitle id="form-dialog-title">Add Feedback</DialogTitle>
      <DialogContent>
        <div>
          *** Vertinimo forma ***
        </div>
      </DialogContent>
      <DialogActions>
        *** Valdymo mygtukai ***
      </DialogActions>
    </Dialog>
  );
}
```

Dabar šį komponentą pridėkime į **App**. 

> failas: `src/App.js`
```diff
// ...
import PageControls from './components/PageControls';
+import AddFeedbackForm from './components/AddFeedbackForm';

import './App.css';

function App() {
// ...
  return (
    <>
      <CssBaseline />
      <div className="main-content">
        // ...
      </div>
      <PageControls/>
+     <AddFeedbackForm/>
    </>
  );
}
```

Galime pamatyti, kad mūsų ekrane yra sėkmingai rodomas modal langas. Jo plotis keičiasi priklausomai nuo ekrano pločio.

Dabar reiktų realizuoti modalo atidarymo, uždarymo valdymą.


## 09.03 modalo atidarymas, uždarymas

Kad galėtume **App** komponente kontruoliuoti modalo rodymą, reiktų pasinaudoti būsenos kintamaisiais ir parašyti atidarymo, uždarymo logikos funkcijas.

Komponento **App** pradžioje pakeiskime React importo sakinį, kad galėtume naudoti būsenos kintamuosius.

> failas: `src/App.js`
```diff
-import React from 'react';
+import React, { useState } from "react";
``` 

Sukurkime deklaraciją naudodami `useState`, kuri sukuria kintamąjį ir jo reikšmės keitimo funkciją. Taip galėsime išsaugoti komponento būsenas.

Tada parašykime paprastas logikos funkcijas:  `showFeedbackForm()` ir `hideFeedbackForm()`, kurios leis rodyti bei paslėps modalą.

> failas: `src/App.js`
```diff
function App() {
  // ...

+ const [feedbackFormVisible, setFeedbackFormVisible] = useState(false);

+ function hideFeedbackForm() {
+   setFeedbackFormVisible(false);
+ }

+ function showFeedbackForm() {
+   setFeedbackFormVisible(true);
+ }

  return (
  // ...
  );
}
```

Prijunkime šį funkcionalumą į render dalį:

> failas: `src/App.js`
```diff
// ...
return (
  <>
    // ...
-   <PageControls/>
-   <AddFeedbackForm/>
+   <PageControls buttonAction={showFeedbackForm}/>
+   {feedbackFormVisible && (
+     <AddFeedbackForm onCancel={hideFeedbackForm}/>
+   )}
  </>
);
```

Panaudojome JSX logiką render dalyje ir priklausomai nuo `feedbackFormVisible` reikšmės rodome modalą.

Kad modalą uždarytume, turime pridėti galimybę perduoti funkcijas `onCancel`, `onSubmit` į **AddFeedbackForm**. Nes uždarymas inicijuojamas **AddFeedbackForm** viduje - žr. `onClose` [Dialog savybė](https://material-ui.com/components/dialogs/#simple-dialogs). 

> failas: `src/components/AddFeedbackForm.js`
```diff
-export default function AddFeedbackForm() {
+export default function AddFeedbackForm({ onCancel, onSubmit }) {
  return (
    <Dialog
      open
+     onClose={onCancel}
      aria-labelledby="form-dialog-title"
      maxWidth="sm"
      fullWidth={true}
    >
      // ...
    </Dialog>
  );
}

```

Dabar mūsų modalas veikia tinkamai: paspaudus mygtuką atsidaro modalas, paspaudus modalo išorėje, užsidaro.


## Svarbūs momentai
* Programėlės pagrindinių duomenų (būsenų) saugojimo vieta
* [React hooks](https://reactjs.org/docs/hooks-intro.html)
* Functional component
* Callback perdavimas child komponentams
* Logika JSX

---
[SEKANTIS ŽINGSNIS &rarr;](https://github.com/saulyz/event-voter-workshop/wiki/%C5%BDingsnis-10)
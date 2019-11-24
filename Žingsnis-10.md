Šiame žingsnyje pertvarkykime UI, kad jis būtų patogesnis vartotojui.

## 10.01 formos perkėlimas į modal

Komponentą **AddFeedbackForm** "apvilkime" dialogo langu (Modal).

Importuokime [Dialog](https://material-ui.com/components/dialogs/) komponentus iš Material UI.

> failas: `src/AddFeedbackForm.js`
```javascript
import Dialog from '@material-ui/core/Dialog';
import DialogActions from '@material-ui/core/DialogActions';
import DialogContent from '@material-ui/core/DialogContent';
import DialogTitle from '@material-ui/core/DialogTitle';
```

Šiuos komponentus panaudokime render dalyje

> failas: `src/AddFeedbackForm.js`
```javascript
// ...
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

        // vertinimo ikonos

      </div>

      // tekstiniai įvedimo laukai

    </DialogContent>
    <DialogActions>

      // mygtukai

    </DialogActions>
  </Dialog>
);
```

Pamatysime, kad forma sėkmingai persikelia į dialogo modalą ir toliau veikia reikšmių įvedimas.

Dabar reiktų realizuoti modalo atidarymo, uždarymo valdymą.

## 10.02 PageControls

Kataloge `src/layout` sukurkime naują komponentą **PageControls.js**.

> failas: `src/layout/PageControls.js`
```javascript
import Fab from '@material-ui/core/Fab';
import AddIcon from '@material-ui/icons/Add';
import React from 'react';

import './PageControls.css';

export default function PageControls({ onOpenFeedbackForm }) {
  return (
    <div className="page-controls">
      <Fab color="primary" aria-label="add" onClick={onOpenFeedbackForm}>
        <AddIcon />
      </Fab>
    </div>
  );
}
```

Callback funkciją `onOpenFeedbackForm` sukursime ir panaudosime vėliau. Ji bus suvykdoma paspaudus mygtuką.

Tame pačiame kataloge susikurkime **PageControls.css** ir jame pridėkime stiliaus taisykles:

> failas: `src/layout/PageControls.css`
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

App.js viduje pridėkime:

> failas: `src/App.js`
```javascript
import PageControls from './layout/PageControls';
```

ir render dalies pačioje apačioje

> failas: `src/App.js`
```javascript
// ...
return (
  <>
    <CssBaseline />
    <div className="main-content">
      // ...
    </div>
    <PageControls/>
  </>
);
```

Galime pastebėti, kad dešiniam apatiniam kampe atsirado apvalus mygtukas, tačiau modalas su forma jį užstoja.

## 10.03 modalo atidarymas, uždarymas

Kad galėtume **App** komponente kontruoliuoti modalo atidarymą, uždarymą ir atitinkamai vaizduoti elementus, reiktų vėl pasinaudoti būsenos kintamaisiais ir parašyti komponento logikos funkcijas.

> failas: `src/App.js`
```javascript
const [feedbackFormVisible, setFeedbackFormVisible] = useState(false);
``` 

Perkelkime `<AddFeedbackForm/>` į render pabaigą šalia susijusio komponento `<PageControls/>`.

Tada apskliauskime `<AddFeedbackForm/>` logine sąlyga (JSX formato), kuri tikrintų ar rodyti šią formą.

> failas: `src/App.js`
```javascript
// ...
return (
  <>
    // ...
    <PageControls/>
    {feedbackFormVisible && (
      <AddFeedbackForm onCancel={cancelFeedback} onAddFeedback={addFeedback}/>
    )}
  </>
);
```

Kadangi `feedbackFormVisible` pradinė reikšmė nustatoma `false`, AddFeedbackForm komponentas neberodomas.

Tęskime darbą **App.js** ir parašykime funkcijas `showFeedbackForm()` ir `hideFeedbackForm()`, kurios leis rodyti ir paslėps modalą. Ištrinkime funkciją `cancelFeedback()`, nes vietoj jos naudosime `hideFeedbackForm()`.

> failas: `src/App.js`
```javascript
// ...
function addFeedback(feedbackInput) {

  // viskas lieka, tik prisideda uždarymas

  hideFeedbackForm();
};

function hideFeedbackForm() {
  setFeedbackFormVisible(false);
}

function showFeedbackForm(initialValues = {}) {
  setFeedbackFormVisible(true);
}
// ...
```

Dabar šias funkcijas prijungime į render dalyje panaudotus `PageControls` ir `AddFeedbackForm`:

> failas: `src/App.js`
```javascript
// ...
return (
  <>
    // ...
    <PageControls onOpenFeedbackForm={showFeedbackForm}/>
    {feedbackFormVisible && (
      <AddFeedbackForm onCancel={hideFeedbackForm} onAddFeedback={addFeedback}/>
    )}
  </>
);
```

Dabar mūsų forma veikia: paspaudus mygtuką atsidaro modalas, paspaudus "Cancel" arba modalo išorėje, užsidaro.


## Svarbūs momentai
* Programėlės pagrindinių duomenų (būsenų) saugojimo vieta
* Callback perdavimas child komponentams
* Logika JSX
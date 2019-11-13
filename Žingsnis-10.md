Šiame žingsnyje pertvarkykime UI, kad jis būtų patogesnis vartotojui.

## 10.01 formos perkėlimas į modal

Komponentą **AddFeedbackForm** "apvilkime" dialogo langu (Modal).

Importuokime [Dialog](https://material-ui.com/components/dialogs/) komponentus iš Material UI.

```javascript
import Dialog from '@material-ui/core/Dialog';
import DialogActions from '@material-ui/core/DialogActions';
import DialogContent from '@material-ui/core/DialogContent';
import DialogTitle from '@material-ui/core/DialogTitle';
```

Šiuos komponentus panaudokime render dalyje

```javascript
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

Kataloge `src\layout` sukurkime naują komponentą **PageControls.js**.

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

Callback funkciją `onOpenFeedbackForm` sukursime ir panaudosime vėliau.

Tame pačiame kataloge susikurkime **PageControls.css** ir jame pridėkime stiliaus taisykles:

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

```javascript
import PageControls from './layout/PageControls';
```

ir render dalies pačioje apačioje

```javascript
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

## Svarbūs momentai

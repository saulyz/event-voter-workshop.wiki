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

Sukurkime naują komponentą

Kataloge `src\layout` sukurkime naują komponentą **PageControls.js**.

```javascript


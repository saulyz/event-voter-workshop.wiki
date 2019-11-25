Šiame žingsnyje sukonstruosime vartotojo vertinimo įvedimo formą - AddFeedbackForm.

## 06.01 AddFeedbackForm pradžia

Kataloge `src` sukurkime **AddFeedbackForm.js** komponentą.

> failas: `src/AddFeedbackForm.js`
```javascript
import React from 'react';

export default function AddFeedbackForm() {
  return (
    <div>
      AddFeedbackForm
    </div>
  );
}
```

ir pridėkime jį į **App** komponentą

> failas: `src/App.js`
```javascript
import AddFeedbackForm from './AddFeedbackForm';

// ..
<div className="main-content__left">
  <PageBox>
    <FeedbackList feedbackList={feedbackList}/>
    <AddFeedbackForm/>
  </PageBox>
</div>
// ..
```

Galime pamatyti, kad PageBox bloke šalia komentarų rodomas naujas turinys.

## 06.02 formos elementų pavaizdavimas

Tame pačiame komponente iš Material UI importuokime šiuos komponentus: [IconButton](https://material-ui.com/api/icon-button/), ThumbUpIcon, ThumbDownIcon, [TextField](https://material-ui.com/api/text-field/), [Button](https://material-ui.com/api/button/) ir pridėkime į render.

Pridėjus minimalų išvardintų komponentų kodą **AddFeedbackForm.js** komponentas atrodo taip:

> failas: `src/AddFeedbackForm.js`
```javascript
import React from 'react';
import IconButton from '@material-ui/core/IconButton';
import ThumbUpIcon from '@material-ui/icons/ThumbUp';
import ThumbDownIcon from '@material-ui/icons/ThumbDown';
import TextField from '@material-ui/core/TextField';
import Button from '@material-ui/core/Button';

export default function AddFeedbackForm() {
  return (
    <div>
      <div>
        <IconButton color={undefined} aria-label="Like">
          <ThumbUpIcon />
        </IconButton>
        <IconButton color={undefined} aria-label="Dislike">
          <ThumbDownIcon />
        </IconButton>
      </div>
      <TextField
        label="Name"
        fullWidth
        margin="normal"
      />
      <TextField
        label="Your comments"
        placeholder="Can add multiline text here"
        multiline
        fullWidth
        margin="normal"
        helperText="comments are optional"
      />
      <div>
        <Button color="default">
          Cancel
        </Button>
        <Button color="primary" variant="contained">
          Submit
        </Button>
      </div>
    </div>
  );
}
```


Šiame žingsnyje pradėsime naudoti karkasą "Material UI" ir perdarysime FeedbackList komponentą, kad galėtume pavaizduoti vertinimų srautą.

## 02.01 - paprastas List

Mums reikalingas sąrašas - [Lists](https://material-ui.com/components/lists/).

Projekto `package.json` faile galime pasitikrinti, ar galime naudoti šią biblioteką. Ten yra nurodyta:

```json
"dependencies": {
    "@material-ui/core": "^4.5.1",
    "@material-ui/icons": "^4.5.1"
}
```

Taigi, panašiai importuosime visus šio karkaso komponentus.

**FeedbackList.js** faile pasirašykime pradinę sąrašo struktūrą ir importuokime reikiamus komponentus.

```javascript
import React from 'react';
import List from '@material-ui/core/List';
import ListItem from '@material-ui/core/ListItem';
import ListItemText from '@material-ui/core/ListItemText';

import './FeedbackList.css';

export default function FeedbackList() {
  return (
    <List>
      <ListItem>
        <ListItemText
          primary="Vardas"
          secondary="informacinis tekstas"
        />
      </ListItem>
    </List>
  );
}
```

**FeedbackList.css** failo turinį ištrinkite. Kol kas stiliaus nereikia.

Tuo tarpu App.js komponento viduje pakoreguokite FeedbackList komponento naudojimą.

```javascript
<FeedbackList/>
````

## 02.02 - sąrašui pridedame papildomus elementus

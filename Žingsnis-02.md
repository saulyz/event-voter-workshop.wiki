Šiame žingsnyje pradėsime naudoti karkasą "Material UI" ir perdarysime statišką FeedbackList komponentą, kad galėtume pavaizduoti vertinimų srautą.

## 02.01 - pradinis paprastas List

Mums reikalingas sąrašas - Material UI [List](https://material-ui.com/components/lists/).

Projekto `package.json` faile galime pasitikrinti, ar galime naudoti šią biblioteką. Ten yra nurodyta:

> failas: `package.json`
```json
"dependencies": {
    "@material-ui/core": "^4.5.1",
    "@material-ui/icons": "^4.5.1"
}
```

Taigi, panašiai importuosime visus šio karkaso komponentus.

Kataloge `src/components` sukurkime komponentą **FeedbackList.js**.

**FeedbackList.js** faile pasirašykime pradinę sąrašo struktūrą ir importuokime reikiamus komponentus.

> failas: `src/components/FeedbackList.js`
```javascript
import React from 'react';
import List from '@material-ui/core/';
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

Tuo tarpu **App** komponento viduje importuokime **FeedbackList** komponentą ir pakoreguokite jo naudojimą.

> failas: `src/App.js`
```diff
import React from 'react';
import './App.css';
+import FeedbackList from './components/FeedbackList';

function App() {
  return (
      <div>
-       Event voter APP
+       <FeedbackList msg="my custom message"/>
      </div>
  );
}

````

## 02.02 - komponentui ListItem pridedame ikoną

Sąrašui pridėkime vertinimo ikonėlę. 

Pamatysime, kad reikia pridėti ir daugiau su ikonėle ir List susijusių Material UI elementų. Visas [ikonų sąrašas](https://material-ui.com/components/material-icons/).

> failas: `src/components/FeedbackList.js`
```diff
import React from 'react';
import List from '@material-ui/core/';
import ListItem from '@material-ui/core/ListItem';
import ListItemText from '@material-ui/core/ListItemText';
+import ListItemAvatar from '@material-ui/core/ListItemAvatar';
+import Avatar from '@material-ui/core/Avatar';
+import ThumbUpIcon from '@material-ui/icons/ThumbUpIcon';

import './FeedbackList.css';

export default function FeedbackList() {
  return (
    <List>
      <ListItem>
+       <ListItemAvatar>
+         <Avatar>
+           <ThumbUpIcon/>
+         </Avatar>
+       </ListItemAvatar>
        <ListItemText
          primary="Vardas"
          secondary="informacinis tekstas"
        />
      </ListItem>
    </List>
  );
}
```

Tikėtumėmės pamatyti stilizuotą sąrašo elementą. Tačiau ar viskas čia gerai?

## Svarbūs momentai

* [Material UI karkasas](https://material-ui.com/)
* [ES6 named imports](https://medium.com/@etherealm/named-export-vs-default-export-in-es6-affb483a0910)
* [props naudojimas Material komponentuose](https://material-ui.com/api/list-item-text/)
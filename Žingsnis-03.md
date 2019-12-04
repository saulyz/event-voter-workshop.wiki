Šiame žingsnyje susikursime duomenis, perduosime juos FeedbackList komponentui ir viską atvaizduosime.

## 03.01 - duomenų struktūra

**App** komponente sukurkime kintamąjį ir įrašykime demonstracinius duomenis.

> failas: `src/App.js`
```diff
function App() {
+ const feedbackList = [
+   { id: '01', name: 'Jonas', datetime: 'YYYY-MM-DD', score: 1, text: 'komentaras kaip vertina Jonas'},
+   { id: '02', name: 'Aldona', datetime: 'YYYY-MM-DD', score: 1, text: 'komentaras kaip vertina Aldona'},
+ ];
  return (
      <div>
-       <FeedbackList/>
+       <FeedbackList feedbackList={feedbackList}/>
      </div>
  );
}
export default App;
```

Komponente **FeedbackList** pasidarykime perduotų duomenų priėmimą.

> failas: `src/components/FeedbackList.js`
```diff
-export default function FeedbackList() {
+export default function FeedbackList({ feedbackList = [] }) {
+ console.log(feedbackList);
  
  // ...
}
```

Naršyklės konsolėje galime pamatyti, kad gavome masyvą, kuriame yra 2 objektai.

## 03.02 sąrašo pagal duotus duomenis vaizdavimas

Masyvo elementams iteruoti naudosime [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) funkciją.

> failas: `src/components/FeedbackList.js`
```diff
export default function FeedbackList({ feedbackList = [] }) {
  return (
    <List>
+     {feedbackList.map(feedback => (
-       <ListItem/>
+       <ListItem key={feedback.id}>
          <ListItemAvatar>
            <Avatar>
              <ThumbUpIcon/>
            </Avatar>
          </ListItemAvatar>
          <ListItemText
-           primary="Vardas"
-           secondary="informacinis tekstas"
+           primary={feedback.name}
+           secondary={<> {feedback.datetime} / {feedback.text}</>}
          />
        </ListItem>
+     ))}
    </List>
  );
}
```

Turėtume pamatyti, kad visi sąrašo elementai dabar yra vaizduojami pagal mūsų turėtą duomenų masyvą. Kol kas ignoravome `score` parametrą, prie jo grįšime netrukus. 

## 03.03 - statinis ScoreIcon

Sukurkime naują failą  **ScoreIcon.js**, kuriame aprašysime komponentą.

> failas: `src/components/ScoreIcon.js`
```javascript
import React from 'react';
import Avatar from '@material-ui/core/Avatar';
import ThumbUpIcon from '@material-ui/icons/ThumbUp';

export default function ScoreIcon() {
  return (
    <Avatar
      variant="rounded"
      style={{ backgroundColor: '#a5d6a7' }}
    >
      <ThumbUpIcon />
    </Avatar>
  );
}
```

Komponente **FeedbackList** panaikinkime importus: Avatar, ThumbUpIcon, kurių nebenaudosime, ir pridedame **ScoreIcon**.

Ir atitinkamai pakeiskime, kad render dalyje naudotume **ScoreIcon**.

> failas: `src/components/FeedbackList.js`
```diff
import React from 'react';
import List from '@material-ui/core/';
import ListItem from '@material-ui/core/ListItem';
import ListItemText from '@material-ui/core/ListItemText';
import ListItemAvatar from '@material-ui/core/ListItemAvatar';
-import Avatar from '@material-ui/core/Avatar';
-import ThumbUpIcon from '@material-ui/icons/ThumbUp';
+import ScoreIcon from './ScoreIcon';

import './FeedbackList.css';

export default function FeedbackList({ feedbackList = [] }) {
  return (
    <List>
      {feedbackList.map(feedback => (
        <ListItem/>
        <ListItem key={feedback.id}>
          <ListItemAvatar>
-           <Avatar>
-             <ThumbUpIcon/>
-           </Avatar>
+           <ScoreIcon/>
          </ListItemAvatar>
          <ListItemText
            primary={feedback.name}
            secondary={<> {feedback.datetime} / {feedback.text}</>}
          />
        </ListItem>
      ))}
    </List>
  );
}
```

## 03.04 - dinaminis ScoreIcon

**ScoreItem** komponente pridėkime daugiau logikos, kad galėtume pavaizduoti neigiamą vertinimą.

> failas: `src/components/ScoreIcon.js`
```diff
import React from 'react';
import Avatar from '@material-ui/core/Avatar';
import ThumbUpIcon from '@material-ui/icons/ThumbUp';
+import ThumbDownIcon from '@material-ui/icons/ThumbDown';

-export default function ScoreIcon() {
+export default function ScoreIcon({ score, onClick }) {
+ if (!score) {
+   return null;
+ }
  return (
    <Avatar
      variant="rounded"
+     onClick={onClick}
-     style={{ backgroundColor: '#a5d6a7' }}
+     style={{ backgroundColor: (score > 0) ? '#a5d6a7' : '#ef9a9a' }}
    >
-     <ThumbUpIcon /> 
+     {(score > 0) ? <ThumbUpIcon /> : <ThumbDownIcon />} 
    </Avatar>
  );
}
```

Ir **FeedbackList** viduje **ScoreIcon** komponentui perduokime vertinimo parametrą.

> failas: `src/components/FeedbackList.js`
```diff
  // ...
  <ListItemAvatar>
-   <ScoreIcon/>  
+   <ScoreIcon score={feedback.score}/>
  </ListItemAvatar>
  // ...
````

Dabar pakoreguokime duomenis **App** komponente, kad turėtume ir neigiamą vertinimą.

> failas: `src/App.js`
```javascript
const feedbackList = [
    { id: '01', name: 'Jonas', datetime: 'YYYY-MM-DD', score: 1, text: 'komentaras kaip vertina Jonas'},
    { id: '02', name: 'Aldona', datetime: 'YYYY-MM-DD', score: -1, text: 'komentaras kaip vertina Aldona'},
  ];
````

Turėtumėte pamatyti, kad vertinimų sąrašo elementai atrodo skirtingai ir atitinka mūsų duomenų masyvą.

Aptarkime kas atlikta ir kokios papildomos galimybės realizuotos.


## Svarbūs momentai
* default prop value - [default function parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters)
* [destructuring props](https://medium.com/@lcriswell/destructuring-props-in-react-b1c295005ce0)
* [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) function
* [React array render using key prop](https://reactjs.org/docs/lists-and-keys.html#keys)
* passing callbacks
* style properties in JS, object structure
* passing props deeper

---
[SEKANTIS ŽINGSNIS &rarr;](https://github.com/saulyz/event-voter-workshop/wiki/%C5%BDingsnis-04)
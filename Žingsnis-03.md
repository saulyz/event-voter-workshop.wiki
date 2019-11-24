Šiame žingsnyje susikursime duomenis, perduosime juos FeedbackList komponentui ir viską atvaizduosime.

## 03.01 - duomenų struktūra

**App** komponente sukurkime kintamąjį ir įrašykime demonstracinius duomenis.

```javascript
//src/App.js
import React from 'react';
import './App.css';

import FeedbackList from './components/FeedbackList';

function App() {
  const feedbackList = [
    { id: '01', name: 'Jonas', datetime: 'YYYY-MM-DD', score: 1, text: 'komentaras kaip vertina Jonas'},
    { id: '02', name: 'Aldona', datetime: 'YYYY-MM-DD', score: 1, text: 'komentaras kaip vertina Aldona'},
  ];
  return (
      <div>
        <FeedbackList feedbackList={feedbackList}/>
      </div>
  );
}
export default App;
```

Komponente **FeedbackList** pasidarykime perduotų duomenų priėmimą.

```javascript
//src/components/FeedbackList.js
export default function FeedbackList({feedbackList = []}) {
  console.log(feedbackList);
  
  // ...
}
```

Naršyklės konsolėje galime pamatyti, kad gavome masyvą, kuriame yra 2 objektai.

## 03.02 sąrašo pagal duotus duomenis vaizdavimas

Masyvo elementams iteruoti naudosime [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) funkciją.

```javascript
//src/components/FeedbackList.js
export default function FeedbackList({feedbackList = []}) {
  return (
    <List>
      {feedbackList.map(feedback => (
        <ListItem key={feedback.id}>
          <ListItemAvatar>
            <Avatar>
              <ThumbUpIcon/>
            </Avatar>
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

Turėtume pamatyti, kad visi sąrašo elementai dabar yra vaizduojami pagal mūsų turėtą duomenų masyvą. Kol kas ignoravome `score` parametrą, prie jo grįšime netrukus. 

## 03.03 - ScoreIcon

Sukurkime naują failą  **ScoreIcon.js**, kuriame aprašysime komponentą.

```javascript
//src/components/ScoreIcon.js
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


Prisidėkime **ScoreIcon** į **FeedbackList** komponentą

```javascript
//src/components/FeedbackList.js
import ScoreIcon from './ScoreIcon';
```

Komponente **FeedbackList** panaikinkime nebenaudojamus importus: Avatar, ThumbUpIcon.

ir atitinkamai pakeiskime šiame fragmente, kad vaizdavime naudotume **ScoreIcon**

```javascript
//src/components/FeedbackList.js
<ListItemAvatar>
  <ScoreIcon/>
</ListItemAvatar>
```

**ScoreItem** komponente pridėkime daugiau logikos, kad galėtume pavaizduoti neigiamą vertinimą.

```javascript
//src/components/ScoreIcon.js
import React from 'react';
import Avatar from '@material-ui/core/Avatar';
import ThumbUpIcon from '@material-ui/icons/ThumbUp';
import ThumbDownIcon from '@material-ui/icons/ThumbDown';

export default function ScoreIcon({ score, onClick }) {
  if (!score) {
    return null;
  }
  if (score >= 0) {
    return (
      <Avatar
        variant="rounded"
        onClick={onClick}
        style={{ backgroundColor: '#a5d6a7' }}
      >
        <ThumbUpIcon />
      </Avatar>
    );
  } else {
    return (
      <Avatar
        variant="rounded"
        onClick={onClick}
        style={{ backgroundColor: '#ef9a9a' }}
      >
        <ThumbDownIcon />
      </Avatar>
    );
  }
}
```

Dabar pakoreguokime duomenis **App** komponente, kad būtų neigiamas vertinimas.

```javascript
//src/App.js
const feedbackList = [
    { id: '01', name: 'Jonas', datetime: 'YYYY-MM-DD', score: 1, text: 'komentaras kaip vertina Jonas'},
    { id: '02', name: 'Aldona', datetime: 'YYYY-MM-DD', score: -1, text: 'komentaras kaip vertina Aldona'},
  ];
````

Ir **FeedbackList** viduje **ScoreIcon** komponentui perduokime vertinimo parametrą.

```javascript
//src/components/FeedbackList.js
<ScoreIcon score={feedback.score}/>
````

Turėtumėte pamatyti, kad vertinimų sąrašo elementai atrodo skirtingai ir atitinka mūsų duomenų masyvą.

Aptarkime kas atlikta ir kokios papildomos galimybės realizuotos.


## Svarbūs momentai
* props decomposition
* [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) function
* React array render using key prop
* passing callbacks
* style properties in JS, object structure
* passing props deeper
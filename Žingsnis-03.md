Šiame žingsnyje susikursime duomenis, perduosime juos FeedbackList komponentui ir viską atvaizduosime.

## 03.01 - duomenų struktūra

**App** komponente sukurkime kintamąjį ir įrašykime demonstracinius duomenis.

```javascript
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
export default function FeedbackList({feedbackList}) {
  console.log(feedbackList);
  // kita dalis lieka
}
```


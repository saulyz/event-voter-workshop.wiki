Šiame žingsnyje sukursime ir išbandysime pirmąjį React komponentą.

`components` kataloge sukurkite **FeedbackList.js** ir **FeedbackList.css**.

### 01.01
Naujam komponentui perduokime parametrus ir atvaizduokime komponento rezultatą.

```javascript
import React from 'react';

export default function FeedbackList(props) {
  const content = <div>My first component with {props.msg}</div>;
  return content;
}
```

Kad pamatytume jį programėlėje, reiktų jį importuoti ir pridėti į App.js komponento turinį.

```javascript
import FeedbackList from './components/FeedbackList';

function App() {
  return (
      <div>
        <FeedbackList msg="my custom message"/>
      </div>
  );
}
```

### 01.02

FeedbackList.css faile sukurkime paprastą stiliaus taisyklę:

```css
.Feedback-List {
  background-color: aqua;
}
```

Tada išplėskime komponentą, perduodami daugiau parametrų ir parašykime daugiau vaizduojamo kodo, importuokime stiliaus failą. 

```javascript
import React from 'react';
import './FeedbackList.css';

export default function FeedbackList({msg, version}) {
  const classes = `Feedback-List Feedback-List-${version}`;
  return (
    <div className={classes}>
      <h1>My first component with {msg}</h1> 
      <p>This is v.{version}</p>
    </div>
  );
}
```

Dabar **App** komponente perduosime papildomą parametrą.

```javascript
<FeedbackList msg="my custom message" version={2}/>
```

Aptarkime kas įvyko ir kaip tai veikia.

### Svarbūs momentai

* Functional components; Class components
* JSX in React render; Single, multiline JSX; Interpolation
* Props; Props object decomposition
* Component lifecycle (vėliau)
* Adding style
* Single root component, multiple root components
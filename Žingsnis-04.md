Šiame žingsnyje dėmesį skirsime programėlės layout, komponentų kompozicijai.

## 04.01 PageBox

Sukurkime katalogą `src/layout`, o jame komponentą **PageBox.js**.

```javascript
//src/layout/PageBox.js
import React from 'react';

export default function PageBox({ children }) {
  return (
    <div className="page-box">
      <div className="page-box__content">{children}</div>
    </div>
  );
}
```

Pridėkime stilius komponentui - tame pačiame `src/layout` kataloge sukurkime **PageBox.css**

```css
/*src/layout/PageBox.css*/
.page-box {
  height: 100%;
  padding: 1em;
}

.page-box__content {
  height: 100%;
  background-color: #fff;
  border-radius: 2px;
  box-shadow: 0 2px 1px -1px rgba(0, 0, 0, 0.2), 
    0 1px 1px 0 rgba(0, 0, 0, 0.14),
    0 1px 3px 0 rgba(0, 0, 0, 0.12);
  overflow: scroll;
}
```

Stiliaus failą importuokime į **PageBox.js**.

```javascript
//src/layout/PageBox.js
import './PageBox.css';
```

Dabar panaudokime **PageBox** komponentą viduje **App**.

```javascript
//src/App.js
import PageBox from './layout/PageBox';
```

Tai kas daroma dabar vadinama **komponentų kompozicija**. 
Į PageBox komponento vidų įdėkime tariamą komponentą - tekstą "PageBox demo turinys".

```javascript
//src/App.js
function App() {
  // ...
  return (
      <div>
        <FeedbackList feedbackList={feedbackList}/>
        <PageBox>PageBox demo turinys</PageBox>
      </div>
  );
}
```

Galime matyti, kad tekstas vaizduojamas komponento viduje.

## 04.02 PageBox naudojimas layout

**App** komponente pridėkime keletą PageBox ir į juos perkelkime kitus komponentus.

```javascript
//src/App.js
function App() {
  // ...
  return (
      <div>
        <PageBox>
          <FeedbackList feedbackList={feedbackList}/>
        </PageBox>
        <PageBox>
          <h2>Renginio informacija</h2>
        </PageBox>
        <PageBox>
          <h2>Renginio rezultatai</h2>
        </PageBox>
      </div>
  );
}
```

## Svarbūs momentai
* React props children
* Composition vs Inheritance
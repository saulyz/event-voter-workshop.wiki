Šiame žingsnyje fokusuosimės į programėlės layout, komponentų kompozicijas.

## 04.01 PageBox

Sukurkime katalogą `src\layout`, o jame komponentą **PageBox.js**.

```javascript
import React from 'react';

export default function PageBox({ children }) {
  return (
    <div className="page-box">
      <div className="page-box__content">{children}</div>
    </div>
  );
}
```

Pridėkime stilius komponentui, tame pačiame `src\layout` kataloge sukurkime **PageBox.css**

```css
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
import './PageBox.css';
```

Dabar panaudokime šį komponentą viduje **App**.

```javascript
import PageBox from './layout/PageBox';
```

Tada padarykime komponentų kompoziciją. Į PageBox komponento vidų įdėkime tariamą komponentą - tekstą "PageBox demo turinys".

```javascript
function App() {
  // ankstesnis kodas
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
function App() {
  // ankstesnis kodas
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
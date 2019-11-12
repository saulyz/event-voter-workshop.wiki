Šiame žingsnyje sukonstruosime statinį komponentą **Dashboard**, kuriame pavaizduosime renginio info ir bendrą rezultatą.

## 07.01 Dashboard pradžia

Kataloge `src\components` sukurkime **Dashboard.js** komponentą. 

Importuokime [Typography](https://material-ui.com/api/typography/). Ir aprašykime ką vaizduos komponentas.

```javascript
import React from 'react';
import Typography from '@material-ui/core/Typography';

export default function Dashboard(){
  return (
    <div className="dashboard">
      <div className="dashboard__event-title">
        <Typography component="h2" variant="h4" align="center">
          MyLiveEvent
        </Typography>
      </div>
      <div className="dashboard__event-description">
        <Typography color="textSecondary" align="center">
          Lorem ipsum dolor sit amet, consectetur adipiscing elit.
        </Typography>
      </div>
      <div className="dashboard__event-score">
        Event Score
      </div>
    </div>
  );
}
```

Kol kas sąmoningai praleidžiame `score` vaizdavimą.

Susikurkime šio komponento stiliaus failą **Dashboard.css**, ir jame pridėkime taisykles.

```css
.dashboard {
  width: 100%;
  padding: 2em 0;
}

.dashboard__event-title,
.dashboard__event-description,
.dashboard__event-score {
  width: 75%;
  margin: 1em auto;
  text-align: center;
}
```

Aprašę stilių, importuokime jį į **Dashboard.js**. Tam, šio komponento importų dalyje, reikia pridėti:

```javascript
import './Dashboard.css';
```

Belieka pridėti šį komponentą į **App.js**. Taigi, šio komponento importų dalyje pridėkime:

```javascript
import Dashboard from './components/Dashboard';
```

ir render dalyje atitinkamoje vietoje pridėkime

```javascript
// ...
<div className="main-content__right">
  <div className="sub-section">
    <PageBox>
      <h2>Renginio informacija</h2>
    </PageBox>
  </div>
  <div className="sub-section">
    <PageBox>
      <Dashboard/>
    </PageBox>
  </div>
</div>
// ...
```

## Svarbūs momentai
* [CSS BEM](http://getbem.com/introduction/)
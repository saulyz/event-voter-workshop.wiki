Šiame žingsnyje sukonstruosime statinį komponentą **Dashboard**, kuriame pavaizduosime renginio info ir bendrą rezultatą.

## 07.01 Dashboard pradžia

Kataloge `src/components` sukurkime **Dashboard.js** komponentą. 

Importuokime [Typography](https://material-ui.com/api/typography/). Ir aprašykime ką vaizduos komponentas.

> failas: `src/components/Dashboard.js`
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

> failas: `src/components/Dashboard.css`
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

Aprašę stilių, importuokime jį į **Dashboard.js**. Tam, pastarojo komponento importų dalyje, reikia pridėti:

> failas: `src/components/Dashboard.js`
```javascript
import './Dashboard.css';
```

Belieka pridėti šį komponentą į **App.js**. Taigi, **App** komponento importų dalyje pridėkime:

> failas: `src/App.js`
```javascript
import Dashboard from './components/Dashboard';
```

ir render dalyje atitinkamoje vietoje pridėkime

> failas: `src/App.js`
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

## 07.02 DashboardScore

Sukurkime komponentą, kuris Dashboard komponento viduje atvaizduos bendrą vertinimo rezultatą.

Kataloge `src/components` sukurkime failą **DashboardScore.js**.

> failas: `src/components/DashboardScore.js`
```javascript
import React from 'react';
import ScoreSeparatorIcon from '@material-ui/icons/Remove';
import ScoreIcon from './ScoreIcon';

export default function DashboardScore() {
  return (
    <div className="dashboard-score">
      <div className="dashboard-score__box">
        <h4 className="dashboard-score__scoreboard-item">0</h4>
        <ScoreIcon score={1}/>
      </div>
      <div className="dashboard-score__scoreboard-item">
        <ScoreSeparatorIcon />
      </div>
      <div className="dashboard-score__box">
        <ScoreIcon score={-1}/>
        <h4 className="dashboard-score__scoreboard-item">0</h4>
      </div>
    </div>
  );
}
```

> **SVARBU !**
> Kad nedarytume iš naujo tokių pačių ikonų, galime panaudoti turimą komponentą **ScoreIcon**. Jį sukūrėmė [03.03 žingsnyje](https://github.com/saulyz/event-voter-workshop/wiki/%C5%BDingsnis-03#0303---scoreicon). Jis gali turėti parametrus.

Ten pat sukurkime stiliaus failą **DashboardScore.css** ir jame taisykles

> failas: `src/components/DashboardScore.css`
```css
.dashboard-score {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  padding: 20px;
}

.dashboard-score__box {
  display: flex;
  justify-content: center;
  align-items: center;
}

.dashboard-score__scoreboard-item {
  margin: 0 10px;
  font-size: 2em;
}
```

Pridėkime sukurtą statinį komponentą **DashboardScore** į prieš tai sukurtą **Dashboard**.

Tai paprasta - importuojame komponentą ir pridedame į render. Atitinkamose  **Dashboard.js** vietose:

> failas: `src/components/Dashboard.js`
```javascript
// ...
import DashboardScore from './DashboardScore';
// ...
<div className="dashboard__event-score">
  <DashboardScore/>
</div>
// ...
```

## Svarbūs momentai
* Turimo Komponento "ScoreIcon" pakartotinis panaudojimas (reuse)
* [CSS BEM](http://getbem.com/introduction/)
* named imports - `import ScoreSeparatorIcon from '@material-ui/icons/Remove';`
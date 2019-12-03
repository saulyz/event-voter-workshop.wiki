Šiame žingsnyje sukursime prisitaikantį dizainą ("Responsive design") ir paruošime programėlę mobiliems bei staliniams įrenginiams.

## 06.01 stiliaus normalizavimas

**App** komponente importuokime normalizuotus stilius iš **CssBaseline** ([CssBaseline](https://material-ui.com/components/css-baseline/)).

Įr įterpkime šį komponentą į pačią render pradžią. Kad tai veiktų, reikalinga panaudoti `React.Fragment`.

> failas: `src/App.js`
```diff
import React from 'react';
import FeedbackList from './components/FeedbackList';
import VideoStream from './components/VideoStream';
import PageBox from './layout/PageBox';
+import CssBaseline from '@material-ui/core/CssBaseline';

import './App.css';

function App() {
  // ...
  return (
+   <>
+     <CssBaseline/>
      <div>
        <PageBox>
          <FeedbackList feedbackList={feedbackList}/>
        </PageBox>
        <PageBox>
          <VideoStream
            videoUrl={`https://www.youtube.com/embed/${eventId}?controls=0`}
          />
        </PageBox>
        <PageBox>Renginio rezultatai</PageBox>
      </div>
+   </>
  );
}
```

## 06.02 layout dalys

**App** komponento render dalyje išskaidykime PageBox komponentus į atskiras "turinio sekcijas".

Grafiškai tai galėtų atrodyti taip:
```
|
└── main-content
    └── main-content__left
    |   └── ...
    |
    └── main-content__right
        └── sub-section
        |   └── ...
        |
        └── sub-section
            └── ...
```

Taigi dabar į šias sekcijas sudėkime savo `PageBox` komponentus.

> failas: `src/App.js`
```diff
function App() {
  // ...
  return (
    <>
      <CssBaseline/>
-     <div>
+      <div className="main-content">
+        <div className="main-content__left">
           <PageBox>
             <FeedbackList feedbackList={feedbackList}/>
           </PageBox>
+        </div>
+        <div className="main-content__right">
+         <div className="sub-section">
            <PageBox>
              <VideoStream
                videoUrl={`https://www.youtube.com/embed/${eventId}?controls=0`}
              />
            </PageBox>
+         </div>
+         <div className="sub-section">
             <PageBox>
               <h2>Renginio rezultatai</h2>
             </PageBox>
+         </div>
+       </div>
      </div>
    </>
  );
}
```

Tada **App.css** prie jau parašytų taisyklių, pabaigoje pridėkime:

> failas: `src/App.css`
```css
/* ... */

.main-content {
  height: 100vh;
  width: 100vw;
  display: flex;
}

.main-content__left {
  height: 100%;
  width: 50%;
  overflow: scroll;
}

.main-content__right {
  height: 100%;
  width: 50%;
}

.sub-section {
  width: 100%;
  overflow: scroll;
}
```

Pamatysime, kad didesniuose ekranuose sekcijos optimaliau užpildė ekraną, tačiau mobiliuose įrenginiuose informacija netilptų. 

## 06.03 Responsive

Toliau tęskime stiliaus papildymus **App.css**. Prie jau parašytų taisyklių pabaigoje pridėkime:

> failas: `src/App.css`
```css
/* ... */

@media only screen and (max-width: 768px) {
  .main-content {
    height: 100%;
    flex-direction: column;
  }

  .main-content__left {
    width: 100%;
    height: 190px;
  }

  .main-content__right {
    width: 100%;
  }
}
```

> **SVARBU!** Tam, kad **VideoStream** komponentas tilptų mobile ekrane, turėtume sumažinti viršuje esančių komentarų skaičiaus rodymą. Būtent toks sprendimas ir yra realizuotas pastarajame CSS faile. Labiau pažengusieji galite atkreipti dėmesį, kad pagal aukščio pokytį prisitaiko ir `PageBox` komponentas.

Dabar galime patikrinti, kad sumažintame ekrane mūsų turinys persitvarko ir sutelpa. Taigi, pritaikymas mobile veikia.


## Svarbūs momentai
* Browser Developer Tools, Device toolbar: Responsive 
* [CssBaseline](https://material-ui.com/components/css-baseline/) iš Material UI
* Single root element / Fragment
* CSS [media queries](https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries/Using_media_queries)

---
[SEKANTIS ŽINGSNIS &rarr;](https://github.com/saulyz/event-voter-workshop/wiki/%C5%BDingsnis-07)
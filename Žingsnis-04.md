Šiame žingsnyje pridėkime renginio video transliacijos vaizdavimo komponentą. 

Tai turinys, kurį turėtume vertinti šios programėlės pagalba.

## 04.01 VideoStream

Kataloge `src/components` sukurkime komponentą **VideoStream.js** ir jo stiliaus failą **VideoStream.css**.

> failas: `src/components/VideoStream.js`
```javascript
import React from 'react';

import './VideoStream.css';

export default function VideoStream({videoUrl}) {
  return (
    <div className="video-stream">
      <iframe
        width="560"
        height="315"
        src={videoUrl}
        frameBorder="0"
        allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
        allowFullScreen
        title="Video stream"
      />
    </div>
  );
}
```

Pridėkime komponento stiliaus taisykles.

> failas: `src/components/VideoStream.css`
```css
.video-stream {
  display: flex;
  height: 100%;
  justify-content: center;
  align-items: center;
}
```

Norint pavaizduoti jį programėlėje, reiktų pridėti į **App** komponente numatytą `PageBox` vietą.

**App.js** viduje importuokime ką tik sukurtą komponentą.

> failas: `src/App.js`
```javascript

```

Tada render dalyje pridėkime jį ir priskirkime parametrą - Youtube Live transliacijos kodą (veiks ir tiesiog youtube video įrašo kodas)

> failas: `src/App.js`
```diff
import React from 'react';
import FeedbackList from './components/FeedbackList';
+import VideoStream from './components/VideoStream';

import './App.css';

function App() {
// ...
  return (
    <div>
      <FeedbackList feedbackList={feedbackList}/>
+     <VideoStream
+       videoUrl={`https://www.youtube.com/embed/${eventId}?controls=0`}
+     />
    </div>
  );
}
```

`eventId` prisiskirkime App komponento viršuje prie pradinių reikšmių:

> failas: `src/App.js`
```diff
// ...
function App() {
  const feedbackList = [
    { id: '01', name: 'Jonas', datetime: 'YYYY-MM-DD', score: 1, text: 'komentaras kaip vertina Jonas'},
    { id: '02', name: 'Aldona', datetime: 'YYYY-MM-DD', score: -1, text: 'komentaras kaip vertina Aldona'},
  ];
+ const eventId = 'xwFMtkbumxM';

  return (
  // ...
```

Vėliau šis kintamasis turėtų būti nustatomas pagal unikalų renginį.

Taigi, dabar ekrane yra matomas Youtube video blokas.

---
[SEKANTIS ŽINGSNIS &rarr;](https://github.com/saulyz/event-voter-workshop/wiki/%C5%BDingsnis-05)



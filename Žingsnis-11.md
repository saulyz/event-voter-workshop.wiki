Šiame žingsnyje pridėkime renginio video transliacijos vaizdavimo komponentą.

## 11.01 VideoStream

Kataloge `src/components` sukurkime komponentą **VideoStream.js**.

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

Tame pačiame kataloge sukurkime **VideoStream.css**, čia pridėsime komponento stiliaus taisykles.

> failas: `src/components/VideoStream.css`
```css
.video-stream {
  display: flex;
  height: 100%;
  justify-content: center;
  align-items: center;
}

@media only screen and (max-width: 600px) {
  .video-stream {
    display: none;
  }
}
```

Norint pavaizduoti jį programėlėje, reiktų pridėti į **App** komponente numatytą `PageBox` vietą.

**App.js** viduje importuokime ką tik sukurtą komponentą.

> failas: `src/App.js`
```javascript
import VideoStream from './components/VideoStream';
```

Tada render dalyje pridėkime jį ir priskirkime parametrą - Youtube Live transliacijos kodą (veiks ir tiesiog youtube video įrašo kodas)

> failas: `src/App.js`
```javascript
<div className="main-content__right">
  <div className="sub-section">
    <PageBox>
      <VideoStream
        videoUrl={`https://www.youtube.com/embed/${eventId}?controls=0`}
      />
    </PageBox>
  </div>

  // Dashboard

</div>
```

`eventId` prisiskirkime App komponento viršuje prie pradinių reikšmių:

> failas: `src/App.js`
```javascript
const eventId = 'xwFMtkbumxM';
```

Vėliau šis kintamasis turėtų būti nustatomas pagal unikalų renginį.

Taigi, Renginio informacijos bloke yra rodomas Youtube video, kuris veikia įprastai, kaip ir Youtube.





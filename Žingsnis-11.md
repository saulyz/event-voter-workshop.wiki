Šiame žingsnyje pridėkime renginio video transliacijos vaizdavimo komponentą.

## 11.01 VideoStream

Kataloge `src\components` sukurkime komponentą **VideoStream.js**.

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

Ten pat sukurkime VideoStream.css, kuriame pridėkime stiliaus taisykles.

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

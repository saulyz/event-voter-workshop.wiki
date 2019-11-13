Šiame žingsnyje realizuosime vartotojo duomenų įvedimą AddFeedbackForm viduje, surinktus duomenis užregistruosime programėlės duomenų saugykloje (kol kas tai `feedbackList` masyvas).

## 09.01 vertinimo įvedimas ir vaizdavimas

Tam, kad galėtume surinkti vartotojo įvedimo informaciją **AddFeedbackForm** komponente turime susikurti ir valdyti vidinę komponento būseną. Tam naudosime [React hooks](https://reactjs.org/docs/hooks-intro.html).

**Kai vartotojo įvedimas bus baigtas ir validus, surinktus duomenis perduosime į aukštesnį komponentą.**

**AddFeedbackForm.js** pakeiskime React importą

```javascript
import React, { useEffect, useState } from 'react';
```

Sukurkime deklaraciją naudodami `useState`, kuri leistų keisti komponento būsenos kintamuosius. 

Tada komponento logikos kintamuosius bei funkcijas, kurios padėtų realizuoti UI pasikeitimus.

```javascript
export default function AddFeedbackForm({initialValues = {}}) {
  const [score, setScore] = useState(initialValues.score);

  function handleLikeClick() {
    setScore(1);
  }

  function handleDislikeClick() {
    setScore(-1);
  }

  const likeClicked = score && score >= 0;
  const dislikeClicked = score && score < 0;

  return (
    // ...
  );
}
```

Turėdami šias priemones (funkcijas ir kintamuosius), prijunkime į render dalį:

```javascript
// ...
return (
  <div>
    <div>
      <IconButton 
        aria-label="Like" 
        color={likeClicked ? "primary" : undefined}
        onClick={handleLikeClick}
      >
        <ThumbUpIcon />
      </IconButton>
      <IconButton 
        aria-label="Dislike" 
        color={dislikeClicked ? "primary" : undefined}
        onClick={handleDislikeClick}
      >
        <ThumbDownIcon />
      </IconButton>
    </div>
    // ...
  </div>
);
```

Turėtume galėti formoje pasirinkti "Like" arba "Dislike" reikšmę.

## 09.02 tekstų įvedimas ir vaizdavimas



## Svarbūs momentai
* [React hooks](https://reactjs.org/docs/hooks-intro.html)
* Functional component
* Accessibility - formos valdymas klaviatūra
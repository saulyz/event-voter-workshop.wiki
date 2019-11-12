Šiame žingsnyje sukonstruosime vartotojo vertinimo įvedimo formą - AddFeedbackForm.

## 06.01 

Kataloge `src` sukurkime **AddFeedbackForm.js** komponentą.

```javascript
import React from 'react';

export default function AddFeedbackForm() {
  return (
    <div>
      AddFeedbackForm
    </div>
  );
}
```

ir pridėkime jį į **App** komponentą

```javascript
import AddFeedbackForm from './AddFeedbackForm';

// ..
<div className="main-content__right">
  <div className="sub-section">
    <PageBox>
      <AddFeedbackForm/>
    </PageBox>
  </div>
  <div className="sub-section">
    <PageBox>
      <h2>Renginio rezultatai</h2>
    </PageBox>
  </div>
</div>
// ..
```

Galime pamatyti, kad viename PageBox bloke rodomas naujas turinys.

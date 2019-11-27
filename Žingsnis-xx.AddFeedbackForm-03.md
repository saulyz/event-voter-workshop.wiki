Šiame žingsnyje pridėkime papildomo funkcionalumo, kad vartotojui būtų patogiau įvesti reikšmes.

## 12.01 Vartotojo vardo išsaugojimas

Dažna praktika, kad vartotojo vardas yra saugomas naršyklės atmintyje. Naudosime LocalStorage funkcionalumą.

Komponente **AddFeedbackForm** viršuje po importais aprašykime konstantą 

> failas: `src/AddFeedbackForm.js`
```javascript
const DEFAULT_NAME = 'Anonymous';
const NAME_STORAGE_KEY = 'author_name';
```

Tada funkcijos `AddFeedbackForm` viduje pridėkime specialią React konstrukciją 

> failas: `src/AddFeedbackForm.js`
```javascript
// ...
useEffect(() => {
  const name = localStorage.getItem(NAME_STORAGE_KEY)
  if (name) {
    setName(name);
  }
}, [setName]);
// ...
```

`useEffect` efektas bus suvykdytas kai tik bus sukurtas komponentas ("componentDidMount").

Mūsų komponentas jau prisimins įvestą vardą. Tačiau negalės pakeisti jo.

Padarykime pakeitimus, kad būtų galima pakeisti ir išsaugoti vartotojo vardą naršyklės LocalStorage.

Tam reiktų pakeisti `handleFormSubmit()` funkciją.

> failas: `src/AddFeedbackForm.js`
```javascript
// ...
function handleFormSubmit() {
  onAddFeedback({
    score, 
    name: name || DEFAULT_NAME, 
    text});

  if (name) {
    localStorage.setItem(NAME_STORAGE_KEY, name);
  }
}
// ...
```

Dabar po formos patvirtinimo naršyklės atmintinėje bus įsimintas naujas vartotojo vardas.

**Štai ir ženkliai pagerinome vartotojo patirtį.**



## Svarbūs momentai
* LocalStorage
* React hooks - [useEffect](https://reactjs.org/docs/hooks-effect.html)
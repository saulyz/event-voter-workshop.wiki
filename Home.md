**FRONTEND DIRBTUVĖS**
# Renginių vertinimo programėlė

## Prieš pradedant

### Reikalingas žinių lygis

Šios dirbtuvės skirtos klausytojams, kurie siekia išmokti kurti dinamines vartotojo sąsajas ir turi praktines žinias apie web technologijas: HTML, CSS, JS.
Jeigu jūsų bagaže yra keletas svetainių projektų, kuriuose naudojote JavaScript, galite jaustis drąsiai ir šiame.

### Naudojamos technologijos ir karkasai

* Git
* Node.js
* React
* Material UI (Material design)


## Pradžia

Tam, kad nereikėtų paruošti programavimo aplinkos jūsų kompiuteryje, pasinaudosime CodeSandbox ir projektą pradėsime atverdami šią nuorodą - https://codesandbox.io/s/github/saulyz/event-voter-workshop. Tolimesnių parengimo žingsnių daryti nereikia.

Jeigu ketinate dirbti lokaliai, t.y. naudodami savo kompiuterio programinę įrangą ir resursus, atlikite šiuos žingsnius:
1. Įdiegkite [Git](https://git-scm.com/downloads)
2. Įdiegkite [Node.js](https://nodejs.org/en/download/)
3. Komandinėje eilutėje įrašykite - `git clone git@github.com:saulyz/event-voter-workshop.git`
4. Ir sukurtą katalogą atidarykite kodo redaktoriumi.

Kuriant frontend programėles rekomenduojama naudoti [Visual Studio Code](https://code.visualstudio.com/download) kodo redaktorių.

## Žingsnis-01
Sukursime ir išbandysime pirmąjį React komponentą.

`components` kataloge sukurkite **FeedbackList.js** ir **FeedbackList.css**.

**01.01** Naujam komponentui perduokime parametrus ir atvaizduokime komponento rezultatą.

```
import React from 'react';

export default function FeedbackList(props) {
  const content = <div>My first component with {props.msg}</div>;
  return content;
```

Kad pamatytume jį programėlėje, reiktų jį importuoti ir pridėti į App.js komponento turinį.

```
import FeedbackList from './components/FeedbackList';

function App() {
  return (
      <div>
        <FeedbackList msg="my custom message"/>
      </div>
  );
}
```

**01.02** Išplėskime komponentą, perduodami daugiau parametrų ir parašykime daugiau vaizduojamo kodo.

...
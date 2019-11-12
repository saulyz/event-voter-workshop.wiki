Šiame žingsnyje sukursime prisitaikantį dizainą ("Responsive design") ir paruošime programėlę mobiliems bei staliniams įrenginiams.

## 05.01 stiliaus normalizavimas

**App** komponente importuokime normalizuotus stilius.

```javascript
import CssBaseline from '@material-ui/core/CssBaseline';
```

Įr įterpkime šį komponentą į pačią render pradžią. Kad tai veiktų, reikalinga panaudoti `React.Fragment`.

```javascript
unction App() {
  // ankstesnis kodas
  return (
    <>
      <CssBaseline />
      <div>
        <PageBox>
          <FeedbackList feedbackList={feedbackList}/>
        </PageBox>
        <PageBox>
          <h2>Renginio informacija</h2>
        </PageBox>
        <PageBox>
          <h2>Renginio rezultatai</h2>
        </PageBox>
      </div>
    </>
  );
}
```

## 05.02 layout dalys

Toliau


## Svarbūs momentai
* [CssBaseline](https://material-ui.com/components/css-baseline/) iš Material UI
* Single root element / Fragment
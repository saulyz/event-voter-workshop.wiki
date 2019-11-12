Šiame žingsnyje apskaičiuosime renginio vertinimo rezultatą ir pagal tai atvaizduosime rezultato skydelį.

## 08.01 DashboardScore su parametrais

**DashboardScore** komponentui pridėkime galimybę gauti parametrus. O tada juos atitinkamai pavaizduokime render dalyje.

```javascript
export default function DashboardScore({likes, dislikes, onLikeClick, onDislikeClick}) {
  return (
    <div className="dashboard-score">
      <div className="dashboard-score__box">
        <h4 className="dashboard-score__scoreboard-item">{likes || 0}</h4>
        <ScoreIcon score={1} onClick={onLikeClick}/>
      </div>
      <div className="dashboard-score__scoreboard-item">
        <ScoreSeparatorIcon />
      </div>
      <div className="dashboard-score__box">
        <ScoreIcon score={-1} onClick={onDislikeClick}/>
        <h4 className="dashboard-score__scoreboard-item">{dislikes || 0}</h4>
      </div>
    </div>
  );
}
```

Po šio pakeitimo, niekas vizualiai nepasikeitė. Ir tai yra svarbu.


## Svarbūs momentai
* Kur saugoma programėlės būsena (pagrindinė info)
* passing props
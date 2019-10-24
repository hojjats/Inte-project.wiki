## Refaktorerade slump till dice klass

 [Se ändringar här](https://github.com/hojjats/Inte-project/commit/a0624cc0c143cce4851441ff89e89d646ed1c50c)

Kod i `Player.java` och `Enemy.java` som simulerade d6 rullningar flyttades till en separat tärningsklass (`Dice.java`)

## Refaktorerade BattleModule med hjälp av Diceklassen

[Se ändringar här](https://github.com/hojjats/Inte-project/commit/35576e72b0dc46055b30875aa6bcaa729a9d09c1)

Med hjälp av en mockad Dice kan tärningsbaserade handlingar kontrolleras vilket möjliggjorde en kraftig refaktorering av koden i BattleModule
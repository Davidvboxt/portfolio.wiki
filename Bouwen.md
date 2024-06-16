## Github data

``` js
// GITHUB API
async function getGithub() {
    const response = await fetch('https://api.github.com/users/Davidvboxt')
    const data = await response.json()

    return data
}

export default async function GithubPage() {
    const github = await getGithub()

    return (
        <h1 className={styles.test2}>{github.name}</h1>
    );
}
```

Deze code doet eigenlijk twee dingen om info van GitHub op te halen en op een webpagina te laten zien. Eerst hebben we de functie getGithub, die een verzoek stuurt naar de GitHub API om gegevens op te halen van de gebruiker Davidvboxt. Deze functie wacht tot de gegevens binnen zijn, zet ze om naar een JSON-object en geeft dit terug.

Dan hebben we de GithubPage-functie, die als een React-component werkt. Deze functie roept getGithub aan en wacht tot de gegevens binnen zijn. Als de gegevens er zijn, laat de functie de naam van de gebruiker zien in een <h1>-element, met een specifieke CSS-stijl (styles.test2). Kortom, de code haalt de naam van een GitHub-gebruiker op en toont die op de webpagina.

## Vaardigheden animatie
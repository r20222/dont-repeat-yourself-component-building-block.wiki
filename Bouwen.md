## Progressive Enhancement

Als de JavaScript uitstaat wil ik graag dat de gegevens over de totaal opgehaalde afval nog steeds kan worden weergegeven. Dat wil ik doen in een tabel. Deze tabel ziet er als volgt uit, en bekijk hieronder ook de code van de tabel:

![image](https://github.com/r20222/dont-repeat-yourself-component-building-block/assets/101579892/e0fe5bac-744a-43d9-bb71-253a8f1109ef)


```HTML
<table >
	<tr>
		<th>{monthNames[0]}</th>
		<td>{laatsteVierMaanden[0].debris_extracted}</td>
	</tr>
	<tr>
		<th>{monthNames[1]}</th>
		<td>{laatsteVierMaanden[1].debris_extracted}</td>
	</tr>
	<tr>
		<th>{monthNames[2]}</th>
		<td>{laatsteVierMaanden[2].debris_extracted}</td>
	</tr>
	<tr>
		<th>{monthNames[3]}</th>
		<td>{laatsteVierMaanden[3].debris_extracted}</td>
	</tr>
</table>
```

Om dit te realiseren in Svelte heb ik een if statement gebruikt in het html gedeelte, bekijk de code hieronder:

```Svelte

{#if isEnabled}
	<section id="container"></section>
{:else}
	<table >
		<tr>
			<th>{monthNames[0]}</th>
			<td>{laatsteVierMaanden[0].debris_extracted}</td>
		</tr>
		<tr>
			<th>{monthNames[1]}</th>
			<td>{laatsteVierMaanden[1].debris_extracted}</td>
		</tr>
		<tr>
			<th>{monthNames[2]}</th>
			<td>{laatsteVierMaanden[2].debris_extracted}</td>
		</tr>
		<tr>
			<th>{monthNames[3]}</th>
			<td>{laatsteVierMaanden[3].debris_extracted}</td>
		</tr>
	</table>
{/if}
```

Binnen de script tags heb ik een variabel gemaakt die isEnabled heet. Deze controleerd of de client side JavaScript aan staat. Ik ben aan het leren over hydration. Ik ben erachter dat er in de script tags in een svelte component zowel client als server side javascript staat. Alle JavaScript in de onMount functie is client side. Bekijk de volgende code:

```JS
<script>
	import { onMount } from 'svelte';

	// controle of JS aanstaat in de browser
	let isEnabled = false;
	

	onMount(() => {

		isEnabled = true;
        });
</script>
```


## Highcharts

Zoals in mijn schetsen te zien is ga ik proberen om een mooie highcharts grafiek te maken. Het lukte mij niet gelijk om met npm install highcharts en import highcharts de grafiek weer te geven. Uiteindelijk is het gelukt zonder dat te doen. Ik zet de volgende code `app.html`:

```HTML
	<script src="https://code.highcharts.com/highcharts.js"></script>
        <script src="https://code.highcharts.com/highcharts-more.js"></script>
```
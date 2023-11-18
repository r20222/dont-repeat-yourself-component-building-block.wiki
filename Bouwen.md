## Progressive Enhancement

Als de JavaScript uitstaat wil ik graag dat de gegevens over de totaal opgehaalde afval nog steeds kan worden weergegeven. Dat wil ik doen in een tabel.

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
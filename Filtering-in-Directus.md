Vandaag heb ik geleerd hoe ik kan filterren in de link van directus. Dit is handig voor het doorgeven van data aan de pagina

1. sorteer van a naar z:  https://fdnd.directus.app/items/person?limit=-1&sort=name
2. begint met de letter D: https://fdnd.directus.app/items/person?limit=-1&filter={%22name%22:{%22_starts_with%22:%22D%22 }}
3. Begint met de letter K of D: https://fdnd.directus.app/items/person?fields=name&filter={ "_or": [ { "name": { "_starts_with": "D" } }, { "name": { "_starts_with": "K" } } ] }

4. Ik wil alle names en birthdates van studenten die een birthdate hebben ingevuld:


Deze filters heb ik nodig in de API link van de opdracht dus dat is super handig


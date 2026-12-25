# Kenya County → Constituency → Ward Dropdown

## Run it
1. Extract the ZIP file.
2. Open `index.html` in a modern browser.
3. Keep an internet connection available so the page can load the JSON datasets.

The page has three dependent dropdowns:
- County (47)
- Constituency (290)
- County Assembly Ward (1,450)

## Data source and important accuracy note
The JSON data is loaded from the `davidamunga/kenya-locations` GitHub repository:
https://github.com/davidamunga/kenya-locations

Its README describes the electoral hierarchy as IEBC 2012. It also discloses that the ward-to-sub-county matching uses a third-party HDX layer: 1,346 ward names match exactly, while 104 are matched by similar name or inferred from constituency. This project uses the ward-to-constituency relationship for the dropdown, not the sub-county relationship.

For formal government, legal, or electoral use, verify names and boundaries against the latest IEBC publications. IEBC states that Kenya has 290 constituencies and 1,450 County Assembly Wards:
https://www.iebc.or.ke/uploads/resources/VG0hVB5JYU.pdf

## Technical notes
- Plain HTML, CSS and JavaScript; no framework or database.
- Data is fetched from GitHub Raw when the page opens.
- The page does not submit or store the selected location.
- County, constituency and ward codes are retained as option values.

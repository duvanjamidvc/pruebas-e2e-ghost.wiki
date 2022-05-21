## Pool de datos a-priori

## Pool de datos (pseudo) aleatorio dinámico

Para obtener los datos pseudo aleatorios se utilizo [Mockaroo](https://mockaroo.com/) 
* Se crea el schema para cada escenario
![image](https://user-images.githubusercontent.com/98857876/169657473-5fe5741d-dc0b-4f4d-9bca-e106ebde88a7.png)
* Se disponibiliza el api del cada schema
![image](https://user-images.githubusercontent.com/98857876/169657501-8519b627-efc3-48f9-b0b5-d15d1dad3bd0.png)
* Se obtiene la información por api
`datos: [
		{
			id: "ESC1",
			url: "/tags-invalid-color-numbers.json",
			data: []
		}]`

`cy.request('${apiUrl}${escenario.url}?key=${apiKey}').then(
				(response) => {
					escenario.data = response.body;
				}
			);`

`let data = myData.getCase("ESC1");`

## Escenario aleatorio

Para obtener los datos aleatorios utilizamos la herramienta [Faker](https://www.npmjs.com/package/faker/v/5.5.3)

`let data = {
			newName: cy.faker.lorem.word(),
			newFacebookDescription: cy.faker.lorem.sentence(10)
		};`
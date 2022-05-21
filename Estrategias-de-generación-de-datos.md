## Pool de datos a-priori
Para la generación de datos a-priori se utilizo la herramienta [Mockaroo](https://mockaroo.com/), en la cual se crearon los schemas 

Se hizo uso de la herramienta [Mockaroo](https://mockaroo.com/) para la generacion de datos a-priori, dentro de esta herramienta se crearon diferentes schemas con el fin de generar datos que cumplan ciertas reglas para su uso dentro de los escenarios. Estos datos fueron generados en formato json y copiados en archivos asociados a la funcionalidad a validar (ej. Post, Profile y Login), y ubicados dentro del folder `[cypress/fixtures](https://github.com/duvanjamidvc/pruebas-e2e-ghost/tree/main/cypress-gen-datos/cypress/fixtures)`. Un ejemplo de los datos generados es el siguiente [profile.json](https://github.com/duvanjamidvc/pruebas-e2e-ghost/blob/main/cypress-gen-datos/cypress/fixtures/profile.json).

Ejemplo de uso:
Dentro del escenario, con cypress se hizo la lectura del archivo de datos a-priori dentro de la función before y se selecciona una tupla del pool de datos de forma aleatoria.
  
![image](https://user-images.githubusercontent.com/98624496/169660928-229280f0-d111-4776-9fa0-8cc8f849cef6.png)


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
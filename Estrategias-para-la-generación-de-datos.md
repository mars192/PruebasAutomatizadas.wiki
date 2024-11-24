## A-priori
Esta estrategia permite cargar los datos al inicio de la ejecución de las pruebas. Así mismo, permite tener un control sobre los datos usados en la ejecución de los casos de prueba.

### Ventajas
* Se tiene un control sobre los datos que se están ingresando en las pruebas
* Se forzan las ejecuciones con datos que se sabe que van a generar tanto resultados exitosos como no exitosos

### Desventajas
* Se necesita una preparación de los casos de prueba, lo cual, para escenarios complejos, puede tomar demasiado tiempo
* Al no tener aleatoriedad, puede que no se cubran los casos de una forma completa, lo cual conlleva a que no se identifiquen algunos errores el sistema
* Dado que los datos deben almacenarse en la máquina donde se ejecutan las pruebas, es importante considerar este factor al estimar los recursos computacionales necesarios

### Ejemplo
Para el caso de este ejemplo, se toma la configuración realizada en el escenario de prueba **F01_E1-Crear tag interno con datos completos**. En donde es requerido un archivo `.json` con la siguiente estructura.

```
[
    {
        "name": "name 1",
        "slug": "slug 1",
        "description": "description 1",
        "longDescription": "longDescription 1"
    },
    {
        "name": "name 2",
        "slug": "slug 2",
        "description": "description 2",
        "longDescription": "longDescription 2"
    },
    .
    .
    .,
    {
        "name": "name n",
        "slug": "slug n",
        "description": "description n",
        "longDescription": "longDescription n"
    }
]
```

El archivo puede ser generado con una herramienta como `Mockaroo` en donde, al momento de crear el _schema_, se especifican las características de cada uno de los campos y la cantidad de registros que tendrá el archivo. Luego de esto, se debe guardar el archivo en la carpeta `cypress/fixtures`.

En el método `beforeEach()` del archivo `cy.js` correspondiente se debe hacer el llamado al archivo que contiene los datos.
```
 beforeEach(() => {
   cy.fixture('tags').then((data) => {
     tagData = data;
   });
 });
```

Luego de esto, en cada escenario, se recorre el archivo y se prueba con cada uno de los registros.

```
  it('F01_E1-Crear tag interno con datos completos', function () {
    var count = 0;
    tagData.forEach((data) => {
      count++;
      tags.clickTagsLink();
      tags.clickInternalTagsLink();
      cy.screenshot('a-priori/F01/E1-Crear tag interno con datos completos. Ejecución: ' + count + '. Paso 1')

      tags.clickCreateNewTag();
      tags.typeName(data.name);
      tags.typeSlug(data.slug);
      tags.typeDescription(data.description);
      cy.screenshot('a-priori/F01/E1-Crear tag interno con datos completos. Ejecución: ' + count + '. Paso 2')

      tags.clickSave();
      tags.verifyConfirmation('Saved');
      cy.screenshot('a-priori/F01/E1-Crear tag interno con datos completos. Ejecución: ' + count + '.  Resultado')

      cy.visit('/')
      cy.wait(1000);
    })
  });
```

Esto nos da como resultado, una ejecución por cada registro presente en el archivo.

## Aleatorio
Esta estrategia permite, por medio de la librería `faker.js`, generar los datos necesarios, de forma aleatoria, para los escenarios de pruebas.

### Ventajas
* No se requiere almacenamiento de datos en la máquina en la que se ejecutan las pruebas.
* Es posible probar con una gran cantidad de datos distintos
* Facilidad en la instalación y uso de la librería `faker.js`
* Se puede configurar los campos dependiendo de las restricciones que tenga la aplicación, por ejemplo, formato de email, datos numéricos, cantidad de caracteres, etc.

### Desventajas
* Dependencia de librería de terceros. Se pueden presentar cambios en el desarrollo o incluso ser descontinuada.
* Para casos de prueba complejos, puede requerir un mayor consumo de recursos.
* Puede generar falsos positivos, esto debido a que no se tiene un control preciso de los datos que se están ingresando.

### Ejemplo
Para el caso de este ejemplo, se toma la configuración realizada en el escenario de prueba **F01_E1-Crear tag interno con datos completos**.

Inicialmente se debe instalar la librería `faker.js` con el siguiente comando.
```
npm install @faker-js/faker --save-dev
```

Luego de esto, importar la librería en el del archivo `cy.js` correspondiente.
```
import { faker } from '@faker-js/faker';
```

Finalmente, configurar el número de ejecuciones que se realizarán y usar de la librería para generar los datos a escribir en cada ejecución.
 
```
  const numCasos = 5;

  it('F01_E1-Crear tag interno con datos completos', function () {
    var count = 0;
    for (let i = 0; i < numCasos; i++) {
      count++;
      const name = faker.animal.dog(); //Se genera un nombre de animal diferente en cada iteración
      const slug = faker.animal.type(); //Se genera un tipo de animal diferente en cada iteración
      const description = name + " - " + slug + ": " + faker.lorem.paragraph();

      tags.clickTagsLink();
      tags.clickInternalTagsLink();
      cy.screenshot('aleatorio/F01/E1-Crear tag interno con datos completos. Ejecución: ' + count + '. Paso 1')

      tags.clickCreateNewTag();
      tags.typeName(name);
      tags.typeSlug(slug);
      tags.typeDescription(description);
      cy.screenshot('aleatorio/F01/E1-Crear tag interno con datos completos. Ejecución: ' + count + '. Paso 2')

      tags.clickSave();
      tags.verifyConfirmation('Saved');
      cy.screenshot('aleatorio/F01/E1-Crear tag interno con datos completos. Ejecución: ' + count + '. Resultado')
      cy.visit('/')
      cy.wait(1000);
    }
  })
```
Esto nos da como resultado, que en cada ejecución se ingresan datos aleatorios.

## Pseudo aleatorio
Con el uso de esta estrategia se optimiza la generación de datos de una forma aleatorio, para posteriormente cargarlos al iniciar la ejecución del conjunto de pruebas.

### Ventajas
* Reduce tiempos en la generación de datos de pruebas
* Fácil de configurar para generar una gran cantidad de registros
* Se puede configurar los campos dependiendo de las restricciones que tenga la aplicación, por ejemplo, formato de email, datos numéricos, cantidad de caracteres, etc.

### Desventajas
* Dado que los datos deben almacenarse en la máquina donde se ejecutan las pruebas, es importante considerar este factor al estimar los recursos computacionales necesarios
* Puede generar falsos positivos, esto debido a que no se tiene un control preciso de los datos que se están ingresando.

### Ejemplo
Para el caso de este ejemplo, se toma la configuración realizada en el escenario de prueba **F01_E1-Crear tag interno con datos completos**. Para el cual, previamente se creó un _schema_ y un API en la herramienta `Mockaroo`. 

Luego de esto, en el método `before()` del archivo `cy.js` correspondiente, se debe acceder al API para guardar su resultado en un archivo `.json` en la ruta `cypress/fixtures`. 

```
  before(() => {
    cy.request('https://my.api.mockaroo.com/tags_schema.json?key=83de8ac0')
      .then((response) => {
        cy.writeFile('cypress/fixtures/tagsMockaroo.json', response.body);
      });

    cy.request('https://my.api.mockaroo.com/tags_categories_schema.json?key=83de8ac0')
      .then((response) => {
        cy.writeFile('cypress/fixtures/tagsDescriptionMockaroo.json', response.body);
      });
  });
```

Posteriormente, en el método `beforeEach()` se accede a este archivo que contiene los datos.
```
  beforeEach(() => {
    cy.fixture('tagsMockaroo').then((data) => {
      tagData = data;
    });

    cy.fixture('tagsDescruptionMockaroo').then((dataCategory) => {
      tagsCategories = dataCategory;
    });
  });
```
Luego de esto, en cada escenario, se recorre el archivo y se prueba con cada uno de los registros.
```
  it('F01_E1-Crear tag interno con datos completos', () => {
    var count = 0;
    tagData.forEach((data) => {
      count++;
      const randomIndex = random(tagsCategories.length - 1);
      const category = tagsCategories[randomIndex];

      tags.clickTagsLink();
      tags.clickInternalTagsLink();
      cy.screenshot('pseudo/F01/E1-Crear tag interno con datos completos. Ejecución: ' + count + '. Paso 1')

      tags.clickCreateNewTag();
      tags.typeName(`${randomIndex} - ${category.category} - ${data.name}`);
      tags.typeSlug(`${data.slug} - ${category.category}`);
      tags.typeDescription(data.description);
      cy.screenshot('pseudo/F01/E1-Crear tag interno con datos completos. Ejecución: ' + count + '. Paso 2')

      tags.clickSave();
      tags.verifyConfirmation('Saved');
      cy.screenshot('pseudo/F01/E1-Crear tag interno con datos completos. Ejecución: ' + count + '. Resultado')

      cy.visit('/')
      cy.wait(1000);
    });
  });
```
Adicionalmente, en este ejemplo se utilizó el método `random()` para hacer una combinación entre los datos obtenidos.
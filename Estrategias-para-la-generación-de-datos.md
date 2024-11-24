## A-priori
Esta estrategia permite tener un control sobre los datos usados en la ejecución de los casos de prueba. Así mismo, permite cargar los datos al inicio de la ejecución de las pruebas.

### Ventajas
* Se tiene un control sobre los datos que se están ingresando en las pruebas
* Se forza las ejecuciones con datos que se sabe que van a generar tanto resultados exitosos como no exitosos.

### Desventajas
* Se necesita una preparación de los casos de prueba, lo cual, para escenarios complejos, puede tomar demasiado tiempo.
* Al no tener aleatoriedad, puede que no se cubran los casos de una forma completa, lo cual conlleva a que no se identifiquen algunos errores el sistema.
* Al guardar el archivo en la ruta de cypress, requiere tenerse en cuenta al momento de realizar el dimensionamiesto de la máquina en la que se están ejecutando las pruebas.

### Ejemplo
Para el caso de este ejemplo, se toma la configuración realizada en el escenario de prueba: **F01_E1-Crear tag interno con datos completos**. En donde es requerido un archivo _.json_ con la siguiente estructura.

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

El archivo puede ser generado con una herramienta como `Mockaroo` en donde, al momento de crear el _schema_, se especifica las características de cada uno de los campos y la cantidad de registros que tendrá el archivo. Luego de esto, se debe guardar el archivo en la carpeta `cypress/fixtures`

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
Esta estrategia permite, por medio de una librería como `faker.js`, generar datos necesarios de forma aleatoria para los escenarios de pruebas.



## Pseudo aleatorio
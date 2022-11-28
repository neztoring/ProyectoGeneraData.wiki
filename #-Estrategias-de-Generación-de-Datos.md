
***
# Generalidades
***


- A continuación de describen las estrategias de generación de datos para los 120 escenarios de las funcionalidades de la aplicación **Ghost 5.18.0**

- Para la implementación de los escenarios de prueba se utilizó la herramienta Playwright y el lenguaje TypeScript

- Para la generación del código de los escenarios de pruebas nos apoyamos en la funcionalidad de Record and Replay que trae la herramienta Playwright

***
# Generación Datos Aleartorio - Faker
***

**- Descripción**: Para la aplicación de esta estrategia en el proyecto, en la codificación de los escenarios de prueba se utilizó la libreria **faker** de **npm** la cual genera data fake que puede ser usada para Unit Testing y E2E testing para el llenado de formulario.

**- Implementación**: En la codificación de los test en los campos input de los formularios involucrados en el escenario se utiliza la librería faker para la generación de los datos de forma aleatoria 



``` typescript
test('TAG01. Crear Tag con datos básicos', async ({ page }) => {
  await page.goto(GhostURL);
  await page.getByPlaceholder('jamie@example.com').click();
  await page.getByPlaceholder('jamie@example.com').fill(USERNAME);
  await page.getByPlaceholder('jamie@example.com').press('Tab');
  await page.getByPlaceholder('•••••••••••••••').fill(PASSWORD);
  await page.getByPlaceholder('•••••••••••••••').press('Enter');
  await page.getByRole('link', { name: 'Tags' }).click();
  
  const tagName=faker.commerce.product();

  await page.locator("//span[normalize-space()='New tag']").click();
  await page.getByLabel('Name').click();
  await page.getByLabel('Name').fill(tagName);

  await page.getByRole('textbox', { name: 'Accent color picker' }).click();
  await page.getByRole('textbox', { name: 'Accent color picker' }).fill(faker.color.rgb({ format: 'hex' }) );
  await page.getByLabel('Slug').click();


  await page.locator("(//textarea[@id='tag-description'])[1]").click();
  await page.locator("(//textarea[@id='tag-description'])[1]").fill(faker.commerce.productDescription());


  await page.getByRole('button', { name: 'Expand' }).first().click();
  
  await page.locator("(//input[@id='meta-title'])[1]").click();
  await page.locator("(//input[@id='meta-title'])[1]").fill(faker.word.verb());


  await page.locator("(//textarea[@id='meta-description'])[1]").click();
  await page.locator("(//textarea[@id='meta-description'])[1]").fill(faker.commerce.productDescription());


  
  await page.getByRole('button', { name: 'Close' }).click();
  await page.getByRole('button', { name: 'Save' }).click();


  await page.locator("(//a[normalize-space()='Tags'])[1]").click();
  await page.locator("(//h3[normalize-space()='"+tagName+"'])[1]").click();

    
  await page.locator('#ember31').click();
  await page.getByRole('link', { name: 'Sign out' }).click();
 
  const locator2 = page.locator("(//span[contains(text(),'Sign in →')])[1]");
  await expect(locator2).toBeVisible();

 
});
```


**- Escenarios de prueba**:
En el [Listado Escenarios de Prueba](Listado-de-Escenarios-de-Prueba) los escenarios que implementan esta estrategia se identifican por los valores Aleatorio y Faker en las columnas Estrategia y Herramienta respectivamente


**- Escenarios de pruebas en el proyecto**:

![image](https://user-images.githubusercontent.com/20029761/204058563-bdc230e8-a447-481b-ad5c-59e73b3f6609.png)


El código de los escenarios de esta estrategia se identifican en el proyecto Git de la siguiente manera:

**Directorio**: test\faker

**Nombre del archivo**:[*Funcionalidad].spec.ts

**Identificación escenario de prueba**: [*ID Escenario]+Nombre del escenario de prueba


*Corresponde al valor de la columna de [Listado Escenarios de Prueba](Listado-de-Escenarios-de-Prueba)






***
# Generación Datos A priori- Mockaroo
***

**- Descripción**: Para la aplicación de esta estrategia en el proyecto, en la codificación de los escenarios de prueba se utilizaron arhivos .json genrados con la herramienta Mockaroo la cual genera data fake relacionada y que puede ser usada para Unit Testing y E2E testing para el llenado de formulario.

**- Implementación**: En la codificación de los test en los campos input de los formularios involucrados en el escenario se llenaron utilizando el archivo .json generado a través de la heramienta Mockaroo.



``` typescript
import { test, expect } from '@playwright/test';
import { faker } from '@faker-js/faker'
import { USERNAME, PASSWORD,GhostURL } from '../../properties.json';
import data from '../../schema/schema_users_tags.json'; 

test('TAG01. Crear Tag con datos básicos', async ({ page }) => {
  await page.goto(GhostURL);
  await page.getByPlaceholder('jamie@example.com').click();
  await page.getByPlaceholder('jamie@example.com').fill(USERNAME);
  await page.getByPlaceholder('jamie@example.com').press('Tab');
  await page.getByPlaceholder('•••••••••••••••').fill(PASSWORD);
  await page.getByPlaceholder('•••••••••••••••').press('Enter');
  await page.getByRole('link', { name: 'Tags' }).click();

  const dataTag=data[Math.floor(Math.random() * (999 - 0 + 1) +0)];
  
  await page.locator("//span[normalize-space()='New tag']").click();
  await page.getByLabel('Name').click();
  await page.getByLabel('Name').fill(dataTag.tag_name);

  await page.getByRole('textbox', { name: 'Accent color picker' }).click();
  await page.getByRole('textbox', { name: 'Accent color picker' }).fill(dataTag.tag_color);
  await page.getByLabel('Slug').click();


  await page.locator("(//textarea[@id='tag-description'])[1]").click();
  await page.locator("(//textarea[@id='tag-description'])[1]").fill(dataTag.tag_description);


  await page.getByRole('button', { name: 'Expand' }).first().click();
  
  await page.locator("(//input[@id='meta-title'])[1]").click();
  await page.locator("(//input[@id='meta-title'])[1]").fill(dataTag.fb_title);


  await page.locator("(//textarea[@id='meta-description'])[1]").click();
  await page.locator("(//textarea[@id='meta-description'])[1]").fill(dataTag.fb_description);


  
  await page.getByRole('button', { name: 'Close' }).click();
  await page.getByRole('button', { name: 'Save' }).click();
 
  
  await page.locator("(//a[normalize-space()='Tags'])[1]").click();
  await page.locator("(//h3[normalize-space()='"+dataTag.tag_name+"'])[1]").click();

    
  await page.locator('#ember31').click();
  await page.getByRole('link', { name: 'Sign out' }).click();
 
  const locator2 = page.locator("(//span[contains(text(),'Sign in →')])[1]");
  await expect(locator2).toBeVisible();

 
});
```
* La variable **dataTag** se llena con el contenido del archivo **schema_users_tags.json** y se selecciona un elemento del arreglo de forma aleatorio. Este elemento contiene los datos relacionados generados para el Login y Tags.




**- Escenarios de prueba**:
En el [Listado Escenarios de Prueba](Listado-de-Escenarios-de-Prueba) los escenarios que implementan esta estrategia se identifican por los valores **A priori** y **Mockaroo** en las columnas Estrategia y Herramienta respectivamente



**- Data Generada**

- Para Login y Tag
![image](https://user-images.githubusercontent.com/20029761/204061228-16c05282-80f8-41c6-8603-f7c510d9a5c8.png)
*El campo **empty_field** se genera para los escenarios donde se requiere realizar validaciones de obligatoriedad
![image](https://user-images.githubusercontent.com/20029761/204061342-b6d0aa93-9b33-4254-8bb2-525f433fcab3.png)

- Para Page

![image](https://user-images.githubusercontent.com/39011208/204145169-f6af992b-316f-4e30-87c4-fd7782d73984.png)
![image](https://user-images.githubusercontent.com/39011208/204145201-4243eb4a-a290-4acb-b724-e8f33fd7a011.png)

- Para Profile
![image](https://user-images.githubusercontent.com/111167445/204179304-19111107-1be1-4e9c-9037-ce67d66b66e0.png)
![image](https://user-images.githubusercontent.com/111167445/204179374-60711650-a0c6-4def-bcfe-058ac3a26286.png)


**- Escenarios de pruebas en el proyecto**:


El código de los escenarios de esta estrategia se identifican en el proyecto Git de la siguiente manera:

**Directorio**: test\mockaroo

**Nombre del archivo**:[*Funcionalidad].spec.ts

**Identificación escenario de prueba**: [*ID Escenario]+Nombre del escenario de prueba


*Corresponde al valor de la columna de [Listado Escenarios de Prueba](Listado-de-Escenarios-de-Prueba)



***
# Generación Datos pseduoaleatorio- Mockaroo
***

**- Descripción**: Para la aplicación de esta estrategia en el proyecto, en la codificación de los escenarios de prueba se utiliza el llamado a un API de Mockaroo la cual genera data fake relacionada en cada petición realizada y que puede ser usada para Unit Testing y E2E testing en el llenado de formulario.

**- Implementación**: En la codificación de los test en los campos input de los formularios involucrados en el escenario se llenaron realizando un request al API de Mockaroo la cual retorna un array de registros de tipo json.



``` typescript
import { test, expect, request } from '@playwright/test';
import { faker } from '@faker-js/faker'
import { USERNAME, PASSWORD,GhostURL,URL_PSEUDO_TAGS } from '../../properties.json';


test('TAG01. Crear Tag con datos básicos', async ({ page, request }) => {
  await page.goto(GhostURL);
  await page.getByPlaceholder('jamie@example.com').click();
  await page.getByPlaceholder('jamie@example.com').fill(USERNAME);
  await page.getByPlaceholder('jamie@example.com').press('Tab');
  await page.getByPlaceholder('•••••••••••••••').fill(PASSWORD);
  await page.getByPlaceholder('•••••••••••••••').press('Enter');
  await page.getByRole('link', { name: 'Tags' }).click();

  const response = await request.get(URL_PSEUDO_TAGS);
  let dataSpseudo= JSON.parse(await response.text());

  const dataTag=dataSpseudo[Math.floor(Math.random() * (99 - 0 + 1) +0)];
  
  await page.locator("//span[normalize-space()='New tag']").click();
  await page.getByLabel('Name').click();
  await page.getByLabel('Name').fill(dataTag.tag_name);

  await page.getByRole('textbox', { name: 'Accent color picker' }).click();
  await page.getByRole('textbox', { name: 'Accent color picker' }).fill(dataTag.tag_color);
  await page.getByLabel('Slug').click();


  await page.locator("(//textarea[@id='tag-description'])[1]").click();
  await page.locator("(//textarea[@id='tag-description'])[1]").fill(dataTag.tag_description);


  await page.getByRole('button', { name: 'Expand' }).first().click();
   await page.locator("(//input[@id='meta-title'])[1]").click();
  await page.locator("(//input[@id='meta-title'])[1]").fill(dataTag.fb_title);

  await page.locator("(//textarea[@id='meta-description'])[1]").click();
  await page.locator("(//textarea[@id='meta-description'])[1]").fill(dataTag.fb_description);

  await page.getByRole('button', { name: 'Close' }).click();
  await page.getByRole('button', { name: 'Save' }).click();
  
  await page.locator("(//a[normalize-space()='Tags'])[1]").click();
  await page.locator("(//h3[normalize-space()='"+dataTag.tag_name+"'])[1]").click();
   
  await page.locator('#ember31').click();
  await page.getByRole('link', { name: 'Sign out' }).click();
 
  const locator2 = page.locator("(//span[contains(text(),'Sign in →')])[1]");
  await expect(locator2).toBeVisible();
 
});
```
* La variable **response** se llena con la respuesta de invocar el API [**schema_users_tags.json** ](https://my.api.mockaroo.com/schema_users_tags.json?key=e1e37550) y luego se baja  la respuesta en formato json a la variable **dataTag** donde se selecciona un elemento del arreglo de forma aleatorio. Este elemento contiene los datos relacionados generados para el Login y Tags.
* La propiedad URL_PSEUDO_TAGS del archivo properties.json contiene el apuntamiento al API de Mockaroo para los escenarios de Login y Tags.




**- Escenarios de prueba**:
En el [Listado Escenarios de Prueba](Listado-de-Escenarios-de-Prueba) los escenarios que implementan esta estrategia se identifican por los valores **A priori** y **Mockaroo** en las columnas Estrategia y Herramienta respectivamente



**- API en Mockaroo**

- Para Login y Tag
La siguientes es la estructura de los elementos para ser retornados por el API
![image](https://user-images.githubusercontent.com/20029761/204061228-16c05282-80f8-41c6-8603-f7c510d9a5c8.png)
*El campo **empty_field** se genera para los escenarios donde se requiere realizar validaciones de obligatoriedad

![image](https://user-images.githubusercontent.com/20029761/204062240-eaab6fa5-69e4-4725-a28c-2604500d5f9a.png)
* Esta es la info de la API expuesta y se generan 100 elementos en cada request.

![image](https://user-images.githubusercontent.com/20029761/204062516-f6a0933f-ee27-4881-80a9-0c6a6a5be0e3.png)

- Para Page

![image](https://user-images.githubusercontent.com/39011208/204145169-f6af992b-316f-4e30-87c4-fd7782d73984.png)

![image](https://user-images.githubusercontent.com/39011208/204145519-0563cc04-87b4-4d5b-91ed-3fe3d0a9cde1.png)
* Esta es la info de la API expuesta y se generan 100 elementos en cada request.

![image](https://user-images.githubusercontent.com/39011208/204145572-4a0d4315-dffd-4a2c-ba59-2775981c7259.png)

- Para Integration
![image](https://user-images.githubusercontent.com/111167445/204179573-a89fdfb0-62a3-4402-81d4-2efeeb1eed0d.png)
![image](https://user-images.githubusercontent.com/111167445/204179600-5b678ccf-4794-493d-b4a1-004f3921dc49.png)
* Esta es la info de la API expuesta y se generan 100 elementos en cada request.
![image](https://user-images.githubusercontent.com/111167445/204179737-89987aa4-c096-4796-879f-ac251a366def.png)


**- Escenarios de pruebas en el proyecto**:


El código de los escenarios de esta estrategia se identifican en el proyecto Git de la siguiente manera:

**Directorio**: test\mockaroo

**Nombre del archivo**:[*Funcionalidad]_pseudo.spec.ts

**Identificación escenario de prueba**: [*ID Escenario]+Nombre del escenario de prueba


*Corresponde al valor de la columna de [Listado Escenarios de Prueba](Listado-de-Escenarios-de-Prueba)


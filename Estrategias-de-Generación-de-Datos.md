



A continuación de describen las estrategias de generación de datos para los 120 escenarios de las funcionalidades de la aplicación **Ghost 5.18.0**

Para la implementación de los escenarios de prueba se utilizó la herramienta Playwright y el lenguaje TypeScript

***
**Generación Datos Aleartorio - Faker**
***

**- Implementación**: En la codificación de los test en los campos input de los formularios involucrados en el escenario se utiliza la librería faker para la generación de los datos de forma aleatoria 


![image](https://user-images.githubusercontent.com/20029761/204055629-68a7fbad-2eb9-4fe4-bd9a-a8d4d78ed640.png)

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




***
**Generación Datos A priori- Mockaroo**
***



***
**Generación Datos pseduoaleatorio- Mockaroo**
***
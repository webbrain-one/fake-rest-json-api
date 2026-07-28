# FAKE REST API 

Fake REST API para pruebas de front end usando formato JSON 🧶 .. 


### `Prerequisites`

  - ✨ Node.js v10+ (requerido)
  - 🧬 Git (opcional)

### `Usage`

Siga estos pasos para poder ejecutar este proyecto;

  1. Abra su terminal (ej. `Terminal`, `PowerShell`, `iTerm2`, `Git Bash`).
  2. Diríjase a la ruta que desee usar para el proyecto (ej. `~/Desktop`).
  3. Prefiero usar __Git__ para clonar este módulo, pero puede hacer clic en el botón de descarga <br /> <`git clone https://github.com/3imed-jaberi/fake-rest-json-api.git`>.
  4. Navegue al repositorio clonado <`cd fake-rest-json-api`>.
  5. Instale las dependencias ejecutando este comando <`npm i` o `yarn`>.
  6. Ahora, puede ejecutar uno de estos scripts (`useJSON`, `useDefaultJSON`, `useModel`, `useDefaultModel`).
      - useJSON: cree su API mediante su archivo `.json` específico <br />
    <`npm run useJSON xxx.json` o `yarn run useJSON xxx.json`>.
      - useDefaultJSON: use el archivo `db.json` para crear su API <br />
    <`npm run useDefaultJSON` o `yarn run useDefaultJSON`>.
      - useModel: cree su API mediante su archivo `.js` específico <br />
    <`npm run useModel xxx.js` o `yarn run useModel xxx.js`>.
      - useDefaultModel: use el archivo `index.js` para crear su API <br />
    <`npm run useDefaultJSON` o `yarn run useDefaultJSON`>.
  7. Si tiene cURL o Postman, puede usarlos para probar el endpoint. <br/>
  O simplemente abra su navegador y copie la ruta del texto que se muestra en la terminal.

**👀 Vea [Aquí](https://github.com/typicode/json-server/blob/master/README.md) para más opciones.**

### `Guides`

<details>
  <summary>
    <b> Guía de JSON </b>
  </summary>
  <pre>
    {
      "entrypoint": [ // --> /entrypoint
        {
          "data": "xxxx"
        },
        ... // otros datos
      ],
      "home": [ // --> /home
        {
          "name": "xxxx"
        },
        ... // otros datos
      ],
      ... // otros entrypoints
    }
  </pre>
</details>

<details>
  <summary>
    <b> Guía de JS </b>
  </summary>
  <pre>
    function generateModel() { // --> /entrypoint
      // use su lógica aquí .. 
      // puede usar el módulo 'faker' ..
      const entrypoint = [
        ...entrypoint,
        {
          // datos
        }
      ];

      return { entrypoint };
    }

    module.exports = generateModel;
  </pre>
</details>

#### LICENSE

[MIT](LICENSE)

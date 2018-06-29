1. Ir a https://heroku.com y crear una cuenta / iniciar sesión.
2. Crear una nueva App de Heroku ("New <>")
3. Una vez creada, en la pestaña/tab de "Deploy", seleccionad "GitHub" como método de deployment. Seleccionad vuestro repo.
4. En la sección de "Automatic Deploys", haced click a "Enable automatic deploys".
5. La raíz de vuestro repositorio tiene que tener un `package.json` con las dependencias de express y socket.io, y especificar un script de `start` con el archivo de servidor que queráis que se ejecute. https://github.com/dasilvacontin/mogc-2018-2/blob/master/package.json
    - Si no tenéis `package.json` en la raíz del repositorio, utilizad `npm init` para generarlo.
    - Haced `npm install --save express socket.io` para instalar las dependencias. `--save` registra en el `package.json` las dependencias y su versión.
    - El script de `start` es el comando que debería permitir iniciar vuestro servidor estando en la raíz de vuestro repositorio.
5. Realizad un "Manual Deploy" para comenzar.
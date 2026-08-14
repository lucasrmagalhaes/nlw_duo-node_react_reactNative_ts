### NLW eSports

* [Hoppscotch](https://hoppscotch.io/)
* [Vite](https://vitejs.dev/)
* [Expo](https://docs.expo.dev/get-started/installation/)
* [Figma](https://www.figma.com/file/m5RmNozdYoSgVBPz8aHI9K/NLW-eSports-(Community)?node-id=6%3A131)
* [Radix](https://www.radix-ui.com/)
* [Phosphor React](https://github.com/phosphor-icons/phosphor-react)
* [React Navigation](https://reactnavigation.org/)
* [Keen Slider](https://keen-slider.io/)
* [Zod](https://zod.dev/)
* [Expo DEV](https://expo.dev/)

### Configuração

O servidor lê a variável `DATABASE_URL` de um arquivo `server/.env`, que não é mais versionado. Antes de rodar o servidor, crie o seu a partir do exemplo:

```
cp server/.env.example server/.env
```

O valor padrão aponta para o banco SQLite local do projeto. Nunca commite o arquivo `.env` (ele já está no `.gitignore`).
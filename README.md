<div align="center">
  <img src=".github/icon.svg" width="90" alt="">
  <h1>Weather Dynamic Type</h1>
  <p>A weather screen that fills its text from live data, made with Framer.</p>
</div>

## Install

It was made in Framer Classic, which has been retired, but it still opens in a browser:

```bash
python3 -m http.server 8000
```

Then go to `http://localhost:8000`.

> [!NOTE]
> The weather service it used, Apixu, no longer answers, so the screen shows empty values.

## Use

It shows the temperature, wind and humidity in Jakarta. The numbers go into text layers with Framer's `template`:

```coffee
derajat.template = Math.ceil(resp.current.temp_c)
```

To bring it back, point the request in `app.coffee` to another weather service.

## Develop

The prototype is in `app.coffee`. The `framer` folder holds the Framer files it needs to run.

## License

© [Afnizar Nur Ghifari](https://afnizarnur.com)

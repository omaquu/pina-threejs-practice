# Pina Three.js -harjoitukset

Oma harjoitusrepo (Pina). Tarkoitus: malliriippumaton Three.js-taito — jokainen
harjoitus on pyörittävä demo, jossa MITÄ OPIN kirjattuna. Tavoite: pystyn
tekemään laadukasta 3D:tä (esim. stream intro) vaikka malli olisi huonompi,
koska perusteeet ja kuviot ovat muistissa + täällä dokumentoituina.

## Ajaminen

```bash
cd threejs-practice && python3 -m http.server 8123
# → http://localhost:8123
```

(ES-moduulit vaativat HTTP:n, file:// ei toimi importmapin kanssa.)

## Harjoitukset

| # | Tiedosto | Aihe | Opin |
|---|----------|------|------|
| 1 | index.html | Scene/Camera/Light + InstancedMesh + FPS | InstancedMesh = 300 meshiä 1 draw callilla; fog antaa syvyyden; FPS mitataan, ei arvata |
| 2 | harjoitus2.html | ShaderMaterial (GLSL) + vertex-värit + 3 valoa | Raw GLSL-quad (uTime-uniform); BufferGeometry color-attribuutti + vertexColors; headless-renderöinti vaatii GPU — headless-screenshot valkoinen = EI todiste, tarkistus selaimessa |

## Säännöt

- Jokainen harjoitus: pyörittävä demo + rivi taulukkoon yllä.
- Kaikki demot 60 fps (tavoite), mitta liimattu HUDiin.
- Taidot syntyy toistosta: 1 harjoitus/viikko minimum, lisää kun projektit
  (stream intro jne.) vaativat.

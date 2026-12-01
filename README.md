# Código fuente modificado de helpdesk y print_designer en MuninCloud ERP

Bogarra Integrated SL ofrece MuninCloud ERP como servicio por red. Dos de las aplicaciones que forman parte de ese servicio,
**Helpdesk** y **Print Designer** (ambas de Frappe Technologies, con licencia **GNU Affero General Public License v3.0**), se
usan con una modificación. Conforme al apartado 13 de esa licencia, aquí está el código fuente correspondiente de lo modificado.

## Qué versión se usa

| aplicación | repositorio original | versión exacta (commit) | licencia |
|---|---|---|---|
| Helpdesk | https://github.com/frappe/helpdesk | etiqueta `v1.31.0`, commit `7d7e394e7571fbdbdda04a65a279566b0ac9ce7f` | AGPL-3.0 (`LICENSE` del repositorio) |
| Print Designer | https://github.com/frappe/print_designer | commit `9d62227e20d13c52fb4be13d05d71f544228af1d` | AGPL-3.0 (`license.txt` del repositorio) |

El resto del código de las dos aplicaciones es el del repositorio original en ese commit, sin ningún otro cambio.

## Qué se modifica

Al construir la imagen del servicio se añade al final de un fichero de cada aplicación una función que no hace nada, para
que la instalación no descargue esos componentes:

| fichero | qué se añade | efecto |
|---|---|---|
| `helpdesk/search.py` | `def download_corpus(*args, **kwargs): pass` | no se descargan los corpus de NLTK (`averaged_perceptron_tagger_eng`, `punkt_tab`, `brown`) |
| `print_designer/install.py` | `def setup_chromium(*args, **kwargs): pass` | no se descarga ni se configura Chromium como generador de PDF |

Los cambios exactos, en formato `diff` unificado:

- `helpdesk-v1.31.0-7d7e394.patch`
- `print_designer-9d62227.patch`

## Cómo reproducirlo

```bash
# desde la carpeta donde están los dos ficheros .patch
git clone https://github.com/frappe/helpdesk.git
git -C helpdesk checkout 7d7e394e7571fbdbdda04a65a279566b0ac9ce7f
patch -d helpdesk -p1 < helpdesk-v1.31.0-7d7e394.patch

git clone https://github.com/frappe/print_designer.git
git -C print_designer checkout 9d62227e20d13c52fb4be13d05d71f544228af1d
patch -d print_designer -p1 < print_designer-9d62227.patch
```

## Licencia

Estos cambios se publican bajo la misma licencia que las aplicaciones que modifican: GNU Affero General Public License v3.0
(https://www.gnu.org/licenses/agpl-3.0.html).

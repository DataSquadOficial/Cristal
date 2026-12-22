<div align="center">

<img src="docs/img/banner.jpg" width="100%" alt="DataSquad Cristal">

# DataSquad Cristal

**Algoritmos sin cajas negras.**
Abre un modelo de machine learning, mételo con tus datos y ve, paso a paso y con números, cómo decide.

![Versión](https://img.shields.io/badge/versión-0.5-334155)
![Plataforma](https://img.shields.io/badge/plataforma-Windows%2010%2F11-0f172a)
![Modelos](https://img.shields.io/badge/modelos-XGBoost%20·%20PMML%20·%20Keras%20h5-7dd3fc)
![Ejecución](https://img.shields.io/badge/ejecución-100%25%20local-16a34a)
![Licencia](https://img.shields.io/badge/licencia-propietaria-6b7280)

[**Sitio web**](https://datasquad.pages.dev/cristal/) ·
[**Descargar**](https://datasquad.pages.dev/suite/) ·
[**Contacto**](mailto:datasquadoficial@gmail.com) ·
[**English**](README.en.md)

</div>

> [!NOTE]
> Este repositorio es la **ficha pública** de DataSquad Cristal: explica qué es, cómo funciona y cómo obtenerlo.
> El código fuente es privado.

<p align="center">
  <a href="https://datasquad.pages.dev/cristal/"><img src="docs/img/video.jpg" width="820" alt="Presentación de DataSquad Cristal (53 s)"></a>
  <br><sub>Presentación de 53 segundos · clic para verla en el sitio</sub>
</p>

---

## ¿Qué es?

DataSquad Cristal es una aplicación de escritorio para **entender y auditar modelos de machine learning**.
Cargas tu modelo preentrenado (XGBoost, PMML, redes neuronales Keras) junto con tu CSV o Excel de variables,
y Cristal muestra qué datos usa, cómo calcula cada predicción y por qué. Al final genera un
**Informe Cristal** en PDF que explica el algoritmo para auditoría.

<p align="center"><img src="docs/img/inicio.jpg" width="900" alt="Inicio de DataSquad Cristal"></p>

## Por qué Cristal

| | |
|---|---|
| 🌳 **Árbol por árbol** | Recorre las iteraciones de un XGBoost y ve cada árbol, su matemática y qué parte del árbol es cada nodo. |
| 🧮 **Con números** | Cada predicción se reconstruye: qué entra, qué sale y cuánto aporta cada variable. |
| 🔍 **SHAP exacto** | TreeSHAP exacto para árboles (igual al de XGBoost) y Shapley por muestreo para redes. |
| 🧠 **Neuronas** | Dibuja la red, la matemática de cada neurona y cómo cambian los pesos al entrenar. |
| 🧾 **Auditable** | Informe Cristal en PDF: algoritmo, datos, variables, métricas de riesgo, equidad y limitaciones. |
| 🖥️ **Local** | Corre en tu equipo; el asistente IA es opcional (Ollama local, Claude, ChatGPT, DeepSeek). |

## Cómo funciona

```mermaid
flowchart LR
    A([Tu modelo<br/>XGBoost · PMML · .h5]) --> C[Asistente<br/>une modelo y datos]
    B([Tus datos<br/>CSV · Excel]) --> C
    C --> D[Explicar<br/>árboles · neuronas · SHAP]
    D --> E[Validar<br/>KS · Gini · PSI · equidad]
    E --> F([Informe Cristal<br/>PDF para auditoría])
```

1. **Abre tu modelo**: XGBoost (JSON), PMML (árboles, bosques, boosting, regresión) o Keras (.h5 / .keras).
2. **Carga tus datos**: el asistente empareja las columnas de tu archivo con las variables del modelo.
3. **Explora**: recorrido por iteraciones, dos árboles lado a lado, matemática del nodo, SHAP, efectos (PDP/ICE).
4. **Pregunta "¿y si…?"**: cambia un caso, mueve el punto de corte y busca contrafactuales.
5. **Valida**: ROC, KS, Gini, deciles, calibración, PSI y equidad por grupo.
6. **Entrega** el Informe Cristal y las reglas del árbol en SQL.

## Capturas

<table>
  <tr>
    <td width="50%"><img src="docs/img/recorrido.jpg" alt="Recorrido"><br><sub><b>Recorrido</b> — un árbol por iteración y el error en cada paso.</sub></td>
    <td width="50%"><img src="docs/img/matematica.jpg" alt="Matemática"><br><sub><b>Matemática</b> — gradientes, hessianos y ganancia del nodo elegido.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/img/shap.jpg" alt="SHAP"><br><sub><b>SHAP</b> — por qué este caso y la importancia global.</sub></td>
    <td><img src="docs/img/caso.jpg" alt="Caso"><br><sub><b>Caso</b> — ¿qué pasa si…? y qué cambiar para aprobar.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/img/neurona.jpg" alt="Neuronas"><br><sub><b>Neuronas</b> — la red, sus pesos y la cuenta de cada neurona.</sub></td>
    <td><img src="docs/img/validacion.jpg" alt="Validación"><br><sub><b>Validación</b> — KS, Gini, deciles y calibración.</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/img/lab.jpg" alt="Mi neurona"><br><sub><b>Mi neurona</b> — escribe tus variables, entrena con retropropagación y ve el algoritmo paso a paso; guárdala en .h5.</sub></td>
  </tr>
</table>

## Funciones

- **Modelos**: XGBoost, Random Forest, regresión logística, PMML (TreeModel, MiningModel, RegressionModel) y redes Keras.
- **Explicar**: recorrido por iteraciones, árbol a árbol, matemática del nodo, TreeSHAP, PDP/ICE, contrafactuales.
- **Riesgo**: ROC/KS, Gini, Brier, deciles, calibración, PSI fuera de tiempo y equidad por grupo.
- **Laboratorio "Mi neurona"**: regresión con una neurona y retropropagación, con exportación a .h5.
- **Informe Cristal** en PDF y exportación de reglas a SQL.
- **Librerías Python**: revisa e instala lo que falta (h5py, numpy) desde la app.
- **Asistente IA** opcional y modo sencillo para quien empieza.

## Casos de uso

| Industria | Ejemplo |
|---|---|
| **Banca** | Explicar a riesgos y auditoría cómo decide un scorecard o un XGBoost de originación, con KS, Gini y PSI. |
| **Retail** | Entender qué variables mueven un pronóstico de demanda antes de usarlo para comprar. |
| **Seguros y salud** | Revisar equidad por grupo y contrafactuales: qué tendría que cambiar para otro resultado. |
| **Educación** | Enseñar machine learning con números reales: árboles, gradientes, neuronas y retropropagación. |

## Para quién

| Si eres… | Lo que obtienes |
|---|---|
| **Auditor o área de riesgos** | Un Informe Cristal en PDF con el algoritmo, los datos, las métricas y las limitaciones. |
| **Científico de datos** | SHAP exacto, PDP/ICE, contrafactuales y reglas del árbol en SQL para validar tu modelo. |
| **Negocio** | El modo sencillo: explicaciones en palabras de por qué el modelo dijo sí o no. |
| **Estudiante** | El laboratorio "Mi neurona" para ver el entrenamiento paso a paso. |

## Arquitectura (resumen)

| Componente | Rol |
|---|---|
| **Aplicación** | Escritorio en Rust: vistas, simulador, asistente de modelo + datos y reportes. |
| **Motor de árboles** | Lee XGBoost y PMML, reproduce cada predicción y calcula TreeSHAP exacto. |
| **Motor de redes** | Ejecuta redes densas (Keras/PMML) y Shapley por muestreo. |
| **Python aislado** | Solo para leer y escribir archivos .h5/.keras, en un proceso aparte. |
| **Informe Cristal** | PDF generado localmente con la huella del modelo. |

## Requisitos

- Windows 10 u 11, 64 bits.
- Python 3 (opcional) para abrir o guardar redes Keras.
- Se instala desde el **lanzador DataSquad** ([descargar](https://datasquad.pages.dev/suite/)).

## Hoja de ruta

| Etapa | Contenido | Estado |
|---|---|---|
| Árboles | XGBoost, Random Forest, regresión logística, recorrido y matemática | ✅ Entregado |
| Explicar | TreeSHAP, PDP/ICE, contrafactuales y simulador de corte | ✅ Entregado |
| Redes | Keras .h5/.keras, PMML, vista de neuronas y laboratorio | ✅ Entregado |
| Auditoría | Validación, PSI, equidad y Informe Cristal | ✅ Entregado |
| Más formatos | ONNX y modelos .pkl en proceso aislado | ⏳ Pendiente |
| Multiclase | Modelos con más de dos clases y variables categóricas en PMML | ⏳ Pendiente |

## Preguntas frecuentes

<details>
<summary><b>¿Mis datos y mis modelos salen de mi computadora?</b></summary>
No. Cristal corre localmente. El asistente IA es opcional; con Ollama también es local.
</details>

<details>
<summary><b>¿Qué formatos de modelo acepta?</b></summary>
XGBoost (JSON), PMML y Keras (.h5 / .keras). ONNX y otros formatos están en la hoja de ruta.
</details>

<details>
<summary><b>¿Puedo usarlo en mi empresa?</b></summary>
Escríbenos a <a href="mailto:datasquadoficial@gmail.com">datasquadoficial@gmail.com</a> y te contamos las opciones.
</details>

## Colabora

¿Tienes una idea, encontraste un error o quieres sumarte? Las propuestas se revisan, se platican
y las que encajan entran en las próximas versiones, con crédito para quien las propuso.

- 💡 [Proponer una idea](../../issues/new)
- 🐞 [Reportar un error](../../issues/new)
- 📧 [datasquadoficial@gmail.com](mailto:datasquadoficial@gmail.com) para pruebas, alianzas o acceso al código.

Lee la [guía para colaborar](CONTRIBUTING.md).

### Colaboradores

<a href="https://github.com/DataSquadOficial/Cristal/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=DataSquadOficial/Cristal" alt="Colaboradores">
</a>

<sub>Hecho con <a href="https://contrib.rocks">contrib.rocks</a>.</sub>

## Licencia

© 2026 DataSquad. Todos los derechos reservados. DataSquad Cristal es software propietario;
este repositorio contiene solo documentación e imágenes del producto. Consulta [LICENSE](LICENSE).

<div align="center">
<sub>Hecho en México por <a href="https://datasquad.pages.dev">DataSquad</a> · ¡El futuro se predice, con DataSquad se aprende!</sub>
</div>

# 💵 Mi Salario SV

Aplicación web que calcula el salario líquido de un trabajador en El Salvador y lo convierte a más de 30 monedas usando una **API pública**.

🔗 **Ver la app:** https://TU-USUARIO.github.io/mi-salario-sv/

## ¿Qué hace?

1. **Calcula el salario líquido.** El usuario escribe su salario mensual y la app calcula al instante los descuentos de ley, tanto mensuales como quincenales:
   - ISSS: 3% con tope de $30
   - AFP: 7.25%
   - Impuesto sobre la Renta: según la tabla de retención mensual vigente (exento hasta $550)
2. **Lo convierte a otras monedas.** El usuario elige una moneda de la lista y ve cuánto vale su salario líquido en esa moneda, con el tipo de cambio del día.
3. **Muestra los datos de la API.** Se puede ver la respuesta JSON que envía la API.

## API utilizada

**Frankfurter API**: https://frankfurter.dev

- Es gratuita y no requiere clave (API key).
- Publica los tipos de cambio de referencia del Banco Central Europeo.

| Endpoint | Para qué se usa |
|---|---|
| `GET https://api.frankfurter.dev/v1/currencies` | Obtener la lista de monedas disponibles |
| `GET https://api.frankfurter.dev/v1/latest?base=USD` | Obtener cuánto vale 1 dólar en cada moneda |

Ejemplo de respuesta:

```json
{
  "amount": 1.0,
  "base": "USD",
  "date": "2026-12-10",
  "rates": { "EUR": 0.85, "GBP": 0.77, "MXN": 17.5 }
}
```

## ¿Cómo funciona?

1. Al abrir la página, JavaScript hace dos peticiones a la API con `fetch()` al mismo tiempo (`Promise.all`).
2. La API responde en formato **JSON** con las monedas y los tipos de cambio.
3. Con esos datos se llena la lista de monedas.
4. Cuando el usuario escribe su salario, la función `calcularSalario()` calcula ISSS, AFP y renta y obtiene el salario líquido.
5. La función `convertir()` multiplica el salario líquido por el tipo de cambio de la moneda elegida.
6. Si la API no responde, la app muestra un mensaje de error en lugar de romperse (`try/catch`).

## Tecnologías

- HTML5
- CSS3 (diseño responsivo para celular y computadora)
- JavaScript (`fetch`, `async/await`, `Promise.all`, JSON)
- GitHub Pages para publicarla

## Cómo usarla

1. Abre el link de la app (o descarga `index.html` y ábrelo en el navegador).
2. Escribe tu salario mensual.
3. Elige una moneda para ver la conversión.

Se necesita conexión a internet para cargar los tipos de cambio.

## Autor

[Tu nombre] — Proyecto escolar

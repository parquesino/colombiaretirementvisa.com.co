# colombiaretirementvisa.com.co — landing de Pensionado (EN)

Sitio estático en inglés (Pensioner Visa, $540). Sin build. Deploy = push a `main` → GitHub Pages. Repo: `parquesino/colombiaretirementvisa.com.co`.

> Pendiente verificar: el `CNAME` está vacío — revisar el cableado del dominio.

## Objetivos (iguales en todas las landings)

1. Generar leads por WhatsApp.
2. Vender consultas estratégicas de $80 (100% abonables al contratar).
3. Transmitir: (a) contratar un abogado es una decisión inteligente; (b) Camila Ocampo / Colombian Passport es la firma correcta para contratar.

## Estructura

- `index.html` — landing única (Pensioner Visa, $540).
- `privacy-policy.html` — política de privacidad (sin precios; no tocar).
- Sin CSS compartido: el HTML lleva su propio `<style>` inline.

## Modelo de precio vigente (oct-2026)

- Precio oficial único en la web: **$540 USD** (ex-Protected). Sin nombres de plan (Essential/Protected/Turnkey).
- Essential (descuento) y Turnkey ($2,900) solo existen en consulta; ni mención en web.
- Garantía: reaplicaciones por inadmisión sin honorarios hasta la aprobación. Cada nuevo estudio oficial ($56) lo paga el cliente al Estado. No cubre el rechazo definitivo.
- Tabla a 2 columnas (Servicio | Precio fijo). Beneficiario a **$300** (unificado; el ex-Protected local era $200).
- Caja "Estimated Other Expenses" con cifras propias del sitio (seguro $450–600, records $150, apostilla $140, estatales $160, huellas $320); sin marco de planes. Si cambian, confirmar contra el dueño (guardan variantes "without" no publicadas).

## Reglas vigentes (oct-2026)

1. **Cero fugas**: badges a `#reviews` o `<span>` sin link; logo del footer sin enlace; flotante nativo de WhatsApp (verde `#22C55E`) en vez de Chaty (pixel eliminado).
2. **No inventar cifras**: fuentes válidas son la tarjeta Protected original y lo que pida el dueño.
3. Push a `main` = deploy. Verificar en vivo con hard refresh.
4. No tocar `canonical` ni la `privacy-policy.html`.

# Do Products Pack

Este es el paquete de productos de React, el cual contiene los componentes necesarios para mostrar un producto, su imagen, título y botones para aumentar o disminuir la cantidad del producto.

## Example:

```tsx
<ProductCard
  key={product.id}
  className="bg-dark text-white"
  product={product}
  initialValues={{
    count: 6,
    maxCount: 10,
  }}
>
  {({ reset, increaseBy, isMaxCountReached, count, maxCount }) => (
    <>
      <ProductImage
        className="custom-image"
        style={{ boxShadow: "10px 10px 10px rgba(0,0,0,0.2)" }}
      />
      <ProductTitle className="text-bold" title={product.title} />
      <ProductButtons className="custom-buttons" />

      <button onClick={reset}>Reset</button>
      <button onClick={() => increaseBy(-2)}>-2</button>
      {!isMaxCountReached && <button onClick={() => increaseBy(2)}>+2</button>}

      <span>
        {count} - {maxCount}
      </span>
      {/* {JSON.stringify(args, null, 3)} */}
    </>
  )}
</ProductCard>
```

<!-- docs:arquitectura -->

---

# Arquitectura del proyecto

## Stack

- React 19.2.7
- TypeScript 6.0.3
- Vitest 4.1.8
- Rollup 4.61.1

## Arquitectura

- Compound components con contexto + render props para estado externo.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/components/` | ProductCard, Image, Title, Buttons |
| `src/hooks/` | useProduct |
| `src/index.ts` | API pública |
| `rollup.config.mjs` | Build |

## Puesta en marcha

```bash
npm install
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `npm test` | `vitest run` |
| `npm run test:watch` | `vitest watch` |
| `npm run build` | `npm run test && rollup -c rollup.config.mjs` |

## Notas

- `build` ejecuta tests antes de Rollup.

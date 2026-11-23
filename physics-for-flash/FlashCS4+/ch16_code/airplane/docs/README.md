# Propuesta de migración: TypeScript + Three.js

Esta propuesta describe cómo migrar la simulación `airplane` de Flash CS4+/ActionScript 3 a una aplicación web moderna basada en TypeScript y Three.js.

El objetivo es conservar el carácter didáctico sin importar directamente las clases, el `Stage` ni los timelines de Flash.

## Navegación

- [Análisis del proyecto airplane](../README.md)
- [README de physics-for-flash](../../../../README.md)
- [Tecnologías de transición desde Adobe Flash](../../../../docs/README.md)
- [Entornos heredados y migración](../../../../docs/entornos-heredados-y-migracion.md)
- [README principal del repositorio](../../../../../README.md)

## Tecnologías

- **TypeScript:** modelo físico tipado y mantenible.
- **Three.js:** geometría, cámaras, luces y perspectiva 3D.
- **Vite:** desarrollo y compilación web.
- **Vitest:** pruebas físicas y numéricas.
- **Playwright:** pruebas visuales opcionales.

Una posible ubicación sería `airplane-modern/`, como proyecto independiente o hermano del directorio heredado.

## Arquitectura

```text
airplane-modern/
├── src/
│   ├── physics/
│   │   ├── AircraftState.ts
│   │   ├── Aerodynamics.ts
│   │   ├── RigidBody.ts
│   │   ├── Integrator.ts
│   │   └── Vector.ts
│   ├── scene/
│   │   ├── AircraftView.ts
│   │   ├── GroundView.ts
│   │   └── CameraController.ts
│   ├── input/
│   │   └── FlightControls.ts
│   ├── ui/
│   │   └── FlightInfo.ts
│   └── main.ts
├── tests/
├── index.html
├── package.json
└── vite.config.ts
```

El módulo de `physics/` no debe importar Three.js, manipular el DOM ni depender del renderer.

## Modelo independiente

```ts
interface AircraftState {
  position: Vector3;
  velocity: Vector3;
  orientation: Quaternion;
  angularVelocity: Vector3;
  mass: number;
  inertia: Vector3;
}

interface FlightControls {
  elevator: number;
  aileron: number;
  rudder: number;
  throttle: number;
}

interface AircraftParameters {
  wingArea: number;
  horizontalTailArea: number;
  verticalTailArea: number;
  aileronArea: number;
  airDensity: number;
  gravity: number;
  dragCoefficient: number;
  liftSlope: number;
  maxThrust: number;
}
```

Una interfaz recomendada sería:

```ts
interface AerodynamicResult {
  force: Vector3;
  torque: Vector3;
}

function calculateAerodynamics(
  state: AircraftState,
  controls: FlightControls,
  parameters: AircraftParameters
): AerodynamicResult;
```

## Ecuaciones y fuerzas

El modelo debe calcular por separado:

- Gravedad.
- Arrastre.
- Empuje.
- Sustentación del ala.
- Sustentación y torque de elevadores.
- Sustentación y torque de alerones.
- Sustentación y torque del timón.
- Amortiguamiento angular.

Las fuerzas aerodinámicas pueden calcularse en el sistema local y convertirse después al sistema mundial.

## Convenciones

Definir explícitamente:

- Eje `X`: longitudinal y positivo hacia la nariz.
- Eje `Y`: vertical positivo hacia arriba.
- Eje `Z`: lateral.
- Masa: kilogramos.
- Tiempo: segundos.
- Fuerza: newtons.
- Torque: newton-metros.
- Velocidad angular: radianes por segundo.

Esto evita confundir píxeles históricos de Flash con metros físicos.

## Integración

Usar un bucle independiente del renderizado:

```text
entrada -> física con paso fijo -> nuevo estado -> escena Three.js
```

Configuración inicial recomendada:

- Paso fijo: `1/120` segundos.
- Máximo de pasos por fotograma limitado.
- Rechazo o reducción de pasos excesivamente grandes.
- Pausa y reinicio explícitos.

Primera implementación:

```text
velocidad += aceleración × dt
posición += velocidad × dt
velocidadAngular += aceleraciónAngular × dt
orientación += velocidadAngular × dt
```

Después puede evaluarse semi-Euler, RK4 o integración con cuaterniones normalizados.

## Renderizado

Three.js recibe el estado físico y modifica la representación:

```ts
aircraftMesh.position.copy(state.position);
aircraftMesh.quaternion.copy(state.orientation);
```

Una primera escena puede utilizar:

- `BoxGeometry` para validar controles y física.
- `PlaneGeometry` para la pista.
- Luz direccional y ambiente.
- Cámara fija o que siga al avión.
- Texto DOM para altitud y velocidad.

Después se puede crear una geometría con vértices y caras extraídos del poliedro original.

## Controles

Mantener las teclas originales como valores normalizados:

- Flechas arriba/abajo: elevadores.
- Flechas izquierda/derecha: alerones.
- Control/Shift: timón.
- Espacio/Enter: empuje.
- Escape: pausa.
- `R`: reinicio.
- `C`: cámara.

Flujo recomendado:

```text
teclado -> FlightControls -> física -> AircraftState -> Three.js
```

## Interfaz

Mostrar:

- Altitud.
- Velocidad horizontal.
- Velocidad vertical.
- Empuje.
- Ángulo de elevador.
- Ángulo de alerones.
- Ángulo de timón.
- Estado de cámara.
- Estado pausado o detenido.

## Fases

1. Vectores y estado.
2. Cuerpo rígido.
3. Gravedad y arrastre.
4. Sustentación y superficies.
5. Controles normalizados.
6. Modelo visual y pista.
7. Cámara e interfaz.
8. Pruebas y ajuste frente al proyecto Flash.

## Pruebas

Vitest debe cubrir:

- Velocidad cero: sin sustentación ni arrastre.
- Empuje cero y gravedad activa: caída controlada.
- Fuerza neta cero: aceleración cero.
- Empuje igual al arrastre: velocidad constante aproximada.
- Elevadores neutros: torque de pitch cero.
- Alerones neutros: torque de roll cero.
- Timón neutro: torque de yaw cero.
- `dt = 0`: estado sin cambios.
- `dt` negativo o excesivo: rechazo o límite.
- Reinicio: restaurar estado inicial.
- Estado no finito: falla controlada.

Las pruebas físicas no deben depender del DOM ni de Three.js.

## Pruebas visuales

Playwright puede comprobar opcionalmente:

- Renderizado sin errores.
- Presencia de pista y avión.
- Cambio visible al activar empuje.
- Cambio visible al mover superficies.
- Cámara alternativa.
- Pausa y reinicio.
- Tamaños diferentes de ventana.

Las capturas del SWF sirven como referencia cualitativa, no como comparación visual automática exacta.

## Migración de geometría

Comenzar con `BoxGeometry` para validar física y controles.

Después:

- Crear `BufferGeometry` desde los vértices y caras originales.
- Preservar el centro de masa.
- Agregar materiales por cara si es necesario.
- Separar geometría visual y cuerpo físico.

## Riesgos

- Los ejes y cuaterniones pueden invertir pitch, roll o yaw.
- Las unidades históricas pueden confundir píxeles y metros.
- Los coeficientes no están calibrados frente a una aeronave real.
- Euler explícito puede ser menos estable.
- La normalización de orientaciones puede ser necesaria.
- El modelo no tiene una colisión terrestre completa.
- `.fla` y `.swf` son referencias, no una especificación ejecutable moderna.

## Criterios de aceptación

- Controles equivalentes al original.
- Pausa y reinicio explícitos.
- Paso fijo o limitado documentado.
- Orientación estable sin números inválidos.
- Sustentación y arrastre comprobados mediante pruebas.
- Respuesta terrestre documentada.
- Sin dependencia de Flash Player.
- Diferencias visuales y numéricas identificadas.
- Física separada del renderer.
- Unidades y coordenadas documentadas.

## Recomendación

La primera versión debe ser pequeña y reproducible: física simplificada, controles, reinicio y una escena Three.js básica.

No conviene migrar primero toda la jerarquía AS3. Es preferible extraer el comportamiento físico, validar casos numéricos y reconstruir después el avión, la pista y la cámara.

## Documentación relacionada

- [Análisis del proyecto airplane](../README.md)
- [Tecnologías de transición desde Adobe Flash](../../../../docs/README.md)
- [Entornos heredados y migración](../../../../docs/entornos-heredados-y-migracion.md)

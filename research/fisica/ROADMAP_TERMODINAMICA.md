# Roadmap Técnico: Miguitas V3 - Módulo de Termodinámica 🌡️💥

**Objetivo:** Transformar el MCP de un modelador estructural estático a un simulador físico-químico dinámico capaz de procesar energía, calor y reacciones de disociación.

---

## Fase 1: Enriquecimiento de Datos (La Base de Datos)
Antes de simular calor, los objetos deben saber "cuánto pesan" y "qué tan fuerte se agarran".

### 1.1. Propiedades Atómicas (Masa)
Actualizar la definición de `Atom` para incluir masa atómica.
*   **Dato:** `atomic_mass` (en u.m.a.).
*   **Uso:** Necesario para calcular inercia térmica y energía cinética ($E_k = \frac{1}{2}mv^2$).

### 1.2. Energía de Enlace (Bond Strength)
Los enlaces ya no pueden ser solo líneas. Deben tener un "costo de ruptura".
*   **Nueva Estructura:**
    ```python
    class Bond:
        type: "SINGLE" | "DOUBLE" | "TRIPLE"
        energy_kj_mol: float  # Ej: 413 para C-H, 348 para C-C
        length_pm: float      # Picómetros (opcional para visualización)
    ```
*   **Lógica:** Al crear un enlace con `connect_atoms`, el sistema asignará automáticamente la energía promedio basada en una tabla de consulta (Lookup Table).

---

## Fase 2: El Motor Térmico (Lógica de Simulación)

### 2.1. Estado del Sistema
La molécula gana nuevas variables de estado.
```python
class Molecule:
    temperature_k: float = 298.15  # 25°C por defecto
    total_energy_joules: float = 0.0
```

### 2.2. Herramienta `apply_energy`
Una nueva herramienta para inyectar energía al sistema.
*   **Input:** `joules` (cantidad de calor) o `target_temperature`.
*   **Cálculo:** Usar capacidad calorífica estimada ($Q = mc\Delta T$) para subir la temperatura de la molécula.

### 2.3. Probabilidad de Ruptura (Arrhenius)
Aquí ocurre la magia. Si la energía térmica supera la energía de enlace, el enlace se rompe.
*   **Algoritmo:**
    1.  Calcular energía vibracional promedio por enlace basándose en $T$.
    2.  Si `Vibrational_Energy > Bond_Dissociation_Energy`:
        *   **¡CRACK!** Eliminar el enlace.
        *   Actualizar estado de los átomos a `FREE` (radicales libres).
        *   Notificar al usuario: "El enlace C-H se rompió por exceso de temperatura (600°C)."

---

## Fase 3: Nuevas Herramientas MCP (API)

| Herramienta | Descripción | Argumentos |
| :--- | :--- | :--- |
| `analyze_stability` | Calcula la energía total de enlace (Entalpía de formación). | `molecule_name` |
| `heat_molecule` | Calienta la molécula y simula efectos (vibración/ruptura). | `molecule_name`, `temp_kelvin` |
| `excite_electron` | Mueve un electrón a una capa superior (requiere Absorción de Fotón). | `atom_id`, `energy_ev` |

---

## Fase 4: Estados Excitados y Espectroscopía (Futuro)
Una vez que manejemos energía, podemos simular luz.
1.  **Salto Cuántico:** Si inyectas energía exacta ($\Delta E$), un electrón sube de nivel (ej: $1s \to 2s$).
2.  **Emisión:** Cuando el electrón cae de nuevo, emite un "fotón" (color).
3.  **Resultado:** El MCP podría decirte: "Tu átomo de Cobre calentado está emitiendo luz verde-azulada."

---

## Ejemplo de Flujo Esperado (V3)

1.  **Usuario:** `create_molecule("Propano")`
2.  **Usuario:** `analyze_stability("Propano")`
    *   *MCP:* "Energía de Enlace Total: 4,000 kJ/mol. Estable a 25°C."
3.  **Usuario:** `heat_molecule("Propano", 800)` (800 Kelvin)
    *   *MCP:* "⚠️ **Alerta:** Agitación térmica alta."
    *   *MCP:* "La temperatura superó el umbral de estabilidad C-C."
    *   *MCP:* "💥 **Ruptura:** La molécula se ha partido en un radical Etilo y un radical Metilo."

---

## Diagrama de Clases Propuesto

```mermaid
classDiagram
    class Molecule {
        +float temperature
        +float internal_energy
        +heat(joules)
        +check_bonds_integrity()
    }

    class Bond {
        +Atom a
        +Atom b
        +float dissociation_energy
        +bool is_broken(temp)
    }

    class PhysicsEngine {
        +calculate_heat_capacity(atoms)
        +simulate_vibration(temp)
    }

    Molecule *-- Bond
    Molecule ..> PhysicsEngine : Usa
```
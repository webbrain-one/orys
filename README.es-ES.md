

<div align="center">
  <picture>
    <img alt="Orys Logo" src="./assets/orys-logo.png" width="280"/>
  </picture>
</div>

<h3 align="center">
  Runtime de inferencia de IA ligero para edge
</h3>
<br/>
<p align="center">
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License">
  </a>
  <img src="https://img.shields.io/badge/status-alpha-red" alt="Alpha">
  <img src="https://img.shields.io/badge/rust-1.70+-orange" alt="Rust 1.70+">
</p>

<div align="center">
  <span>
    Runtime de inferencia de alto rendimiento y seguro en memoria para redes neuronales. Desarrollado en Rust para despliegue en edge, con soporte para modelos en JSON y enlaces para Python.
  </span>
</div>

---

## Cómo Funciona

Orys permite la inferencia eficiente de redes neuronales a través de un runtime modular:
- **Cargar modelos** desde formato JSON con validación automática
- **Ejecutar grafos** utilizando ordenamiento topológico para un rendimiento óptimo  
- **Manejar tensores** con operaciones de broadcasting al estilo de NumPy
- **Desplegar en cualquier lugar** con binarios estáticos sin dependencias

## Características Principales

### **Operadores Principales**
- MatMul, Add (con broadcasting), ReLU, Sigmoid
- Operaciones de tensores seguras en memoria con validación de forma
- Optimizado para inferencia por CPU en dispositivos edge

### **Carga de Modelos**
- Formato JSON con esquema legible por humanos
- Detección y validación automática de formatos
- Sistema de carga extensible para formatos futuros

### **Motor de Runtime** 
- Grafo de computación con ejecución topológica
- E/S de tensores con nombre y manejo exhaustivo de errores
- Estadísticas de ejecución y soporte para depuración

### **Integración con Python**
- Compatibilidad con arrays de NumPy y conversión automática
- API estilo Python para carga de modelos e inferencia
- Construido con PyO3 para transferencia de datos sin copia (zero-copy)

### **Optimizado para Edge**
- Dependencias mínimas en runtime
- Enlace estático para despliegue portátil
- Banderas de características configurables para optimización de tamaño

## Inicio Rápido

### Rust
```rust
use orys::prelude::*;

let mut inputs = HashMap::new();
inputs.insert("input".to_string(), ones(vec![1, 784]));

let outputs = run_model("model.json", inputs)?;
let prediction = &outputs["output"];
```

### Python
```python
import orys
import numpy as np

inputs = {"input": np.ones((1, 784), dtype=np.float32)}
outputs = orys.run_model("model.json", inputs)
print(outputs["output"])
```

## Estado de Desarrollo

> [!WARNING]
> Orys está en fase **ALPHA** y debe considerarse experimental.
> La API puede cambiar entre versiones.

## Instalación

### Rust
```bash
cargo add orys
```

### Python
```bash
pip install maturin
cd python-bindings
maturin develop
```

## Licencia

Licenciado bajo la Licencia MIT. Consulta [LICENSE](LICENSE) para más información.

## Construido Con

- **Lenguaje**: [Rust](https://rust-lang.org/) - Seguridad en memoria y rendimiento
- **Enlaces**: [PyO3](https://pyo3.rs/) - Integración con Python
- **Serialización**: [Serde](https://serde.rs/) - Análisis rápido de JSON
- **Tensores**: Implementación personalizada con soporte para broadcasting

## Historial de Estrellas

Gracias por el increíble apoyo 💖

[![Star History Chart](https://api.star-history.com/svg?repos=amosehiguese/orys&type=Date)](https://star-history.com/#amosehiguese/orys&Date)

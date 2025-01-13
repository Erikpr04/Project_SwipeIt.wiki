
# 📊 Algoritmo de Ponderación de Perfiles de SwipeIt

Este algoritmo tiene como objetivo ordenar los perfiles de usuarios en la aplicación **SwipeIt!** utilizando una ponderación basada en dos factores: la diferencia de edad y la distancia. A continuación, se detalla cómo funciona y cómo se aplica la lógica.

## 💡 Descripción General

El algoritmo toma dos factores clave para ordenar los perfiles de usuarios:
1. **Edad**: La diferencia de edad entre el perfil mostrado y el usuario actual.
2. **Distancia**: La distancia entre la ubicación del perfil mostrado y la ubicación del usuario.

Ambos factores se normalizan y se combinan usando una ponderación de:
- 70% para la diferencia de edad.
- 30% para la distancia.

El algoritmo asegura que los perfiles más relevantes (con menor puntaje) son los más cercanos a las preferencias del usuario.

## ⚙️ Funcionamiento del Algoritmo

### 1. **Obtener Perfiles de la Base de Datos**

El algoritmo comienza obteniendo los perfiles de la base de datos que coinciden con los criterios de sexo y orientación sexual del usuario.

### 2. **Cálculo de la Distancia**

Usando la fórmula de Haversine, se calcula la distancia entre el usuario y el perfil mostrado. Este cálculo toma en cuenta las coordenadas geográficas de ambos.


### 3. **Normalización de la Edad y la Distancia**

Ambos factores (edad y distancia) se normalizan en un rango de 0 a 1:
- **Edad**: Se normaliza en función de una diferencia máxima de edad (por ejemplo, 100 años).
- **Distancia**: Se normaliza en función de una distancia máxima relevante (por ejemplo, 20,000 km).

### 4. **Cálculo del Puntaje Ponderado**

El puntaje final de cada perfil se calcula con la siguiente fórmula:
```
puntaje = (0.7 * diferencia de edad normalizada) + (0.3 * distancia normalizada)
```

### 5. **Ordenación de los Perfiles**

Los perfiles se ordenan en función de su puntaje total, de menor a mayor. Los perfiles con menor puntaje son los más cercanos a las preferencias del usuario.

Para el sexo y la orientación sexual se ha decidido tener en cuenta los siguientes aspectos:

-Hombres Heterosexuales: Verán perfiles de mujeres heterosexuales o bisexuales.
-Hombres Homosexuales: Verán perfiles de hombres homosexuales o bisexuales.
-Hombres Bisexuales: Verán perfiles de hombres y mujeres, siempre que la orientación sexual sea bisexual.

-Mujeres Heterosexuales: Verán perfiles de hombres heterosexuales o bisexuales.
-Mujeres Homosexuales: Verán perfiles de mujeres homosexuales o bisexuales.
-Mujeres Bisexuales: Verán perfiles de hombres y mujeres bisexuales.
-Personas No Binarias: Verán todos los perfiles, tanto de hombres,mujeres y no binarios.

## 🔧 Ejemplo de Funcionamiento

Supongamos que el usuario tiene las siguientes características:
- Edad: **25 años**
- Ubicación: **41.35598639470981, 2.0708668587714194** (Coordenadas de Barcelona)
- Sexo: **Hombre**
- Orientación sexual: **Heterosexual**

### Cálculos

- **Diferencia de Edad**:
  - Ana: |25 - 22| = 3 años
  - Juan: |25 - 30| = 5 años
  - Marta: |25 - 27| = 2 años

- **Distancia**:
  - Ana: 5.2 km
  - Juan: 15.6 km
  - Marta: 2.1 km

### Normalización

- **Diferencia de Edad Normalizada**:
  - Ana: 3 / 100 = 0.03
  - Juan: 5 / 100 = 0.05
  - Marta: 2 / 100 = 0.02

- **Distancia Normalizada**:
  - Ana: 5.2 / 20,000 = 0.00026
  - Juan: 15.6 / 20,000 = 0.00078
  - Marta: 2.1 / 20,000 = 0.000105

### Puntaje Final

```
Puntuación de Ana = (0.7 * 0.03) + (0.3 * 0.00026) = 0.021078
Puntuación de Juan = (0.7 * 0.05) + (0.3 * 0.00078) = 0.035234
Puntuación de Marta = (0.7 * 0.02) + (0.3 * 0.000105) = 0.0140315
```

### Ordenación Final

Los perfiles serán ordenados de la siguiente manera (de menor a mayor puntaje):
1. **Marta** (Puntaje: 0.0140315)
2. **Ana** (Puntaje: 0.021078)
3. **Juan** (Puntaje: 0.035234)


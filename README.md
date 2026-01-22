# Flujo n8n: PYMEs en Madrid

Este repo incluye un flujo de n8n que consulta el directorio de unidades económicas del Ayuntamiento de Madrid y genera un CSV con:

- Nombre de la empresa.
- Nombre del representante/contacto (si se puede obtener por dominio).
- Correo del contacto.

## Archivo del flujo

- `n8n/workflows/sme-madrid.json`

## Requisitos

- n8n instalado.
- Variable de entorno `HUNTER_API_KEY` para enriquecer contactos con el API de Hunter.
  - Si no hay dominio o no se configura la clave, el flujo sigue generando el CSV, pero sin contacto.

## Cómo usar

1. Importa `n8n/workflows/sme-madrid.json` en n8n.
2. Configura `HUNTER_API_KEY` en tu entorno de ejecución de n8n.
3. Ejecuta el flujo manualmente.
4. El archivo se guardará como `/files/pymes_madrid.csv` dentro del contenedor/host donde corre n8n.

## Notas de datos

El directorio de unidades económicas no siempre expone representante o email. El flujo intenta inferirlos a partir del dominio web con Hunter, por lo que el resultado depende de la calidad de los datos del portal.

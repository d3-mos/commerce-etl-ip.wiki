Enunciado.

Convertir base de datos de segmento de red en formato ip/cidr a formato 
"deste tal ip hasta tal ip (formato de rangos)" para las IP en México.



Algoritmo.

Descargar archivo con base de datos ip/cidr mundial.

Filtrar registros por México (3996063).

Para cada registros de México.

  Convertir cada ip a formato binario a 4 segmentos de 8 bits.
  Truncar ip en formato binario de acuerdo con bloque CIDR.
  Calcular mínimo del segmento.
  Calcular máximo del segmento.
  
  Crear estructura para tabla ip_cities
  insertar registro en la tabla.


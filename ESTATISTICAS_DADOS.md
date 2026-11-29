# Estatísticas dos dados das feiras livres

Este documento resume o arquivo
[`web/data/equipamento_feira_livre.geojson`](web/data/equipamento_feira_livre.geojson).
Os números são uma fotografia dos dados disponíveis no arquivo e devem ser
recalculados quando ele for atualizado.

## Referência

- **Fonte:** [CRAISA - Santo André](https://www.craisa.com.br/feiras-livres/), Prefeitura
  de Santo André.
- **Sistema de coordenadas:** WGS 84 (EPSG:4326).
- **Licença dos dados das feiras:** verificar as condições de uso da fonte.
- **Registros analisados:** 70 feições: 66 do tipo `LineString` e 4 do tipo
  `MultiLineString`.

## Distribuição por dia de funcionamento

| Dia | Registros | Percentual |
| --- | ---: | ---: |
| Domingo | 14 | 20,0% |
| Segunda-feira | 0 | 0,0% |
| Terça-feira | 12 | 17,1% |
| Quarta-feira | 12 | 17,1% |
| Quinta-feira | 10 | 14,3% |
| Sexta-feira | 9 | 12,9% |
| Sábado | 13 | 18,6% |
| **Total** | **70** | **100,0%** |

## Período de funcionamento

O arquivo não contém uma categoria tradicional/noturna/ou orgânica. Os 70
registros identificam o período diretamente pelos campos de horário:

| Período | Horário | Registros | Percentual |
| --- | --- | ---: | ---: |
| Diurno | 8h às 12h | 66 | 94,3% |
| Noturno | 17h às 20h | 4 | 5,7% |
| **Total** |  | **70** | **100,0%** |

## Quantidade de barracas

A quantidade total abaixo é a soma dos valores registrados em cada feição;
registros em dias diferentes podem corresponder à mesma feira.

- **Soma registrada:** 3.238 barracas.
- **Média por registro:** 46,3 barracas.
- **Mediana:** 47 barracas.
- **Menor valor:** 3.
- **Maior valor:** 105.

### Registros com maiores quantidades

| Feira | Dia | Barracas |
| --- | --- | ---: |
| Vila Pires | Sábado | 105 |
| Vila Luzita | Domingo | 104 |
| Vila Guiomar | Domingo | 101 |

### Registros com menores quantidades

Não há registros com zero barracas. A tabela lista os três menores valores:

| Feira | Dia | Barracas |
| --- | --- | ---: |
| Jardim Santo Antônio | Quarta-feira | 3 |
| Vila Camilópolis | Terça-feira | 3 |
| Parque Jaçatuba | Domingo | 4 |

## Nomes, endereços e coordenadas

- **Bairros distintos:** 56.
- **Endereços distintos:** 70.
- **IDs distintos:** 70.
- **Vértices de coordenadas distintos:** 251.
- **Registros sem endereço preenchido:** 0.
- **Limites dos vértices observados:** longitude de -46,56136461 a
  -46,48045101; latitude de -23,74070128 a -23,61852483.

## Extensão das feições geográficas

Como o arquivo contém linhas em vez de pontos, a extensão aproximada de cada
feira foi calculada pela distância dos segmentos das suas geometrias:

- **Comprimento total aproximado:** 15,0 km.
- **Comprimento médio por registro:** 196,8 m.
- **Comprimento mediano:** 176,4 m.
- **Menor extensão:** 15,1 m.
- **Maior extensão:** 577,8 m.

Os totais representam registros presentes na fonte, não necessariamente
quantidades de feiras ou locais únicos: uma feira pode ocorrer em mais de um
dia, e mais de um registro pode compartilhar coordenadas.

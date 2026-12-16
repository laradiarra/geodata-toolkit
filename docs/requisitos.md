# Requisitos: Geodata Toolkit

| | |
|---|---|
| Versão do documento | 0.1 |
| Data | 16/12/2026 |
| Responsável | Lara Diarra |

## Requisitos funcionais

### Módulo `coordinates` (prioridade)

| ID | Requisito |
|---|---|
| RF-01 | Converter uma coordenada em graus, minutos e segundos (GMS/DMS) para graus decimais |
| RF-02 | Converter uma coordenada em graus decimais para GMS/DMS |
| RF-03 | Reconhecer o hemisfério tanto por letra (N, S, E, W, L, O) quanto por sinal (+ ou -) |
| RF-04 | Aceitar variações de escrita: com e sem espaços, diferentes símbolos de grau, minuto e segundo |
| RF-05 | Rejeitar latitudes fora de -90 a 90 e longitudes fora de -180 a 180 |
| RF-06 | Rejeitar minutos ou segundos maiores ou iguais a 60 |
| RF-07 | Converter uma lista de coordenadas e informar quais não puderam ser convertidas, e por quê |

### Módulos seguintes

| ID | Requisito |
|---|---|
| RF-08 | Verificar se um ponto está dentro de um limite geográfico informado (por exemplo, o Brasil) |
| RF-09 | Exportar registros processados para CSV |
| RF-10 | Exportar registros processados para GeoJSON |
| RF-11 | Padronizar nomes de colunas, espaços e acentos em planilhas |

## Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF-01 | O núcleo não depende de interface gráfica ou aplicação web |
| RNF-02 | Mensagens de erro indicam o valor problemático e o motivo |
| RNF-03 | Cada função pública tem testes automatizados |
| RNF-04 | O pacote pode ser instalado e importado por outros projetos |
| RNF-05 | Código e identificadores em inglês; documentação em português |

## Casos de teste iniciais para RF-01

| Entrada | Saída esperada |
|---|---|
| `23°32'51"S` | `-23.5475` |
| `23° 32' 51" S` | `-23.5475` |
| `46°38'10"W` | `-46.636111…` |
| `15°47'38"N` | `15.793888…` |
| `23°60'00"S` | Erro: minutos devem ser menores que 60 |
| `95°00'00"N` | Erro: latitude fora do intervalo |

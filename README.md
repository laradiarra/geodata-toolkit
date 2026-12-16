# Geodata Toolkit

Biblioteca Python para validar, converter, normalizar, enriquecer e exportar dados geoespaciais vindos de planilhas.

> Projeto autoral e independente. Os exemplos usam apenas dados sintéticos ou públicos.

🚧 **Status:** em construção. Primeiro módulo em desenvolvimento: `coordinates`.

## O problema

Dados geográficos costumam chegar em planilhas com coordenadas em formatos diferentes (graus, minutos e segundos misturados com graus decimais), erros de digitação, valores fora dos limites e estruturas inconsistentes. Antes de qualquer análise, alguém precisa identificar e corrigir tudo isso, e normalmente esse trabalho é refeito do zero em cada projeto.

O Geodata Toolkit reúne essas funções em módulos reutilizáveis, que qualquer projeto pode importar.

## Módulos

| Módulo | Responsabilidade | Status |
|---|---|---|
| `coordinates` | Reconhecer, validar e converter coordenadas GMS/DMS ↔ decimal | Em desenvolvimento |
| `normalize` | Padronizar planilhas antes do processamento geográfico | Planejado |
| `enrich` | Relacionar pontos a camadas territoriais (UF, município etc.) | Planejado |
| `export` | Exportar resultados para CSV e GeoJSON | Planejado |

## Exemplo de uso (planejado)

```python
from geodata_toolkit.coordinates.convert import dms_to_decimal

dms_to_decimal("23°32'51\"S")
# -23.5475
```

Os nomes das funções podem mudar até a primeira versão publicada.

## Princípios

- **Núcleo independente de interface:** as funções não dependem de aplicação web ou gráfica.
- **Um módulo por responsabilidade:** conversão, validação, normalização e exportação ficam separadas.
- **Erros compreensíveis:** quando um valor é inválido, a mensagem diz qual valor e por quê.
- **Testado:** cada função tem testes com casos reais de planilhas, incluindo os estranhos.

## Estrutura do repositório

```
geodata-toolkit/
├── src/geodata_toolkit/
│   ├── coordinates/        # parse, validate, convert
│   ├── normalize/
│   ├── enrich/
│   ├── export/
│   ├── errors.py
│   └── log.py
├── tests/                  # espelha src/
├── examples/
└── docs/
```

## Roteiro

- [ ] Conversão GMS/DMS → decimal
- [ ] Conversão decimal → GMS/DMS
- [ ] Reconhecimento de formatos variados (com e sem espaços, aspas diferentes, hemisfério por letra ou sinal)
- [ ] Validação de limites geográficos
- [ ] Conversão em lote (vários registros)
- [ ] Exportação para CSV e GeoJSON
- [ ] Normalização de planilhas
- [ ] Enriquecimento com camadas territoriais
- [ ] Testes automáticos no GitHub Actions

## Projetos que usam o toolkit

- [territorio-vivo](https://github.com/SEU-USUARIO/territorio-vivo)
- [protected-areas-data](https://github.com/SEU-USUARIO/protected-areas-data)

## Autora

Lara Diarra
